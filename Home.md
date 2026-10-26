# Taller de Docker

**Curso:** Diseño y Arquitectura de Software — Universidad de La Sabana
**Taller:** Docker, Docker Compose, balanceo de carga con Traefik y registro de imágenes

## Integrantes

**[REEMPLAZA ESTA LÍNEA: nombres y correos institucionales, igual que en `integrantes.txt`]**

## Propósito

En este taller se construyen imágenes propias a partir de una aplicación web sencilla en Python (Flask + Redis) aplicando buenas prácticas: versiones fijas, orden de capas, `.dockerignore`, usuario sin privilegios y `HEALTHCHECK`. Luego se orquestan varios servicios con Docker Compose, se reparte la carga entre 5 réplicas con Traefik, se publica la imagen en Docker Hub y, por último, se contenteriza el servidor de un proyecto Java con un Dockerfile *multi-stage*.

## Enlaces

- Repositorio del taller: https://github.com/vykymoon/DYAS-Docker
- Imagen en Docker Hub: https://hub.docker.com/r/victorlume/friendlyhello
- Repositorio del proyecto: https://github.com/vykymoon/rpg-character-creator (rama `mejoras-ui`)

## Contenido

1. [Imágenes](#1-imágenes)
2. [Caché de capas](#2-caché-de-capas)
3. [Docker Compose](#3-docker-compose)
4. [Balanceo de carga con Traefik](#4-balanceo-de-carga-con-traefik)
5. [Registro (Docker Hub)](#5-registro-docker-hub)
6. [Proyecto: Dockerfile multi-stage](#6-proyecto-dockerfile-multi-stage)
7. [Reflexión final](#7-reflexión-final)

---

## 1. Imágenes

### Paso 1: primer Dockerfile (`hello-world/`)

```dockerfile
FROM busybox:1.37
COPY hello /
RUN cat /hello
```

| Directiva | Para qué sirve |
|---|---|
| `FROM` | Imagen base. Se usa una versión fija (`1.37`) para que el resultado no cambie con el tiempo. |
| `COPY` | Copia un archivo del *build context* a la imagen. |
| `RUN` | Ejecuta un comando **durante la construcción** de la imagen. |

Se construyó con `docker build --progress=plain -t helloapp:v1 .`. En la salida se ve el `hello` impreso por el `RUN cat /hello`:

![Salida del build de hello-world](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/01-hello-world-build.png)

```
IMAGE         ID             DISK USAGE   CONTENT SIZE
helloapp:v1   7a8050333f29   6.79MB       2.22MB
```

### Pasos 2 y 3: aplicación web `friendlyhello/`

Aplicación Flask que cuenta visitas con Redis y se sirve con **gunicorn** (servidor de producción, en lugar del servidor de desarrollo de Flask).

#### Dockerfile

```dockerfile
# Imagen base oficial de Python, con versión fija
FROM python:3.14-slim

WORKDIR /app

# Primero solo las dependencias: esta capa se reutiliza mientras requirements.txt no cambie
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Después el código de la aplicación
COPY . .

# Usuario sin privilegios para ejecutar la aplicación
RUN useradd --system --create-home app
USER app

ENV NAME=World
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

#### Buenas prácticas aplicadas

| Práctica | Cómo se aplicó |
|---|---|
| Versiones fijas | `python:3.14-slim` y `requirements.txt` con `Flask==3.1.3`, `redis==8.1.0`, `gunicorn==26.2.0` |
| Orden de capas | Las dependencias se instalan **antes** de copiar el código (ver [Caché de capas](#2-caché-de-capas)) |
| `.dockerignore` | Excluye `data/`, los archivos de Compose, `Dockerfile*`, `.git` y `__pycache__/` |
| Usuario sin privilegios | `USER app` |
| `HEALTHCHECK` | Consulta `/health`, que no depende de Redis |
| Servidor de producción | `gunicorn` en lugar del servidor de desarrollo de Flask |

#### Revisión del Dockerfile

`docker build --check .` terminó sin advertencias:

![docker build --check sin advertencias](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/02-build-check.png)

#### Ejecución

```
docker build -t friendlyhello .
docker run --rm -p 4000:8000 friendlyhello
```

Sin Redis, la página responde pero el contador queda deshabilitado, como se espera en este paso:

![Página sin Redis](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/03-pagina-sin-redis.png)

Estado del contenedor y usuario con el que corre la aplicación:

```
$ docker ps
CONTAINER ID   IMAGE           STATUS                        PORTS
21cb23e33b98   friendlyhello   Up About a minute (healthy)   0.0.0.0:4000->8000/tcp

$ docker exec 21cb23e33b98 id
uid=999(app) gid=999(app) groups=999(app)
```

El contenedor aparece `healthy` y corre como el usuario `app`, no como `root`.

### Problema encontrado: `Control server error` en gunicorn

Con `useradd --system --no-create-home app`, el log de gunicorn mostró:

```
[ERROR] Control server error: [Errno 13] Permission denied: '/home/app'
```

Esta versión de gunicorn intenta crear un socket de control dentro del directorio *home* del usuario. Como se había creado sin directorio *home*, el usuario `app` no podía crearlo. La aplicación sí funcionaba, pero el error quedaba en el log. Se resolvió cambiando a `useradd --system --create-home app`. Después del cambio, el log muestra:

```
[INFO] Control socket listening at /home/app/.gunicorn/gunicorn.ctl
```

El usuario sigue sin privilegios; solo tiene su propia carpeta.

---

## 2. Caché de capas

Cada instrucción del Dockerfile que modifica archivos (`COPY`, `RUN`) genera una **capa**. Docker reutiliza (`CACHED`) las capas que no cambiaron, **pero si una capa cambia, todas las que vienen después se reconstruyen**.

### Experimento

Se comparó el Dockerfile normal con una variante (`Dockerfile.malo`) que solo cambia el orden: copia todo el código **antes** de instalar las dependencias.

| | Dockerfile normal | `Dockerfile.malo` |
|---|---|---|
| Orden | `COPY requirements.txt` → `RUN pip install` → `COPY . .` | `COPY . .` → `RUN pip install` |
| Cambio hecho | Se editó `app.py` | Se editó `app.py` |
| `RUN pip install` | `CACHED` | Se vuelve a ejecutar (7.6 s) |
| **Tiempo total del build** | **2.49 s** | **12.08 s** |

El orden correcto fue unas 5 veces más rápido. En la primera medición del orden correcto, tras el primer cambio, el build tardó 2.96 s.

#### Orden correcto: la capa de dependencias queda en caché

![RUN pip install aparece como CACHED](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/06-cache-bueno-cached.png)

![Tiempo del build con el orden correcto: 2.49 s](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/07-cache-bueno-tiempo.png)

#### Orden incorrecto: las dependencias se reinstalan

![RUN pip install se ejecuta de nuevo, 7.6 s](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/04-cache-malo-pip-reinstala.png)

![Tiempo del build con el orden incorrecto: 12.08 s](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/05-cache-malo-tiempo.png)

### Respuesta a la pregunta de discusión

> ¿Qué pasaría si el Dockerfile tuviera `COPY . .` antes de `RUN pip install`?

Cualquier edición de `app.py` cambia el contenido de la capa `COPY . .`. Como `pip install` viene después de esa capa, Docker la considera inválida y vuelve a descargar e instalar todas las dependencias, aunque `requirements.txt` no haya cambiado. En la práctica eso significó pasar de 2.49 s a 12.08 s en una aplicación de solo tres dependencias.

Con el orden correcto, las dependencias (que cambian poco) quedan en una capa propia que se reutiliza, y solo se reconstruyen las capas del código (que cambia mucho). En un proyecto Java con Maven, que descarga muchas más librerías, la diferencia sería de minutos.

---

## 3. Docker Compose

Con Compose se describen en un archivo YAML los dos servicios de la aplicación (`web` y `redis`) y se levantan juntos. Los servicios comparten una red y se encuentran por su nombre, por eso la aplicación se conecta a `host="redis"`.

### `docker-compose.yaml`

```yaml
services:
  web:
    build: .
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

| Elemento | Explicación |
|---|---|
| `build: .` | `web` se construye con el Dockerfile de la carpeta; `redis` usa una imagen ya publicada. |
| `volumes: ./data:/data` | Los datos de Redis se guardan en la carpeta `data/` del equipo y sobreviven a la eliminación del contenedor. |
| `healthcheck` + `depends_on: condition: service_healthy` | `web` no arranca hasta que Redis responde. Un `depends_on` sin condición solo espera a que el contenedor **inicie**, no a que esté listo. |

La carpeta `data/` está excluida del repositorio con `.gitignore`.

### Servicios funcionando

Con `docker compose up -d --build`, ambos servicios quedan en estado `healthy`:

![docker compose ps con redis y web healthy](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/08-compose-ps-healthy.png)

El contador de visitas ya funciona y aumenta al recargar:

![Contador de visitas en 2](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/09-compose-contador-visits-2.png)

### Persistencia de los datos

Se ejecutó `docker compose down` y luego `docker compose up -d`. El contenedor `web` es **nuevo** (cambió el *hostname*, de `6b93e95fb771` a `5669a0743ad9`) pero el contador **continuó** (de 2 a 3) en lugar de volver a 1, porque Redis guardó su información en la carpeta `data/`:

![Tras reiniciar, el contador continúa en 3 con otro hostname](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/10-compose-persistencia-visits-3.png)

Esto muestra la diferencia entre la capa de escritura de un contenedor, que se pierde al eliminarlo, y un volumen, que conserva los datos.

---

## 4. Balanceo de carga con Traefik

Se ejecutaron **5 réplicas** del servicio `web` detrás de Traefik, que reparte las peticiones entre ellas.

### `docker-compose.traefik.yaml`

```yaml
services:
  web:
    build: .
    depends_on:
      redis:
        condition: service_healthy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`localhost`)"
      - "traefik.http.routers.web.entrypoints=web"
      - "traefik.http.services.web.loadbalancer.server.port=8000"
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
  traefik:
    image: traefik:v3.7
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedByDefault=false"
      - "--entrypoints.web.address=:4000"
    ports:
      - "4000:4000"
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
```

Diferencias con el Compose anterior:

- `web` **ya no publica puertos**: solo Traefik recibe tráfico desde fuera.
- Traefik lee las **etiquetas** (`labels`) para saber a qué contenedores enviar tráfico, en qué puerto y con qué regla.
- Traefik solo envía tráfico a réplicas en estado `healthy`; por eso es importante el `HEALTHCHECK` del Dockerfile.

Comandos:

```
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

### Las 5 réplicas arrancando

Justo después del `up`, las réplicas aparecen con `health: starting`:

![Las 5 réplicas iniciando](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/11-traefik-ps-5-replicas-iniciando.png)

Pasados unos segundos, las 5 réplicas de `web`, `redis` y `traefik` están en marcha y `healthy`:

![docker ps con las 5 réplicas healthy](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/13-traefik-docker-ps-5-replicas.png)

### Cada petición la atiende una réplica distinta

Al recargar `http://localhost:4000`, el *hostname* cambia entre las 5 réplicas, y el contador sigue aumentando (de 51 a 55) porque todas comparten el mismo Redis:

| Visita | Hostname | Réplica |
|---|---|---|
| 51 | `74c25b87e6ad` | `friendlyhello-web-1` |
| 52 | `dab0c99cab58` | `friendlyhello-web-4` |
| 53 | `ef2cb973494b` | `friendlyhello-web-2` |
| 54 | `169c264667db` | `friendlyhello-web-5` |
| 55 | `e03deb0d9ea9` | `friendlyhello-web-3` |

Los hostnames coinciden con la columna `CONTAINER ID` del `docker ps` anterior.

![Visita 51, hostname 74c25b87e6ad](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/15-host-74c25b87e6ad.png)
![Visita 52, hostname dab0c99cab58](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/16-host-dab0c99cab58.png)
![Visita 53, hostname ef2cb973494b](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/17-host-ef2cb973494b.png)
![Visita 54, hostname 169c264667db](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/18-host-169c264667db.png)
![Visita 55, hostname e03deb0d9ea9](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/19-host-e03deb0d9ea9.png)

### Dashboard de Traefik

Vista general en `http://localhost:8080`:

![Dashboard de Traefik](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/12-traefik-dashboard.png)

Detalle del servicio `web@docker`: el balanceador tiene las **5 réplicas** (`172.18.0.4` a `172.18.0.8`, puerto 8000) en estado `UP`, con la regla ``Host(`localhost`)``:

![Servidores del servicio web@docker](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/14-traefik-servers-web.png)

### Alcance de la demostración

Las 5 réplicas corren en la **misma máquina**: si esa máquina falla, fallan todas, así que esto reparte la carga pero no da alta disponibilidad. Además, `--api.insecure=true` deja el dashboard sin autenticación y montar `docker.sock` le da a Traefik control sobre Docker, por lo que esta configuración solo es aceptable en un entorno local de pruebas.

---

## 5. Registro (Docker Hub)

Imagen publicada: https://hub.docker.com/r/victorlume/friendlyhello

### Comandos

```
docker login -u victorlume
docker build -t victorlume/friendlyhello:0.1.0 -t victorlume/friendlyhello:latest .
docker push victorlume/friendlyhello:0.1.0
docker push victorlume/friendlyhello:latest
```

Se usa una etiqueta de versión fija (`0.1.0`) además de `latest`. Si se publica una versión nueva, `0.2.0` y `latest` apuntarán a la misma imagen y `0.1.0` seguirá disponible.

### Problema encontrado: token con permisos insuficientes

El primer `docker push` falló con:

```
authentication required - access token has insufficient scopes
```

![Error de permisos del token](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/20-push-error-token.png)

El *Personal Access Token* se había creado con permisos de solo lectura. Se creó otro con permisos **Read & Write**, se hizo `docker logout` y `docker login` de nuevo, y se repitió el push.

### Publicación correcta

![Los dos push exitosos](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/21-push-correcto.png)

Las dos etiquetas apuntan a la misma imagen: en el segundo push todas las capas dicen `Layer already exists` y ambas muestran el mismo *digest*.

![Etiquetas 0.1.0 y latest en Docker Hub](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/22-dockerhub-tags.png)

### Ejercicio 1: usar la imagen publicada propia

Se cambió `build: .` por `image: victorlume/friendlyhello:0.1.0` en `docker-compose.yaml`, después de borrar la imagen local (`docker rmi`) para forzar la descarga desde el registro. En la columna `IMAGE` se ve que `web` usa la imagen de Docker Hub y ambos servicios quedan `healthy`:

![docker compose ps con la imagen publicada](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/23-ejercicio1-compose-ps.png)

La aplicación funciona y el contador continúa gracias a los datos de Redis (`Visits: 57`):

![Aplicación funcionando con la imagen del registro](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/24-ejercicio1-pagina.png)

> Un error durante este ejercicio: se pegó por accidente el texto `docker rmi ...` al final de la línea `image:`, y Compose respondió `invalid reference format`. La línea `image:` debe contener solo el nombre de la imagen.

### Ejercicio 2: usar la imagen de un compañero

Se cambió la imagen por la de un compañero: `danielsan09/friendlyhello:0.1.0`. En `docker compose ps` se ve su imagen en el servicio `web`, con ambos servicios `healthy`:

![docker compose ps con la imagen de un compañero](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/25-ejercicio2-compose-ps.png)

Después se restauró la imagen propia en el archivo.

---

## 6. Proyecto: Dockerfile multi-stage

Repositorio del proyecto: https://github.com/vykymoon/rpg-character-creator
Rama con los archivos de Docker: [`mejoras-ui`](https://github.com/vykymoon/rpg-character-creator/tree/mejoras-ui)

### Qué se contenteriza y por qué

El proyecto es un creador de personajes RPG: una aplicación de escritorio **JavaFX** (Java 17, Maven) sin base de datos. Una interfaz gráfica de escritorio no es adecuada para un contenedor, pero el proyecto incluye un **servidor multijugador por WebSocket sin interfaz** (`ServerMain`, puerto 8887), que sí se puede ejecutar en un contenedor.

Se revisó el código y ese servidor solo usa las capas `domain` y `application`, sin JavaFX ni archivos del disco. Por eso JavaFX se excluye de la imagen final.

![Archivos de Docker en la raíz del proyecto](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/26-proyecto-archivos.png)

### Dockerfile multi-stage

```dockerfile
# syntax=docker/dockerfile:1

# Etapa 1: compilar con Maven y reunir las dependencias de ejecución
FROM maven:3.9.16-eclipse-temurin-21-noble AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp -q package -DskipTests \
 && mvn -B -ntp -q dependency:copy-dependencies \
      -DoutputDirectory=/libs -DincludeScope=runtime -DexcludeGroupIds=org.openjfx \
 && cp target/rpg-character-creator-*.jar /libs/

# Etapa 2: imagen final solo con el JRE, el .jar y sus librerías
FROM eclipse-temurin:21.0.12.1_1-jre-noble
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY --from=build --chown=app:app /libs /app/libs
USER app

ENV SERVER_PORT=8887
EXPOSE 8887

HEALTHCHECK --interval=30s --timeout=3s --start-period=15s --retries=3 \
  CMD bash -c 'exec 3<>/dev/tcp/127.0.0.1/${SERVER_PORT}' || exit 1

ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-cp", "/app/libs/*", "com.proyecto.rpg.adapters.server.ServerMain"]
CMD ["8887"]
```

| Elemento | Explicación |
|---|---|
| Dos etapas | La primera tiene JDK y Maven y compila; la imagen final solo copia el `.jar` y las librerías. Maven y el código fuente no llegan a producción. |
| `COPY pom.xml` antes de `COPY src` | Las dependencias se descargan en una capa propia que se reutiliza mientras el `pom.xml` no cambie. |
| `--mount=type=cache` | Caché de BuildKit para las dependencias de Maven entre *builds*. |
| `-DexcludeGroupIds=org.openjfx` | El servidor no usa JavaFX, así que no se incluye en la imagen. |
| `USER app` | El proceso no corre como `root`. |
| `HEALTHCHECK` por TCP | El servidor usa WebSocket y no tiene endpoint HTTP, así que se comprueba que el puerto acepte conexiones. |
| `MaxRAMPercentage=75` | La JVM respeta el límite de memoria del contenedor. |

### `.dockerignore`, Compose y variables de entorno

- `.dockerignore`: excluye `target/`, `.git/`, `.idea/`, `docs/`, `perf/`, `.env` y similares.
- `docker-compose.yml`: levanta el servidor y toma el puerto de la variable `SERVER_PORT`.
- `.env.example`: documenta la variable. El `.env` real queda fuera del repositorio con `.gitignore`.

### Aplicación funcionando

Con `docker compose up -d --build`, el contenedor `rpg-servidor-1` queda `healthy`, el log muestra que el servidor escucha en el puerto 8887 y el proceso corre como `uid=999(app)`, es decir, sin privilegios:

![Contenedor healthy, log del servidor y usuario sin privilegios](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/27-proyecto-healthy-log-id.png)

> Los tres avisos `SLF4J: No SLF4J providers were found` del log no son un error: la librería Java-WebSocket no encontró una herramienta de logs y usa una vacía.

Los archivos se subieron al repositorio del proyecto en el commit `e31d8c2`:

![Commit con el Dockerfile multi-stage y el compose](https://raw.githubusercontent.com/vykymoon/DYAS-Docker/main/images/28-proyecto-commit-github.png)

### Decisiones

- **Java 21 en las imágenes:** el proyecto compila con `<release>17</release>`, y el JDK/JRE 21 ejecuta ese código sin problema.
- **Healthcheck por TCP:** el servidor no expone HTTP ni usa Spring Boot Actuator.
- **Solo el servidor:** la interfaz JavaFX necesita pantalla y no se contenteriza.

---

## 7. Reflexión final

> **Borrador:** está escrito con lo que ocurrió en este taller. Léelo, ajústalo y reescribe con tus palabras lo que no suene a ti antes de entregarlo.

### ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Una **imagen** es una plantilla de solo lectura con el sistema base, las librerías y el código; un **contenedor** es una instancia en ejecución de esa imagen. De la misma imagen `friendlyhello` se levantaron 5 contenedores a la vez (las réplicas detrás de Traefik), cada uno con su propio *hostname*, y se pudieron eliminar sin afectar la imagen.

Lo que un contenedor escribe mientras corre va a su **capa de escritura**, que desaparece cuando se elimina. Un **volumen** vive fuera del contenedor. Lo comprobé con el contador de visitas: tras `docker compose down` el contenedor `web` era otro (cambió el *hostname*), pero el contador continuó de 2 a 3 porque Redis guardaba sus datos en la carpeta `data/`. Si esos datos hubieran estado solo en la capa de escritura, el contador habría vuelto a 1.

### ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Cada instrucción genera una capa, y cuando una capa cambia, Docker reconstruye esa capa y todas las siguientes. Si `COPY . .` va antes de `pip install`, cualquier cambio en `app.py` obliga a reinstalar todas las dependencias. En la prueba, con el orden correcto el build tardó 2.49 s (con `pip install` en `CACHED`) y con el orden incorrecto 12.08 s. Por eso se copian primero los archivos que cambian poco (`requirements.txt`, `pom.xml`) y al final el código, que cambia todo el tiempo. En el Dockerfile del proyecto Java se aplicó lo mismo copiando el `pom.xml` antes que `src`, de modo que las dependencias de Maven queden en su propia capa.

### ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Porque las 5 réplicas comparten la misma máquina, el mismo Docker y el mismo Traefik. Si el equipo se apaga, se cae la red o falla Docker, fallan las 5 a la vez. Además, el único Redis y el único Traefik siguen siendo puntos únicos de falla. Las réplicas sirven para repartir la carga (se vio cómo el *hostname* cambiaba en cada visita), pero la alta disponibilidad exige distribuir las réplicas en varios nodos con un orquestador como Kubernetes.

### ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

Si alguien compromete la aplicación y el proceso corre como `root`, tendría permisos de administrador dentro del contenedor, y combinado con otra falla podría afectar al equipo anfitrión. Por eso las imágenes del taller usan un usuario sin privilegios (`USER app`): lo verifiqué con `docker exec ... id`, que mostró `uid=999(app)`.

Las herramientas de compilación (Maven, el JDK, el código fuente) en la imagen final aumentan su tamaño y su superficie de ataque: más programas que pueden tener vulnerabilidades y que un atacante podría usar. En el proyecto, el Dockerfile *multi-stage* deja Maven y el código fuente en la primera etapa y la imagen final solo lleva el JRE, el `.jar` y sus librerías. También quedó fuera JavaFX, porque el servidor no lo usa.

### Qué aprendí

- Los errores reales aparecen al ejecutar: el error de permisos de gunicorn con `--no-create-home` o el token de Docker Hub sin permisos de escritura no se veían leyendo la guía.
- Un contenedor `healthy` no es lo mismo que uno que arrancó: el `HEALTHCHECK` y `depends_on` con condición evitan que los servicios se usen antes de estar listos.
- Contenterizar un proyecto exige entender qué parte realmente puede correr en un contenedor: en el proyecto RPG fue el servidor, no la interfaz JavaFX.
