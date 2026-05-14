# Laboratorio 9 - Cloud Storage (S3)

Aplicación web para gestión de imágenes usando Amazon S3 con presigned URLs.

## Descripción

El backend genera presigned URLs para que el navegador suba y descargue imágenes directamente a S3 sin exponer credenciales AWS al frontend.

## Tecnologías

- Node.js + Express
- AWS SDK v3
- HTML + CSS + JavaScript vanilla

## Estructura

```
backend/
  server.js       
  package.json    
  .env            # No incluido en el repositorio
frontend/
  index.html      
  app.js          
  styles.css      
```

## Configuración

Crear el archivo `backend/.env` con las siguientes variables:

```
AWS_REGION=us-east-1
S3_BUCKET=lab-imagenes-aguirre-20260513
AWS_ACCESS_KEY_ID=tu_access_key
AWS_SECRET_ACCESS_KEY=tu_secret_key
PORT=3000
```

## Instalación y ejecución

```
cd backend
npm install
npm start
```

Luego en otra terminal servir el frontend:

```
cd frontend
npx serve .
```

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | /api/upload-url | Genera presigned URL para subir imagen |
| GET | /api/images | Lista imágenes con presigned URLs de visualización |
| DELETE | /api/images/:key | Elimina una imagen del bucket |

## Validaciones

- Tipos permitidos: image/jpeg, image/png, image/webp
- Tamaño máximo: 5 MB
- Validación en frontend y backend

## Arquitectura

```
Navegador → POST /api/upload-url → Backend → presigned URL
Navegador → PUT directo a S3 con presigned URL
```

Las credenciales AWS nunca llegan al navegador.
