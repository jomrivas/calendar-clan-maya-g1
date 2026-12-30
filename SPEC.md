# SPEC — Calendar Clan Maya G1

> Spec-Driven Development. Fuente de verdad del alcance, la arquitectura y las fases.
> Versión 1.0 · 2026-11-03 · Owner: Mauricio Rivas

## 1. Objetivo

Portal de control de **asistencia sabatina** del Clan Maya G1: cada rover marca su asistencia o permiso antes del corte; la dirigencia consulta métricas semestrales y gestiona usuarios y feriados.

- **Alcance de esta versión:** salir de Lovable y operar de forma independiente en **Vercel + Supabase propio**, a partir del **ciclo 2027** (datos limpios).
- **Lovable** se mantiene operativo hasta cerrar el ciclo 2026 y después se archiva.

## 2. Arquitectura

```
Navegador ──► Vercel (TanStack Start SSR + server functions, Nitro preset "vercel")
                │  JWT del usuario (Bearer)
                ▼
            Supabase propio
              ├─ Auth (email + contraseña; registro abierto apagado)
              ├─ Postgres + RLS (reglas de negocio en BD)
              └─ service_role → solo en server functions de gestión de usuarios
```

| Capa | Tecnología |
|---|---|
| UI | React 19, TanStack Router, Tailwind 4, shadcn/ui (15 componentes) |
| Servidor | TanStack Start `createServerFn` + Nitro → Vercel Functions |
| Datos | Supabase Postgres 17, RLS, triggers |
| Zona horaria | `America/El_Salvador` (UTC-6, sin horario de verano) |

**Principio:** la seguridad vive en la BD (RLS + triggers). Las server functions validan rol como segunda capa, nunca como única.

## 3. Roles

| Rol | Puede |
|---|---|
| `user` (rover) | Ver/editar su propia asistencia **antes del corte** y editar su nombre |
| `admin` (máx. 2) | Lo anterior + ver todos los perfiles, asistencias y el dashboard |
| `super_admin` | Todo: usuarios (CRUD + roles), feriados, corte, asistencia fuera de plazo y backfill |

- No se puede crear `super_admin` desde la app; solo con `supabase/seed/bootstrap_super_admin.sql`.
- Nadie puede cambiar ni borrar su propio rol.

## 4. Esquema de datos

```
auth.users 1─1 profiles      (id, full_name, email, is_active, created_at)
auth.users 1─1 user_roles    (user_id UNIQUE, role app_role)
profiles   1─N attendances   (user_id, saturday_date, status, justification) UNIQUE(user_id, saturday_date)
holidays_sv                  (holiday_date PK, name)
app_settings (fila única)    (cutoff_day_offset 0–6, cutoff_time)
VIEW semester_attendance     (security_invoker) → % por usuario del semestre actual
```

**Reglas en la BD:**
- `attendances.saturday_date` debe ser sábado y no puede ser feriado (trigger).
- `Permiso` exige justificación (trigger).
- Corte = sábado + `cutoff_day_offset` días a las `cutoff_time` (hora SV) → `attendance_cutoff()` (RLS).
- `profiles.email` e `is_active` solo los modifica el super_admin o el service_role (trigger).
- Borrar un usuario de Auth borra en cascada su perfil, rol y asistencias.
- `% = (Asistió + Permiso) / sábados elegibles`. Los sábados elegibles cuentan desde la fecha de alta del usuario.

## 5. Fases

| Fase | Entregable | Estado |
|---|---|---|
| **1. Migración** | Repo limpio sin Lovable, migración consolidada, build para Vercel, RLS probado | ✅ Listo |
| **2a. Supabase** | Proyecto `jrnulomihiemizemjpat` (us-east-1), 4 migraciones aplicadas, advisors de seguridad en 0 | ✅ Listo |
| **2b. Despliegue** | Bootstrap super_admin, proyecto Vercel `calendar-clanmaya-g1` (iad1), CVE TanStack parcheada, flujo de usuarios validado | ✅ Listo |
| **3. Reportes** | `/admin/reportes` (KPIs, 3 gráficos, matriz, registros, filtros) + exportar a Excel (clan y rover) | ✅ Listo |
| **4. UI Clan Maya** | Tokens de marca, Poppins/Lato auto-hospedadas, greca, login y sidebar nuevos, favicon; 0 violaciones WCAG 2.1 AA (axe) | ✅ Listo |
| **5. QA** | Suite E2E con Playwright (POM): login, marcar, corte, permisos por rol, exportación | 🔜 |
| **6. Progresión Rover** | Módulo de progresión personal y seguimiento del dirigente (ver §7) | 📝 Propuesta, sin aprobar |

