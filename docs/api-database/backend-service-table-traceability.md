# Trazabilidad Backend → Tablas de Base de Datos

**Propósito:** Documento de referencia que mapea cada servicio NestJS del backend SACDIA con las tablas de PostgreSQL (modelos Prisma) que lee o escribe. Permite responder rápidamente "¿quién toca `club_role_assignments`?" o "¿qué tablas modifica el módulo de investidura?".

**Fecha de generación:** 2026-04-14 (secciones A, B y D: snapshot manual)
**Regeneración parcial:** 2026-12-15 (sección C regenerada automáticamente contra `sacdia-backend` `development`, commit `b0d7a3c`: 270 modelos Prisma)

> [!IMPORTANT]
> Las secciones A y B son un snapshot del 2026-04-14 y no cubren los modelos añadidos después (seguros, insumos y pedidos de camporee, órdenes de pago, certificaciones versionadas, importación de certificados, historia institucional, materiales, rankings anuales, etc.). La **sección C** es el índice vigente: cubre todos los modelos del schema de `development`. Para la descripción de cada modelo, ver [`docs/database/SCHEMA-REFERENCE.md`](../database/SCHEMA-REFERENCE.md).

**Cómo mantenerlo actualizado:**
- Cuando se agrega un nuevo servicio: agregar subsección en Sección B y actualizar Sección C.
- Cuando se agrega un nuevo modelo Prisma: agregar fila en Sección A y verificar si Sección D ya no aplica.
- Referencia de esquema completa: [`docs/database/SCHEMA-REFERENCE.md`](../database/SCHEMA-REFERENCE.md)
- Referencia de endpoints: [`docs/api/ENDPOINTS-LIVE-REFERENCE.md`](../api/ENDPOINTS-LIVE-REFERENCE.md)

---

## Sección A — Referencia de Tablas (Modelos Prisma)

Los modelos sin `@@map` usan el nombre del modelo como nombre físico de tabla.

### Dominio: Auth / Sesiones

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `session` | `sessions` | Auth | Sesiones activas de Better Auth. Vincula `user_id` con un token de sesión con expiración. | `users` |
| `account` | `accounts` | Auth | Cuentas OAuth / credenciales vinculadas a un usuario (Google, Apple, email+password). | `users` |
| `verification` | `verifications` | Auth | Tokens temporales de verificación de email y recuperación de contraseña. | — |

### Dominio: Usuarios

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `users` | `users` | Usuarios | Perfil central de cada persona registrada en SACDIA. Incluye datos personales, estado de aprobación y flags de acceso. | `countries`, `local_fields`, `unions` (y decenas de tablas hijas) |
| `users_pr` | `users_pr` | Usuarios | Estado de completitud del proceso de post-registro (pasos: foto, info personal, selección de club). | `users` |
| `users_allergies` | `users_allergies` | Usuarios | Relación N:M entre usuarios y alergias conocidas. | `users`, `allergies` |
| `users_diseases` | `users_diseases` | Usuarios | Relación N:M entre usuarios y enfermedades registradas. | `users`, `diseases` |
| `users_medicines` | `users_medicines` | Usuarios | Relación N:M entre usuarios y medicamentos en uso. | `users`, `medicines` |
| `emergency_contacts` | `emergency_contacts` | Usuarios | Contactos de emergencia de un miembro; puede ser interno (otro usuario) o externo. | `users`, `relationship_types` |
| `legal_representatives` | `legal_representatives` | Usuarios | Representante legal de un miembro menor de edad (puede ser otro usuario registrado). | `users`, `relationship_types` |

### Dominio: Catálogos / Datos de referencia

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `allergies` | `allergies` | Catálogos | Catálogo de alergias disponibles para asignar a usuarios. | `users_allergies` |
| `diseases` | `diseases` | Catálogos | Catálogo de enfermedades disponibles. | `users_diseases` |
| `medicines` | `medicines` | Catálogos | Catálogo de medicamentos disponibles. | `users_medicines` |
| `relationship_types` | `relationship_types` | Catálogos | Tipos de relación (padre, madre, tutor, etc.) para contactos de emergencia y representantes legales. | `emergency_contacts`, `legal_representatives` |
| `club_types` | `club_types` | Catálogos | Tipos de club (Conquistadores, Aventureros, Guías Mayores). Pivote central de casi todos los módulos. | Decenas de tablas |
| `activity_types` | `activity_types` | Catálogos | Tipos de actividad (campamento, reunión, culto, etc.). | `activities` |
| `club_ideals` | `club_ideals` | Catálogos | Ideales de club por tipo; texto para mostrar en UI. | `club_types` |
| `system_config` | `system_config` | Catálogos | Parámetros de configuración global del sistema en forma clave-valor (ej: deadlines de membresía). | — |

### Dominio: Geografía

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `countries` | `countries` | Geografía | Países disponibles en SACDIA. | `unions`, `users` |
| `unions` | `unions` | Geografía | Uniones eclesiásticas, agrupan campos locales dentro de un país. | `local_fields`, `countries` |
| `local_fields` | `local_fields` | Geografía | Campos locales (nivel más granular de la jerarquía eclesiástica). | `unions`, `districts`, `clubs` |
| `districts` | `districts` | Geografía | Distritos dentro de un campo local; contienen iglesias. | `local_fields`, `churches` |
| `churches` | `churches` | Geografía | Iglesias locales vinculadas a distritos y clubs. | `districts`, `clubs` |

### Dominio: Clubs

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `clubs` | `clubs` | Clubs | Club físico (ej: "Club Conquistadores Central"). Puede tener varias secciones. | `churches`, `local_fields`, `districts` |
| `club_sections` | `club_sections` | Clubs | Instancia de un tipo de club dentro de un club físico (ej: sección Aventureros del Club Central). Nodo central de la mayoría de operaciones. | `clubs`, `club_types` |
| `club_enrollments` | `club_enrollments` | Clubs | Matrícula anual del club para un año eclesiástico. Habilita carpetas anuales y reportes. | `club_sections`, `ecclesiastical_years` |
| `club_role_assignments` | `club_role_assignments` | Clubs | Asignaciones de roles a usuarios dentro de una sección para un año eclesiástico (director, secretario, miembro, etc.). | `users`, `roles`, `club_sections`, `ecclesiastical_years` |
| `club_transfer_requests` | `club_transfer_requests` | Clubs | Solicitudes de transferencia de un miembro de una sección a otra. | `users`, `club_sections` |
| `role_assignment_requests` | `role_assignment_requests` | Clubs | Solicitudes de asignación de rol (pendiente de aprobación). | `club_sections`, `users`, `roles` |
| `ecclesiastical_years` | `ecclesiastical_years` | Clubs | Años eclesiásticos (ciclos anuales). Pivote temporal de la mayoría de entidades. | `club_role_assignments`, `enrollments`, `folders`, etc. |

### Dominio: RBAC

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `roles` | `roles` | RBAC | Roles del sistema (GLOBAL o CLUB). | `role_permissions`, `users_roles`, `club_role_assignments` |
| `permissions` | `permissions` | RBAC | Permisos atómicos del sistema. | `role_permissions`, `users_permissions` |
| `role_permissions` | `role_permissions` | RBAC | Relación N:M entre roles y permisos. | `roles`, `permissions` |
| `users_roles` | `users_roles` | RBAC | Roles globales asignados directamente a usuarios (ej: `super_admin`). | `users`, `roles` |
| `users_permissions` | `users_permissions` | RBAC | Permisos directos asignados a usuarios (overrides individuales). | `users`, `permissions` |
| `role_slot_limits` | `role_slot_limits` | RBAC | Límite máximo de usuarios por rol por sección (ej: máx. 1 director). | `roles` |

### Dominio: Clases / Investidura

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `classes` | `classes` | Clases | Clases de inversión disponibles por tipo de club (ej: Conquistador 1er año). | `club_types`, `class_modules` |
| `class_modules` | `class_modules` | Clases | Módulos de una clase. | `classes`, `class_sections` |
| `class_sections` | `class_sections` | Clases | Secciones dentro de un módulo de clase. | `class_modules` |
| `enrollments` | `enrollments` | Clases | Inscripción de un usuario en una clase para un año eclesiástico. Seguimiento de estado de investidura. | `users`, `classes`, `ecclesiastical_years` |
| `class_module_progress` | `class_module_progress` | Clases | Progreso por módulo del usuario en su clase. | `users`, `classes`, `enrollments` |
| `class_section_progress` | `class_section_progress` | Clases | Progreso por sección (nota, evidencias, estado de validación). | `users`, `classes`, `enrollments` |
| `investiture_validation_history` | `investiture_validation_history` | Clases | Historial de acciones de validación de investidura (quién aprobó, rechazó, etc.). | `enrollments`, `users` |
| `investiture_config` | `investiture_config` | Clases | Configuración de fecha límite e investidura por campo local y año eclesiástico. | `local_fields`, `ecclesiastical_years` |

### Dominio: Honores

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `honors` | `honors` | Honores | Catálogo de honores disponibles (con imagen, categoría, nivel de habilidad). | `honors_categories`, `club_types`, `master_honors` |
| `honors_categories` | `honors_categories` | Honores | Categorías de honores (artesanías, deportes, naturaleza, etc.). | `honors` |
| `master_honors` | `master_honors` | Honores | Honores maestros (agrupadores de honores relacionados). | `honors` |
| `users_honors` | `users_honors` | Honores | Honores asignados a un usuario con estado de validación. | `users`, `honors` |
| `honor_requirements` | `honor_requirements` | Honores | Requisitos jerárquicos de un honor (con sub-ítems y grupos de elección). | `honors`, self-ref |
| `user_honor_requirement_progress` | `user_honor_requirement_progress` | Honores | Progreso del usuario en cada requisito de un honor. | `users_honors`, `honor_requirements` |
| `requirement_evidence` | `requirement_evidence` | Honores | Evidencias (imagen, archivo, link) adjuntadas a un progreso de requisito. | `user_honor_requirement_progress` |

### Dominio: Actividades

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `activities` | `activities` | Actividades | Actividades programadas de un club (reuniones, campamentos, cultos). | `club_types`, `activity_types`, `club_sections` |
| `activity_instances` | `activity_instances` | Actividades | Instancias de actividades conjuntas (una por sección participante). | `activities`, `club_sections` |

### Dominio: Carpetas / Evidencias

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `folders` | `folders` | Carpetas | Carpetas de trabajo (tipo Grúa) por tipo de club y año eclesiástico. | `club_types`, `ecclesiastical_years` |
| `folders_modules` | `folders_modules` | Carpetas | Módulos dentro de una carpeta. | `folders` |
| `folders_sections` | `folders_sections` | Carpetas | Secciones dentro de un módulo de carpeta. | `folders_modules` |
| `folder_assignments` | `folder_assignments` | Carpetas | Asignación de una carpeta a un usuario o sección con seguimiento de progreso. | `folders`, `users`, `club_sections` |
| `folders_modules_records` | `folders_modules_records` | Carpetas | Registro de puntos por módulo para una sección. | `folders`, `folders_modules`, `club_sections` |
| `folders_section_records` | `folders_section_records` | Carpetas | Registro por sección con estado de validación, puntos y evidencias. | `folders`, `folders_modules`, `folders_sections`, `club_sections` |
| `evidence_files` | `evidence_files` | Carpetas | Archivos de evidencia adjuntados a registros de sección o progreso de clase o honores. | `folders_section_records`, `class_section_progress`, `users_honors` |

### Dominio: Carpetas Anuales (Annual Folders)

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `folder_templates` | `folder_templates` | Carpetas Anuales | Plantilla de carpeta anual por tipo de club y año eclesiástico. | `club_types`, `ecclesiastical_years` |
| `folder_template_sections` | `folder_template_sections` | Carpetas Anuales | Secciones de una plantilla (con puntaje máximo y mínimo). | `folder_templates` |
| `annual_folders` | `annual_folders` | Carpetas Anuales | Carpeta anual de un club (instancia de una plantilla para una matrícula). | `club_enrollments`, `folder_templates` |
| `annual_folder_evidences` | `annual_folder_evidences` | Carpetas Anuales | Evidencias subidas a una sección de la carpeta anual. | `annual_folders`, `folder_template_sections`, `users` |
| `annual_folder_section_evaluations` | `annual_folder_section_evaluations` | Carpetas Anuales | Evaluación (puntaje) de una sección por un evaluador autorizado. | `annual_folders`, `folder_template_sections`, `users` |
| `annual_folder_section_submissions` | `annual_folder_section_submissions` | Carpetas Anuales | Registro de envío por sección (antes de enviar la carpeta completa). | `annual_folders`, `folder_template_sections`, `users` |
| `award_categories` | `award_categories` | Carpetas Anuales | Categorías de premios (Oro, Plata, etc.) con rangos de puntaje. | `club_types`, `club_annual_rankings` |
| `club_annual_rankings` | `club_annual_rankings` | Carpetas Anuales | Ranking anual de un club por categoría de premio y año eclesiástico. | `club_enrollments`, `award_categories`, `ecclesiastical_years` |

### Dominio: Finances

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `finances` | `finances` | Finanzas | Movimientos financieros (ingresos/egresos) de una sección por mes/año. | `club_sections`, `club_types`, `finances_categories`, `users` |
| `finances_categories` | `finances_categories` | Finanzas | Categorías de movimientos financieros (cuotas, donaciones, gastos, etc.). | `finances` |
| `FinancePeriodClosing` | `finance_period_closings` | Finanzas | Cierre de período financiero mensual para un club (snapshot con totales). | `clubs` |

### Dominio: Camporees

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `local_camporees` | `local_camporees` | Camporees | Camporees organizados a nivel de campo local. | `local_fields`, `ecclesiastical_years` |
| `union_camporees` | `union_camporees` | Camporees | Camporees a nivel de unión (pueden abarcar varios campos). | `unions`, `ecclesiastical_years` |
| `union_camporee_local_fields` | `union_camporee_local_fields` | Camporees | Campos locales participantes en un camporee de unión (tabla join). | `union_camporees`, `local_fields` |
| `camporee_clubs` | `camporee_clubs` | Camporees | Registro de participación de una sección de club en un camporee. | `local_camporees`, `union_camporees`, `club_sections` |
| `camporee_members` | `camporee_members` | Camporees | Registro de participación de un miembro individual en un camporee. | `users`, `local_camporees`, `union_camporees`, `member_insurances` |
| `camporee_payments` | `camporee_payments` | Camporees | Pagos de inscripción registrados para un miembro de camporee. | `camporee_members`, `users` |
| `member_insurances` | `member_insurances` | Camporees | Pólizas de seguro de un miembro (general, camporee, alto riesgo). | `users` |

