# NutriVida

## Ejecutar localmente

1. Copia `.env.example` como `.env`:

   En PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Completa las claves y contraseñas en `.env`.
3. Inicia la aplicación:

   ```bash
   docker compose up -d --build
   ```

4. Abre `http://localhost`.
5. Para detenerla, ejecuta `docker compose down`.

## Publicar con Docker Hub

1. Inicia sesión y reemplaza los valores de ejemplo:

   ```bash
   docker login
   docker build -t USUARIO/nutrivida-back:1.0 ./nutrivida-backend
   docker build --build-arg VITE_API_URL=http://IP_PUBLICA:8080/api/v1 -t USUARIO/nutrivida-front:1.0 ./nutrivida-frontend/nutrivida-frontend
   docker push USUARIO/nutrivida-back:1.0
   docker push USUARIO/nutrivida-front:1.0
   ```

2. Configura `.env` en el servidor con tus valores.
3. Inicia los servicios:

   ```bash
   docker compose -f docker-compose.prod.yml up -d
   ```

## Publicar en AWS

1. Crea una base MySQL en RDS, una instancia EC2 y un bucket S3.
2. En GitHub, define `VITE_API_URL` con la dirección pública del backend.
3. Ejecuta el workflow `CI` y descarga los artefactos generados.
4. Configura Java y la conexión a RDS en EC2 usando los archivos del artefacto del backend; inicia el servicio.
5. Activa el alojamiento de sitio estático en S3 y sube el contenido de `dist`:

   ```bash
   aws s3 sync dist/ s3://NOMBRE-BUCKET --delete
   ```

6. Abre el sitio desplegado: [NutriVida en AWS S3](http://nutrivida-frontend-2026.s3-website-us-east-1.amazonaws.com/)

No subas `.env` ni secretos a Git. El alojamiento estático de S3 usa HTTP; para producción, configura HTTPS.