### Paleta de marca (para Fase 4)

| Token | Hex |
|---|---|
| Azul Maya oscuro | `#0F1D38` |
| Marrón tierra | `#634B30` |
| Amarillo pirámide | `#E6BE3C` |
| Morado Scout | `#4A1A7B` |
| Crema de fondo | `#FAF6F1` |

## 5.1 Fase 3 — Reportes

**Decisiones:** ExcelJS en el navegador (lazy) · Recharts · umbral de riesgo 75% · admins ven todo, cada rover exporta lo suyo.

```
/admin/reportes ──useQuery──► getReportData({from,to})   (server fn, admin-only, ≤3 años)
      │                         └─ profiles + attendances + holidays del rango
      └─ buildReport()  (src/lib/reports.ts, puro, 16 tests)
            ├─ KPIs · bySaturday · rows · matrix · records
            ├─ <ReportBody/>  (src/components/reports/report-body.tsx)
            └─ exportClanReport() ─► import("exceljs") ─► .xlsx (src/lib/excel.ts, 2 tests round-trip)
/dashboard ── "Descargar mi historial {año}" ─► exportRoverHistory() (RLS: solo sus datos)
```

| Bloque | Detalle |
|---|---|
| Filtros | Período (semestre actual/anterior, año actual/anterior, rango libre) · rover · estado (afecta *Registros*) · incluir inactivos |
| KPIs | % promedio del clan · sábados realizados · asistentes promedio · permisos · rovers en riesgo (< 75%) |
| Gráficos | Tendencia por sábado (barras apiladas) · ranking por rover con línea de umbral · distribución (dona) |
| Matriz | Rover × sábado: A / P / X / — (sin marcar) / · (antes del alta) |
| Excel clan | Hojas *Portada* (filtros + KPIs + leyenda), *Resumen*, *Matriz*, *Registros*; autofiltros y paneles fijos |
| Excel rover | Resumen por semestre + historial del año visible (sin sábados previos al alta) |

**Reglas de cálculo** (idénticas a `semester_attendance`): solo sábados, sin feriados, hasta hoy (SV), cada rover desde su `created_at` (SV); % = (Asistió + Permiso) / elegibles.

**Peso en bundle:** Recharts va solo en el chunk de `/admin/reportes` (~123 KB gz); ExcelJS (~271 KB gz) se descarga únicamente al exportar.

## 5.2 Fase 4 — Identidad visual

Fuente de verdad: el sitio del clan (`clan-maya-g1.netlify.app`) — mismos colores, tipografías y greca.

| Token | Valor | Uso |
|---|---|---|
| `--primary` / `navy` | `#0F1D38` | Botones, sidebar, títulos |
| `gold` / `gold-2` | `#E6BE3C` / `#F4D876` | Acentos sobre navy, greca, CTA de exportar |
| `purple` | `#4A1A7B` (foco `#6B2CAA`) | Eyebrows, chip de rol, **anillo de foco** |
| `brown` → `gold` | gradiente | Barra de progreso del semestre |
| `--background` / `cream` | `#FAF6F1` | Fondo general |
| `--success` / `--destructive` | `#2E7D4F` / `#B3261E` | Estados (variantes `-strong` para texto sobre tinte) |
| Tipografía | Poppins 500–800 (títulos) · Lato 400/700 (texto) | `@fontsource`, subset latin, sin Google Fonts |
| Radio | `0.875rem` | Tarjetas y controles |

**Componentes de marca** (`src/components/brand/`): `Greca`, `BrandMark`, `PageHeader` (eyebrow + título + acciones), `AuthShell` (login/registro).

