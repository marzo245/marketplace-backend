# VisuBuy, backend

Convierte las fotos de un producto en un modelo 3D que se puede ver con realidad aumentada. Es el servidor de la app móvil [VisuBuy](https://github.com/marzo245/marketplace_app).

## Cómo funciona

1. La app envía las fotos del producto y el servidor las guarda en Cloudinary.
2. El trabajo entra a una cola (BullMQ y Redis), así la app no se queda esperando.
3. Un proceso aparte reserva los créditos del mes y pide el modelo 3D a Meshy AI.
4. Meshy avisa por webhook con firma HMAC cuando termina.
5. El servidor guarda los archivos `.glb` y `.usdz` y publica el producto.

Si Meshy falla antes de aceptar la tarea, los créditos se devuelven.

## Qué hay en el repositorio

| Ruta | Contenido |
|---|---|
| [`meshy-worker/`](meshy-worker) | API en Express y proceso que atiende la cola |
| `docker-compose.yml` | Redis, API y proceso de la cola, para correr en local |
| `firestore.rules`, `storage.rules` | Reglas de seguridad de Firebase |
| `render.yaml` | Configuración de despliegue en Render |

## Correr en local

Necesitas Docker y las credenciales de Firebase, Meshy y Cloudinary.

```bash
cp meshy-worker/.env.example meshy-worker/.env   # completa tus credenciales
docker compose up --build
```

La API queda en `http://localhost:3000` y puedes comprobarla en `/health`. Las variables, los endpoints y la autenticación están explicados en [`meshy-worker/README.md`](meshy-worker/README.md).

## Tecnologías

Node.js, Express, BullMQ, Redis, Firebase, Cloudinary y Meshy AI.
