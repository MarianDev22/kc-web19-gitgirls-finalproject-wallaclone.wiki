# Wallaclone Wiki

Esta Wiki recoge la documentación técnica y funcional del proyecto **Wallaclone**, una plataforma de compraventa inspirada en Wallapop.

El objetivo de la documentación es mantener claro el contrato entre frontend y backend, las decisiones técnicas del proyecto y la configuración necesaria para trabajar en local y en producción.

---

## Índice de documentación

La documentación está dividida en varias páginas para que sea más fácil encontrar cada tipo de información:

- [[Información general/Configuración]]: configuración del entorno, variables `.env`, healthcheck y URLs de la API.
- [[Project Notes]]: decisiones generales del proyecto, stack, flujo de trabajo, alcance MVP/no-MVP y Definition of Done.
- [[Data Shape (Modelos)]]: modelos de datos compartidos entre backend y frontend, como `User`, `Ad` y respuestas paginadas.
- [[Propuesta API (Backend → Frontend)]]: contrato de endpoints, requests, responses, headers y notas de integración entre backend y frontend.

---

## URLs base
### Local
- En local, el backend se ejecuta sin prefijo `/api`: <http://localhost:3000>

Ejemplos:
- Login: <http://localhost:3000/auth/login>
- Health: <http://localhost:3000/health>

### Producción
En producción, el prefijo `/api` lo gestiona Nginx.

<https://wallaclone.gitgirlskcweb19.duckdns.org/api>

Ejemplo:
- Login: <https://wallaclone.gitgirlskcweb19.duckdns.org/api/auth/login>
- Health: <https://wallaclone.gitgirlskcweb19.duckdns.org/api/health>

---

## Rutas principales
### Auth
| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/auth/register` | Registro de usuario |
| `POST` | `/auth/login` | Login de usuario |
| `POST` | `/auth/logout` | Logout de usuario autenticado |

### Anuncios
| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/adverts` | Listado y búsqueda de anuncios |
| `POST` | `/adverts` | Creación de anuncio |
| `GET` | `/adverts/:id` | Detalle de anuncio |
| `PUT/PATCH` | `/adverts/:id` | Edición de anuncio |
| `DELETE` | `/adverts/:id` | Eliminación de anuncio |
| `PATCH` | `/adverts/:id/status` | Cambio de estado: disponible, reservado o vendido |

> Nota: algunas rutas pueden estar pendientes de implementación. Esta Wiki debe usarse como contrato objetivo.

---

## Notas importantes
- El frontend debe usar una variable de entorno para la base de la API.
- No se debe hardcodear `/api` dentro de cada llamada `fetch`.
- En local, `VITE_API_BASE_URL` apunta a `http://localhost:3000`.
- En producción, `VITE_API_BASE_URL` apunta a `https://wallaclone.gitgirlskcweb19.duckdns.org/api`.
- Los endpoints privados deben enviarse con header `Authorization: Bearer <token>`.
- El propietario de un anuncio debe obtenerse del usuario autenticado, no del body enviado desde frontend.
- Las contraseñas deben guardarse hasheadas, nunca en texto plano.
- Las variables sensibles deben estar en `.env` y no subirse al repo.
