# hola-aws
Proyecto de ejemplo "Hola Mundo" desplegado en DigitalOcean con Docker.

## Instrucciones

### 1. Build local y test
```bash
docker build -t hola-digitalocean:v1 .
docker run -p 3000:3000 hola-digitalocean:v1
