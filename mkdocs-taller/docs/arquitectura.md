# Arquitectura

Studium Plus es una **Single Page Application (SPA)** que consume servicios REST
del backend y delega la autenticación a un servidor Keycloak mediante
**Authorization Code + PKCE**.

## Stack tecnológico

| Categoría        | Tecnología                                |
| ---------------- | ----------------------------------------- |
| Build / dev      | Vite 4                                     |
| UI               | React 18 + React Router 6                 |
| Estilos          | Sass, Tailwind CSS 3, Reactstrap          |
| HTTP             | Axios                                      |
| Autenticación    | keycloak-js 25 (PKCE) + jwt-decode        |
| Contenerización  | Docker + Docker Compose                    |

## Consumo de la API

El frontend lee la URL base del backend desde la variable `VITE_API_URL`.
Así se solicita el listado de cursos:

=== "Axios (como en el proyecto)"

```js
    import axios from "axios";

    const API = import.meta.env.VITE_API_URL;
    const { data } = await axios.get(`${API}/cursos`);
```

=== "fetch"

```js
    const res = await fetch(`${import.meta.env.VITE_API_URL}/cursos`);
    const data = await res.json();
```

## Scripts disponibles

| Script    | Descripción                                      |
| --------- | ------------------------------------------------ |
| `dev`     | Inicia el servidor de desarrollo (Vite + HMR)    |
| `build`   | Genera el bundle de producción en `dist/`        |
| `preview` | Sirve `dist/` localmente para verificar el build |
| `lint`    | Ejecuta ESLint                                   |

Para levantar el entorno, vuelve a la [guía de instalación](instalacion.md).