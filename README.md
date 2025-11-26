Resumen de video "Aprende Docker ahora"

Docker es una herramienta que ayuda muchísimo en el desarrollo de software porque permite ejecutar aplicaciones dentro de contenedores que ya traen todo lo necesario para funcionar. Esto es súper útil porque evita esos típicos problemas de “a mí sí me funciona, pero a ti no”, que antes eran súper comunes por las diferencias de versiones o configuraciones entre computadores. Con Docker, cada proyecto corre siempre igual, sin importar en qué equipo esté.

A diferencia de una máquina virtual, Docker no tiene que simular un computador completo, sino que usa el kernel del sistema, y por eso los contenedores son rápidos, livianos y se inician en segundos. Para manejar todo esto de forma más cómoda está Docker Desktop, que funciona con WSL2 en Windows y permite ver imágenes, contenedores, redes, volúmenes, etc. Algunos comandos básicos son docker pull para descargar imágenes, docker run para ejecutar contenedores o docker images para ver las imágenes que ya tienes.

Un ejemplo común es tener un contenedor para una aplicación en Node.js y otro para MongoDB, ambos conectados entre sí para que trabajen juntos. Cuando uno quiere crear sus propias imágenes, se usa un archivo llamado Dockerfile, y si la aplicación necesita varios servicios, es mucho más fácil manejar todo con Docker Compose, usando un archivo docker-compose.yml.

Para no perder datos si un contenedor se borra, Docker usa volúmenes, que guardan la información por fuera del contenedor. En desarrollo se usan archivos especiales como Dockerfile.dev y docker-compose.dev.yml para ver cambios en tiempo real, por ejemplo con nodemon. En resumen, Docker hace que el trabajo sea más ordenado, más rápido y mucho más fácil de compartir, así que aprenderlo es casi obligatorio para cualquier estudiante o desarrollador actual.


Resumen de video "Aprende Docker ahora"

Docker permite crear contenedores que básicamente son “cajitas” donde va una aplicación con todas sus dependencias listas para funcionar. Esto hace que no importe si el sistema es Windows, Linux o Mac, la aplicación siempre se ejecuta igual. Los contenedores son mucho más ligeros y rápidos que las máquinas virtuales porque no necesitan simular un sistema completo: simplemente comparten el kernel del sistema principal. En Windows y Mac, Docker usa una pequeña máquina virtual Linux para que todo funcione bien.

Instalar Docker es sencillo: en Windows y Mac es como instalar cualquier programa, y en Linux se hace por comandos (aunque es recomendable eliminar versiones antiguas antes). Las imágenes funcionan como plantillas, y los contenedores son esas plantillas puestas en marcha. Para crear una imagen se usa un Dockerfile con instrucciones como FROM, RUN o COPY, y luego se construye todo con docker build.

Entre los comandos más usados están docker pull para bajar imágenes, docker run para levantarlas, docker ps para ver los contenedores activos y docker stop o docker rm para detenerlos o borrarlos. Si necesitas entrar a un contenedor que está corriendo, se usa docker exec -it. Como los datos que se guardan dentro del contenedor se pierden si este se elimina, Docker usa volúmenes para que esa información quede almacenada de forma permanente.

Docker Hub es el lugar donde se pueden subir y bajar imágenes para compartirlas con otros. Cuando una app necesita varios contenedores (por ejemplo, la aplicación y su base de datos), Docker permite conectarlos en una red interna para que se comuniquen. Y si manejas varios servicios al mismo tiempo, lo mejor es usar Docker Compose, donde todo se define en un archivo docker-compose.yml. Con docker-compose up levantas toda la aplicación, y con docker-compose down la detienes.

En pocas palabras, Docker hace que desarrollar y desplegar aplicaciones sea mucho más simple, organizado y profesional, por eso es una herramienta que vale la pena aprender si estás entrando al mundo del desarrollo.

//jonathan Bernal Portuguez
