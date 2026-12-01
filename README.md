## Despliegue en AWS

El proyecto está desplegado en AWS (cuenta AWS Academy Learner Lab, región `us-east-1`). El backend completo corre en una sola instancia EC2 con Docker Compose, detrás de Amazon API Gateway, que valida los tokens de Microsoft Entra ID. El frontend se publica en Vercel.

### URL del despliegue

| Recurso | Dirección |
|---|---|
| Frontend (Vercel) | https://e-maintenance-cloud.vercel.app |
| API (API Gateway) | https://2pf5hyb1mg.execute-api.us-east-1.amazonaws.com |
| Instancia EC2 (IP elástica) | 34.228.207.97 |

### Arquitectura en la nube

```mermaid
flowchart LR
    U[Usuario] --> V[Frontend en Vercel<br/>React + Vite + MSAL]
    V -. login .-> E[Microsoft Entra ID]
    V -->|Bearer JWT| AG[Amazon API Gateway<br/>HTTP API · authorizer JWT]
    AG -->|HTTP :8080| EC2[EC2 t3.large<br/>Docker Compose]
    subgraph EC2
        GW[api-gateway] --> MS[Microservicios]
        MS --> MQ[(RabbitMQ<br/>2 nodos + HAProxy)]
        MS --> KF[(Kafka<br/>3 brokers + 3 Zookeeper)]
        MS --> PG[(PostgreSQL)]
    end
```

| Componente | Servicio |
|---|---|
| IDaaS | Microsoft Entra ID (tokens v2, roles `Usuario` y `Admin`) |
| API Manager | Amazon API Gateway (HTTP API) con authorizer JWT |
| Cómputo | Amazon EC2, una instancia con Docker Compose |
| Mensajería | Clúster RabbitMQ de 2 nodos y clúster Kafka de 3 brokers, dentro de la instancia |
| Frontend | Vercel, conectado al repositorio de GitHub |

### API Gateway

- **Tipo:** HTTP API (`emaintenance-api`), con una integración HTTP hacia `http://<IP elástica>:8080/{proxy}`.
- **Rutas:** `ANY /{proxy+}` con el authorizer `entra-id`, y `OPTIONS /{proxy+}` **sin** authorizer, porque el navegador no envía token en el preflight de CORS.
- **Authorizer JWT:** origen de identidad `$request.header.Authorization`; emisor `https://login.microsoftonline.com/<tenant id>/v2.0`; audiencia, el client ID del registro de la API.
- **CORS:** orígenes del frontend (Vercel y `http://localhost:5173`), cabeceras `authorization` y `content-type`, métodos `GET`, `POST`, `PUT`, `PATCH`, `DELETE` y `OPTIONS`.
- **Sin token:** responde `401` desde API Gateway, antes de llegar al backend.

El puerto 8080 de la instancia sigue abierto, pero el gateway y cada microservicio vuelven a validar el JWT, por lo que sin token siguen respondiendo `401`.

### Instancia EC2

| Parámetro | Valor |
|---|---|
| Tipo | `t3.large` (2 vCPU, 8 GiB); el Learner Lab no permite `t3.xlarge` |
| Sistema | Ubuntu Server 24.04 LTS (x86) |
| Disco | 40 GiB gp3 |
| Swap | 4 GB (`/swapfile`) |
| Security group | SSH (22) y TCP 8080 |
| IP | Elastic IP, para que la dirección no cambie al detener e iniciar la instancia |

Para que el stack completo entre en 8 GB, el archivo `docker-compose.aws.yml` agrega límites de memoria sobre el compose base, sin cambiar puertos, redes ni volúmenes:

| Componente | Límite |
|---|---|
| Brokers de Kafka | Heap máximo de 384 MB |
| Microservicios Spring Boot | Heap máximo de 192 a 256 MB, con `-XX:+UseSerialGC` |
| Kafka-UI | Heap máximo de 192 MB |
| Nodos de RabbitMQ | 1 GB por contenedor |
| `prediccion-ml` | 768 MB por contenedor |

