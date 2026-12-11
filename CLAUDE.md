# CLAUDE.md — myc-api

Guía para Claude Code en este repositorio. Mantén este archivo actualizado cuando cambien decisiones de arquitectura, comandos o convenciones.

## Qué es Manage Your Church

**Manage Your Church (MYC)** es un ERP open source (AGPL-3.0) para iglesias evangélicas, publicado por `diakonia-labs` en GitHub. Se divide en tres repositorios:

| Repo | Rol | Stack |
|------|-----|-------|
| `myc-web` | Web informativa: tutoriales, redes sociales, info y descargas | Astro |
| **`myc-api`** (este) | API en la nube: reglas de negocio, auth, recepción de cambios de sincronización | Go, PostgreSQL, Docker |
| `myc-app` | App multiplataforma local-first (móvil, tablet, escritorio) | React Native (Expo) + RN Web + Electron |

Sincronización: **PowerSync**. Diseño UX/UI: **Penpot**.

## Responsabilidades de esta API

1. **Almacén en la nube** (PostgreSQL) de los datos sincronizados, que llegan **cifrados de extremo a extremo**, y de las **reglas de negocio** que pueden verificarse sin descifrar.
2. **Autenticación**: gestiona usuarios y emite **JWT propios** (access token corto + refresh token). Expone un endpoint **JWKS** para que el servicio PowerSync valide los tokens.
3. **Endpoint de subida de PowerSync**: recibe en lote las operaciones CRUD (PUT/PATCH/DELETE) que la app encola offline, valida autenticación, tenant, permisos y metadatos, y las aplica en una transacción.
4. **Gestión de organizaciones, iglesias/sedes, usuarios, invitaciones y roles.**
5. **Descubrimiento de instancia** (p. ej. `GET /v1/instance`): versión, endpoint de PowerSync, capacidades. Lo usa la app para conectarse a una instancia self-hosted con una sola URL.
6. Ser **desplegable con Docker** tanto en la nube oficial como **self-hosted** por cualquier iglesia.

La app tiene tres modos (nube, solo local, self-hosted). El modo solo local no usa esta API. Nube y self-hosted ejecutan exactamente el mismo código: nada debe depender de servicios exclusivos de la nube oficial sin una alternativa self-hosted.

## Alcance funcional (módulos iniciales)

- **Miembros y familias**: directorio, familias, visitantes, bautismos, estado de membresía.
- **Ministerios y grupos**: ministerios, células/grupos pequeños, líderes, asistencia.
- **Eventos y calendario**: cultos, eventos, reservas de salas, voluntarios y turnos.
- **Finanzas**: diezmos, ofrendas, gastos, presupuestos, recibos/certificados de donativos.

## Cifrado de extremo a extremo (E2E)

El servidor **nunca** tiene acceso a los datos de dominio en claro ni a las claves para descifrarlos. Esto aplica igual a la nube oficial y al self-hosted.

- Las tablas sincronizadas guardan en claro **sólo metadatos** necesarios para autorizar y sincronizar (`id`, `organization_id`, `church_id`, tipo, timestamps, `created_by`/`updated_by`, relaciones usadas por las sync rules) y un campo cifrado opaco (p. ej. `encrypted_data bytea`) con el resto.
- La API **no puede validar el contenido** (nombres, importes, etc.): sólo autenticación, tenant, roles/permisos, estructura de la operación, tamaño del payload y metadatos. Las reglas sobre el contenido viven en `myc-app`. Informes y agregados (p. ej. totales de finanzas) se calculan en el cliente.
- Las **sync rules** sólo pueden filtrar por columnas en claro.
- **Gestión de claves (propuesta)**: la API almacena material de claves que no le permite descifrar nada: claves públicas de los usuarios, claves privadas cifradas por el cliente, y la clave de cada iglesia/ámbito **envuelta** para cada usuario autorizado. Al revocar a un usuario, el cliente rota la clave y re-envuelve; la API sólo guarda el resultado.
- **Login**: la API recibe una clave de autenticación derivada en el cliente, nunca la contraseña con la que se deriva la clave de cifrado. Guardarla igualmente con argon2id.
- **Recuperación de cuenta**: por **email** (restablecimiento clásico con token de un solo uso y caducidad corta) o con **clave de recuperación** (se gestiona en el cliente; la API sólo guarda la clave privada cifrada con ella). El restablecimiento por email devuelve el acceso a la cuenta, no a los datos: la API marca al usuario como pendiente de claves y guarda su nueva clave pública hasta que otro dispositivo suyo o un administrador de la iglesia suba la clave de la iglesia re-envuelta para él.
- Lo que el servidor no puede hacer por el cifrado (validar contenido, búsquedas, informes) lo hace la app.
- Nunca añadir funcionalidades de servidor que requieran leer contenido cifrado (búsqueda, emails con datos de miembros, etc.) sin replantear el diseño.

## Multi-tenancy

- Jerarquía: **organización → iglesias/sedes (campus)**.
- Los usuarios tienen **roles por iglesia** (tabla de membresía usuario–iglesia–rol).
- Toda tabla de dominio lleva `organization_id` y `church_id`. Toda consulta y toda operación de subida debe filtrar/verificar por tenant. Nunca confiar en el `church_id` que manda el cliente sin comprobar que el usuario tiene permiso sobre esa iglesia.
- Las **sync rules** de PowerSync deben crear buckets por iglesia (y por rol cuando haya datos restringidos, p. ej. finanzas sólo para tesorería/administración).

