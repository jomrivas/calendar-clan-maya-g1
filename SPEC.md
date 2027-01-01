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
| **6. PaddleOn** | Progresión Rover: ruta, proyecto de vida y seguimiento del dirigente (ver §7) | 📝 Propuesta v2, sin aprobar |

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

## 7. PaddleOn — Progresión Rover

> **Estado: PROPUESTA v2 — pendiente de aprobación de Mauricio.** 2027-01-01. No hay migraciones ni código de este módulo.
> Reemplaza la v1 (2026-12-30, commit `3a24043`), escrita antes de conocer la documentación del plan.

**Objetivo:** una herramienta sencilla para que cada Rover sepa en qué etapa está, qué le falta y qué sigue, y para que la dirigencia acompañe y valide sin llenar hojas aparte.

**Principios**

| Principio | Cómo se cumple |
|---|---|
| El Rover es protagonista; el dirigente acompaña | El Rover registra y envía; la dirigencia valida, devuelve y comenta |
| Simple | Tres pantallas para el Rover y dos para la dirigencia |
| Cambios sin tocar código | Etapas, requisitos, objetivos, insignias y preguntas son **datos**, no código (7.4) |
| Datos mínimos | No se copian los datos personales sensibles del Excel actual (7.7) |

**Fuera de alcance:** notificaciones por correo, integración con la plataforma de inscripciones GS1 (bases separadas), app móvil nativa, evaluación de las ~100 habilidades del Manual VAAL.

**PaddleOn** es el nombre clave. Vive dentro de este portal: comparte usuarios, roles y asistencia.

### 7.1 Fuentes y reglas del plan

| Fuente (Google Drive) | Qué aporta |
|---|---|
| **4.1 Ficha de seguimiento** (Mauricio) | **Base del módulo:** 48 requisitos, categorías, obligatoriedad, estados y resumen por etapa |
| 2 Resumen ejecutivo (Mauricio), 1 Esquema, `00` Plan, infografías `01` y `02` | Etapas, tres pilares, salida voluntaria en Transformación |
| 3 Control del dirigente | Historial: VAAL, competencias, cargos, ceremonias, programas mundiales, horas de servicio |
| 6 Proyecto de vida + `02` El proyecto personal de vida | Línea de tiempo anual, códigos y contenido mínimo de cada proyecto |
| 6.1 Guía de autoevaluación (Clan Maya) | Preguntas de autoconocimiento, metas SMART, compromiso |
| Objetivos terminales, Campos prioritarios, Infografía de competencias | 35 objetivos en 6 áreas, 4 campos, 6 campos de competencia |
| 5 Manual VAAL (2024) | Insignia pentagonal con 0 a 3 estrellas |

**Requisitos de la ficha 4.1**

| Etapa | Total | Obligatorios | Deseables | Opcionales |
|---|---|---|---|---|
| 1. El Llamado | 8 | 8 | 0 | 0 |
| 2. Compromiso | 13 | 10 | 2 | 1 |
| 3. Navegación | 10 | 8 | 2 | 0 |
| 4. Transformación | 8 | 5 | 2 | 1 |
| 5. Retribución | 9 | 6 | 1 | 2 |
| **Total** | **48** | **37** | **7** | **4** |

La Partida no tiene requisitos: se registra como cierre, con fecha de despedida.

**Diferencias entre fuentes por resolver**

| # | Diferencia | Propuesta |
|---|---|---|
| C1 | La ficha y el control del dirigente usan insignias VAAL por color (amarilla, verde, azul, roja); el Manual vigente desde el 6-mar-2024 usa una insignia con 0, 1, 2 o 3 estrellas y deja sin validez las versiones anteriores | Ver D2. No encontré una tabla oficial de equivalencias |
| C2 | Metas del 2.º proyecto: 3 en las fichas 4 y 4.1; 5 en el manual del proyecto personal y en la infografía `02` | Dejar 3 (base 4.1); es un dato editable |
| C3 | La ficha 4 llama «tercero» al proyecto de Transformación; la 4.1 y el manual dicen 4.º | 4.º |
| C4 | La ficha 4.1 pide en 3.1 llevar un ahijado hasta su Compromiso; la ficha 4 no, la infografía `02` sí | Mantener la 4.1 |

### 7.2 Experiencia

**Rover**

