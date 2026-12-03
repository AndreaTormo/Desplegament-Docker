# PostgreSQL 16: misma base estable que usamos en local
FROM postgres:16
LABEL org.opencontainers.image.source=https://github.com/andtorcer3/discos-docker

# Los datos iniciales, en la carpeta que la imagen oficial ejecuta al inicializarse
COPY 01-init.sql 02-seed.sql /docker-entrypoint-initdb.d/