## Stack

- **Go** con router **chi**, **pgx/v5** como driver.
- **sqlc** para generar código tipado a partir de SQL; nada de ORM.
- **goose** para migraciones SQL.
- **PostgreSQL** con replicación lógica para PowerSync (`wal_level=logical`, publicación `powersync`, rol con permiso de replicación).
- **Servicio PowerSync** (self-hosted, imagen Docker oficial). Su almacén interno (bucket storage) es **PostgreSQL**, no MongoDB.
- **Docker / docker compose** para desarrollo y despliegue.

### Bases de datos en el servidor

Un único servidor PostgreSQL (un contenedor) con **dos bases de datos**:

| Base de datos | Uso | Quién la gestiona |
|---|---|---|
| `myc` | Datos de la aplicación (metadatos en claro + payloads cifrados). Origen de la replicación lógica hacia PowerSync | `myc-api` (migraciones goose) |
| `powersync_storage` | Almacén interno de PowerSync: buckets precalculados e historial de operaciones para sincronización incremental | El servicio PowerSync (no tocar desde la API ni con migraciones propias) |

- Usar roles separados: el de la API, el de replicación que usa PowerSync sobre `myc`, y el de PowerSync sobre `powersync_storage`.
- Ambas contienen sólo datos cifrados o metadatos; `powersync_storage` es reconstruible desde `myc`, así que las copias de seguridad críticas son las de `myc`.
- No confundir con la base local de la app (SQLite en cada dispositivo, gestionada por PowerSync en `myc-app`).

## PowerSync: puntos importantes

- Las tablas sincronizadas tienen clave primaria `id` **UUID generada en el cliente**. El endpoint de subida debe aceptar ese `id` (upsert idempotente: la cola puede reenviar operaciones).
- El JWT que emite la API debe incluir `sub` (user id), `aud` y `kid` coherentes con la configuración del servicio PowerSync. Las sync rules usan el `user_id` del token para resolver a qué iglesias/roles tiene acceso.
- Las sync rules (`powersync/sync-rules.yaml` o equivalente) y la configuración del servicio viven en este repo. **Cualquier cambio de esquema que afecte a tablas sincronizadas requiere actualizar: migración goose + queries sqlc + sync rules + `AppSchema` en `myc-app`.**
- Conflictos: por defecto, la última escritura aplicada gana (el payload cifrado se reemplaza entero). Cuando el endpoint de subida rechace una operación (permisos, tenant, metadatos), devolver un error claro que la app pueda mostrar.
- Respuestas del endpoint de subida: distinguir errores **reintentables** (5xx, red) de **permanentes** (validación/permisos, 4xx) para que la app no bloquee su cola.

## Convenciones

- API versionada bajo `/v1`. JSON en `camelCase`.
- Errores con formato consistente (`{ "error": { "code", "message", "details" } }`).
- Datos de dominio dentro del payload cifrado: el formato (dinero en céntimos + ISO 4217, fechas ISO 8601 UTC) lo define `myc-app`.
- **Fechas** en claro: `timestamptz` en UTC.
- Columnas de auditoría en tablas de dominio: `created_at`, `updated_at`, `created_by`, `updated_by`.
- Configuración por **variables de entorno** (12-factor); documentar cada variable nueva en el README y en `.env.example`.
- Logs estructurados (`log/slog`). **No registrar datos personales ni tokens.**
- Contraseñas con argon2id (o bcrypt). Claves de firma JWT rotables (varios `kid` en el JWKS).
- `context.Context` en todas las llamadas a BD y servicios; transacciones explícitas en operaciones multi-tabla.

## Privacidad

Los datos son personales, de **creencias religiosas** (categoría especial del RGPD) y financieros; por eso van cifrados E2E. Además: minimizar los metadatos en claro, controles de acceso por rol estrictos, TLS en tránsito y permitir borrar todos los datos de un usuario u organización.

## Estructura (propuesta, ajustar al crear el proyecto)

```
cmd/api/              # main
internal/
  http/               # router chi, middlewares (auth, tenant, logging)
  auth/               # usuarios, JWT, JWKS, refresh tokens
  keys/               # claves públicas y claves envueltas (sin capacidad de descifrar)
  sync/               # endpoint de subida PowerSync y aplicación de operaciones
  org/                # organizaciones, iglesias, roles, invitaciones
  members/ groups/ events/ finance/
db/
  migrations/         # goose
  queries/            # SQL para sqlc
  sqlc/               # código generado (no editar a mano)
powersync/            # config del servicio y sync rules
docker-compose.yml    # api + powersync + postgres (bases myc y powersync_storage)
```

## Comandos

> Pendiente: el proyecto aún no está inicializado. Al crearlo, documentar aquí los comandos reales (arranque con docker compose, `go test ./...`, `sqlc generate`, `goose up`, lint, build de imagen).

## Decisiones pendientes

- Envío de emails (invitaciones, recuperación de contraseña) en self-hosted: SMTP configurable.
- Diseño final del protocolo E2E y de las invitaciones (cómo recibe un nuevo usuario la clave de la iglesia).
- Estrategia de tests de integración (p. ej. testcontainers con PostgreSQL).
- Modelo de planes/limitaciones de la nube oficial (si aplica) sin afectar al self-hosted.