| Pantalla | Responde a | Contenido |
|---|---|---|
| **Mi ruta** `/ruta` | ¿Dónde estoy y qué me falta? | Camino de 5 etapas, avance de la actual, requisitos por categoría, siguiente paso sugerido |
| **Mi proyecto de vida** `/proyecto` | ¿Qué me propongo este año? | Línea de tiempo del año, metas, actividades, proyectos, competencias; autoevaluación |
| **Mis logros** `/logros` | ¿Qué he conseguido? | Insignias, competencias, cargos, horas de servicio, ceremonias |

```
┌ Mi ruta ─────────────────────────────┐
│  ●────●────◉────○────○               │
│ Llam. Comp. Nav. Transf. Retr.       │
│                                      │
│ Navegación          5 de 8 oblig.    │
│ ███████████░░░░░░░  63 %             │
│ + 1 de 2 deseables                   │
│                                      │
│ Siguiente: 3.5 Segunda competencia   │
│                                      │
│ [Pendientes] [En revisión] [Hechos]  │
│ ○ 3.2 Charla «Rema tu propia canoa»  │
│ ◔ 3.9 Proyecto en campo prioritario  │
└──────────────────────────────────────┘
```

Cada requisito abre una ficha con el texto, la evidencia sugerida, una nota, los adjuntos o enlaces y un solo botón: *Enviar a revisión*.

**Dirigencia**

| Pantalla | Contenido |
|---|---|
| **Clan** `/admin/clan` | Bandeja *Por validar* y lista de Rovers: etapa, avance, asistencia, último movimiento, alertas |
| **Ficha del Rover** `/admin/clan/$userId` | Ruta, proyecto de vida, logros, notas, cierre de etapa, exportar |
| **Catálogos** `/admin/catalogos` (super_admin) | Editar requisitos, objetivos, insignias y listas |

- **Menú:** se agrupa en *Mi espacio* y *Dirigencia* para no mostrar todos los enlaces juntos.
- **Alertas:** requisitos en revisión, 90 días sin movimiento, preparación de la despedida a partir de los 21 años y 9 meses (regla del control actual).
- **Móvil primero**, identidad de §5.2, WCAG 2.1 AA. El estado nunca se comunica solo con color.

**Flujo de un requisito** (sin fila = *Pendiente*)

```
Pendiente ─► En progreso ─► En revisión ─► Completado (bloqueado para el Rover)
                 ▲               │              │
                 │               ▼              │ solo dirigencia, con comentario
                 └────────── Devuelto ◄─────────┘
```

Son los estados de la ficha 4.1, más *En revisión* y *Devuelto*, necesarios para que la validación ocurra en la app.

**Avance y cierre de etapa**
- `% de etapa = obligatorios completados / obligatorios de la etapa`. Deseables y opcionales se muestran aparte, para que no impidan llegar al 100 %. El Excel conserva también el % total de la ficha 4.1.
- El cierre no es automático: al completar los obligatorios la app lo sugiere y la dirigencia registra fecha de insignia, sinodal y observaciones, como en la ficha.
- Cerrar con obligatorios pendientes exige escribir el motivo.

### 7.3 Roles y permisos

| Acción | `user` | `admin` | `super_admin` |
|---|---|---|---|
| Leer catálogos | ✅ | ✅ | ✅ |
| Editar catálogos | — | — | ✅ |
| Leer ruta, proyecto de vida, logros, evidencias | Lo propio | Todo el clan | Todo el clan |
| Registrar avance, proyecto de vida, evidencias | Lo propio | Lo propio | Lo propio |
| Autoevaluación personal | Lo propio; decide si la comparte | Solo la compartida | Solo la compartida |
| Validar, devolver, cerrar etapa, registrar logros | — | ✅ salvo a sí mismo | ✅ salvo a sí mismo |
| Notas de seguimiento | Lee las compartidas | Lee todas; edita las suyas | Lee todas; edita las suyas |

- **Nadie se valida a sí mismo**, tampoco un dirigente que progresa.
- La dirigencia puede marcar `Completado` sin envío previo, para cargar el histórico.
- **Padrino/madrina y sinodal** se registran como dato. No dan permisos en esta versión.
- Solo aparecen en la lista del clan quienes tienen ficha Rover.

### 7.4 Base de datos

#### Qué se cambia sin programar

