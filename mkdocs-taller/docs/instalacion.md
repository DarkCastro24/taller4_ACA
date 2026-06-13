# Instalación

Tienes dos formas de levantar Studium Plus: con Docker o de forma
local con Node.js.

## Requisitos previos

- **Docker Desktop**, o bien **Node.js 20 LTS+** con **npm 10+** / **Yarn 1.22+**.
- Una instancia de **Keycloak ≥ 25** accesible.
- Acceso al **backend** de Studium (local o desplegado).

## Clonar y configurar

```bash
git clone https://codeberg.org/darkcastroll24/Studium_Frontend_Plus.git
cd Studium_Frontend_Plus
cp .env.example .env.local
```

Luego edita `.env.local` con tus valores (URL del backend, Keycloak, etc.).

## Levantar el proyecto

=== "Docker (recomendado)"

```bash
    docker compose up -d
    docker compose logs -f
```

    El frontend queda en `http://localhost:5173` y Keycloak en
    `http://localhost:8080/admin`.

=== "Local con npm"

```bash
    npm install
    npm run dev
```

=== "Local con Yarn"

```bash
    yarn install
    yarn dev
```

!!! warning "Cuidado con los secretos"
    Nunca hay que subir el archivo `.env.local` de Keycloak o
    Microsoft al repositorio. Si se filtran, rótalos de inmediato.