### Dominio: Notificaciones

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `user_fcm_tokens` | `user_fcm_tokens` | Notificaciones | Tokens FCM de dispositivos de usuarios para push notifications. | `users` |
| `notification_logs` | `notification_logs` | Notificaciones | Log de notificaciones enviadas (con conteos de éxito/fallo). | `users` (sender), `notification_deliveries` |
| `notification_deliveries` | `notification_deliveries` | Notificaciones | Entrega individual de una notificación a un usuario con timestamp de lectura. | `notification_logs`, `users` |
| `notification_preferences` | `notification_preferences` | Notificaciones | Preferencias de notificación del usuario por categoría (opt-in/out). | `users` |

### Dominio: Unidades / Puntuación

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `units` | `units` | Unidades | Unidades (escuadrones) dentro de una sección, con roles de capitán/secretario/asesor. | `club_sections`, `club_types`, `users` (x4) |
| `unit_members` | `unit_members` | Unidades | Membresía de un usuario en una unidad. | `units`, `users` |
| `weekly_records` | `weekly_records` | Unidades | Planilla semanal por unidad/miembro; total materializado desde categorías, con asistencia/puntualidad legacy. | `units`, `users` |
| `weekly_record_scores` | `weekly_record_scores` | Unidades | Detalle de puntaje por categoría para un registro semanal. | `weekly_records`, `scoring_categories` |
| `scoring_categories` | `scoring_categories` | Unidades | Categorías de puntuación con modo `numeric` o `boolean_full` (definidas por división/unión/campo local). | `weekly_record_scores` |
| `member_of_month` | `member_of_month` | Unidades | Miembro del mes calculado por sección con total de puntos. | `club_sections`, `users` |

### Dominio: Certifications

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `certifications` | `certifications` | Certificaciones | Certificaciones disponibles (ej: Primeros Auxilios, Guía Mayor). | `certification_modules` |
| `certification_modules` | `certification_modules` | Certificaciones | Módulos de una certificación. | `certifications`, `certification_sections` |
| `certification_sections` | `certification_sections` | Certificaciones | Secciones dentro de un módulo de certificación. | `certification_modules` |
| `users_certifications` | `users_certifications` | Certificaciones | Inscripción de un usuario en una certificación. | `users`, `certifications` |
| `certification_module_progress` | `certification_module_progress` | Certificaciones | Progreso por módulo de certificación. | `users`, `certifications` |
| `certification_section_progress` | `certification_section_progress` | Certificaciones | Progreso por sección de certificación. | `users`, `certifications` |

### Dominio: Reportes Mensuales

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `monthly_reports` | `monthly_reports` | Reportes | Reporte mensual de un club para un año/mes (con snapshot de datos). | `club_enrollments`, `users` (submitter) |
| `monthly_report_manual_data` | `monthly_report_manual_data` | Reportes | Datos manuales complementarios del reporte mensual (reuniones, biblias, etc.). | `monthly_reports` |

### Dominio: Recursos

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `resource_categories` | `resource_categories` | Recursos | Categorías de recursos descargables (manuales, guías, etc.). | `resources` |
| `resources` | `resources` | Recursos | Recursos descargables (archivos en R2 o URLs externas) con scoping por sección/campo/unión. | `resource_categories`, `club_types`, `users` |

### Dominio: Achievements (Logros)

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `achievement_categories` | `achievement_categories` | Logros | Categorías de logros (Participación, Honores, Clases, etc.). | `achievements` |
| `achievements` | `achievements` | Logros | Definición de un logro con criterios JSON, tipo, alcance y tier. | `achievement_categories`, `club_types`, `user_achievements` |
| `user_achievements` | `user_achievements` | Logros | Progreso y estado de un logro para un usuario. | `users`, `achievements`, `ecclesiastical_years` |
| `achievement_event_log` | `achievement_event_log` | Logros | Log de eventos de usuario que disparan evaluación de logros. | `users` |

### Dominio: Auditoría

| Modelo Prisma | Tabla física | Dominio | Propósito | Relaciones clave |
|---|---|---|---|---|
| `validation_logs` | `validation_logs` | Auditoría | Log genérico de acciones de validación (quién validó qué entidad). | `users` (x2) |
| `error_logs` ⚠️ **DEPRECATED** | `error_logs` | Auditoría | **DEPRECADO (2026-04-14)** — Ningún servicio lee/escribe. Candidato a eliminar en próxima migración. | — |
| `inventory_history` | `inventory_history` | Auditoría | Historial de cambios en ítems de inventario. | `club_inventory`, `users` |

---

## Sección B — Servicios → Tablas

### auth

#### `auth/auth.service.ts` (`AuthService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique), `users_pr` (findUnique), `club_role_assignments` (findFirst), `verification` (findFirst) |
| **Writes** | `users_pr` (upsert), `users` (update — email_verified), `verification` (create, delete via $transaction) |
| **Transactions** | `$transaction` en verificación de email (actualiza `users` + elimina `verification`) |

#### `auth/oauth.service.ts` (`OAuthService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique), `users_pr` (findUnique), `account` (findMany x2) |
| **Writes** | `account` (deleteMany) |
| **Transactions** | `$transaction` en desvinculación de cuenta OAuth |

---

### better-auth

#### `better-auth/better-auth.service.ts` (`BetterAuthService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique x4), `account` (findFirst x3), `session` (findFirst), `verification` (findFirst x2) |
| **Writes** | `session` (create, deleteMany), `users` (create), `account` (create, update), `verification` (create, deleteMany x2) |
| **Raw SQL** | `$queryRaw` — consulta de refresh tokens en `accounts` para rotación de tokens OAuth |

---

### users

#### `users/users.service.ts` (`UsersService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique x5), `countries` (findFirst), `unions` (findFirst, findUnique), `local_fields` (findFirst, findUnique), `allergies` (findMany), `diseases` (findMany), `medicines` (findMany), `users_allergies` (findMany), `users_diseases` (findMany), `users_medicines` (findMany) |
| **Writes** | `users` (update x4), `users_allergies` (updateMany), `users_diseases` (updateMany), `users_medicines` (updateMany) |
| **Transactions** | `$transaction` en actualización masiva de alergias/enfermedades/medicamentos (3 transacciones separadas) |

---

### post-registration

#### `post-registration/post-registration.service.ts` (`PostRegistrationService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users_pr` (findUnique), `users` (findUnique x3), `emergency_contacts` (count) |
| **Writes** | `users_pr` (update x2) |
| **Transactions** | `$transaction` en completar paso de información personal |

---

### clubs

#### `clubs/clubs.service.ts` (`ClubsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `clubs` (findMany, findUnique, count), `club_sections` (findMany, findUnique), `club_types` (findUnique), `club_role_assignments` (findMany, count, findFirst x2), `roles` (findUnique x2, findFirst x2, findMany), `ecclesiastical_years` (findFirst), `role_slot_limits` (findUnique) |
| **Writes** | `clubs` (create, update x2), `club_sections` (create, update), `club_role_assignments` (create, update x2) |

---

### club-enrollments

#### `club-enrollments/club-enrollments.service.ts` (`ClubEnrollmentsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_sections` (findUnique), `club_enrollments` (findUnique x3, findMany) |
| **Writes** | `club_enrollments` (create via $transaction, update) |
| **Transactions** | `$transaction` en creación de matrícula (puede crear `annual_folders` simultáneamente) |

---

### rbac

#### `rbac/rbac.service.ts` (`RbacService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `permissions` (findMany, findUnique, findFirst x2), `roles` (findMany, findUnique x2, findFirst), `role_permissions` (findFirst, findMany), `users_permissions` (findMany, findFirst), `users_roles` (findMany, findFirst x2), `users` (findUnique x2) |
| **Writes** | `permissions` (create, update x2), `role_permissions` (create, update, updateMany), `users_permissions` (create, update), `users_roles` (create, update x2) |

---

### catalogs

#### `catalogs/catalogs.service.ts` (`CatalogsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_types` (findMany), `activity_types` (findMany), `relationship_types` (findMany), `countries` (findMany), `unions` (findMany), `local_fields` (findMany), `districts` (findMany), `churches` (findMany), `roles` (findMany), `ecclesiastical_years` (findMany, findFirst), `club_ideals` (findMany), `allergies` (findMany), `diseases` (findMany), `medicines` (findMany) |
| **Writes** | Ninguna — servicio de solo lectura |

#### `catalogs/catalog-cache.service.ts` (`CatalogCacheService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | Ninguna directa — orquesta llamadas a `CatalogsService` |
| **Writes** | Ninguna — gestiona caché Redis |

---

### activities

#### `activities/activities.service.ts` (`ActivitiesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `activities` (findMany, count, findUnique x4), `clubs` (findUnique x3), `club_sections` (findUnique, findMany), `users` (findMany) |
| **Writes** | `activities` (create x2, update x5), `activity_instances` (updateMany x3, upsert) |
| **Transactions** | `$transaction` array para actualizar `activity_instances` + `activities` al mismo tiempo |

#### `activities/activities-reminder.service.ts` (`ActivitiesReminderService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `system_config` (findUnique), `activities` (findMany, con `club_sections` → `clubs` → `local_fields` para la zona horaria) |
| **Writes** | `activities` (update — flag `reminder_sent`) |

---

### honors

#### `honors/honors.service.ts` (`HonorsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `honors` (findMany x3, count, findUnique), `honors_categories` (findMany), `users_honors` (findMany x2, findFirst x3, count x5) |
| **Writes** | `users_honors` (update x3, create x3) |
| **Transactions** | `$transaction` en reasignación de honores de usuario |

#### `honors/honor-requirements.service.ts` (`HonorRequirementsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `honors` (findUnique x2), `honor_requirements` (findMany x3, findUnique x2), `users_honors` (findFirst x4), `user_honor_requirement_progress` (findMany), `requirement_evidence` (count x2, findMany, findFirst) |
| **Writes** | `user_honor_requirement_progress` (upsert x3), `requirement_evidence` (create x2, update) |
| **Transactions** | `$transaction` en completado masivo de requisitos de un honor |

---

### admin

#### `admin/admin-users.service.ts` (`AdminUsersService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findMany, count, findFirst, findUnique), `enrollments` (findMany), `ecclesiastical_years` (findFirst) |
| **Writes** | `users` (update x2) |

#### `admin/admin-auth.service.ts` (`AdminAuthService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `session` (findMany, findFirst), `users` (findUnique) |
| **Writes** | `session` (delete, deleteMany), `verification` (deleteMany) |

#### `admin/admin-geography.service.ts` (`AdminGeographyService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `countries` (findMany, findFirst x2, findUnique), `unions` (count, findMany, findFirst x2, findUnique), `local_fields` (count, findMany, findFirst x2, findUnique), `districts` (count, findMany, findFirst, findUnique), `churches` (count, findMany, findFirst, findUnique) |
| **Writes** | `countries` (create, update x2), `unions` (create, update x2), `local_fields` (create, update x2), `districts` (create, update x2), `churches` (create, update x2) |

#### `admin/admin-reference.service.ts` (`AdminReferenceService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `activity_types` (findMany, findUnique, findFirst x2), `relationship_types` (findMany, findUnique, findFirst x2), `allergies` (findMany, findUnique, findFirst x2), `diseases` (findMany, findUnique, findFirst x2), `medicines` (findMany, findUnique, findFirst x2), `ecclesiastical_years` (findMany, findUnique), `club_ideals` (findMany), `honors_categories` (findMany, count, findUniqueOrThrow, findUnique, findFirst), `honors` (count), `club_role_assignments` (count), `legal_representatives` (count), `users_allergies` (count), `users_diseases` (count), `users_medicines` (count) |
| **Writes** | `activity_types` (create, update x2), `relationship_types` (create, update x2), `allergies` (create, update x2), `diseases` (create, update x2), `medicines` (create, update x2), `ecclesiastical_years` (update x2 — activate/deactivate), `honors_categories` (create, update x2) |
| **Transactions** | `$transaction` en creación de año eclesiástico (activa nuevo, desactiva anterior) |

#### `admin/admin-honors.service.ts` (`AdminHonorsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `honors` (findUnique x2), `honor_requirements` (findMany x2, count, findUnique x2) |
| **Writes** | `honor_requirements` (update, updateMany) |
| **Transactions** | `$transaction` en reordenación de requisitos y operaciones en bloque sobre `honor_requirements` |

---

### classes

#### `classes/classes.service.ts` (`ClassesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `enrollments` (findUnique x2, findMany x2), `ecclesiastical_years` (findFirst), `classes` (findMany, count, findUnique), `class_section_progress` (groupBy, findMany x2, findFirst x2), `class_sections` (groupBy, findFirst), `class_modules` (findMany) |
| **Writes** | `class_section_progress` (create, update), `enrollments` (create via $transaction) |
| **Transactions** | `$transaction` en creación de inscripción (puede crear registros de progreso iniciales); `$transaction` en actualización de progreso de sección |

---

### investiture

#### `investiture/investiture.service.ts` (`InvestitureService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `enrollments` (findUnique x3, findFirst x4, findMany x4), `club_role_assignments` (findFirst x2), `investiture_validation_history` (findFirst, findMany), `users` (findUnique), `investiture_config` (findFirst x3, findUnique, findMany) |
| **Writes** | `enrollments` (update, multiple via $transaction), `investiture_validation_history` (create, multiple via $transaction), `investiture_config` (create, update x2) |
| **Transactions** | 10+ `$transaction` — flujo de aprobación multi-etapa (club → coordinador → campo → director → investido) |

---

### honors (validación)

#### `validation/validation.service.ts` (`ValidationService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `enrollments` (findUnique x2, findMany x2), `users_honors` (findUnique x2, findMany, aggregate x2), `club_role_assignments` (findFirst x2), `validation_logs` (findMany), `system_config` (findUnique) |
| **Writes** | `enrollments`, `users_honors`, `validation_logs`, `evidence_files` (todos vía `$transaction`) |
| **Transactions** | 4× `$transaction` — validación de clase (approve/reject), validación de honor (approve/reject) |

---