| Cambio | Se hace en |
|---|---|
| Agregar, corregir o retirar un requisito; cambiar su obligatoriedad | Catálogo `requirements` |
| Cambiar el mínimo de un proyecto personal (p. ej. 3 a 5 metas) | `requirements.min_items` |
| Cambiar insignias VAAL de color a estrellas, agregar un programa mundial o un cargo | Catálogo `catalog_items` |
| Cambiar las preguntas de autoevaluación | Catálogo `catalog_items` |
| Agregar un tipo de registro, un estado o una pantalla | **Requiere código** |

#### Tablas

Nombres en inglés y textos y enums en español, como las actuales. Todas llevan `created_at` y `updated_at`; `id uuid PK` salvo `rover_files`.

**Catálogos**

| Tabla | Columnas | Reglas |
|---|---|---|
| `stages` | `code` UNIQUE, `name`, `description`, `sort_order` UNIQUE, `is_active` | 5 etapas |
| `requirements` | `code` UNIQUE (`3.10`), `stage_id` FK, `category_id` FK, `obligation`, `title`, `evidence_hint`, `min_items` jsonb, `sort_order`, `is_active` | 48 filas. Se retira con `is_active = false`; no se borra si tiene avances. `sort_order` evita que 2.10 quede antes de 2.2 |
| `growth_areas` | `code` UNIQUE, `name`, `sort_order` | 6 áreas |
| `terminal_objectives` | `code` UNIQUE (`CO_ESFIS`), `area_id` FK, `name`, `description`, `is_active` | 35 filas: 6 + 6 + 6 + 5 + 7 + 5 |
| `catalog_items` | `kind`, `code`, `name`, `description`, `color`, `sort_order`, `is_active` | UNIQUE (`kind`,`code`). Una tabla para todas las listas cortas: categoría, campo prioritario, VAAL, campo de competencia, programa mundial, cargo, ceremonia, pregunta |

`min_items` indica el contenido mínimo de un proyecto personal: `{"plan": 1, "ME": 3, "AC": 2, "VA": 1}`. La app muestra «2 de 3 metas»; decide la dirigencia.

**Progresión**

| Tabla | Columnas | Reglas |
|---|---|---|
| `rover_files` | `user_id` PK/FK, `joined_on`, `birth_date`, `mentor_name`, `farewell_on`, `farewell_reason` | Cabecera de la ficha 4.1. La escribe la dirigencia |
| `rover_stages` | `user_id` FK, `stage_id` FK, `started_on`, `completed_on`, `closed_by` FK, `sinodal_name`, `remarks` | UNIQUE (`user_id`,`stage_id`); una sola etapa abierta por Rover |
| `rover_progress` | `user_id` FK, `requirement_id` FK, `status`, `fulfilled_on`, `rover_note`, `leader_feedback`, `submitted_at`, `validated_by` FK, `validated_at` | UNIQUE (`user_id`,`requirement_id`) |

**Proyecto de vida y logros**

| Tabla | Columnas | Reglas |
|---|---|---|
| `life_plans` | `user_id` FK, `number` 1–5, `starts_on`, `ends_on`, `status` | UNIQUE (`user_id`,`number`) |
| `life_plan_items` | `plan_id` FK, `user_id` FK, `kind`, `title`, `target_date`, `area_id`, `field_id`, `objective_id`, `role`, `status`, `completed_on`, `details` jsonb | Una fila por hito de la línea de tiempo |
| `self_reviews` | `plan_id` FK UNIQUE, `user_id` FK, `answers` jsonb, `is_shared` (default `false`) | Respuestas de la guía 6.1, por código de pregunta |
| `rover_records` | `user_id` FK, `item_id` FK, `title`, `occurred_on`, `hours`, `notes`, `recorded_by` FK | Logros reconocidos: VAAL, competencia, cargo, ceremonia, programa mundial, servicio |

- **Una sola tabla de hitos** cubre metas (ME), actividades (AC), proyectos (PR), competencias (CO) y VAAL (VA), igual que la plantilla 6. El código `PR-SO-NT` se genera a partir del tipo, el área y el campo.
- `details` guarda los campos propios de cada tipo (meta: cómo, qué aprenderé, evaluación; competencia: evaluador, método, horas; proyecto: objetivo, ODS, resultado), validados con Zod. Agregar un campo no exige migración.
- **Hito y logro son distintos:** el hito es lo que el Rover planifica; el logro, lo que la dirigencia reconoce.