**Accesibilidad:** el oro no se usa como texto sobre claro ni como foco (1.65:1); el foco es púrpura (7.6:1). Auditoría axe-core WCAG 2.1 AA en las 6 pantallas: 0 violaciones (incluye etiquetas accesibles agregadas a controles heredados).

## 6. Cambios respecto a la versión de Lovable

| Antes | Ahora |
|---|---|
| `@lovable.dev/vite-tanstack-config` (target Cloudflare) | Vite estándar + Nitro preset `vercel` |
| 8 migraciones con parches y UUID hardcodeado | 1 migración consolidada + seed de bootstrap por email |
| El primer usuario registrado se volvía admin | El trigger siempre asigna `user` |
| `user_roles` sin políticas de escritura (fallaba el cambio de rol) | Políticas para super_admin + `user_id UNIQUE` + upsert atómico |
| Se podía cambiar el propio rol | Bloqueado en RLS y en el servidor |
| Usuario podía editar `is_active`/`email` propios vía API | Trigger `protect_profile_fields` |
| La vista penalizaba sábados previos al alta | Cuenta desde `created_at` del perfil |
| El backfill marcaba "No Asistió" antes del alta | Respeta la fecha de alta y usa `cutoffUtc()` |
| Registro público abierto | `VITE_ALLOW_SIGNUP=false` por defecto |
| Funciones de rol expuestas vía `/rpc` | Movidas al esquema `private` (no expuesto) |
| `attendances` sin FK a `profiles` (join del admin fallaba en silencio) | FK `attendances.user_id → profiles.id` |
| RLS con `auth.uid()` evaluado por fila | `(select auth.uid())` → evaluado una vez por consulta |
| `.env` versionado y código muerto de Lovable | `.env.example` y código muerto eliminado; 43 → 15 componentes UI |

## 7. Progresión Rover

> **Estado: PROPUESTA — pendiente de aprobación de Mauricio.** 2026-12-30. No hay migraciones ni código de este módulo.
> `⏳ PENDIENTE` = contenido que define Mauricio con su material (guía Rover, Excel de seguimiento).

**Objetivo:** que cada Rover lleve su progresión personal en la app (autoevaluación, objetivos, proyectos) y que la dirigencia valide y dé seguimiento, junto con la asistencia. Retoma la Bitácora Digital Clan Maya.

**Fuera de alcance:** notificaciones por correo, integración con la plataforma de inscripciones GS1 (bases separadas), app móvil nativa.

### 7.1 Punto de partida: esquema real

| Se asumía | Real en el repo | Efecto en el diseño |
|---|---|---|
| `asistencias`, `feriados` | `attendances`, `holidays_sv` | Tablas nuevas en inglés, textos y enums en español, como las actuales |
| `nombre_completo`, `activo` | `full_name`, `is_active` (+ `email`, `created_at`) | — |
| `presente / permiso / ausente` | `'Asistió' / 'Permiso' / 'No Asistió'` | — |
| No mencionada | `app_settings` (corte) y rutas `/admin/holidays`, `/signup` | — |
| Umbral 75% en la vista SQL | La vista solo calcula el %; el 75% está en `src/lib/reports.ts` | El Excel nuevo reutiliza esa constante |
| Reportes con service role | Reportes usan el JWT del usuario + RLS; service role solo en el CRUD de usuarios | Progresión también usa JWT + RLS |
| Máx. 2 admin como regla de datos | Solo se valida en la server function, no en la BD | Sin cambios |
| `admin` administra | `admin` hoy **solo lee**; todas las escrituras son de `super_admin` | Validar progresión será su primer permiso de escritura |

Dos hallazgos que condicionan los permisos:
- **`is_active` no bloquea nada en la BD.** Un usuario inactivo todavía puede iniciar sesión y escribir su asistencia. Las tablas nuevas sí lo exigen para escribir.
- **`profiles_update` deja al Rover editar su fila** y el trigger solo protege `email` e `is_active`. Una columna `profiles.etapa_actual_id` le permitiría ascenderse solo vía API (ver decisión D1).

