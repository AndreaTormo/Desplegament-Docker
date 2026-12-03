# Discos: aplicación Node.js + PostgreSQL con Docker

Aplicación web (Express + frontend estático) con una API de reserva de cargadores sobre PostgreSQL.

## Requisitos

Docker Desktop (o Docker Engine) con Docker Compose y conexión a Internet para descargar las imágenes base e instalar las dependencias durante la construcción. No hace falta instalar Node.js ni PostgreSQL en el ordenador.

## Puesta en marcha

Clona el repositorio y entra en la carpeta que contiene la configuración de Docker:

```text
git clone https://github.com/AndreaTormo/Desplegament-Docker.git
cd Desplegament-Docker/discos-docker1
```

En PowerShell, copia el ejemplo de configuración y edítalo para establecer contraseñas y un secreto JWT propios:

```powershell
Copy-Item .env.example .env
notepad .env
```

En Linux o macOS, usa `cp .env.example .env` y edita `.env` con tu editor de texto. Después, en cualquiera de estos sistemas, construye e inicia la aplicación:

```text
docker compose up -d --build
docker compose ps
```

`docker compose up -d --build` construye la aplicación y PostgreSQL desde el código clonado, por lo que no depende de imágenes publicadas en un registro. La primera construcción necesita Internet. Si el puerto 3051 ya está ocupado, cambia el puerto publicado en `compose.yml`.

Abre http://localhost:3051 y entra con `admin@centro.edu` / `admin123`.

## Parar

```bash
docker compose down         # para y borra los contenedores (los datos se conservan)
docker compose down -v      # además BORRA los datos (vuelven los datos iniciales)
```

## Datos iniciales

La imagen de PostgreSQL ejecuta `01-init.sql` y `02-seed.sql` solo la primera vez, cuando el volumen está vacío: crea las tablas, 4 cargadores y 5 usuarios de prueba. Si haces `docker compose down -v`, ese contenido se recupera en el siguiente arranque.
