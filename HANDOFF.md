# Handoff · kodo-motors-expo-backend

Para retomar en otra sesión (nube o local). Fecha: 2026-11-27.

## Dónde está todo
- API (este repo): `PieroBaP/kodo-motors-expo-backend`, rama `main`. `upstream` = `jcondori-ucal/kodo-motors-backend`.
- Front + laboratorio: `PieroBaP/kodo-motors-expo`, rama `main`. Su `HANDOFF.md` cubre la parte web.
- Los dos repos se esperan como carpetas hermanas (`../kodo-motors-expo`).

## Estado
- Fases 1–4 hechas: los 8 servicios del sistema de gestión existen y están probados.
- Jest: 988 en verde, 2 omitidas (las de concurrencia real, `npm run test:bd`).
- Postman `kodo-comercial`: 64 aserciones en verde contra MariaDB real (XAMPP, puerto 3300).
- Exposición del sábado: `docs/exposicion/GUION-SABADO.md`. Al grupo le tocan contactos, promociones,
  cotizaciones y recordatorios (pruebas de manejo existe en la API pero no se expone). Manual para el equipo: `docs/MANUAL.md`.
- Memoria detallada (decisiones, pendientes, cómo probar): `docs/estado.md`. Reglas del repo: `CLAUDE.md`.

## Para arrancar en la nube
1. `npm ci && npm test` → no necesita base de datos (repositorios simulados con `jest.mock`).
2. Para la API real hace falta MySQL: `npm run bd:levantar` (Docker) o un MySQL/MariaDB con `database/01`–`05` cargados.
3. `.env` desde `.env.example` (no se sube). `DB_PASSWORD` vacío se rechaza; `JWT_SECRET` ≥ 32 caracteres.
4. `npm run usuarios:crear-admin`, luego `npm run dev` (puerto 4000).

## Siguiente paso: v1 del sistema de gestión
Plan completo en **`docs/PLAN-V1.md`**. Empezar por la **Fase 1, punto 1: reservas sin sesión** desde el portal
(`POST /api/reservas` público con límite de peticiones). Con pruebas Jest y carpeta de Postman.

## Trabajar desde el celular (sesión en la nube)
Prompt sugerido para abrir la sesión:
> Lee HANDOFF.md, CLAUDE.md, docs/estado.md y docs/PLAN-V1.md. Haz la Fase 1 punto 1 del plan con sus pruebas.
> Cuando `npm test` esté en verde, haz commit y push a una rama nueva y abre un PR a main.

- Sin MySQL en la nube: `npm test` basta (repositorios simulados). Para probar contra la base real, hacerlo en la PC.
- La exposición del sábado no depende de esto: `main` queda estable; lo nuevo va en ramas con PR.

## Pendientes conocidos
- Colección `kodo-motor-backend` con datos fijos (409 si se repite).
- `bajo_stock=1` pasa la validación pero el repositorio solo reconoce `'true'`.
- README general desactualizado (habla de 61 pruebas y `test-suite.js`).
- En la PC del usuario: quitar `ADMIN_PASSWORD` del `.env` después de la exposición; el usuario MySQL `kodo`
  perdió sus permisos al repararse `mysql.db` (los de `kodo_api` y `pma` ya se restauraron).

## Reglas que siguen vigentes
- Secretos solo en `.env`; nunca contraseñas en el repo, en los `.sql` ni en logs.
- Todo módulo nuevo sale con pruebas y carpeta de Postman.
- Explicaciones en español y simples.