También le pasa a `admin-rabbitmq` el origen permitido (`APP_CORS_ALLOWED_ORIGINS`), ya que ese servicio valida el `Origin` por su cuenta.

### Despliegue en la instancia

Tras instalar Docker en la instancia (más Git y tmux) y crear el swap:

```bash
git clone https://github.com/gonzalopalma22/EMaintenance.git
cd EMaintenance
nano .env                                   # mismas variables que en local; CORS_ORIGIN = URL del frontend
export COMPOSE_FILE=docker-compose.yml:docker-compose.aws.yml
docker network create emaintenance-net
export COMPOSE_PARALLEL_LIMIT=2
docker compose build
docker compose up -d
docker compose ps -a
```

- El `.env` no está en el repositorio: se crea a mano en el servidor.
- `COMPOSE_FILE` hay que exportarlo en cada sesión SSH nueva.
- La compilación toma unos 5 minutos en esta instancia, y conviene correrla dentro de `tmux`.
- En el primer arranque, `docker compose up -d` puede abortar porque `rabbit-1` tarda en pasar su chequeo de salud: se repite el comando y levanta el resto.
- Los servicios Spring tardan algunos minutos en responder. Cuando termina, `rabbit-init` y `kafka-init` quedan en `Exited (0)`.
- Kafka-UI no está expuesto a internet: se abre por túnel SSH (`ssh -L 8090:127.0.0.1:8090 ubuntu@<IP elástica>`) en `http://localhost:8090`.

### Frontend en Vercel

1. Importar el repositorio en Vercel con **Root Directory** `mantenimiento-web` (preset Vite).
2. Cargar las variables `VITE_TENANT_ID`, `VITE_SPA_CLIENT_ID`, `VITE_API_CLIENT_ID` y `VITE_API_BASE_URL` (la URL de API Gateway, sin barra final).
3. `mantenimiento-web/vercel.json` redirige todas las rutas a `index.html`, de modo que recargar una pantalla no deja la página en blanco.
4. Agregar la URL de Vercel como *redirect URI* en la plataforma **Single-page application** del registro del SPA en Entra ID.

### CORS entre las capas

El origen del frontend debe quedar registrado en tres lugares:

| Dónde | Qué se configura |
|---|---|
| Entra ID (registro del SPA) | La URL como *redirect URI* de tipo SPA, sin barra final |
| API Gateway | La URL como origen permitido de CORS, sin barra final |
| `.env` de la instancia | `CORS_ORIGIN` con la misma URL (lo usa el `api-gateway`; `admin-rabbitmq` lo toma de `docker-compose.aws.yml`) |

### Verificación

| Prueba | Esperado |
|---|---|
| `curl -i https://2pf5hyb1mg.execute-api.us-east-1.amazonaws.com/api/alertas` (sin token) | `401` con `{"message":"Unauthorized"}` |
| `GET /api/kafka/cluster` con token de Entra ID | `200` con los 3 brokers |
| Frontend: inicio de sesión con Microsoft | Regresa a la URL de Vercel con el rol del usuario |
| Frontend: pantallas Kafka y Analítica | Muestran datos y las peticiones van a API Gateway |

### Notas del Learner Lab

- **Tipos de instancia:** el Lab bloquea tamaños por encima de `large`, por eso se usa `t3.large`.
- **CloudFront:** el rol del Lab no tiene permisos sobre CloudFront, así que el frontend no se sirve desde S3 con CloudFront. Se publica en Vercel; el build se subió también a un bucket S3 privado como respaldo.
- **Sesión del Lab:** al terminar la sesión, el entorno puede detener la instancia. La IP elástica se conserva; al volver a iniciarla, hay que entrar por SSH y ejecutar `docker compose up -d` (con `COMPOSE_FILE` exportado).
- **Presupuesto:** el Lab trae un saldo limitado en dólares, que se consume mientras la instancia esté encendida.