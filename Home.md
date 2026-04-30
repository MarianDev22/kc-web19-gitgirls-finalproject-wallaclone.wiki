# API de Wallaclone - Gestión de anuncios de segunda mano

Esta Wiki recoge las decisiones técnicas y el contrato entre backend y frontend para el proyecto **Wallaclone**,  una plataforma de compra/venta de segunda mano.

El objetivo es que frontend y backend trabajen con las mismas rutas, modelos de datos y criterios de integración.

---

## Índice de documentación

- [Project Notes](Project-Notes): decisiones generales del proyecto, stack, flujo de trabajo, MVP, no-MVP y Definition of Done.
- [Data Shape \(Modelos\)](Data-Shape-(Modelos)): modelos de datos que intercambian backend y frontend, como `User`, `Ad` y respuestas paginadas.
- [Propuesta API \(Backend → Frontend\)](Propuesta-API-(Backend-%E2%86%92-Frontend)): contrato de endpoints, requests, responses, headers y notas de integración.

---

## URLs base
### Local
- Backend: `http://localhost:3000`
- Variable de entorno del frontend: `VITE_API_BASE_URL=http://localhost:3000`

### Producción
* Variable de entorno del frontend: `VITE_API_BASE_URL=https://wallaclone.gitgirlskcweb19.duckdns.org/api`

En producción, el prefijo `/api` lo gestiona Nginx.

Por eso, en el código del frontend se llamará a las rutas así:

```typescript
fetch(`${API_BASE_URL}/auth/login`)
```

No así:

```typescript
fetch(`${API_BASE_URL}/api/auth/login`)
```

---

## Rutas principales
### Auth
* `POST /auth/register`
* `POST /auth/login`
* `POST /auth/logout`

### Ads
* `POST /adverts`
* `GET /adverts`

---

## Notas
- El backend en Express no debe duplicar el prefijo `/api`.
- El frontend usará `VITE_API_BASE_URL` como base para todas las llamadas a la API.
- Las funcionalidades marcadas como no-MVP pueden quedar documentadas, pero no bloquean la entrega inicial.