### 7.2 Módulos

| # | Módulo | Rover | Dirigencia |
|---|---|---|---|
| 1 | Asistencia (existente) | Sin cambios | Sin cambios; se agrega el calendario de actividades |
| 2 | Progresión | Se autoevalúa, adjunta evidencia y envía a revisión | Valida o devuelve con comentario; asigna etapa |
| 3 | Objetivos y proyectos | CRUD de lo propio, evidencias | Solo lectura |
| 4 | Seguimiento | Ve solo las notas compartidas con él | Escribe notas privadas o compartidas |
| 5 | Panel del dirigente | — | Avance por Rover, bandeja de validaciones, Excel combinado |
| 6 | Guía Rover | Consulta etapas y competencias | Igual |

**Dónde queda cada elemento de la Bitácora:**

| Elemento | Se modela como |
|---|---|
| Etapas de progresión | `stages` + `rover_stages` |
| Campamento de Soledad | Competencia de tipo `Hito` en su etapa; la fecha del campamento, en `activities` |
| Proyecto de Vida | `projects` con tipo `Proyecto de vida` |
| Insignias de servicio | Competencia de tipo `Insignia` (puede no tener etapa) |
| Eventos distritales y nacionales | `activities` por tipo (participación por Rover: ver D5) |
| Autoevaluación + validación | Flujo de `rover_progress` |

**Flujo de una competencia** (sin fila = *Pendiente*):

```
Pendiente ─► En progreso ─► En revisión ─► Validada (bloqueada para el Rover)
                 ▲               │             │
                 │               ▼             │ solo dirigencia, con comentario
                 └────────── Devuelta ◄────────┘
```

### 7.3 Roles y permisos

| Acción | `user` | `admin` | `super_admin` |
|---|---|---|---|
| Leer catálogos y actividades | ✅ | ✅ | ✅ |
| Editar catálogos | — | — | ✅ |
| Crear y editar actividades | — | ✅ | ✅ |
| Leer progresión, objetivos, proyectos, evidencias | Lo propio | Todo el clan | Todo el clan |
| Autoevaluar, objetivos, proyectos, evidencias | Lo propio | Lo propio | Lo propio |
| Validar, devolver, asignar etapa | — | ✅ salvo a sí mismo | ✅ salvo a sí mismo |
| Notas de seguimiento | Lee las compartidas | Lee y crea; edita las suyas | Lee y crea; edita las suyas |

- **Nadie se valida a sí mismo**, tampoco un dirigente que también progresa.
- La dirigencia puede registrar una competencia como `Validada` sin envío previo, para cargar el histórico.
- Solo cuentan como Rovers en progresión quienes tienen etapa asignada; así no aparecen dirigentes sin progresión propia.

### 7.4 Esquema de base de datos

```
stages 1─N competencies N─1 growth_areas 1─N personal_goals N─1 profiles
stages 1─N rover_stages N─1 profiles
competencies 1─N rover_progress N─1 profiles 1─N projects
rover_progress 1─N evidences N─1 projects        (una evidencia pertenece a uno de los dos)
profiles 1─N leader_notes (rover) · profiles 1─N leader_notes (autor)
activities (independiente; se cruza con attendances por fecha)
```

Todas llevan `id uuid PK`, `created_at` y `updated_at`. FK a `profiles` con `ON DELETE CASCADE` cuando es el dueño y `SET NULL` cuando es autor o validador, para que borrar a un dirigente no borre validaciones.

**Catálogos**

| Tabla (nombre propuesto por Mauricio) | Columnas | Reglas |
|---|---|---|
| `growth_areas` (área) | `code` UNIQUE, `name`, `sort_order` | Compartida por competencias y objetivos |
| `stages` (etapas) | `code` UNIQUE, `name`, `description`, `sort_order` UNIQUE, `is_active` | |
| `competencies` (competencias) | `code` UNIQUE, `stage_id` FK, `area_id` FK, `kind`, `title`, `description`, `sort_order`, `is_active` | FK `RESTRICT`; `stage_id` obligatorio salvo en `Insignia`. Se retira con `is_active=false`, no se borra |

