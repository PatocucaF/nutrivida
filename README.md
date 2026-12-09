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
   - [Swagger UI](http://localhost:8080/swagger-ui.html)
   - [Documentación OpenAPI](http://localhost:8080/v3/api-docs)
5. Para detenerla, ejecuta `docker compose down`.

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
