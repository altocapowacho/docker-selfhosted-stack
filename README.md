# docker-selfhosted-stack

Configuración de Docker Compose que uso para desplegar apps en mi propio servidor.

Incluye Traefik como reverse proxy con SSL automático vía Let's Encrypt. Cada servicio en su contenedor, red interna compartida y volúmenes persistentes.

Sin downtime en deploys. Lo tengo corriendo en producción para Udix desde 2024.

Stack: Docker, Docker Compose, Traefik.