**Progresión**

| Tabla | Columnas | Reglas |
|---|---|---|
| `rover_stages` (reemplaza `etapa_actual_id`) | `user_id` FK, `stage_id` FK, `started_on`, `completed_on`, `recorded_by` FK | UNIQUE (`user_id`,`stage_id`); índice único parcial: una sola etapa abierta por Rover |
| `rover_progress` (progresion_rover) | `user_id` FK, `competency_id` FK, `status`, `self_assessment`, `leader_feedback`, `submitted_at`, `validated_by` FK, `validated_at` | UNIQUE (`user_id`,`competency_id`); UNIQUE (`id`,`user_id`) para la FK de evidencias |

**Objetivos, proyectos y seguimiento**

| Tabla | Columnas | Reglas |
|---|---|---|
| `personal_goals` (objetivos_personales) | `user_id` FK, `area_id` FK, `title`, `description`, `status`, `target_date`, `completed_on` | |
| `projects` (proyectos) | `user_id` FK, `title`, `kind`, `description`, `status`, `starts_on`, `ends_on` | UNIQUE (`id`,`user_id`) |
| `evidences` (evidencias) | `user_id` FK, `project_id`, `progress_id`, `storage_path` UNIQUE, `file_name`, `mime_type`, `size_bytes` | Exactamente uno de `project_id` / `progress_id`; FK compuesta (`…_id`,`user_id`) que impide adjuntar a algo ajeno |
| `leader_notes` (seguimiento_dirigente) | `user_id` FK, `author_id` FK, `noted_on`, `note`, `is_shared` (default `false`) | |
| `activities` (actividades) | `title`, `kind`, `starts_on`, `ends_on`, `location`, `description`, `created_by` FK | `ends_on >= starts_on` |

**Enums**

| Enum | Valores |
|---|---|
| `competency_kind` | `Competencia`, `Hito`, `Insignia` |
| `progress_status` | `En progreso`, `En revisión`, `Validada`, `Devuelta` |
| `goal_status` | `Activo`, `Cumplido`, `Descartado` |
| `project_status` | `Idea`, `En curso`, `Finalizado`, `Cancelado` |
| `project_kind` | `Proyecto de vida`, `Servicio`, `Personal` ⏳ confirmar |
| `activity_kind` | `Sábado`, `Campamento`, `Servicio`, `Distrital`, `Nacional` ⏳ confirmar |

**Funciones, triggers y vista**

| Objeto | Función |
|---|---|
| `private.is_active_member(uid)` | El usuario tiene `is_active = true` |
| `private.can_lead(uid, rover)` | `uid` es admin o super_admin, está activo y no es el propio Rover |
| Trigger `guard_progress` | RLS no limita columnas: el Rover solo pasa a `En progreso` / `En revisión` (exige autoevaluación); la dirigencia solo a `Validada` / `Devuelta` (exige comentario) y no altera la autoevaluación. `validated_by` y las fechas las pone la BD |
| `public.advance_rover_stage(user, stage, date)` | Cierra la etapa abierta y abre la siguiente en una transacción. `SECURITY INVOKER`: aplica la RLS de quien llama |
| Vista `rover_progress_summary` | `security_invoker`. Por Rover: etapa actual, activas, validadas, en revisión, % |

`% de etapa = competencias validadas / competencias activas de la etapa actual`. Sin catálogo cargado muestra «—». El avance de etapa no es automático: al 100% la app lo sugiere y la dirigencia decide.

**Políticas RLS** (`TO authenticated`; `uid` = `(select auth.uid())`; `anon` sin acceso)