### certifications

#### `certifications/certifications.service.ts` (`CertificationsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `certifications` (findMany, count, findUnique x2), `users_certifications` (findFirst x2, findMany), `enrollments` (findFirst), `certification_module_progress` (count, findMany), `certification_section_progress` (findMany) |
| **Writes** | `users_certifications` (create, update) |
| **Transactions** | `$transaction` en actualización de sección con recalculación de progreso |

---

### finances

#### `finances/finances.service.ts` (`FinancesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `finances_categories` (findMany), `clubs` (findUnique x3), `finances` (findMany x3, count x2, findUnique), `club_sections` (findUnique x2) |
| **Writes** | `finances` (create, update x2) |

#### `finances/finance-period.service.ts` (`FinancePeriodService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `financePeriodClosing` (findUnique x2), `club_sections` (findMany), `finances` (findMany), `clubs` (findMany) |
| **Writes** | `financePeriodClosing` (create) — `@@map("finance_period_closings")` |

---

### camporees

#### `camporees/camporees.service.ts` (`CamporeeService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `local_camporees` (findMany, count, findUnique), `union_camporees` (findMany, count, findUnique), `ecclesiastical_years` (findFirst x2), `local_fields` (findUnique, findMany), `unions` (findUnique), `camporee_members` (findMany x4, findFirst x4), `camporee_clubs` (findMany x3, findFirst x3), `camporee_payments` (findMany x4, findUnique) |
| **Writes** | `local_camporees` (create, update x2), `union_camporees` (create, update), `camporee_members` (update x3), `camporee_clubs` (update x3), `camporee_payments` (update) |
| **Transactions** | 8× `$transaction` — registro/aprobación/rechazo de clubs y miembros en camporees (local y unión) |

#### `camporees/camporee-late-approvals.service.ts` (`CamporeeLatApprovalService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `camporee_clubs` (findMany x2), `camporee_members` (findMany x2), `camporee_payments` (findMany x2) |
| **Writes** | `camporee_clubs`, `camporee_members`, `camporee_payments` (todos vía $transaction) |
| **Transactions** | 13× `$transaction` — aprobaciones tardías de registros de camporee |

---

### notifications

#### `notifications/notifications.service.ts` (`NotificationsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `notification_logs` (findMany, count), `notification_deliveries` (findMany, count, findFirst), `user_fcm_tokens` (findMany x4), `users` (findMany x2), `club_role_assignments` (findMany x2), `users_roles` (findMany) |
| **Writes** | `notification_deliveries` (update, updateMany), `user_fcm_tokens` (updateMany — invalida tokens expirados) |
| **Transactions** | 5× `$transaction` — escritura atómica de `notification_logs` + `notification_deliveries` al enviar |

#### `notifications/fcm-tokens.service.ts` (`FcmTokensService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `user_fcm_tokens` (findFirst x2, findUnique, findMany) |
| **Writes** | `user_fcm_tokens` (update x2, create, updateMany x2, deleteMany) |

#### `notifications/notification-preferences.service.ts` (`NotificationPreferencesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `notification_preferences` (findMany x2, findUnique) |
| **Writes** | `notification_preferences` (upsert) |

---

### folders

#### `folders/folders.service.ts` (`FoldersService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `folders` (findMany, count, findUnique x2), `folder_assignments` (findFirst x2, findMany), `users` (findUnique), `folders_modules_records` (findMany), `folders_section_records` (findMany) |
| **Writes** | `folder_assignments` (create, update) |
| **Transactions** | `$transaction` en asignación de carpeta con creación de registros iniciales |

#### `folders/evidence-folder.service.ts` (`EvidenceFolderService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | Verificar archivo — no hay llamadas directas a Prisma registradas |
| **Writes** | — |

---

### annual-folders

#### `annual-folders/annual-folders.service.ts` (`AnnualFoldersService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `folder_templates` (findUnique x4), `club_types` (findUnique x2), `ecclesiastical_years` (findUnique x2), `folder_template_sections` (create vía $transaction, findUnique x2, findFirst x2), `annual_folders` (findUnique x5), `club_enrollments` (findUnique), `annual_folder_evidences` (create, findUnique x3, count), `annual_folder_section_submissions` (findUnique, upsert), `annual_folder_section_evaluations` (findUnique) |
| **Writes** | `folder_templates` (create), `folder_template_sections` (create, update, delete), `annual_folders` (create, update x2), `annual_folder_evidences` (create, update x2, delete), `annual_folder_section_submissions` (upsert) |

#### `annual-folders/evaluation.service.ts` (`EvaluationService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `annual_folders` (findUnique x2), `annual_folder_section_evaluations` (findMany) |
| **Writes** | `annual_folder_section_evaluations` (upsert vía $transaction), `annual_folders` (update vía $transaction) |
| **Transactions** | 2× `$transaction` — evaluación de sección y cierre de carpeta |

#### `annual-folders/rankings.service.ts` (`RankingsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `annual_folders` (findMany), `award_categories` (findMany), `club_annual_rankings` (findMany x2), `club_enrollments` (findUnique), `ecclesiastical_years` (findUnique, findFirst) |
| **Writes** | `club_annual_rankings` (upsert x N vía $transaction) |
| **Transactions** | `$transaction` en recálculo masivo de rankings |

#### `annual-folders/award-categories.service.ts` (`AwardCategoriesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_types` (findUnique x2), `award_categories` (findMany, findUnique) |
| **Writes** | `award_categories` (create, update x2) |

---

### monthly-reports

#### `monthly-reports/monthly-reports.service.ts` (`MonthlyReportsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `monthly_reports` (findUnique x4, findMany, count), `club_enrollments` (findUnique x2), `monthly_report_manual_data` (implícito en update/create), `club_role_assignments` (count, findMany x2), `users_honors` (findMany), `activities` (findMany), `finances` (findMany) |
| **Writes** | `monthly_reports` (create, update x2), `monthly_report_manual_data` (update, create) |

#### `monthly-reports/monthly-reports-cron.service.ts` (`MonthlyReportsCronService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `system_config` (findUnique x2), `club_enrollments` (findMany) |
| **Writes** | `monthly_reports` (create implícito vía `MonthlyReportsService`) |

#### `monthly-reports/monthly-reports-pdf.service.ts` (`MonthlyReportsPdfService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `monthly_reports` (findUnique) |
| **Writes** | — |

---

### units

#### `units/units.service.ts` (`UnitsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `clubs` (findUnique x2), `club_sections` (findUnique), `units` (findMany, findFirst), `users` (findUnique), `unit_members` (findFirst x3), `weekly_records` (findMany, findUnique), `unit_members` (findFirst — re-check) |
| **Writes** | `units` (create, update x2), `unit_members` (update, create), `weekly_records` (create/update vía $transaction), `weekly_record_scores` (updateMany vía $transaction) |
| **Transactions** | `$transaction` en creación/actualización de registro semanal con scores |

---

### scoring-categories

#### `scoring-categories/scoring-categories.service.ts` (`ScoringCategoriesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `scoring_categories` (findMany x3, findUnique x4), `club_role_assignments` (findFirst x2), `local_fields` (findUnique x2) |
| **Writes** | `scoring_categories` (create x3, update x4) |

---

### member-of-month

#### `member-of-month/member-of-month.service.ts` (`MemberOfMonthService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `member_of_month` (findMany x2), `club_sections` (findUnique x2), `club_role_assignments` (findMany, findFirst), `users` (findMany) |
| **Writes** | `member_of_month` (updateMany vía $transaction) |
| **Raw SQL** | `$queryRaw` x3 — cálculo de ranking de miembro del mes con agregaciones complejas sobre `weekly_records` |
| **Transactions** | `$transaction` en guardado de miembro del mes |

#### `member-of-month/member-of-month-cron.service.ts` (`MemberOfMonthCronService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_sections` (findMany) |
| **Writes** | Delega a `MemberOfMonthService` |

---

### inventory

#### `inventory/inventory.service.ts` (`InventoryService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_inventory` (findMany, findUnique x3), `inventory_categories` (findMany x2, findUnique x3), `club_sections` (findUnique), `inventory_history` (findMany) |
| **Writes** | `club_inventory` (create, update x2), `inventory_history` (createMany) |

---

### insurance

#### `insurance/insurance.service.ts` (`InsuranceService`, línea 1)

> No se encontraron llamadas directas a Prisma. Posible orquestador puro o servicio con implementación pendiente.

---

### emergency-contacts

#### `emergency-contacts/emergency-contacts.service.ts` (`EmergencyContactsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `relationship_types` (findUnique), `emergency_contacts` (count, findFirst x3, findMany) |
| **Writes** | `emergency_contacts` (create, updateMany x2, update x2) |

---

### legal-representatives

#### `legal-representatives/legal-representatives.service.ts` (`LegalRepresentativesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `legal_representatives` (findUnique x3), `users` (findUnique x3), `relationship_types` (findUnique x2) |
| **Writes** | `legal_representatives` (create, update, delete) |

---

### requests

#### `requests/requests.service.ts` (`RequestsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_role_assignments` (findFirst, count), `club_sections` (findUnique x2), `club_transfer_requests` (findFirst, findUnique x2, findMany), `role_assignment_requests` (findFirst, findUnique x2, count, findMany), `users` (findUnique), `roles` (findUnique x2), `role_slot_limits` (findUnique) |
| **Writes** | `club_transfer_requests` (create, update x2), `role_assignment_requests` (create, update x2), `club_role_assignments` (create vía $transaction) |
| **Transactions** | 2× `$transaction` — aprobación de transfer + aprobación de asignación de rol |

---

### membership-requests

#### `membership-requests/membership-requests.service.ts` (`MembershipRequestsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_role_assignments` (findMany, findFirst x2), `system_config` (findUnique) |
| **Writes** | `club_role_assignments` (update x2, updateMany) |

#### `membership-requests/membership-requests-cron.service.ts` (`MembershipRequestsCronService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | Delega a `MembershipRequestsService` |
| **Writes** | Delega a `MembershipRequestsService` |

---

### evidence-review

#### `evidence-review/evidence-review.service.ts` (`EvidenceReviewService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `folders_section_records` (findMany, findUnique x3), `class_section_progress` (findMany, findUnique x3), `users_honors` (findMany, findUnique x3), `validation_logs` (findMany) |
| **Writes** | `folders_section_records`, `class_section_progress`, `users_honors`, `validation_logs`, `evidence_files` (todos vía $transaction) |
| **Transactions** | 6× `$transaction` — approve/reject para cada tipo de evidencia (folders, clases, honores) |

---

### resources

#### `resources/resources.service.ts` (`ResourcesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `resource_categories` (findUnique), `resources` (findMany x2, count x2, findUnique x3) |
| **Writes** | `resources` (create, update x2) |
| **Transactions** | 2× `$transaction` array — paginación atómica (findMany + count) |

#### `resources/resource-categories.service.ts` (`ResourceCategoriesService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `resource_categories` (findMany, findUnique), `resources` (count) |
| **Writes** | `resource_categories` (create, update x2) |

---

### achievements

#### `achievements/achievements.service.ts` (`AchievementsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `achievements` (findMany x2, count, findUnique), `user_achievements` (findMany x2, findFirst), `achievement_categories` (findMany) |
| **Writes** | `achievement_event_log` (create) |

#### `achievements/admin/admin-achievements.service.ts` (`AdminAchievementsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `achievement_categories` (findMany, findUnique, count), `achievements` (count x3, findUnique x4), `user_achievements` (findMany, count x2, groupBy x2), `users` (findMany) |
| **Writes** | `achievement_categories` (create, update x2), `achievements` (create, update x3) |
| **Raw SQL** | `$queryRaw` x2 — estadísticas de desbloqueos por tier y por categoría (Prisma groupBy no soporta joins de relación) |

---

### analytics

#### `analytics/analytics.service.ts` (`AnalyticsService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_sections` (findMany), `enrollments` (groupBy, count x2), `class_section_progress` (count), `users_honors` (count), `camporee_clubs` (count), `camporee_members` (count), `camporee_payments` (count), `investiture_validation_history` (count x2) |
| **Writes** | — Solo lectura |
| **Raw SQL** | `$queryRaw` x5 — SLA de investidura (tiempos por etapa), throughput de validaciones; consultas complejas con agregaciones temporales |

---

### dashboard

#### `dashboard/dashboard.service.ts` (`DashboardService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique con `users_pr`, `users_honors`, `enrollments` take 1, `club_role_assignments` activas), `activities` (findMany). El progreso de clase lo calcula `ClassRequirementEligibilityService.calculateForEnrollmentRecord` (sin re-fetch de enrollment). |
| **Writes** | — Solo lectura |

---

### system-config

#### `system-config/system-config.service.ts` (`SystemConfigService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `system_config` (findMany, findUnique x2) |
| **Writes** | `system_config` (update) |

---

### year-end

#### `year-end/year-end.service.ts` (`YearEndService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `club_enrollments` (findMany x2), `monthly_reports` (findMany, count), `annual_folders` (count), `ecclesiastical_years` (findUnique) |
| **Writes** | `club_enrollments` (update — campo `status` vía $transaction), `monthly_reports` (update vía $transaction) |
| **Transactions** | `$transaction` en cierre de año (marca enrollments y reportes como cerrados) |

---

### common (servicios de infraestructura)

#### `common/services/authorization-context.service.ts` (`AuthorizationContextService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | `users` (findUnique), `clubs` (findUnique) |
| **Writes** | — |

#### `common/services/cleanup.service.ts` (`CleanupService`, línea 1)

| Operación | Tablas |
|---|---|
| **Reads** | — |
| **Writes** | `session` (deleteMany), `verification` (deleteMany) — limpieza periódica de tokens expirados |

#### `common/services/session-management.service.ts` · `distributed-lock.service.ts` · `token-blacklist.service.ts` · `mfa.service.ts` · `file-storage.service.ts` · `r2-file-storage.service.ts`

> Ninguno hace llamadas directas a Prisma. Son servicios de infraestructura (Redis, JWT, R2/Cloudflare).

---

### app / prisma

#### `app.service.ts` (`AppService`, línea 1)

> Sin llamadas a Prisma. Health check puro.

#### `prisma/prisma.service.ts` (`PrismaService`, línea 1)

> Extiende `PrismaClient`. No contiene lógica de negocio ni queries propias.

---

## Sección C — Índice Inverso: Tabla → Servicios