**Apoyo**

| Tabla | Columnas | Reglas |
|---|---|---|
| `evidences` | `user_id` FK, `progress_id` o `plan_item_id`, `url` o `storage_path`, `file_name`, `mime_type`, `size_bytes` | Exactamente un destino y un origen. FK compuesta con `user_id`: impide adjuntar a algo ajeno |
| `leader_notes` | `user_id` FK, `author_id` FK, `noted_on`, `note`, `is_shared` (default `false`) | |

**Enums:** `obligation` (Obligatorio, Deseable, Opcional) · `progress_status` (En progreso, En revisión, Completado, Devuelto) · `plan_status` (Borrador, Presentado, En curso, Cerrado) · `plan_item_kind` (ME, AC, PR, CO, VA) · `plan_item_status` (Planificado, En curso, Logrado, Descartado) · `plan_item_role` (Líder, Colíder, Participante, Asesor).

#### Seguridad

| Objeto | Función |
|---|---|
| `private.is_active_member(uid)` | Exige `is_active = true`. Hoy ese campo no bloquea nada en la BD |
| `private.can_lead(uid, rover)` | admin o super_admin, activo y distinto del propio Rover |
| Trigger `guard_progress` | El Rover solo pasa a `En progreso` o `En revisión`; la dirigencia, a `Completado` o `Devuelto` (con comentario). `validated_by` y fechas de validación los pone la BD |
| RPC `close_stage(...)` | Cierra la etapa y abre la siguiente en una transacción, con la RLS de quien llama |
| Vista `rover_progress_summary` | `security_invoker`. Avance por Rover y etapa |

**RLS** (`TO authenticated`; `anon` sin acceso)

| Tabla | SELECT | INSERT / UPDATE | DELETE |
|---|---|---|---|
| Catálogos | Todos | super_admin | super_admin, si no está en uso |
| `rover_files`, `rover_stages`, `rover_records` | Dueño o dirigencia | `can_lead` | `can_lead`; fichas y etapas, solo super_admin |
| `rover_progress` | Dueño o dirigencia | Dueño activo si no está `Completado`, o `can_lead` | Dueño, solo `En progreso` |
| `life_plans`, `life_plan_items` | Dueño o dirigencia | Dueño activo | Dueño activo |
| `self_reviews` | Dueño, o dirigencia si `is_shared` | Dueño activo | Dueño |
| `evidences` | Dueño o dirigencia | Dueño activo; sin UPDATE | Dueño, si no respalda algo `Completado` |
| `leader_notes` | `can_lead`, o dueño si `is_shared` | Autor con `can_lead` | Autor con `can_lead` |

**Evidencias**
- **Audio y video: por enlace** (Drive, YouTube no listado). **Documentos e imágenes: archivo** PDF, JPG, PNG o WebP, hasta 10 MB. Así no se agota el almacenamiento de Supabase.
- Bucket privado `evidencias`, ruta `{user_id}/{evidence_id}.{ext}`; subida directa desde el navegador y lectura con URL firmada de corta duración.
- Supabase no permite borrar un usuario de Auth que tenga archivos: `deleteManagedUser` debe vaciar antes su carpeta.

**Validación hecha:** el modelo de permisos de la v1 (validación, autovalidación, acceso cruzado, usuario inactivo) pasó 35 de 35 casos en un PostgreSQL local sobre las 4 migraciones reales. Las tablas nuevas de la v2 **no se han probado**; se cubren en 6.1.

### 7.5 Stack

Sin cambios de tecnología: TanStack Start, React 19, Tailwind 4, shadcn/ui, Supabase y Vercel ya cubren lo necesario. Otra app u otro framework duplicaría login, roles y despliegue.

| Archivo | Contenido |
|---|---|
| `progress.functions.ts`, `life-plan.functions.ts`, `catalog.functions.ts` | Server functions con `requireSupabaseAuth` (JWT + RLS) |
| `progress.ts` | Cálculo de avance, alertas y siguiente paso; puro y con tests |
| `excel-progress.ts` | Exportaciones |

### 7.6 Excel

Reutiliza ExcelJS y los estilos de la fase 3. El Excel de asistencia no cambia.

