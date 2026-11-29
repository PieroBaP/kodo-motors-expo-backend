# Handoff · Kodo Motors v1

Para el próximo agente (nube o local). Fecha: 2026-11-29. Punto de entrada único: este archivo.

## Los dos repos de trabajo
| Repo | Rol | Rama de partida |
|---|---|---|
| **`PieroBaP/kodo-motors-expo-backend`** (este) | API Express + MySQL. Base de todo. | `feat/reservas-publicas` (si ya se subió; si no, `main`) |
| **`PieroBaP/backoffice`** (fork de `jcondori-ucal/backoffice`) | Pantallas del taller y asesores (Next.js, puerto 3002). Aquí va la Fase 3. | `main` |

Relacionados, sin trabajo pendiente: `jcondori-ucal/frontend` (portal de clientes, Fase 2 hecha en la rama
`feat/portal-reserva-publica`, PR desde el fork `PieroBaP/frontend`) y `PieroBaP/kodo-motors-expo` (presentación).

> Si `PieroBaP/backoffice` no existe todavía: el usuario debe hacer Fork de `jcondori-ucal/backoffice` en GitHub.
> Es repo del curso: los commits salen con la identidad del usuario (PieroBaP), **sin** mencionar a Claude.

## Estado (v1)
Plan completo: **`docs/PLAN-V1.md`**. Memoria y decisiones: `docs/estado.md`. Reglas del repo: `CLAUDE.md`.
- ✅ Backend: los 8 servicios, login JWT + renovación con cookie, permisos por rol. Jest 1012 en verde.
- ✅ Fase 1 punto 1: portal sin sesión → `GET /api/publico/disponibilidad`, `POST /api/publico/reservas`,
  `GET /api/publico/satisfaccion` (`docs/API-PORTAL-PUBLICO.md`). Postman `kodo-portal-publico`: 23 aserciones.
- ✅ Fase 2: portal de clientes reserva y consulta por placa sin sesión; probado en el navegador contra MySQL real.
- ⏭️ **Siguiente: Fase 3 · Backoffice** (abajo). Luego Fase 1 puntos 2–4 y Fase 4 (despliegue).

## Siguiente tarea: Fase 3 · Backoffice (repo `PieroBaP/backoffice`)
Hoy el backoffice no tiene login: todo lo protegido le responde 401. Orden sugerido:
1. **Login**: pantalla de ingreso → `POST /api/auth/login` `{ email, password }` → `{ accessToken, expiraEn, usuario }`.
   Guardar el token **solo en memoria** (no localStorage). Enviar `Authorization: Bearer <token>`.
   Ante 401: `POST /api/auth/renovar` (la cookie HttpOnly viaja sola con `credentials: 'include'`) y reintentar una vez.
   `GET /api/auth/yo` = usuario actual; `POST /api/auth/salir` = cerrar sesión. Menú según `usuario.rol`.
2. **Formulario de órdenes**: solo enviar `reserva_id, vehiculo_id, sede_id, servicio_id, tecnico, km_ingreso,
   diagnostico, codigo_promocion`. Hoy manda `costo` y `estado` → 400. El costo lo calcula el servidor; el estado
   avanza con `PATCH /api/ordenes/:id` `{ estado }` una etapa a la vez (recibido → diagnostico → en_proceso → listo → entregado).
3. **Confirmar reservas del portal**: lista de reservas `pendiente` → `PUT /api/reservas/:id` `{ estado: 'confirmada' }`.
   Solo una reserva confirmada abre una orden.
4. Pantallas nuevas: clientes → vehículos → cotizaciones → promociones → recordatorios → pruebas de manejo → pagos →
   usuarios (solo admin). Contratos: `docs/API-*.md` de este repo.

Permisos por rol: `src/config/permisos.js` (admin, gerente, asesor, tecnico, almacen). CORS ya admite `localhost:3002`.
**Hecho cuando:** un asesor atiende a un cliente de principio a fin desde el backoffice, sin Postman.

## Arrancar
**Backend (nube o PC):** `npm ci && npm test` no necesita base de datos (repositorios simulados).
Para la API real: MySQL con `database/01`–`05` (`npm run bd:levantar` con Docker), `.env` desde `.env.example`
(`DB_PASSWORD` no vacío, `JWT_SECRET` ≥ 32 caracteres), `npm run usuarios:crear-admin`, `npm run dev` (puerto 4000).

**Backoffice:** `npm ci && npm run dev` (puerto 3002). Proxy o `NEXT_PUBLIC_API_URL=http://localhost:4000`.
No tiene pruebas: agregar Vitest para la lógica pura (como se hizo en el portal, `lib/portal.test.ts`).

### Prompt sugerido (sesión en la nube, desde el celular)
> Lee HANDOFF.md, CLAUDE.md, docs/estado.md y docs/PLAN-V1.md del backend. Haz la Fase 3 punto 1 (login del
> backoffice) en PieroBaP/backoffice, con pruebas. Si hace falta algo en la API, hazlo en el backend con Jest y Postman.
> Cuando las pruebas estén en verde, haz commit y push a una rama nueva en cada repo y abre los PR.

## Pendientes conocidos
- Fase 1: `bajo_stock=1` (el repositorio solo reconoce `'true'`), paginación en SQL, README viejo (61 pruebas),
  recuperar contraseña, aviso de privacidad y consentimiento (Ley 29733).
- Colección `kodo-motor-backend` con datos fijos (409 si se repite).
- Para correr la colección pública varias veces seguidas: API con `LIMITE_RESERVA_PUBLICA` alto (por defecto 10/15 min).
- PC del usuario: MySQL de XAMPP se dañó 2 veces por apagado brusco (respaldo en
  `C:/xampp/mysql/data/mysql.respaldo-2026-11-29`); el usuario MySQL `kodo` perdió permisos; quitar `ADMIN_PASSWORD`
  del `.env`. Recomendado: pasar a MySQL en Docker.

## Reglas vigentes
- Secretos solo en `.env`; nunca contraseñas en el repo, en los `.sql`, en logs ni en respuestas.
- Todo módulo sale con pruebas (y Postman si toca la API). Nada se da por hecho sin pruebas en verde.
- Ningún dato de clientes en rutas públicas. `main` estable: lo nuevo va en ramas con PR.
- Español, explicaciones simples y cortas.
