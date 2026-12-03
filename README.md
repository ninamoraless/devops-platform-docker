# DevOps Platform · Docker Compose

Plataforma autoalojada que reúne gestión de proyectos, automatización y monitoreo detrás de un proxy inverso.

**Tecnologías:** Docker Compose · Nginx · PostgreSQL 17 · OpenProject 16 · n8n · Grafana

| Servicio | Función | URL |
|---|---|---|
| OpenProject | Gestión de proyectos | http://localhost:8080 |
| n8n | Automatización de flujos | http://localhost:5678 |
| Grafana | Paneles y monitoreo | http://localhost:3000 |

## Puntos clave
- Nginx es el único servicio que publica puertos; los demás se comunican por una red interna.
- OpenProject y n8n comparten PostgreSQL, cada uno con su propia base, y esperan a su *healthcheck*.
- Los datos se guardan en volúmenes y las credenciales en `.env`, fuera del repositorio.

## Cómo ejecutarlo
```bash
cp .env.example .env              # completar con valores propios
docker compose up -d postgres

# Solo la primera vez: crear la base de n8n (valor de N8N_DB)
docker compose exec postgres sh -c 'createdb -U "$POSTGRES_USER" n8n'

docker compose up -d
```

Configuración para uso local, sin HTTPS.