| Archivo | Hojas | Reproduce |
|---|---|---|
| **Ficha del Rover** | Resumen por etapa y detalle de requisitos · Proyecto de vida · Logros | Fichas 4.1 y 6 |
| **Control del clan** | Resumen (etapa, avance, asistencia) · Progresión personal · VAAL y competencias · Programas mundiales · Servicio | Control 3, sin la hoja *Generales* completa |

- La ficha exportada conserva columnas y orden de la 4.1. Las notas y la autoevaluación no se exportan.
- Las consultas se paginan: la API de Supabase devuelve 1,000 filas por defecto y 21 Rovers × 48 requisitos ya las superan.

### 7.7 Datos personales

El control actual incluye religión, discapacidad, si vive con ambos padres, dirección y datos del responsable. **No se migran:** no hacen falta para la progresión y elevan el riesgo ante una filtración. De *Generales* solo entran fecha de nacimiento (alerta de despedida) y fecha de ingreso.

El Manual VAAL y otros documentos son de la Asociación de Scouts de El Salvador; el manual exige permiso escrito para reproducirlo. La app enlaza a los documentos y solo muestra los requisitos.

### 7.8 Fases

| Fase | Entregable | Listo cuando |
|---|---|---|
| **6.0 Definición** | Decisiones 7.9 | Mauricio aprueba esta sección |
| **6.1 Base** | Migraciones, RLS, carga de 48 requisitos y 35 objetivos, tests de permisos | Casos en verde en Supabase **local** |
| **6.2 Mi ruta** | `/ruta`, evidencias, menú agrupado | Un Rover registra y envía; no ve datos ajenos |
| **6.3 Panel del clan** | `/admin/clan`, ficha, validación, cierre de etapa, notas, Excel *Ficha del Rover* | Un admin valida, devuelve y cierra etapa; no a sí mismo |
| | **▲ MVP: la ficha 4.1 funciona de punta a punta** | |
| **6.4 Proyecto de vida** | `/proyecto`, línea de tiempo, autoevaluación | Un proyecto presentado muestra si cumple los mínimos |
| **6.5 Logros** | `/logros`, Excel *Control del clan* | Cotejo con el control 3 |
| **6.6 Catálogos** | `/admin/catalogos` | Se cambia un requisito sin desplegar |
| **6.7 Ciclo de programa** | Calendario de actividades del clan con pilotos, enlazable a los proyectos de vida | La asistencia sabatina sigue igual |

- **Cada fase** incluye pruebas E2E (Playwright, POM) por rol y 0 violaciones AA con axe.
- **Hasta 6.6**, los catálogos se editan desde Supabase.
- **Entorno:** los Preview de Vercel usan las variables de producción (README §3). Se desarrolla contra Supabase local.
- **Producción:** las migraciones se aplican solo con aprobación explícita y respaldo previo. Son aditivas: no modifican tablas existentes.

### 7.9 Decisiones por aprobar

| # | Decisión | Propuesta | Alternativa |
|---|---|---|---|
| D1 | ¿Dónde vive PaddleOn? | Módulo de este portal: un solo login, roles y asistencia ya conectados | App aparte: independiente, pero duplica usuarios y mantenimiento |
| D2 | Insignias VAAL | Iniciar con colores, como la ficha 4.1, y pasar a estrellas cuando el clan confirme la equivalencia; es un cambio de catálogo | Estrellas desde el inicio, según el manual 2024; obliga a reescribir 7 requisitos (1.3, 2.6, 3.6, 3.7, 4.6, 5.8 y el texto de 1.5) |
| D3 | % de avance | Sobre obligatorios; el resto aparte | Sobre el total, como la ficha 4.1 |
| D4 | Quién valida | `admin` y `super_admin` | Solo `super_admin` |
| D5 | Autoevaluación personal | Privada; el Rover decide compartirla | Siempre visible para la dirigencia |
| D6 | Padrino/madrina | Solo se registra el nombre | Ve el avance de su ahijado (requiere permisos nuevos) |
| D7 | Alcance inicial | MVP hasta 6.3 y luego ampliar | Todo junto: entrega más tardía |

### 7.10 Pendiente de Mauricio

| Insumo | Bloquea |
|---|---|
| Decisiones D1–D7 y diferencias C1–C4 | 6.1 |
| Etapa actual, fecha de ingreso y requisitos ya cumplidos de cada Rover | Salida a producción |
| Confirmar que los requisitos pueden mostrarse en la app (material de la Asociación) | Salida a producción |