| Tabla | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| `growth_areas`, `stages`, `competencies` | `true` | `is_super_admin(uid)` | `is_super_admin(uid)` | `is_super_admin(uid)` |
| `activities` | `true` | `has_admin_access(uid)` + activo | igual | igual |
| `rover_stages` | dueño o `has_admin_access(uid)` | `can_lead(uid, user_id)` | `can_lead(uid, user_id)` | `is_super_admin(uid)` y no propia |
| `rover_progress` | dueño o `has_admin_access(uid)` | dueño activo o `can_lead` | (dueño activo y no `Validada`) o `can_lead` | dueño activo, solo `En progreso` |
| `personal_goals`, `projects` | dueño o `has_admin_access(uid)` | dueño activo | dueño activo | dueño activo |
| `evidences` | dueño o `has_admin_access(uid)` | dueño activo y avance no `Validada` | — | dueño activo y avance no `Validada` |
| `leader_notes` | (dueño y `is_shared`) o `can_lead` | `can_lead` y `author_id = uid` | autor y `can_lead` | autor y `can_lead` |

**Storage:** bucket privado `evidencias`, ruta `{user_id}/{evidence_id}.{ext}`.

| Regla | Detalle |
|---|---|
| Políticas en `storage.objects` | Subir: solo a la carpeta propia y activo. Leer: dueño o dirigencia. Sobrescribir: no. Borrar: dueño, si no respalda una competencia `Validada` |
| Subida | Directa del navegador a Storage (Vercel limita el cuerpo de una función a 4.5 MB) |
| Lectura | URL firmada de corta duración |
| Límites ⏳ confirmar | PDF, JPG, PNG, WebP; 10 MB por archivo |
| Borrar un usuario | Supabase no permite borrar un usuario de Auth que tenga archivos en Storage: `deleteManagedUser` debe vaciar antes su carpeta |

**Validación del diseño:** prototipo desechable en PostgreSQL 16 local, sobre las 4 migraciones reales: 35 de 35 casos de permisos correctos (autovalidación, acceso cruzado, usuario inactivo, evidencia ajena, borrados). No cubre `activities`, la vista, las políticas de Storage ni los DELETE de catálogos, etapas, avances, objetivos, proyectos y notas; se prueban en la fase 6.1.

### 7.5 Rutas y pantallas

| Ruta | Rol | Contenido |
|---|---|---|
| `/dashboard` (existente) | Todos | + actividad del sábado, si existe |
| `/progresion` | Todos | Etapa actual y %, competencias por área con estado, autoevaluación, evidencias, comentario del dirigente, historial de etapas, notas compartidas |
| `/proyectos` | Todos | Mis objetivos y mis proyectos con evidencias |
| `/guia` | Todos | Guía Rover: etapas y competencias desde el catálogo |
| `/admin/progresion` | admin+ | Avance por Rover (etapa, %, asistencia, última actividad) y bandeja *Validaciones pendientes* |
| `/admin/progresion/$userId` | admin+ | Ficha: competencias, objetivos, proyectos, notas, asistencia, asignar etapa |
| `/admin/actividades` | admin+ | Calendario y CRUD de actividades |
| `/admin/reportes` (existente) | admin+ | + *Exportar seguimiento* |

- **Menú:** pasa de 5 a 10 enlaces para un admin; se agrupa en *Mi espacio* y *Administración*.
- **Código:** `progress.functions.ts`, `projects.functions.ts`, `activities.functions.ts` (server functions con `requireSupabaseAuth`), `progress.ts` (cálculos puros con tests) y `excel-tracking.ts`. Se mantiene la identidad visual de §5.2 y WCAG 2.1 AA.

### 7.6 Excel de seguimiento

Archivo `seguimiento-clan-maya_{desde}_{hasta}.xlsx`. Reutiliza ExcelJS, estilos y `buildReport()`; el Excel de asistencia actual no cambia.
⏳ PENDIENTE: contrastar columnas y orden con el Excel que hoy lleva el dirigente.

| Hoja | Una fila por | Columnas |
|---|---|---|
| *Portada* | — | Período, generado por, filtros, KPIs de asistencia y progresión, leyenda |
| *Seguimiento* | Rover | Nombre · estado · etapa actual · desde · validadas / total · % etapa · en revisión · % asistencia · en riesgo (< 75%) · objetivos activos · proyectos en curso · última validación |
| *Matriz asistencia* | Rover | Un sábado por columna (A / P / X / —) |
| *Matriz progresión* | Rover | Una competencia por columna, agrupadas por etapa: V / R / E / D / — |
| *Competencias* | Rover × competencia | Etapa · área · competencia · tipo · estado · autoevaluación · comentario · validó · fecha |
| *Objetivos y proyectos* | Objetivo o proyecto | Rover · tipo · título · área · estado · fecha meta o fin · n.º de evidencias |
| *Notas* (opcional, apagada por defecto) | Nota | Rover · fecha · autor · nota · compartida |