Regenerado el 2026-12-15 con una extracción estática: llamadas `<cliente>.<modelo>.<operación>(` (también partidas en varias líneas) en `sacdia-backend/src/**/*.ts` (sin `*.spec.ts`); los modelos en PascalCase se buscan por su nombre en el cliente (`materialOrder`). Lecturas: `findUnique`, `findFirst`, `findMany`, `count`, `aggregate`, `groupBy` y variantes `OrThrow`. Escrituras: `create*`, `update*`, `upsert`, `delete*`. No detecta `include`/`select` anidados, `$queryRaw`/`$executeRaw` ni accesos dinámicos por nombre (por ejemplo, las tablas `*_translations` que escribe `TranslationService`). Lista todos los modelos del schema: «—» en las dos columnas significa que ninguna llamada directa los toca (solo esos accesos no detectados, o nadie). Las rutas son relativas a `sacdia-backend/src/`.

| Tabla (modelo Prisma) | Archivos que leen | Archivos que escriben |
|---|---|---|
| `account_deletion_log` | — | `auth/account-deletion.service.ts` |
| `accounts` (`account`) | `admin/admin-auth.service.ts`, `auth/account-deletion.service.ts`, `auth/oauth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `auth/social-sign-in/social-sign-in.service.ts`, `better-auth/better-auth.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `membership-requests/consent-verification.service.ts`, `membership-requests/membership-requests.service.ts`, `users/users.service.ts` | `auth/account-deletion.service.ts`, `auth/oauth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `auth/social-sign-in/social-sign-in.service.ts`, `better-auth/better-auth.service.ts`, `guardianships/adult-claim.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/supervised-logins.service.ts` |
| `achievement_categories` | `achievements/achievements.service.ts`, `achievements/admin/admin-achievements.service.ts` | `achievements/admin/admin-achievements.service.ts` |
| `achievement_event_log` | `achievements/achievements.processor.ts`, `achievements/achievements.service.ts`, `achievements/handlers/collection.handler.ts`, `achievements/handlers/compound.handler.ts`, `achievements/handlers/milestone.handler.ts`, `achievements/handlers/streak.handler.ts`, `achievements/handlers/threshold.handler.ts`, `investiture-requests/investiture-authorization-requests.service.ts` | `achievements/achievements.processor.ts`, `achievements/achievements.service.ts` |
| `achievements` | `achievements/achievements.processor.ts`, `achievements/achievements.service.ts`, `achievements/admin/admin-achievements.service.ts` | `achievements/admin/admin-achievements.service.ts` |
| `activities` | `activities/activities-reminder.service.ts`, `activities/activities.service.ts`, `admin/admin-reference.service.ts`, `clubs/clubs.service.ts`, `common/authorization/policies/club/activity.policy.ts`, `dashboard/dashboard.service.ts`, `guardianships/guardian-summary.service.ts`, `monthly-reports/monthly-reports.service.ts`, `qr/qr.service.ts`, `reports/periodic-report-activities.ts` | `activities/activities-reminder.service.ts`, `activities/activities.service.ts`, `qr/qr.service.ts` |
| `activity_instances` | `activities/activities.service.ts` | `activities/activities.service.ts` |
| `activity_series` | `activities/activities.service.ts`, `common/authorization/policies/club/activity-series.policy.ts` | `activities/activities.service.ts` |
| `activity_series_sections` | — | `activities/activities.service.ts` |
| `activity_types` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts` | `admin/admin-reference.service.ts` |
| `activity_types_translations` | — | — |
| `allergies` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts`, `users/users.service.ts` | `admin/admin-reference.service.ts` |
| `allergies_translations` | — | — |
| `annual_folder_evidences` | `annual-folders/annual-folders.service.ts` | `annual-folders/annual-folders.service.ts` |
| `annual_folder_section_evaluations` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts`, `dashboard/dashboard-pending.service.ts` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts`, `year-end/year-end-commit.ts` |
| `annual_folder_section_submissions` | `annual-folders/annual-folders.service.ts` | `annual-folders/annual-folders.service.ts` |
| `annual_folders` | `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts`, `annual-folders/rankings.service.ts`, `annual-folders/score-calculators/folder-score.ts`, `dashboard/dashboard-pending.service.ts`, `rankings/annual-ranking-progress/annual-ranking-config.service.ts`, `rankings/annual-ranking-progress/annual-ranking-progress.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts`, `annual-folders/rankings.service.ts`, `year-end/year-end-commit.ts` |
| `annual_ranking_axis_configs` | — | `rankings/annual-ranking-progress/annual-ranking-config.service.ts` |
| `annual_ranking_component_configs` | — | `rankings/annual-ranking-progress/annual-ranking-config.service.ts` |
| `annual_ranking_configs` | `annual-folders/annual-folders.service.ts`, `rankings/annual-ranking-progress/annual-ranking-config.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts` | `rankings/annual-ranking-progress/annual-ranking-config.service.ts` |
| `annual_ranking_progress_snapshots` | `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts` | `rankings/annual-ranking-progress/services/annual-ranking-progress-snapshot.service.ts` |
| `annual_reports` | `annual-reports/annual-reports-pdf.service.ts`, `annual-reports/annual-reports.service.ts`, `reports/reports-compliance.service.ts`, `reports/reports-delivery.service.ts`, `year-end/year-end-overview.service.ts` | `annual-reports/annual-reports.service.ts` |
| `audit_logs` | `audit-logs/audit-logs.service.ts`, `audit-logs/critical-audit-writer.service.ts`, `rbac/global-user-role-write.service.ts` | `audit-logs/audit-logs.service.ts`, `audit-logs/critical-audit-writer.service.ts`, `auth/device/linked-device-revocation.ts`, `guardianships/device-pairing.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/supervised-logins.service.ts`, `membership-requests/consent-verification.service.ts`, `year-end/year-end-closure.service.ts` |
| `authorization_context_versions` | `scripts/backfill-local-field-timezones.ts` (el runtime ya no la lee ni la escribe) | `scripts/backfill-local-field-timezones.ts` |
| `award_categories` | `annual-folders/award-categories.service.ts`, `annual-folders/rankings.service.ts` | `annual-folders/award-categories.service.ts` |
| `camporee_clubs` | `analytics/analytics.service.ts`, `annual-folders/annual-folders.service.ts`, `camporee-events/camporee-events.service.ts`, `camporee-orders/eligibility.service.ts`, `camporee-supplies/plans.service.ts`, `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `reports/periodic-report-data.service.ts` | `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts` |
| `camporee_event_attachments` | `camporee-events/camporee-events.service.ts` | `camporee-events/camporee-events.service.ts` |
| `camporee_event_honors` | `camporee-events/camporee-events.service.ts` | `camporee-events/camporee-events.service.ts` |
| `camporee_event_judge_assignments` | `camporees/camporees.service.ts` | — |
| `camporee_event_rubrics` | `camporee-events/camporee-events.service.ts` | `camporee-events/camporee-events.service.ts`, `camporee-scoring/camporee-scoring.service.ts` |
| `camporee_event_schedule_block_assignments` | — | — |
| `camporee_event_schedule_blocks` | — | — |
| `camporee_event_score_submission_items` | — | `camporee-scoring/camporee-scoring.service.ts` |
| `camporee_event_score_submissions` | `camporee-scoring/camporee-scoring.service.ts` | `camporee-scoring/camporee-scoring.service.ts` |
| `camporee_event_section_results` | `camporee-scoring/camporee-scoring.service.ts`, `camporees/camporees.service.ts` | `camporee-scoring/camporee-scoring.service.ts` |
| `camporee_event_staff_assignments` | — | — |
| `camporee_event_template_rubrics` | — | `camporee-event-templates/camporee-event-templates.service.ts` |
| `camporee_event_templates` | `camporee-event-templates/camporee-event-templates.service.ts`, `camporee-events/camporee-events.service.ts` | `camporee-event-templates/camporee-event-templates.service.ts` |
| `camporee_event_types` | `admin/admin-camporee-event-types.service.ts`, `camporee-event-templates/camporee-event-templates.service.ts`, `camporee-events/camporee-events.service.ts` | `admin/admin-camporee-event-types.service.ts` |
| `camporee_event_types_translations` | — | — |
| `camporee_events` | `admin/admin-camporee-event-types.service.ts`, `camporee-events/camporee-events.service.ts`, `common/authorization/policies/camporee/camporee-event.policy.ts` | `camporee-events/camporee-events.service.ts`, `camporee-scoring/camporee-scoring.service.ts` |
| `camporee_external_participants` | — | — |
| `camporee_judges` | — | — |
| `camporee_members` | `analytics/analytics.service.ts`, `camporee-orders/eligibility.service.ts`, `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `rankings/member-rankings/member-rankings.service.ts` | `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts` |
| `camporee_order_folio_counters` | — | — |
| `camporee_order_lines` | `camporee-orders/catalog.service.ts`, `camporee-orders/distribution.service.ts` | `camporee-orders/distribution.service.ts` |
| `camporee_order_offerings` | `camporee-orders/camporee-orders.service.ts`, `camporee-orders/offerings.service.ts` | `camporee-orders/offerings.service.ts` |
| `camporee_order_product_options` | `camporee-orders/catalog.service.ts` | `camporee-orders/catalog.service.ts` |
| `camporee_order_products` | `camporee-orders/catalog.service.ts`, `camporee-orders/offerings.service.ts` | `camporee-orders/catalog.service.ts` |
| `camporee_order_proofs` | `camporee-orders/camporee-orders.service.ts`, `camporee-orders/proof.service.ts` | `camporee-orders/camporee-orders.service.ts`, `camporee-orders/proof.service.ts` |
| `camporee_orders` | `camporee-orders/camporee-orders.service.ts`, `payment-obligations/payment-obligations.service.ts` | `camporee-orders/camporee-orders.service.ts`, `camporee-orders/proof.service.ts` |
| `camporee_payments` | `analytics/analytics.service.ts`, `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `common/authorization/policies/camporee/camporee-payment.policy.ts` | `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts` |
| `camporee_staff_members` | `camporee-staff/camporee-staff.service.ts` | `camporee-staff/camporee-staff.service.ts` |
| `camporee_supply_deliveries` | — | `camporee-supplies/plans.service.ts` |
| `camporee_supply_folio_counters` | — | — |
| `camporee_supply_lines` | `camporee-supplies/plans.service.ts` | `camporee-supplies/plans.service.ts` |
| `camporee_supply_payment_docs` | `camporee-supplies/plans.service.ts`, `payment-obligations/payment-obligations.service.ts` | `camporee-supplies/plans.service.ts` |
| `camporee_supply_plan_audits` | — | `camporee-supplies/plans.service.ts` |
| `camporee_supply_plans` | `camporee-supplies/config.service.ts`, `camporee-supplies/plans.service.ts` | `camporee-supplies/plans.service.ts` |
| `camporee_supply_products` | `camporee-supplies/config.service.ts`, `camporee-supplies/plans.service.ts` | `camporee-supplies/config.service.ts` |
| `camporee_supply_slots` | `camporee-supplies/config.service.ts`, `camporee-supplies/plans.service.ts` | `camporee-supplies/config.service.ts` |
| `camporee_venues` | `camporee-venues/camporee-venues.service.ts`, `common/authorization/policies/camporee/camporee-venue.policy.ts` | `camporee-venues/camporee-venues.service.ts` |
| `certificate_bulk_import_batches` | `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-import-draft-deletion.service.ts`, `certificate-bulk-imports/certificate-import-files.service.ts` | `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-import-draft-deletion.service.ts` |
| `certificate_bulk_import_files` | `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-import-files.service.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts` | `certificate-bulk-imports/certificate-import-files.service.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts` |
| `certificate_bulk_import_item_events` | — | `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts` |
| `certificate_bulk_import_items` | `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-import-files.service.ts`, `classes/classes.service.ts` | `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts` |
| `certification_closeout_evidences` | `certifications/closeout/certification-closeout.service.ts` | `certifications/closeout/certification-closeout.service.ts` |
| `certification_component_responses` | `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` | `certifications/evidence/certification-evidence.service.ts`, `certifications/requirements/certification-requirements.service.ts` |
| `certification_eligibility_rules` | `certifications/definitions/certification-definitions.service.ts`, `certifications/eligibility/certification-eligibility.service.ts` | `certifications/definitions/certification-definitions.service.ts` |
| `certification_evidences` | `certifications/evidence/certification-evidence.service.ts`, `certifications/review/certification-review.service.ts` | `certifications/evidence/certification-evidence.service.ts` |
| `certification_modules` | `certifications/certifications.service.ts`, `certifications/definitions/certification-definitions.service.ts` | `certifications/definitions/certification-definitions.service.ts` |
| `certification_requirement_components` | — | `certifications/definitions/certification-definitions.service.ts` |
| `certification_review_events` | `certifications/review/certification-review.service.ts` | `certifications/certifications.service.ts`, `certifications/closeout/certification-closeout.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` |
| `certification_section_progress` | `certifications/certifications.service.ts`, `certifications/closeout/certification-closeout.service.ts`, `certifications/evidence/certification-evidence.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` | `certifications/evidence/certification-evidence.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` |
| `certification_sections` | `certifications/closeout/certification-closeout.service.ts`, `certifications/evidence/certification-evidence.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` | `certifications/definitions/certification-definitions.service.ts` |
| `certification_versions` | `certifications/certifications.service.ts`, `certifications/definitions/certification-definitions.service.ts`, `certifications/eligibility/certification-eligibility.service.ts` | `certifications/definitions/certification-definitions.service.ts` |
| `certifications` | `certifications/certifications.service.ts`, `certifications/definitions/certification-definitions.service.ts`, `role-requirements/admin-role-requirements.service.ts` | `certifications/definitions/certification-definitions.service.ts` |
| `church_district_history` | — | — |
| `churches` | `admin/admin-geography.service.ts`, `catalogs/catalogs.service.ts`, `classes/district-investiture-pastors.service.ts`, `clubs/clubs.service.ts`, `common/authorization/actor-territory-scope.ts` | `admin/admin-geography.service.ts` |
| `churches_translations` | — | — |
| `class_counselor_assignments` | `classes/class-progress-access.service.ts`, `classes/class-progress-scope.service.ts`, `year-cut/year-cut.service.ts` | `year-cut/year-cut.service.ts` |
| `class_honors` | `admin/admin-phase-e-catalogs.service.ts`, `classes/classes.service.ts` | `admin/admin-phase-e-catalogs.service.ts`, `honors/adventurer-specialties-importer.ts` |
| `class_module_progress` | `classes/classes.service.ts` | `classes/classes.service.ts` |
| `class_modules` | `admin/admin-phase-e-catalogs.service.ts`, `evidence-review/evidence-review.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `class_modules_translations` | — | — |
| `class_prerequisites` | `admin/admin-phase-e-catalogs.service.ts`, `classes/class-enrollment-policy.service.ts`, `classes/classes.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `class_section_progress` | `analytics/analytics.service.ts`, `classes/class-requirement-eligibility.service.ts`, `classes/classes.service.ts`, `data-export/data-export.service.ts`, `evidence-review/evidence-review.service.ts`, `validation/validation.service.ts` | `classes/classes.service.ts`, `evidence-review/evidence-review.service.ts`, `year-end/year-end-commit.ts` |
| `class_sections` | `admin/admin-phase-e-catalogs.service.ts`, `classes/class-requirement-eligibility.service.ts`, `classes/classes.service.ts`, `evidence-review/evidence-review.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `class_sections_translations` | — | — |
| `classes` | `activities/activities.service.ts`, `admin/admin-phase-e-catalogs.service.ts`, `annual-folders/rankings.service.ts`, `annual-membership/annual-membership.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/class-certificate-historical-age.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `classes/class-counselor-assignments.service.ts`, `classes/class-enrollment-policy.service.ts`, `classes/class-enrollment-writer.service.ts`, `classes/class-progress-scope.service.ts`, `classes/classes.service.ts`, `classes/next-class.resolver.ts`, `common/services/class-assignment-resolver.service.ts`, `honors/adventurer-specialties-importer.ts`, `investiture-requests/investiture-communications.loader.ts`, `post-registration/post-registration.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `classes_translations` | — | — |
| `club_annual_rankings` | `annual-folders/rankings.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `rankings/annual-ranking-progress/annual-rankings.service.ts` | `annual-folders/rankings.service.ts` |
| `club_enrollments` | `analytics/local-field-dashboard.service.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/rankings.service.ts`, `club-enrollments/club-enrollment-review.service.ts`, `club-enrollments/club-enrollments.service.ts`, `common/authorization/policies/club/monthly-report.policy.ts`, `common/authorization/tenant-binding.enforcer.ts`, `dashboard/dashboard-pending.service.ts`, `monthly-reports/monthly-reports.service.ts`, `rankings/annual-ranking-progress/annual-ranking-progress.service.ts`, `rankings/annual-ranking-progress/services/annual-ranking-progress-snapshot.service.ts`, `reports/operating-sections.ts`, `reports/reports-compliance.service.ts`, `reports/reports-delivery.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `club-enrollments/club-enrollment-review.service.ts`, `club-enrollments/club-enrollments.service.ts`, `year-end/year-end-commit.ts` |
| `club_ideals` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts` | `admin/admin-reference.service.ts` |
| `club_ideals_translations` | — | — |
| `club_institutional_history` | — | — |
| `club_inventory` | `common/authorization/policies/club/inventory-item.policy.ts`, `inventory/inventory-summary.service.ts`, `inventory/inventory.service.ts` | `inventory/inventory.service.ts` |
| `club_role_assignments` | `activities/activities-reminder.service.ts`, `activities/activities.service.ts`, `admin/admin-reference.service.ts`, `annual-folders/annual-folders.service.ts`, `annual-membership/annual-membership-policy.service.ts`, `annual-membership/annual-membership.service.ts`, `auth/auth.service.ts`, `camporees/camporees.service.ts`, `certifications/certifications.service.ts`, `certifications/eligibility/eligibility-rule-handlers.ts`, `classes/class-counselor-assignments.service.ts`, `classes/class-progress-access.service.ts`, `classes/class-progress-scope.service.ts`, `classes/class-requirement-eligibility.service.ts`, `clubs/club-role-candidates.queries.ts`, `clubs/clubs.service.ts`, `clubs/director-designation.service.ts`, `common/authorization/member-territory-scope.service.ts`, `common/authorization/periodic-report-people.ts`, `common/authorization/policies/club/club-assignment.policy.ts`, `common/authorization/policies/club/investiture-enrollment.policy.ts`, `common/authorization/policies/club/member-assignment-scopes.ts`, `common/authorization/reviewer-scope.service.ts`, `common/authorization/section-board-snapshot.service.ts`, `common/authorization/section-member-access.ts`, `common/authorization/section-responsibles.service.ts`, `common/authorization/service-credential-review-scope.service.ts`, `common/authorization/target-user-scope.ts`, `common/guards/club-roles.guard.ts`, `coordination/actor-section-scope.service.ts`, `coordination/coordination.service.ts`, `dashboard/dashboard.service.ts`, `data-export/data-export.service.ts`, `evidence-review/evidence-review.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/guardian-summary.service.ts`, `guardianships/guardianship-queries.ts`, `honors/honor-validation-workflow.service.ts`, `honors/honors.service.ts`, `honors/master-honors-evaluator.service.ts`, `honors/master-honors.service.ts`, `insurance/insurance.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture/investiture.service.ts`, `member-of-month/member-of-month.service.ts`, `membership-requests/consent-verification.service.ts`, `membership-requests/membership-requests.service.ts`, `monthly-reports/monthly-reports.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts`, `post-registration/post-registration.service.ts`, `qr/qr.service.ts`, `rankings/member-rankings/services/enrollment-club-resolver.service.ts`, `rbac/rbac.service.ts`, `requests/requests.service.ts`, `scoring-categories/scoring-categories.service.ts`, `service-credentials/service-credential-review.service.ts`, `units/units.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `annual-membership/annual-membership-policy.service.ts`, `annual-membership/annual-membership.service.ts`, `clubs/clubs.service.ts`, `guardianships/director-dependents.service.ts`, `membership-requests/membership-request-cancellation.ts`, `membership-requests/membership-requests.service.ts`, `post-registration/post-registration.service.ts`, `requests/requests.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-commit.ts` |
| `club_sections` | `activities/activities.service.ts`, `admin/admin-reference.service.ts`, `admin/admin-users.service.ts`, `annual-folders/rankings.service.ts`, `annual-membership/annual-membership-policy.service.ts`, `annual-membership/annual-membership.service.ts`, `annual-reports/annual-reports.service.ts`, `camporee-orders/camporee-orders.service.ts`, `camporees/camporees.service.ts`, `classes/class-counselor-assignments.service.ts`, `classes/class-progress-scope.service.ts`, `classes/next-class.resolver.ts`, `club-enrollments/club-enrollments.service.ts`, `club-role-eligibility/club-role-eligibility.service.ts`, `clubs/club-role-candidates.queries.ts`, `clubs/club-role-candidates.service.ts`, `clubs/clubs.service.ts`, `clubs/director-designation.service.ts`, `common/authorization/coordinator-section-scope.ts`, `common/authorization/local-field-timezone.resolver.ts`, `common/authorization/policies/club/club-section.policy.ts`, `common/authorization/policies/club/club.policy.ts`, `common/authorization/policies/club/inventory-instance.policy.ts`, `common/authorization/reviewer-scope.service.ts`, `common/authorization/section-role-mutation.policy.ts`, `common/authorization/tenant-binding.enforcer.ts`, `coordination/actor-section-scope.service.ts`, `coordination/coordination.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `finances/finance-aggregation.service.ts`, `finances/finance-period.service.ts`, `finances/finance-reminder.service.ts`, `finances/finance-reports.service.ts`, `finances/finances.service.ts`, `guardianships/director-dependents.service.ts`, `insurance/insurance-annual-config.service.ts`, `insurance/insurance-deadline-reminder.service.ts`, `insurance/insurance.service.ts`, `inventory/inventory.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `materials/orders/orders.service.ts`, `member-of-month/member-of-month-coverage.service.ts`, `member-of-month/member-of-month.service.ts`, `membership-requests/membership-requests.service.ts`, `monthly-reports/monthly-reports.service.ts`, `notifications/notifications.service.ts`, `post-registration/post-registration.service.ts`, `quarterly-reports/quarterly-reports.service.ts`, `rankings/annual-ranking-progress/annual-ranking-progress.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `rankings/annual-ranking-progress/annual-rankings.service.ts`, `rankings/section-rankings/section-rankings.service.ts`, `reports/periodic-report-data.service.ts`, `reports/report-territory-scope.ts`, `reports/reports-compliance.service.ts`, `reports/reports-delivery.service.ts`, `requests/requests.service.ts`, `role-requirements/role-requirement.service.ts`, `units/units.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-overview.service.ts` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `clubs/clubs.service.ts` |
| `club_transfer_requests` | `annual-membership/annual-membership-policy.service.ts`, `requests/requests.service.ts` | `requests/requests.service.ts`, `year-end/year-end-commit.ts` |
| `club_types` | `admin/admin-reference.service.ts`, `analytics/local-field-dashboard.service.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/award-categories.service.ts`, `annual-membership/annual-membership-policy.service.ts`, `annual-membership/annual-membership.service.ts`, `catalogs/catalogs.service.ts`, `classes/classes.service.ts`, `classes/next-class.resolver.ts`, `clubs/clubs.service.ts`, `coordination/coordination.service.ts`, `honors/adventurer-specialties-importer.ts`, `insurance/insurance-annual-config.service.ts`, `materials/catalog/catalog.service.ts`, `materials/inventory/inventory.service.ts`, `year-cut/year-cut.service.ts` | `admin/admin-reference.service.ts` |
| `club_types_translations` | — | — |
| `club_year_transitions` | `common/services/club-cycle-readiness.service.ts`, `year-cut/year-cut.service.ts` | `year-cut/year-cut.service.ts` |
| `clubs` | `activities/activities.service.ts`, `analytics/local-field-dashboard.service.ts`, `annual-folders/rankings.service.ts`, `annual-reports/annual-reports.service.ts`, `camporee-orders/camporee-orders.service.ts`, `classes/district-investiture-pastors.service.ts`, `clubs/clubs.service.ts`, `common/authorization/policies/scope/pastor-district.ts`, `common/authorization/section-responsibles.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `finances/finance-aggregation.service.ts`, `finances/finance-period.service.ts`, `finances/finance-reports.service.ts`, `finances/finances.service.ts`, `inventory/inventory-summary.service.ts`, `materials/shared/actor-local-field.ts`, `monthly-reports/monthly-reports.service.ts`, `quarterly-reports/quarterly-reports.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `reports/report-territory-scope.ts`, `reports/reports-delivery.service.ts`, `units/units.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-overview.service.ts` | `clubs/clubs.service.ts` |
| `coordination_zone_districts` | `common/authorization/coordinator-section-scope.ts`, `coordination/coordination.service.ts` | `coordination/coordination.service.ts` |
| `coordination_zones` | `analytics/operations-dashboard-scope.service.ts`, `coordination/coordination.service.ts` | `coordination/coordination.service.ts` |
| `coordinator_assignments` | `common/authorization/coordinator-section-scope.ts`, `coordination/coordination.service.ts` | `coordination/coordination.service.ts` |
| `countries` | `admin/admin-geography.service.ts`, `auth/auth.service.ts`, `catalogs/catalogs.service.ts`, `common/age/country-age-policy.service.ts`, `membership-requests/assignment-activation-gate.ts`, `users/users.service.ts` | `admin/admin-geography.service.ts` |
| `countries_translations` | — | — |
| `cron_alerts_log` | — | — |
| `cron_run_log` | `analytics/cron-runs.service.ts`, `common/services/cron-alert.service.ts` | `common/services/cron-run-logger.service.ts` |
| `data_export_requests` | `data-export/data-export.service.ts` | `data-export/data-export.service.ts` |
| `dependent_profiles` | `admin/admin-users.service.ts`, `clubs/clubs.service.ts`, `data-export/data-export.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardian-evidence.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/release-completion.service.ts`, `guardianships/supervision-state.service.ts`, `legal/legal.service.ts`, `membership-requests/consent-verification.service.ts`, `membership-requests/membership-requests.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/family-age-transitions-cron.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/guardianships.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/pending-teen-cron.service.ts`, `guardianships/release-completion.service.ts`, `legal/legal.service.ts`, `membership-requests/consent-verification.service.ts`, `membership-requests/membership-requests.service.ts` |
| `device_pairing_tokens` | `guardianships/device-pairing.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/device-pairing.service.ts` |
| `director_succession_plans` | `clubs/director-designation.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `clubs/director-designation.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-commit.ts` |
| `diseases` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts`, `users/users.service.ts` | `admin/admin-reference.service.ts` |
| `diseases_translations` | — | — |
| `district_investiture_pastors` | `camporee-scoring/camporee-scoring.service.ts`, `classes/district-investiture-pastors.service.ts`, `common/authorization/reviewer-scope.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture-requests/investiture-pastor-eligibility.ts` | `classes/district-investiture-pastors.service.ts` |
| `district_local_field_history` | — | — |
| `districts` | `admin/admin-geography.service.ts`, `catalogs/catalogs.service.ts`, `classes/district-investiture-pastors.service.ts`, `clubs/clubs.service.ts`, `common/authorization/actor-territory-scope.ts`, `coordination/coordination.service.ts` | `admin/admin-geography.service.ts` |
| `districts_translations` | — | — |
| `divisions` | `admin/admin-phase-e-catalogs.service.ts`, `analytics/operations-dashboard-scope.service.ts`, `honors/master-honor-rule-importer.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `reports/report-territory-scope.ts` | — |
| `divisions_translations` | — | — |
| `ecclesiastical_years` | `activities/activities-reminder.service.ts`, `activities/activities.service.ts`, `admin/admin-reference.service.ts`, `admin/admin-users.service.ts`, `analytics/local-field-dashboard.service.ts`, `analytics/operations-dashboard.repository.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/rankings.service.ts`, `annual-reports/annual-reports.service.ts`, `camporees/camporees.service.ts`, `catalogs/catalogs.service.ts`, `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-import-year-resolver.service.ts`, `certificate-bulk-imports/class-certificate-historical-age.ts`, `certificate-bulk-imports/class-certificate-live-authorization.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `classes/class-counselor-assignments.service.ts`, `classes/class-progress-scope.service.ts`, `classes/classes.service.ts`, `classes/field-investiture-window-config.service.ts`, `classes/next-class.resolver.ts`, `clubs/club-role-candidates.service.ts`, `common/services/ecclesiastical-year.service.ts`, `dashboard/dashboard-pending.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `finances/finance-period.service.ts`, `finances/finances.service.ts`, `guardianships/director-dependents.service.ts`, `insurance/insurance-config.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture/investiture.service.ts`, `monthly-reports/monthly-reports.service.ts`, `post-registration/post-registration.service.ts`, `quarterly-reports/quarterly-reports.service.ts`, `rankings/annual-ranking-progress/annual-ranking-progress.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `rankings/annual-ranking-progress/annual-rankings.service.ts`, `rankings/annual-ranking-progress/services/annual-ranking-progress-snapshot.service.ts`, `rankings/member-rankings/member-rankings.service.ts`, `rankings/member-rankings/services/camporee-score.service.ts`, `reports/operating-sections.ts`, `reports/periodic-report-history.ts`, `reports/reports-compliance.service.ts`, `reports/reports-delivery.service.ts`, `requests/requests.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts`, `year-end/year-end-schedule.ts` | `admin/admin-reference.service.ts`, `year-end/year-end-commit.ts` |
| `emergency_contacts` | `emergency-contacts/emergency-contacts.service.ts`, `post-registration/post-registration.service.ts`, `qr/qr.service.ts` | `emergency-contacts/emergency-contacts.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts` |
| `enrollment_ranking_weights` (`EnrollmentRankingWeight`) | `rankings/member-ranking-weights/member-ranking-weights.service.ts`, `rankings/member-rankings/services/enrollment-weights-resolver.service.ts` | `rankings/member-ranking-weights/member-ranking-weights.service.ts` |
| `enrollment_rankings` (`EnrollmentRanking`) | `annual-folders/rankings.service.ts`, `rankings/member-rankings/member-rankings.service.ts`, `rankings/section-rankings/section-rankings.service.ts`, `rankings/section-rankings/services/section-aggregation.service.ts` | `annual-folders/rankings.service.ts` |
| `enrollments` | `activities/activities-reminder.service.ts`, `activities/activities.service.ts`, `admin/admin-users.service.ts`, `analytics/analytics.service.ts`, `annual-folders/rankings.service.ts`, `annual-membership/annual-membership.service.ts`, `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/class-certificate-live-authorization.ts`, `certifications/eligibility/eligibility-rule-handlers.ts`, `classes/class-enrollment-policy.service.ts`, `classes/class-enrollment-writer.service.ts`, `classes/class-progress-access.service.ts`, `classes/class-progress-mutable.ts`, `classes/class-progress-scope.service.ts`, `classes/class-requirement-eligibility.service.ts`, `classes/classes.service.ts`, `classes/next-class.resolver.ts`, `club-role-eligibility/club-role-eligibility.service.ts`, `clubs/club-role-candidates.service.ts`, `clubs/clubs.service.ts`, `common/authorization/policies/club/investiture-enrollment.policy.ts`, `common/guards/club-roles.guard.ts`, `field-payment-orders/insurance-coverage.service.ts`, `guardianships/guardian-summary.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture/enrollment-expiry.ts`, `investiture/investiture.service.ts`, `investiture/legacy-lock-release.service.ts`, `post-registration/post-registration.service.ts`, `qr/qr.service.ts`, `rankings/member-rankings/member-rankings.service.ts`, `rankings/member-rankings/services/class-score.service.ts`, `rankings/member-rankings/services/enrollment-club-resolver.service.ts`, `rankings/member-rankings/services/investiture-score.service.ts`, `rankings/member-rankings/services/member-composite-score.service.ts`, `validation/validation.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `classes/class-enrollment-writer.service.ts`, `classes/classes.service.ts`, `club-enrollments/club-enrollment-review.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture/enrollment-expiry.ts`, `investiture/legacy-lock-release.service.ts`, `post-registration/post-registration.service.ts`, `year-end/year-end-commit.ts` |
| `error_logs` | — | — |
| `evidence_files` | `classes/classes.service.ts`, `data-export/data-export.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `honors/honor-validation-workflow.service.ts` | `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `classes/classes.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts` |
| `field_payment_folio_counters` | — | — |
| `field_payment_order_configs` | `camporee-orders/camporee-orders.service.ts`, `field-payment-orders/field-payment-order-configs.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `insurance/insurance-annual-config.service.ts`, `materials/config/collection.service.ts`, `materials/shared/collection-account.ts` | `field-payment-orders/field-payment-order-configs.service.ts` |
| `field_payment_order_lines` | `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage.service.ts` | `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `field-payment-orders/insurance-reassignments.service.ts`, `year-end/year-end-commit.ts` |
| `field_payment_order_proofs` | `field-payment-orders/field-payment-order-proof.service.ts`, `field-payment-orders/field-payment-orders.service.ts` | `field-payment-orders/field-payment-order-proof.service.ts`, `field-payment-orders/field-payment-orders.service.ts` |
| `field_payment_orders` | `field-payment-orders/field-payment-order-proof.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `payment-obligations/payment-obligations.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `field-payment-orders/field-payment-order-proof.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `year-end/year-end-commit.ts` |
| `finance_evidence_files` | `finances/finance-reports.service.ts` | — |
| `finance_period_closings` (`FinancePeriodClosing`) | `finances/finance-period.service.ts`, `finances/finance-reports.service.ts`, `year-end/year-end-overview.service.ts` | `finances/finance-period.service.ts` |
| `finance_post_closing_changes` | `finances/finances.service.ts` | `finances/finances.service.ts` |
| `finances` | `common/authorization/policies/club/finance.policy.ts`, `finances/finance-period.service.ts`, `finances/finance-reminder.service.ts`, `finances/finance-reports.service.ts`, `finances/finances.service.ts` | `finances/finances.service.ts` |
| `finances_categories` | `admin/admin-phase-e-catalogs.service.ts`, `finances/finance-reports.service.ts`, `finances/finances.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `finances_categories_translations` | — | — |
| `folder_assignments` | — | — |
| `folder_template_sections` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts` | `annual-folders/annual-folders.service.ts` |
| `folder_templates` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-folders/annual-folders.service.ts` | `annual-folders/annual-folders.service.ts` |
| `folders` | — | — |
| `folders_modules` | — | — |
| `folders_modules_records` | — | — |
| `folders_modules_translations` | — | — |
| `folders_section_records` | — | — |
| `folders_sections` | — | — |
| `folders_sections_translations` | — | — |
| `folders_translations` | — | — |
| `guardianship_consent_evidences` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/guardian-evidence.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/guardian-evidence.service.ts` |
| `guardianship_link_codes` | `guardianships/adult-claim.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/supervision-state.service.ts` | `guardianships/adult-claim.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/link-codes.service.ts` |
| `guardianships` | `admin/admin-reference.service.ts`, `admin/admin-users.service.ts`, `auth/acting-for/acting-for.resolver.ts`, `auth/auth.service.ts`, `data-export/data-export.service.ts`, `guardianships/adult-claim-issue.service.ts`, `guardianships/device-pairing.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardian-evidence.service.ts`, `guardianships/guardian-powers.policy.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/guardianship-queries.ts`, `guardianships/guardianships.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/pending-teen-cron.service.ts`, `guardianships/supervision-state.service.ts`, `membership-requests/assignment-activation-gate.ts`, `membership-requests/consent-gate.service.ts`, `membership-requests/consent-verification.service.ts`, `membership-requests/membership-requests.service.ts`, `users/users.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/guardianships.controller.ts`, `guardianships/guardianships.service.ts`, `guardianships/link-codes.service.ts`, `membership-requests/consent-verification.service.ts` |
| `hierarchy_contexts` | `annual-folders/rankings.service.ts`, `rankings/member-rankings/member-rankings.service.ts` | — |
| `honor_club_types` | — | `honors/adventurer-specialties-importer.ts` |
| `honor_instructor_proposals` | `honors/honor-instructor-proposal-view.ts`, `honors/honor-instructor-proposals.service.ts` | `honors/honor-instructor-proposals.service.ts` |
| `honor_requirements` | `admin/admin-honors.service.ts`, `evidence-review/evidence-review.service.ts`, `honors/honor-requirements.service.ts`, `honors/honor-validation-workflow.service.ts` | `admin/admin-honors.service.ts`, `honors/adventurer-specialties-importer.ts` |
| `honors` | `admin/admin-honors.service.ts`, `admin/admin-phase-e-catalogs.service.ts`, `admin/admin-reference.service.ts`, `camporee-events/camporee-events.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `honors/adventurer-specialties-importer.ts`, `honors/honor-requirements.service.ts`, `honors/honors.service.ts`, `honors/master-honor-rule-importer.ts` | `admin/admin-phase-e-catalogs.service.ts`, `honors/adventurer-specialties-importer.ts` |
| `honors_categories` | `admin/admin-phase-e-catalogs.service.ts`, `admin/admin-reference.service.ts`, `honors/honors.service.ts`, `honors/master-honor-rule-importer.ts` | `admin/admin-reference.service.ts`, `honors/adventurer-specialties-importer.ts` |
| `honors_categories_translations` | — | — |
| `honors_translations` | — | — |
| `institutional_certificate_request_events` | — | `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `year-end/year-end-commit.ts` |
| `institutional_certificate_requests` | `certificate-bulk-imports/certificate-import-draft-deletion.service.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `clubs/club-role-candidates.service.ts`, `year-end/year-end-commit.ts` | `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `year-end/year-end-commit.ts` |
| `institutional_lineage_edges` | — | — |
| `institutional_name_version_translations` | — | — |
| `institutional_name_versions` | — | — |
| `institutional_reorganization_participants` | — | — |
| `institutional_reorganizations` | — | — |
| `insurance_assignments` | `clubs/club-role-candidates.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `field-payment-orders/insurance-reassignments.service.ts`, `insurance/insurance.service.ts`, `year-end/year-end-commit.ts` | `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `field-payment-orders/insurance-reassignments.service.ts`, `year-end/year-end-commit.ts` |
| `insurance_coverage_slots` | `year-end/year-end-commit.ts` | `field-payment-orders/fulfillment/insurance-fulfillment.service.ts` |
| `insurance_cycle_configs` | `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `insurance/insurance-annual-config.service.ts`, `insurance/insurance-config.service.ts`, `insurance/insurance-deadline-reminder.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-commit.ts`, `year-end/year-end-overview.service.ts` | `insurance/insurance-annual-config.service.ts`, `insurance/insurance-config.service.ts` |
| `insurance_evidence_files` | — | — |
| `insurance_products` | `insurance/insurance-annual-config.service.ts`, `insurance/insurance-config.service.ts` | `insurance/insurance-annual-config.service.ts`, `insurance/insurance-config.service.ts` |
| `insurance_purchases` | `field-payment-orders/insurance-coverage-territory.service.ts`, `insurance/insurance-annual-config.service.ts`, `insurance/insurance-config.service.ts`, `year-end/year-end-commit.ts` | `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `year-end/year-end-commit.ts` |
| `insurance_reassignment_requests` | `field-payment-orders/insurance-coverage-territory.service.ts`, `field-payment-orders/insurance-reassignments.service.ts` | `field-payment-orders/insurance-reassignments.service.ts`, `year-end/year-end-commit.ts` |
| `insurance_slot_movements` | `field-payment-orders/insurance-coverage.service.ts` | `field-payment-orders/fulfillment/insurance-fulfillment.service.ts`, `field-payment-orders/insurance-reassignments.service.ts` |
| `inventory_categories` | `admin/admin-phase-e-catalogs.service.ts`, `inventory/inventory.service.ts` | `admin/admin-phase-e-catalogs.service.ts` |
| `inventory_categories_translations` | — | — |
| `inventory_evidence_files` | — | — |
| `inventory_history` | `inventory/inventory-summary.service.ts`, `inventory/inventory.service.ts` | `inventory/inventory.service.ts` |
| `investiture_authorization_people` | `certificate-bulk-imports/class-certificate-live-authorization.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture-requests/investiture-request-lock.ts`, `investiture-requests/investiture-year-close.ts`, `investiture/legacy-lock-release.service.ts`, `year-cut/year-cut.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-overview.service.ts` | `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/class-certificate-live-authorization.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-year-close.ts` |
| `investiture_authorization_requests` | `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture-requests/investiture-communications.service.ts` | `investiture-requests/investiture-authorization-requests.service.ts` |
| `investiture_config` | — | — |
| `investiture_message_dispatches` | `investiture-requests/investiture-communications.service.ts` | `investiture-requests/investiture-communications.service.ts` |
| `investiture_pastor_quota` | `classes/district-investiture-pastors.service.ts` | `classes/district-investiture-pastors.service.ts` |
| `investiture_reminder_runs` | — | — |
| `investiture_validation_history` | `analytics/analytics.service.ts`, `investiture/investiture.service.ts` | `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `investiture/enrollment-expiry.ts`, `investiture/legacy-lock-release.service.ts` |
| `legal_acceptances` | `data-export/data-export.service.ts`, `legal/legal.service.ts` | `auth/account-deletion.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `legal/legal.service.ts` |
| `linked_devices` | `admin/admin-auth.service.ts`, `admin/admin-users.service.ts`, `auth/auth.service.ts`, `auth/device/linked-device-revocation.ts`, `auth/device/linked-device.gate.ts`, `auth/sessions.service.ts`, `guardianships/device-pairing.service.ts`, `guardianships/family-age-transitions-cron.service.ts`, `guardianships/guardianships.service.ts`, `guardianships/linked-devices.service.ts`, `notifications/fcm-tokens.service.ts` | `auth/device/linked-device-revocation.ts`, `auth/device/linked-device.gate.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/device-pairing.service.ts`, `notifications/fcm-tokens.service.ts` |
| `local_camporees` | `annual-folders/annual-folders.service.ts`, `camporee-events/camporee-events.service.ts`, `camporee-orders/camporee-orders.service.ts`, `camporee-orders/offerings.service.ts`, `camporee-supplies/camporee-context.ts`, `camporee-venues/camporee-venues.service.ts`, `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `common/authorization/policies/scope/territory-scope.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `payment-obligations/payment-obligations.service.ts`, `rankings/member-rankings/member-rankings.service.ts` | `camporee-orders/offerings.service.ts`, `camporee-supplies/config.service.ts`, `camporees/camporees.service.ts` |
| `local_field_class_thresholds` | — | — |
| `local_field_investiture_windows` | `classes/field-investiture-window-config.service.ts`, `investiture-requests/investiture-authorization-requests.service.ts`, `investiture-requests/investiture-communications.loader.ts` | `classes/field-investiture-window-config.service.ts` |
| `local_field_union_history` | — | — |
| `local_fields` | `admin/admin-geography.service.ts`, `admin/admin-users.service.ts`, `analytics/local-field-dashboard.service.ts`, `analytics/operations-dashboard-scope.service.ts`, `annual-folders/annual-folders.service.ts`, `camporee-event-templates/camporee-event-templates.service.ts`, `camporee-orders/camporee-orders.service.ts`, `camporee-orders/catalog.service.ts`, `camporees/camporees.service.ts`, `catalogs/catalogs.service.ts`, `classes/district-investiture-pastors.service.ts`, `classes/field-investiture-window-config.service.ts`, `common/authorization/actor-territory-scope.ts`, `common/authorization/local-field-timezone.resolver.ts`, `common/authorization/member-territory-scope.service.ts`, `common/authorization/policies/camporee/camporee-venue.policy.ts`, `coordination/coordination.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `insurance/insurance-annual-config.service.ts`, `inventory/inventory-summary.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `materials/categories/categories.service.ts`, `materials/config/collection.service.ts`, `materials/config/config.service.ts`, `materials/inventory/inventory.service.ts`, `materials/orders/orders.service.ts`, `materials/shared/materials-actor.ts`, `rankings/annual-ranking-progress/annual-ranking-config.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `reports/report-territory-scope.ts`, `resources/resources.service.ts`, `scoring-categories/scoring-categories.service.ts`, `users/users.service.ts` | `admin/admin-geography.service.ts` |
| `local_fields_translations` | — | — |
| `master_honor_divisions` | — | `admin/admin-phase-e-catalogs.service.ts`, `honors/master-honor-rule-importer.ts` |
| `master_honor_evaluation_history` | — | `honors/master-honors-evaluator.service.ts` |
| `master_honor_requirement_groups` | — | `admin/admin-phase-e-catalogs.service.ts`, `honors/master-honor-rule-importer.ts` |
| `master_honor_requirement_option_honors` | — | — |
| `master_honor_requirement_options` | — | — |
| `master_honors` | `admin/admin-phase-e-catalogs.service.ts`, `honors/master-honor-rule-importer.ts`, `honors/master-honors-evaluator.service.ts`, `honors/master-honors-recalculation.processor.ts`, `honors/master-honors.service.ts` | `admin/admin-phase-e-catalogs.service.ts`, `honors/master-honor-rule-importer.ts` |
| `master_honors_translations` | — | — |
| `material_categories` (`MaterialCategory`) | `materials/catalog/catalog.service.ts`, `materials/categories/categories.service.ts`, `materials/inventory/inventory.service.ts` | `materials/categories/categories.service.ts` |
| `material_comprobantes` (`MaterialComprobante`) | `materials/orders/orders.service.ts`, `materials/receipts/receipts.service.ts` | `materials/receipts/receipts.service.ts` |
| `material_config` (`MaterialConfig`) | `materials/config/collection.service.ts`, `materials/config/config.service.ts`, `materials/orders/orders.service.ts`, `materials/shared/collection-account.ts` | `materials/config/config.service.ts` |
| `material_folio_counters` (`MaterialFolioCounter`) | — | — |
| `material_order_lines` (`MaterialOrderLine`) | `materials/inventory/inventory.service.ts`, `materials/orders/orders.service.ts` | `materials/orders/orders.service.ts` |
| `material_orders` (`MaterialOrder`) | `materials/config/collection.service.ts`, `materials/orders/orders.service.ts`, `materials/receipts/receipts.service.ts`, `materials/shared/order-lookup.ts`, `payment-obligations/payment-obligations.service.ts` | `materials/orders/orders.service.ts`, `materials/receipts/receipts.service.ts` |
| `material_products` (`MaterialProduct`) | `materials/catalog/catalog.service.ts`, `materials/categories/categories.service.ts`, `materials/inventory/inventory.service.ts`, `materials/orders/orders.service.ts` | `materials/inventory/inventory.service.ts`, `materials/orders/stock.service.ts` |
| `material_variant_options` (`MaterialVariantOption`) | `materials/inventory/inventory.service.ts`, `materials/orders/orders.service.ts` | `materials/inventory/inventory.service.ts`, `materials/orders/stock.service.ts` |
| `material_variants` (`MaterialVariant`) | — | — |
| `medicines` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts`, `users/users.service.ts` | `admin/admin-reference.service.ts` |
| `medicines_translations` | — | — |
| `member_insurances` | `camporees/camporees.service.ts`, `clubs/club-role-candidates.service.ts`, `common/authorization/policies/club/insurance-record.policy.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `insurance/insurance.service.ts` | `field-payment-orders/insurance-coverage.service.ts` |
| `member_of_month` | `member-of-month/member-of-month-coverage.service.ts`, `member-of-month/member-of-month.service.ts` | `member-of-month/member-of-month.service.ts` |
| `member_of_month_evaluations` | `member-of-month/member-of-month-coverage.service.ts`, `member-of-month/member-of-month.service.ts` | `member-of-month/member-of-month.service.ts` |
| `monthly_report_manual_data` | `monthly-reports/monthly-reports.service.ts` | `monthly-reports/monthly-reports.service.ts` |
| `monthly_reports` | `common/authorization/policies/club/monthly-report.policy.ts`, `dashboard/dashboard-pending.service.ts`, `monthly-reports/monthly-report-artifacts.service.ts`, `monthly-reports/monthly-reports-pdf.service.ts`, `monthly-reports/monthly-reports.service.ts`, `reports/operating-sections.ts`, `reports/periodic-report-data.service.ts`, `reports/reports-delivery.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-overview.service.ts` | `monthly-reports/monthly-report-artifacts.service.ts`, `monthly-reports/monthly-reports.service.ts`, `year-end/year-end-closure.service.ts` |
| `notification_deliveries` | `data-export/data-export.service.ts`, `notifications/notifications.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/guardian-security-notifications.service.ts`, `investiture-requests/investiture-communications.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts` |
| `notification_logs` | `finances/finance-reminder.service.ts`, `insurance/insurance-deadline-reminder.service.ts`, `investiture-requests/investiture-communications.service.ts`, `notifications/notifications.service.ts` | `guardianships/guardian-security-notifications.service.ts`, `investiture-requests/investiture-communications.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts` |
| `notification_preferences` | `data-export/data-export.service.ts`, `notifications/notification-preferences.service.ts` | `notifications/notification-preferences.service.ts` |
| `permissions` | `rbac/rbac.service.ts` | `rbac/rbac.service.ts` |
| `quarterly_reports` | `quarterly-reports/quarterly-reports-pdf.service.ts`, `quarterly-reports/quarterly-reports.service.ts`, `reports/reports-compliance.service.ts`, `reports/reports-delivery.service.ts`, `year-end/year-end-overview.service.ts` | `quarterly-reports/quarterly-reports.service.ts` |
| `ranking_tiers` | `rankings/annual-ranking-progress/annual-ranking-progress.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `rankings/annual-ranking-progress/annual-rankings.service.ts`, `rankings/annual-ranking-progress/ranking-tiers.service.ts` | `rankings/annual-ranking-progress/ranking-tiers.service.ts` |
| `ranking_weight_configs` | `annual-folders/score-calculators/weights-resolver.ts`, `ranking-weights/ranking-weights.service.ts` | `ranking-weights/ranking-weights.service.ts` |
| `relationship_types` | `admin/admin-reference.service.ts`, `catalogs/catalogs.service.ts`, `emergency-contacts/emergency-contacts.service.ts`, `guardianships/guardianships.service.ts` | `admin/admin-reference.service.ts` |
| `relationship_types_translations` | — | — |
| `requirement_evidence` | `guardianships/dependent-profiles-purge-cron.service.ts`, `honors/honor-requirements.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `honors/honor-requirements.service.ts` |
| `resource_categories` | `resources/resource-categories.service.ts`, `resources/resources.service.ts` | `resources/resource-categories.service.ts` |
| `resources` | `resources/resource-categories.service.ts`, `resources/resources.service.ts` | `resources/resources.service.ts` |
| `role_assignment_requests` | `clubs/clubs.service.ts`, `requests/requests.service.ts` | `requests/requests.service.ts`, `year-end/year-end-commit.ts` |
| `role_permissions` | `rbac/rbac.service.ts` | `rbac/rbac.service.ts` |
| `role_requirements` | `role-requirements/admin-role-requirements.service.ts`, `role-requirements/role-requirement.service.ts` | `role-requirements/admin-role-requirements.service.ts` |
| `role_slot_limits` | `clubs/clubs.service.ts`, `requests/requests.service.ts` | — |
| `roles` | `admin/admin-users.service.ts`, `annual-membership/annual-membership-policy.service.ts`, `annual-membership/annual-membership.service.ts`, `audit-logs/audit-logs.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `catalogs/catalogs.service.ts`, `club-role-eligibility/club-role-eligibility.service.ts`, `clubs/club-role-candidates.service.ts`, `clubs/clubs.service.ts`, `clubs/director-designation.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/guardianships.service.ts`, `post-registration/post-registration.service.ts`, `rbac/global-user-role-write.service.ts`, `rbac/rbac.service.ts`, `requests/requests.service.ts`, `year-cut/year-cut.service.ts` | `rbac/rbac.service.ts` |
| `scoring_categories` | `scoring-categories/scoring-categories.service.ts` | `scoring-categories/scoring-categories.service.ts` |
| `scoring_categories_translations` | — | — |
| `section_rankings` (`SectionRanking`) | `rankings/section-rankings/section-rankings.service.ts` | `annual-folders/rankings.service.ts` |
| `service_credentials` | `clubs/club-role-candidates.service.ts`, `role-requirements/role-requirement.service.ts`, `service-credentials/my-service-credentials.service.ts`, `service-credentials/service-credential-review.service.ts` | `service-credentials/my-service-credentials.service.ts`, `service-credentials/service-credential-review.service.ts` |
| `sessions` (`session`) | `admin/admin-auth.service.ts`, `auth/device/linked-device-revocation.ts`, `auth/device/linked-device.gate.ts`, `auth/sessions.service.ts`, `auth/strategies/jwt.strategy.ts`, `auth/supervised/supervised-principal.resolver.ts`, `better-auth/better-auth.service.ts`, `data-export/data-export.service.ts` | `admin/admin-auth.service.ts`, `admin/admin-users.service.ts`, `auth/account-deletion.service.ts`, `auth/auth.service.ts`, `auth/device/linked-device-revocation.ts`, `auth/sessions.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `better-auth/better-auth.service.ts`, `common/services/cleanup.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/supervised-logins.service.ts` |
| `supervised_logins` | `admin/admin-users.service.ts`, `better-auth/better-auth.service.ts`, `guardianships/guardian-security-notifications.service.ts`, `guardianships/pending-teen-cron.service.ts`, `guardianships/supervised-logins.service.ts`, `guardianships/supervision-state.service.ts` | `auth/auth.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/pending-teen-cron.service.ts`, `guardianships/supervised-logins.service.ts`, `membership-requests/consent-verification.service.ts`, `users/users.service.ts` |
| `support_reports` | `support/support.service.ts` | `support/support.service.ts` |
| `system_config` | `activities/activities-reminder.service.ts`, `annual-folders/rankings.service.ts`, `annual-folders/score-calculators/activities-registered-score.ts`, `annual-folders/score-calculators/monthly-reports-timeliness-score.ts`, `annual-reports/annual-reports-cron.service.ts`, `camporee-orders/camporee-orders.service.ts`, `dashboard/dashboard-pending.service.ts`, `field-payment-orders/field-payment-orders-flag.service.ts`, `membership-requests/membership-requests.service.ts`, `monthly-reports/monthly-reports.service.ts`, `notifications/notification-category-settings.service.ts`, `quarterly-reports/quarterly-reports-cron.service.ts`, `rankings/annual-ranking-progress/services/annual-ranking-progress-snapshot.service.ts`, `reports/monthly-delivery-state.ts`, `reports/periodic-report-data.service.ts`, `scoring-categories/scoring-categories.service.ts`, `system-config/system-config.service.ts`, `validation/validation.service.ts` | `notifications/notification-category-settings.service.ts`, `system-config/system-config.service.ts` |
| `union_camporee_local_fields` | `camporee-orders/eligibility.service.ts`, `camporee-supplies/config.service.ts`, `camporee-supplies/plans.service.ts`, `camporees/camporees.service.ts`, `common/authorization/policies/scope/territory-scope.ts` | `camporees/camporees.service.ts` |
| `union_camporees` | `camporee-events/camporee-events.service.ts`, `camporee-orders/camporee-orders.service.ts`, `camporee-orders/offerings.service.ts`, `camporee-supplies/camporee-context.ts`, `camporee-venues/camporee-venues.service.ts`, `camporees/camporee-late-approvals.service.ts`, `camporees/camporees.service.ts`, `common/authorization/policies/scope/territory-scope.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/fulfillment/camporee-fulfillment.service.ts`, `payment-obligations/payment-obligations.service.ts`, `rankings/member-rankings/member-rankings.service.ts` | `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `camporee-orders/offerings.service.ts`, `camporee-supplies/config.service.ts`, `camporees/camporees.service.ts` |
| `union_division_history` | — | — |
| `unions` | `admin/admin-geography.service.ts`, `admin/admin-users.service.ts`, `analytics/operations-dashboard-scope.service.ts`, `annual-folders/annual-folders.service.ts`, `camporee-event-templates/camporee-event-templates.service.ts`, `camporee-orders/catalog.service.ts`, `camporees/camporees.service.ts`, `common/authorization/actor-territory-scope.ts`, `common/authorization/policies/camporee/camporee-venue.policy.ts`, `rankings/annual-ranking-progress/annual-ranking-config.service.ts`, `rankings/annual-ranking-progress/annual-ranking-territory-summary.service.ts`, `reports/report-territory-scope.ts`, `resources/resources.service.ts`, `scoring-categories/scoring-categories.service.ts`, `users/users.service.ts` | `admin/admin-geography.service.ts` |
| `unions_translations` | — | — |
| `unit_members` | `clubs/clubs.service.ts`, `units/units.service.ts` | `units/units.service.ts` |
| `units` | `units/guards/unit-weekly-record-writer.guard.ts`, `units/units.service.ts` | `units/units.service.ts` |
| `user_achievements` | `achievements/achievements.processor.ts`, `achievements/achievements.service.ts`, `achievements/admin/admin-achievements.service.ts` | `achievements/achievements.processor.ts` |
| `user_fcm_tokens` | `admin/admin-notifications.service.ts`, `data-export/data-export.service.ts`, `notifications/dependent-push-router.service.ts`, `notifications/fcm-tokens.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts` | `auth/account-deletion.service.ts`, `auth/device/linked-device-revocation.ts`, `common/services/cleanup.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `notifications/fcm-tokens.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts` |
| `user_honor_requirement_progress` | `evidence-review/evidence-review.service.ts`, `honors/honor-requirements.service.ts`, `honors/honor-validation-workflow.service.ts` | `honors/honor-requirements.service.ts` |
| `users` | `achievements/admin/admin-achievements.service.ts`, `activities/activities.service.ts`, `admin/admin-users.service.ts`, `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `annual-membership/annual-membership.service.ts`, `audit-logs/audit-logs.service.ts`, `auth/account-deletion.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `auth/social-sign-in/social-sign-in.service.ts`, `auth/supervised/supervised-principal.resolver.ts`, `better-auth/better-auth.service.ts`, `camporee-orders/camporee-orders.service.ts`, `camporees/camporees.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certificate-bulk-imports/certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-import-files.service.ts`, `certificate-bulk-imports/class-certificate-historical-age.ts`, `certificate-bulk-imports/institutional-certificate-requests.service.ts`, `certifications/eligibility/certification-eligibility.service.ts`, `classes/district-investiture-pastors.service.ts`, `classes/next-class.resolver.ts`, `club-enrollments/club-enrollment-review.service.ts`, `clubs/club-role-candidates.service.ts`, `common/authorization/actor-territory-scope.ts`, `common/authorization/member-territory-scope.service.ts`, `common/authorization/policies/club/insurance-member.policy.ts`, `common/authorization/target-user-scope.ts`, `common/reviewer-scope/reviewer-scope.ts`, `common/services/authorization-context.service.ts`, `common/services/class-assignment-resolver.service.ts`, `common/services/post-registration-row.service.ts`, `coordination/coordination.service.ts`, `dashboard/dashboard.service.ts`, `data-export/data-export.service.ts`, `field-payment-orders/field-payment-orders.service.ts`, `field-payment-orders/insurance-coverage-territory.service.ts`, `field-payment-orders/insurance-coverage.service.ts`, `field-payment-orders/insurance-reassignments.service.ts`, `finances/finance-reports.service.ts`, `guardianships/adult-claim-issue.service.ts`, `guardianships/adult-claim.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/device-pairing.service.ts`, `guardianships/family-age-transitions-cron.service.ts`, `guardianships/family-majority-release-cron.service.ts`, `guardianships/guardian-notifications.service.ts`, `guardianships/guardian-security-notifications.service.ts`, `guardianships/guardian-summary.service.ts`, `guardianships/guardianship-lifecycle.service.ts`, `guardianships/guardianships.service.ts`, `guardianships/link-codes.service.ts`, `guardianships/pending-teen-cron.service.ts`, `guardianships/release-completion.service.ts`, `guardianships/release.service.ts`, `guardianships/supervised-logins.service.ts`, `guardianships/supervision-state.service.ts`, `instructors/instructors.service.ts`, `insurance/insurance.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `investiture-requests/investiture-pastor-eligibility.ts`, `materials/orders/orders.service.ts`, `materials/receipts/receipts.service.ts`, `member-of-month/member-of-month.service.ts`, `membership-requests/assignment-activation-gate.ts`, `notifications/club-data-recipients.service.ts`, `notifications/dependent-push-router.service.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts`, `post-registration/post-registration.service.ts`, `qr/qr.service.ts`, `rbac/global-user-role-write.service.ts`, `rbac/rbac.service.ts`, `requests/requests.service.ts`, `units/units.service.ts`, `users/users.service.ts` | `admin/admin-users.service.ts`, `annual-folders/__tests__/confirm-union.e2e-spec.ts`, `auth/account-deletion.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `better-auth/better-auth.service.ts`, `guardianships/adult-claim.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/guardianships.service.ts`, `guardianships/release.service.ts`, `guardianships/supervised-logins.service.ts`, `post-registration/post-registration.service.ts`, `users/users.service.ts` |
| `users_allergies` | `admin/admin-reference.service.ts`, `users/users.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `users/users.service.ts` |
| `users_certifications` | `certifications/certifications.service.ts`, `certifications/closeout/certification-closeout.service.ts`, `certifications/review/certification-review.service.ts`, `certifications/shared/owned-enrollment.ts`, `clubs/club-role-candidates.service.ts`, `role-requirements/role-requirement.service.ts` | `certifications/certifications.service.ts`, `certifications/closeout/certification-closeout.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `certifications/review/certification-review.service.ts` |
| `users_diseases` | `admin/admin-reference.service.ts`, `users/users.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `users/users.service.ts` |
| `users_honors` | `analytics/analytics.service.ts`, `certificate-bulk-imports/admin-certificate-bulk-imports.service.ts`, `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `certifications/requirements/certification-requirements.service.ts`, `classes/classes.service.ts`, `clubs/club-role-candidates.service.ts`, `data-export/data-export.service.ts`, `evidence-review/evidence-review.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `guardianships/guardian-summary.service.ts`, `honors/honor-instructor-proposals.service.ts`, `honors/honor-requirements.service.ts`, `honors/honor-validation-workflow.service.ts`, `honors/honors.service.ts`, `honors/master-honors-evaluator.service.ts`, `honors/master-honors-recalculation.processor.ts`, `honors/master-honors.service.ts`, `monthly-reports/monthly-reports.service.ts`, `reports/periodic-report-data.service.ts`, `validation/validation.service.ts` | `certificate-bulk-imports/certificate-bulk-imports-application.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts`, `honors/honor-instructor-proposals.service.ts`, `honors/honor-requirements.service.ts`, `honors/honor-validation-workflow.service.ts`, `honors/honors.service.ts` |
| `users_master_honors` | `honors/master-honors-evaluator.service.ts`, `honors/master-honors-recalculation.processor.ts`, `honors/master-honors.service.ts` | `honors/master-honors-evaluator.service.ts` |
| `users_medicines` | `admin/admin-reference.service.ts`, `users/users.service.ts` | `guardianships/dependent-profiles-purge-cron.service.ts`, `users/users.service.ts` |
| `users_permissions` | `rbac/rbac.service.ts` | `rbac/rbac.service.ts` |
| `users_pr` | `auth/social-sign-in/social-account.resolver.ts`, `auth/social-sign-in/social-sign-in.service.ts`, `classes/class-requirement-eligibility.service.ts`, `common/services/post-registration-row.service.ts`, `honors/honor-validation-workflow.service.ts`, `honors/honors.service.ts`, `honors/master-honors-evaluator.service.ts`, `honors/master-honors.service.ts`, `requests/requests.service.ts` | `admin/admin-users.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `common/services/post-registration-row.service.ts`, `guardianships/director-dependents.service.ts`, `guardianships/guardianships.service.ts`, `membership-requests/membership-requests.service.ts`, `post-registration/onboarding/onboarding-mode.service.ts`, `post-registration/post-registration.service.ts` |
| `users_roles` | `annual-folders/annual-folders.service.ts`, `annual-folders/evaluation.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `common/services/cron-alert.service.ts`, `insurance/insurance-deadline-reminder.service.ts`, `investiture-requests/investiture-communications.loader.ts`, `notifications/notifications.processor.ts`, `notifications/notifications.service.ts`, `rbac/exact-super-admin-write.policy.ts`, `rbac/global-user-role-write.service.ts`, `rbac/rbac.service.ts` | `admin/admin-users.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `guardianships/director-dependents.service.ts`, `guardianships/guardianships.service.ts`, `rbac/global-user-role-write.service.ts`, `rbac/rbac.service.ts` |
| `validation_logs` | `evidence-review/evidence-review.service.ts`, `validation/validation.service.ts` | `evidence-review/evidence-review.service.ts`, `honors/honor-instructor-proposals.service.ts`, `honors/honor-validation-workflow.service.ts`, `honors/honors.service.ts` |
| `verifications` (`verification`) | `auth/auth.service.ts`, `better-auth/better-auth.service.ts` | `admin/admin-auth.service.ts`, `auth/account-deletion.service.ts`, `auth/auth.service.ts`, `auth/social-sign-in/social-account.resolver.ts`, `better-auth/better-auth.service.ts`, `common/services/cleanup.service.ts`, `guardianships/dependent-profiles-purge-cron.service.ts` |
| `weekly_record_scores` | `units/units.service.ts` | `units/units.service.ts` |
| `weekly_records` | `clubs/clubs.service.ts`, `units/units.service.ts` | `units/units.service.ts` |
| `year_end_closures` | `admin/admin-reference.service.ts`, `year-end/year-end-closure.service.ts`, `year-end/year-end-overview.service.ts`, `year-end/year-end-schedule.ts` | `admin/admin-reference.service.ts`, `year-end/year-end-closure.service.ts` |

## Sección D — Gaps y Observaciones

### Servicios sin acceso directo a la DB (orquestadores / infraestructura)

| Servicio | Rol |
|---|---|
| `app.service.ts` | Health check puro |
| `insurance/insurance.service.ts` | Sin implementación de Prisma detectada — posible stub |
| `catalogs/catalog-cache.service.ts` | Orquesta `CatalogsService` + Redis; sin Prisma directo |
| `common/services/distributed-lock.service.ts` | Redis solamente |
| `common/services/token-blacklist.service.ts` | Redis solamente |
| `common/services/mfa.service.ts` | Lógica TOTP; sin Prisma |
| `common/services/file-storage.service.ts` | Abstracción de storage; sin Prisma |
| `common/services/r2-file-storage.service.ts` | Cloudflare R2; sin Prisma |
| `common/services/session-management.service.ts` | Gestión de sesiones Redis; sin Prisma |
| `membership-requests/membership-requests-cron.service.ts` | Cron que delega a `MembershipRequestsService` |
| `member-of-month/member-of-month-cron.service.ts` | Cron que delega a `MemberOfMonthService` |
| `monthly-reports/monthly-reports-cron.service.ts` | Cron que delega a `MonthlyReportsService` (Prisma solo en config check) |
| `monthly-reports/monthly-reports-pdf.service.ts` | Solo lee `monthly_reports`; genera PDF sin escrituras |
| `folders/evidence-folder.service.ts` | Sin llamadas Prisma detectadas |

### Tablas sin llamadas Prisma directas detectadas (2026-10-04)

Con la extracción de la sección C, estos modelos no tienen llamadas `<cliente>.<modelo>.<operación>(` directas. Muchos sí se usan por otras vías: `include` anidado, SQL crudo (por ejemplo, la historia institucional en `common/services/institutional-hierarchy.service.ts` y los contadores de folio) o acceso dinámico (`*_translations` vía `TranslationService`). `error_logs` sigue marcada como DEPRECATED desde 2026-04-14. Las tablas `folders*` pertenecen al módulo legacy `folders`, ya retirado.

- `activity_types_translations`
- `allergies_translations`
- `camporee_event_schedule_block_assignments`
- `camporee_event_types_translations`
- `camporee_external_participants`
- `camporee_order_folio_counters`
- `camporee_supply_folio_counters`
- `church_district_history`
- `churches_translations`
- `class_modules_translations`
- `class_sections_translations`
- `classes_translations`
- `club_ideals_translations`
- `club_institutional_history`
- `club_types_translations`
- `countries_translations`
- `cron_alerts_log`
- `diseases_translations`
- `district_local_field_history`
- `districts_translations`
- `divisions_translations`
- `error_logs`
- `field_payment_folio_counters`
- `finance_evidence_files`
- `finances_categories_translations`
- `folder_assignments`
- `folders`
- `folders_modules`
- `folders_modules_records`
- `folders_modules_translations`
- `folders_section_records`
- `folders_sections`
- `folders_sections_translations`
- `folders_translations`
- `honors_categories_translations`
- `honors_translations`
- `institutional_lineage_edges`
- `institutional_name_version_translations`
- `institutional_name_versions`
- `institutional_reorganization_participants`
- `institutional_reorganizations`
- `inventory_categories_translations`
- `inventory_evidence_files`
- `local_field_union_history`
- `local_fields_translations`
- `master_honor_requirement_option_honors`
- `master_honor_requirement_options`
- `master_honors_translations`
- `material_folio_counters` (`MaterialFolioCounter`)
- `material_variants` (`MaterialVariant`)
- `medicines_translations`
- `relationship_types_translations`
- `scoring_categories_translations`
- `union_division_history`
- `unions_translations`

### Observaciones sorprendentes

1. **`analytics.service.ts` usa 5 `$queryRaw`** para calcular SLA de investidura y throughput de validaciones. Son las consultas más complejas del sistema. Cualquier cambio en las tablas `enrollments`, `investiture_validation_history` o `class_section_progress` debe verificar compatibilidad con esas queries.

2. **`camporee-late-approvals.service.ts` tiene 13 `$transaction`** — el número más alto de transacciones por servicio. Toda la lógica de aprobación tardía de camporees está serializada en transacciones atómicas, lo cual es correcto pero requiere atención en timeouts.

3. **`notifications.service.ts` lee `club_role_assignments` y `users_roles`** — un servicio de notificaciones haciendo queries de RBAC. Esto es cross-domain: el módulo de notificaciones necesita conocer la estructura de roles para saber a quién mandar notificaciones por sección. No es un error, pero es un acoplamiento a documentar.

4. **`member_of_month.service.ts` usa `$queryRaw`** para el cálculo de ranking acumulado por sección (agrega `weekly_records` con joins complejos). Si el schema de `weekly_records` o `weekly_record_scores` cambia, estas queries rawSQL deben actualizarse manualmente.

5. **`validation.service.ts` es un hub de validación cross-domain**: toca `enrollments`, `users_honors` y `folders_section_records` en el mismo servicio con transacciones. Es el punto de mayor acoplamiento estructural del sistema.
