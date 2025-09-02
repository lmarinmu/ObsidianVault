
2025-06-16 00:46

Status:

Tags:

# What is

Docker is a platform that allows to create, execute and manage, applications from containers

>[!note] 
>a Container is like a small box that includes everything necessary for the application to run/function, ex: code, dependencies, file structure, etc

## dockerfile

the instructions to create a docker image or container

## docker-compose

|Dockerfile|docker-compose.yml|
|---|---|
|Define **cómo construir** una imagen|Define **cómo correr** esa imagen (y otras) como servicios|
|Se usa con `docker build`|Se usa con `docker-compose up`|
|Solo 1 contenedor|Múltiples contenedores (backend, base de datos, etc)|
👉 En **proyectos simples** puedes usar solo el `Dockerfile`.

👉 En **proyectos reales**, necesitas ambos para organizar bien.

## volumes

- allows to share files/folders between host and container

``` yaml
environment:
  - DISPLAY=$DISPLAY
volumes:
  - /tmp/.X11-unix:/tmp/.X11-unix

```

- here were a mounting the communication socket with the X11 of the host

so $DISPLAY is an env variable of the graphical system, i guess it tells you if you are using X11 WSLG or WAYLAND or other
# References