- El período filtra asistencia, notas y actividades; la progresión se exporta al estado actual.
- Las consultas deben paginarse: la API de Supabase devuelve 1,000 filas por defecto y `rover_progress` crece como Rovers × competencias.

### 7.7 Fases de implementación

| Fase | Entregable | Listo cuando |
|---|---|---|
| **6.0 Definición** | Decisiones 7.8 y catálogos 7.9 | Mauricio aprueba esta sección |
| **6.1 Base de datos** | Migraciones, RLS, bucket, seed de catálogos, tipos, tests de permisos | Todos los casos pasan en Supabase **local**; advisors sin avisos |
| **6.2 Vista del Rover** | `/progresion`, `/guia`, menú agrupado | Un Rover se autoevalúa y envía; no ve datos ajenos |
| **6.3 Panel del dirigente** | `/admin/progresion`, ficha, notas, asignar etapa | Un admin valida, devuelve y avanza etapa; no a sí mismo |
| **6.4 Objetivos y proyectos** | `/proyectos`, evidencias, borrado de usuario con archivos | Subir, ver y borrar evidencias según permisos |
| **6.5 Excel** | *Exportar seguimiento* | Test round-trip y cotejo con el Excel del dirigente |
| **6.6 Actividades** | `/admin/actividades`, actividad en `/dashboard` | La asistencia sabatina sigue igual |
| **6.7 QA** | E2E Playwright (POM) del módulo + axe | Flujos por rol en verde, 0 violaciones AA |

- **Orden sugerido:** cubrir antes login, marcar asistencia y permisos de la fase 5, como red de regresión.
- **Entorno:** los Preview de Vercel usan las mismas variables que producción (README §3). Antes de 6.1, desarrollar contra Supabase local y no contra el proyecto real.
- **Producción:** las migraciones se aplican solo con aprobación explícita y respaldo previo. Todas son aditivas; no modifican tablas existentes.

### 7.8 Decisiones por aprobar

| # | Decisión | Propuesta | Alternativa |
|---|---|---|---|
| D1 | Etapa actual | Tabla `rover_stages`: guarda fechas e historial y el Rover no puede alterarla | `profiles.etapa_actual_id`: más simple, sin historial, obliga a ampliar el trigger de `profiles` |
| D2 | Actividad ↔ asistencia | Cruce por fecha, sin tocar `attendances`: la actividad es del sábado, no de cada registro | `attendances.activity_id`: repite el dato por Rover y no cubre campamentos fuera de sábado |
| D3 | Notas del dirigente | Privadas por defecto, con opción de compartir | Siempre visibles o siempre privadas |
| D4 | Quién valida | `admin` y `super_admin` | Solo `super_admin`, como las escrituras actuales |
| D5 | Participación por Rover en eventos | Fuera de esta versión; un evento requerido se registra como `Hito` | Tabla `activity_participants` |

### 7.9 ⏳ Pendiente de Mauricio

| Insumo | Formato útil | Bloquea |
|---|---|---|
| Etapas: nombres, orden, descripción | Lista ordenada | 6.1 (seed) |
| Áreas | Lista | 6.1 (seed) |
| Competencias: etapa, área, tipo, texto | Hoja con una fila por competencia | 6.1 (seed), 6.2 |
| Contenido de la guía Rover para `/guia` | Documento o extractos, y si puede publicarse en la app | 6.2 |
| Excel actual del dirigente | Archivo `.xlsx`, sin datos personales si se comparte | 6.5 |
| Tipos de proyecto y de actividad; límites de archivos | Confirmar 7.4 | 6.1 |
| Etapa y fecha de inicio de cada Rover, e histórico a cargar | Hoja por Rover | Salida a producción |
