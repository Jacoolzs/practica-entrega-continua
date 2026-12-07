# Practica Entrega Continua

Aplicacion web **Hola Mundo** en Node.js contenerizada con Docker para el ciclo completo de DevOps.

## Requisitos

- Node.js 22+ (para ejecucion local sin contenedor)
- Docker Desktop / Docker Engine

## Ejecucion local

```bash
npm start
```

La aplicacion estara disponible en `http://localhost:3000`.

### Pruebas

```bash
npm test
```

## Ejecucion con Docker

Construir la imagen:

```bash
docker build -t practica-entrega-continua:latest .
```

Ejecutar el contenedor:

```bash
docker run -d -p 3000:3000 --name hola-mundo practica-entrega-continua:latest
```

Endpoints disponibles:

- `GET /`: Pagina web Hola Mundo
- `GET /health`: Estado del servicio (`{"status":"ok"}`)
