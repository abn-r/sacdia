<!-- CANONICAL-API-NOTE -->
> [!WARNING]
> Documento de especificación técnica/arquitectura.
> Para endpoints runtime consumibles por agentes, usar:
> [ENDPOINTS-LIVE-REFERENCE.md](./ENDPOINTS-LIVE-REFERENCE.md)

# Especificación Técnica - REST API SACDIA

**Estado**: ACTIVE
**Versión**: 3.0.0 (contrato runtime unificado)
**Fecha**: 6 de julio de 2026
**Status**: ACTIVE en `development` (el producto aún no está en producción). Endpoints canónicos en ENDPOINTS-LIVE-REFERENCE.md

**Nota**:
- Este documento conserva decisiones de arquitectura, seguridad y contratos.
- El listado y conteo vigente de endpoints se mantiene en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md).

---

## 📋 Referencias y Decisiones Aplicadas

Este documento integra:

- ✅ **Base documental**: `docs/README.md`
- ✅ **Stack tecnológico**: `docs/steering/tech.md`
- ✅ **Estándares de código/datos**: `docs/steering/coding-standards.md`, `docs/steering/data-guidelines.md`
- ✅ **Referencia live de endpoints**: `docs/api/ENDPOINTS-LIVE-REFERENCE.md`
- ✅ **Contrato de roles de club**: `docs/features/auth/CLUB-ROLE-ASSIGNMENT-FIRST-CONTRACT.md`

###Decisiones Finales Aplicadas

1. ✅ Nombres de campos descriptivos: `paternal_last_name`, `maternal_last_name`
2. ✅ Sistema RBAC con `role_category` (GLOBAL | CLUB)
3. ✅ Tabla `legal_representatives` para menores
4. ✅ `users_pr` con tracking granular por paso
5. ✅ `club_role_assignments` con `ecclesiastical_year_id`
6. ✅ Validación máximo 5 contactos de emergencia

---

## 🎯 Decisiones Arquitectónicas

### Stack Final

- **Backend**: NestJS 11.x + Node.js 24.x + TypeScript 6.x
- **Database**: PostgreSQL (Neon/Postgres como baseline operacional)
- **ORM**: Prisma 7.x
- **Auth**: Better Auth self-hosted + JWT HS256 emitido/validado por backend
- **Storage**: Cloudflare R2 vía abstracción backend `FileStorageService`
- **Push Notifications**: Firebase Cloud Messaging (FCM)
- **Real-time**: No es contrato runtime global; no asumir WebSockets salvo doc específica del módulo
- **Cache / colas**: Redis-compatible + BullMQ cuando el módulo lo requiera
- **Hosting**: Backend NestJS standalone; no asumir runtime serverless para la API

### Versionado

**Estrategia**: URI-based (`/api/v1/`)

- Visible, cacheable, simple
- Swagger multi-version
- Máximo 2 versiones mayores simultáneas

📖 **Documentación completa**: [API-VERSIONING.md](./API-VERSIONING.md)

### Seguridad (Desde Día 1)

**Fase 1-3 (Básico)**:

- Helmet (security headers)
- @nestjs/throttler (rate limiting: 3/seg, 20/10seg, 100/min)
- CORS configurado con whitelist
- JWT validation con `JwtAuthGuard`/Passport JWT y sesiones Better Auth
- Secrets en variables de entorno
- Validación con class-validator
- Sanitización XSS (sanitize-html)
- Compression (gzip)

**Fase 4 (Avanzado)** ✅ NUEVO:

- **2FA TOTP** vía Better Auth / backend cuando aplique
- **Token Blacklist** (revocación antes de expiración)
- **Session Limits** (máximo 5 sesiones por usuario)
- **Audit Logging** (todas las requests)
- **Error Handling seguro** (oculta detalles en producción)

---

## 📐 Arquitectura de Módulos

Extracto de `sacdia-backend/src/` (66 directorios en `development`). La lista completa de controllers y rutas está en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md).

```
src/
├── auth/                        # Autenticación SACDIA + Better Auth bridge
├── better-auth/                 # Config/adapter Better Auth
├── users/                       # Gestión de usuarios y perfiles
├── clubs/                       # Gestión de clubes y secciones
├── classes/                     # Clases progresivas
├── honors/                      # Especialidades/honores
├── activities/                  # Actividades
├── finances/                    # Finanzas
├── inventory/                   # Inventarios por sección de club
├── camporees*/                  # Camporees, eventos, rúbricas y jueces
├── annual-folders/              # Carpeta Anual de Evidencias
├── resources/                   # Recursos y URLs firmadas R2
├── notifications/               # Push notifications (FCM)
├── catalogs/                    # Catálogos maestros
├── common/
│   ├── guards/                  # GlobalJwtAuthGuard y PermissionsGuard (APP_GUARD), JwtAuthGuard, GlobalRolesGuard, ClubRolesGuard, OwnerOrAdminGuard
│   ├── decorators/              # @Roles(), @Permissions(), @ClubRole()
│   ├── interceptors/            # Response transformation
│   ├── filters/                 # Exception handling
│   └── pipes/                   # Validation pipes
└── prisma/prisma.service.ts
```

---

## 🔐 Sistema de Autenticación y Autorización

### Sistema RBAC Completo

#### Categorías de Roles (`role_category`)

```typescript
enum RoleCategory {
  GLOBAL = "GLOBAL", // Roles de sistema
  CLUB = "CLUB", // Roles de sección de club
}
```

**Tabla `roles`**:

```sql
CREATE TABLE roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  role_name VARCHAR(50) UNIQUE NOT NULL,
  role_category VARCHAR(10) NOT NULL CHECK (role_category IN ('GLOBAL', 'CLUB')),
  description TEXT,
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

#### Roles Globales (tabla: `users_roles`)

Asignados directamente al usuario, aplican a todo el sistema:

```typescript
-super_admin - // Acceso total al sistema
  admin - // Administrador de campo local
  coordinator - // Coordinador de asociación/unión
  user; // Usuario estándar (asignado en registro)
```

**Tabla `users_roles`**:

```sql
CREATE TABLE users_roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role_id UUID NOT NULL REFERENCES roles(id),
  assigned_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT unique_user_global_role UNIQUE (user_id, role_id)
);
```

---

#### Roles de Club (tabla: `club_role_assignments`)

Asignados a instancias específicas de club, vinculados a año eclesiástico:

```typescript
-director - // Director del club
  subdirector - // Subdirector
  secretary - // Secretario
  treasurer - // Tesorero
  counselor - // Consejero
  member; // Miembro regular (asignado en post-registro)
```

**Tabla `club_role_assignments`** (con `ecclesiastical_year_id`):

```sql
CREATE TABLE club_role_assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  role_id UUID NOT NULL REFERENCES roles(id),  -- Debe tener role_category = 'CLUB'

  -- Sección de club (FK directa)
  club_section_id INT NOT NULL REFERENCES club_sections(club_section_id),

  -- ✅ Año eclesiástico
  ecclesiastical_year_id INT NOT NULL REFERENCES ecclesiastical_years(id),

  -- Metadata
  start_date DATE NOT NULL DEFAULT CURRENT_DATE,
  end_date DATE,
  active BOOLEAN DEFAULT true,
  status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('pending', 'active', 'inactive')),

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  -- Constraints
  CONSTRAINT unique_user_role_section_year UNIQUE (
    user_id, role_id, club_section_id, ecclesiastical_year_id
  )
);
```

---

### Guards en NestJS

```typescript
@Controller("clubs/:clubId/activities")
@UseGuards(JwtAuthGuard, PermissionsGuard)
export class ActivitiesController {
  @Post()
  @Roles("director", "subdirector", "secretary")
  @Permissions("CREATE:ACTIVITIES")
  async create(
    @Param("clubId") clubId: string,
    @Body() dto: CreateActivityDto,
  ) {
    // Solo usuarios con rol de director/subdirector/secretary en este club
  }

  @Delete(":id")
  @ClubRole("director") // ✅ Decorator personalizado
  async remove(@Param("id") id: string) {
    // Solo director del club
  }
}
```

---

## 🧩 Tablas Principales

### 1. Tabla `users`

```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,  -- UUID interno sincronizado con usuario Better Auth
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(100),
  paternal_last_name VARCHAR(100),
  maternal_last_name VARCHAR(100),

  -- Info personal
  gender CHAR(1) CHECK (gender IN ('M', 'F')),
  birthday DATE,
  baptism BOOLEAN,
  baptism_date DATE,
  blood TEXT,

  -- Ubicación
  country_id INTEGER REFERENCES countries(country_id),
  union_id INTEGER REFERENCES unions(union_id),
  local_field_id INTEGER REFERENCES local_fields(local_field_id),

  -- Avatar/imagen de perfil
  user_image TEXT,  -- URL/clave de archivo gestionada por backend sobre Cloudflare R2

  -- Metadata
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  modified_at TIMESTAMP DEFAULT NOW()
);
```

---

### 2. Tabla `users_pr` (Post-Registro)

**Con tracking granular** (Opción B):

```sql
CREATE TABLE users_pr (
  user_id UUID PRIMARY KEY REFERENCES users(user_id),

  -- Tracking por paso
 complete BOOLEAN DEFAULT false,
  profile_picture_complete BOOLEAN DEFAULT false,  -- ✅ Paso 1
  personal_info_complete BOOLEAN DEFAULT false,    -- ✅ Paso 2
  club_selection_complete BOOLEAN DEFAULT false,   -- ✅ Paso 3

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

**Flujo**:

1. Foto subida → `profile_picture_complete = true`
2. Info personal guardada → `personal_info_complete = true`
3. Club seleccionado → `club_selection_complete = true` AND `complete = true`

---

### 3. Tabla `legal_representatives` (✅ NUEVA)

Para usuarios menores de 18 años:

```sql
CREATE TABLE legal_representatives (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,

  -- Opción 1: Representante es usuario registrado
  representative_user_id UUID REFERENCES users(user_id),

  -- Opción 2: Solo datos del representante
  name VARCHAR(100),
  paternal_last_name VARCHAR(100),
  maternal_last_name VARCHAR(100),
  phone VARCHAR(20),

  -- Tipo de relación (padre, madre, tutor)
  relationship_type_id UUID REFERENCES relationship_types(relationship_type_id),

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  -- Constraints
  CONSTRAINT one_representative_per_user UNIQUE(user_id),
  CONSTRAINT representative_data_check CHECK (
    (representative_user_id IS NOT NULL) OR
    (name IS NOT NULL AND paternal_last_name IS NOT NULL AND phone IS NOT NULL)
  )
);
```

---

### 4. Tabla `emergency_contacts`

**Validación**: Máximo 5 contactos por usuario

```sql
CREATE TABLE emergency_contacts (
  emergency_id SERIAL PRIMARY KEY,
  owner_id UUID NOT NULL REFERENCES users(user_id) ON DELETE RESTRICT,
  contact_user_id UUID REFERENCES users(user_id) ON DELETE SET NULL,
  name VARCHAR(100) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  relationship_type_id UUID NOT NULL REFERENCES relationship_types(relationship_type_id),
  primary BOOLEAN DEFAULT false,
  active BOOLEAN DEFAULT true,

  created_at TIMESTAMP DEFAULT NOW(),
  modified_at TIMESTAMP DEFAULT NOW(),

  -- Evitar duplicados
  CONSTRAINT unique_owner_contact UNIQUE (owner_id, name, phone)
);

-- Trigger para validar máximo 5
CREATE OR REPLACE FUNCTION check_max_emergency_contacts()
RETURNS TRIGGER AS $$
BEGIN
  IF (SELECT COUNT(*) FROM emergency_contacts WHERE owner_id = NEW.owner_id AND active = true) >= 5 THEN
    RAISE EXCEPTION 'User cannot have more than 5 emergency contacts';
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_max_emergency_contacts
BEFORE INSERT ON emergency_contacts
FOR EACH ROW EXECUTE FUNCTION check_max_emergency_contacts();
```

---

## 📦 DTOs y Validación

### RegisterDto

```typescript
import {
  IsString,
  IsNotEmpty,
  IsEmail,
  MinLength,
  Matches,
} from "class-validator";

export class RegisterDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsString()
  @IsNotEmpty()
  paternal_last_name: string; // ✅ Descriptivo

  @IsString()
  @IsNotEmpty()
  maternal_last_name: string; // ✅ Descriptivo

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  @Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/, {
    message: "Password must contain uppercase, lowercase and number",
  })
  password: string;
}
```

---

### UpdateUserDto

```typescript
export class UpdateUserDto {
  @IsEnum(["M", "F"])
  @IsOptional()
  gender?: "M" | "F";

  @IsOptional()
  @IsDateString()
  birthday?: string;

  @IsOptional()
  @IsBoolean()
  baptism?: boolean;

  @IsOptional()
  @IsDateString()
  @ValidateIf((o) => o.baptism === true)
  baptism_date?: string;

  @IsOptional()
  @IsEnum(blood_type)
  blood?: blood_type;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  country_id?: number;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  union_id?: number;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  local_field_id?: number;
}
```

---

### UpdateUserAllergiesDto

```typescript
export class UpdateUserAllergiesDto {
  @IsArray()
  @ArrayMaxSize(100)
  @ValidateNested({ each: true })
  @Type(() => AllergyEntryDto)
  allergies: AllergyEntryDto[]; // { id, severity: 'leve' | 'media' | 'alta', other_text? }
}
```

---

### UpdateUserDiseasesDto

```typescript
export class UpdateUserDiseasesDto {
  @IsArray()
  @ArrayUnique()
  @Type(() => Number)
  @IsInt({ each: true })
  @Min(1, { each: true })
  disease_ids: number[];
}
```

---

### CreateLegalRepresentativeDto

```typescript
export class CreateLegalRepresentativeDto {
  // Opción 1: Usuario registrado
  @IsOptional()
  @IsUUID()
  representative_user_id?: string;

  // Opción 2: Solo datos
  @IsOptional()
  @ValidateIf((o) => !o.representative_user_id)
  @IsString()
  name?: string;

  @IsOptional()
  @ValidateIf((o) => !o.representative_user_id)
  @IsString()
  paternal_last_name?: string;

  @IsOptional()
  @ValidateIf((o) => !o.representative_user_id)
  @IsString()
  maternal_last_name?: string;

  @IsOptional()
  @ValidateIf((o) => !o.representative_user_id)
  @IsString()
  phone?: string;

  @IsUUID()
  relationship_type_id: string;
}
```

---

## 🔗 Endpoints Principales

> [!IMPORTANT]
> El listado completo y vigente de endpoints del backend está en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md).
> Esta especificación se mantiene para arquitectura, seguridad, contratos y decisiones técnicas.

### Módulos Runtime

No se mantiene una lista de módulos aquí. El resumen por dominio y la matriz completa (866 rutas en `development`) están en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md).

## 📊 Respuestas Estándar

### Success

```json
{
  "status": "success",
  "data": {
    /* resource */
  },
  "meta": {
    "timestamp": "2026-01-29T17:00:00Z",
    "version": "1.0.0",
    "requestId": "uuid"
  }
}
```

### Paginated

```json
{
  "status": "success",
  "data": [
    /* items */
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "totalPages": 8
    }
  }
}
```

### Error

```json
{
  "status": "error",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [{ "field": "email", "message": "must be a valid email" }]
  }
}
```

### Contrato Canónico: Class progress enrollment-aware (FS-03)

Las rutas de progreso de clases mantienen compatibilidad transicional en el path, pero la identidad operativa del progreso ya no es `(user_id, class_id)` sino `enrollments.enrollment_id`.

```http
GET /api/v1/users/:userId/classes/:classId/progress?enrollmentId=123
PATCH /api/v1/users/:userId/classes/:classId/progress
```

```json
{
  "module_id": 10,
  "section_id": 55,
  "score": 100,
  "evidences": { "urls": ["https://..."] },
  "enrollment_id": 123
}
```

Reglas:

- Sin override explícito, el backend resuelve una sola inscripción activa del año eclesiástico actual para `(userId, classId)`.
- `GET` acepta `enrollmentId` por query; `PATCH` acepta `enrollment_id` en body como override aditivo.
- La respuesta exitosa de lectura incluye `enrollment_id` y `ecclesiastical_year_id` para exponer el owner anual resuelto.
- `404 NOT_FOUND`: no existe inscripción anual resoluble para ese `userId` + `classId`.
- `409 CONFLICT`: existe ambigüedad de resolución y la API devuelve `code = ENROLLMENT_RESOLUTION_AMBIGUOUS` para forzar selección explícita.
- `class_section_progress` es la fuente operativa; `class_module_progress` se mantiene como proyección sincronizada por `enrollment_id`.

### Contrato Canónico: Health Profile Baseline

El baseline health activo del runtime queda anclado sobre sub-recursos sensibles de `user`:

- `allergies`
- `diseases`
- `medicines`

Fuera de scope del baseline activo actual:

- vínculo `medicine <-> disease`;
- dosis, frecuencia, prescripción o historial clínico.

Rutas verificadas en backend:

```http
GET /api/v1/users/:userId/allergies
GET /api/v1/users/:userId/diseases
GET /api/v1/users/:userId/medicines
PUT /api/v1/users/:userId/allergies
PUT /api/v1/users/:userId/diseases
PUT /api/v1/users/:userId/medicines
DELETE /api/v1/users/:userId/allergies/:allergyId
DELETE /api/v1/users/:userId/diseases/:diseaseId
DELETE /api/v1/users/:userId/medicines/:medicineId
```

Reglas:

- Son sub-recursos sensibles `user`, no recursos health globales.
- Deben usar `@AuthorizationResource({ type: 'user', ownerParam: 'userId' })`.
- Owner-or-global: ownership sobre `userId` habilita self-service; para terceros, lectura acepta `health:read` o fallback legacy `users:read_detail`, y escritura acepta `health:update` o fallback legacy `users:update`.
- Club-scoped read: `health:read` en la asignación de club activa, además de `users:read_detail` en esa misma asignación (sacdia-backend #766), permite leer la salud de un miembro activo de la sección activa del actor (sin fallback legacy; escritura sigue requiriendo permiso global).
- Permisos de club provenientes solo de `active_assignment` no habilitan acceso a health de terceros.
- Responden con envelope `{ status: 'success', data: [...] }`.
- `GET` devuelve una lista plana de selecciones activas:
  - alergias: `{ allergy_id, name, other_text, severity }`
  - enfermedades: `{ disease_id, name, since_year }`
  - medicamentos: `{ medicine_id, name, other_text, dose }`
- Entrada «Otra» / «Otro» (`is_other: true` en `GET /catalogs/allergies|medicines`; una por catálogo, al final de la lista; sacdia-backend #766): la persona escribe lo que falta en el catálogo. En el `PUT` esa entrada lleva `other_text` (hasta 120 caracteres; varias van separadas por comas) y en el `GET` ese texto llega como `name`. Sin texto responde 400 `USER_HEALTH_OTHER_TEXT_REQUIRED`; un cliente que manda solo el `id` de una entrada ya activa conserva el texto guardado. En las demás entradas `other_text` se ignora.
- Si el usuario existe sin selecciones activas, la respuesta es `200` con `data: []`.
- `PUT` reemplaza el conjunto activo completo.
- `DELETE` por item existe en runtime y desactiva logicamente una seleccion puntual (`active=false`) sin inventar un recurso nuevo.
- `DELETE` responde `404` cuando la seleccion puntual no esta activa en ese usuario.
- `404` aplica en `GET` solo cuando `userId` no existe.

### Contrato Canónico: User ownership y sub-recursos sensibles

Para las rutas sensibles que cuelgan de `/api/v1/users/:userId/...`, el runtime vigente verificable en backend es:

- ownership sobre `userId` habilita self-service;
- para terceros, solo cuentan permisos globales resueltos explicitamente;
- lecturas finas aceptan `family:read` o fallback legacy `users:read_detail`;
- escrituras finas aceptan `family:update` o fallback legacy `users:update`;
- permisos de club provenientes solo de `active_assignment` no habilitan acceso a datos `user` de terceros.

Familias sensibles confirmadas en runtime:

- `health` (`allergies`, `diseases`, `medicines`);
- `emergency-contacts`;
- `legal-representative`;
- `post-registration/status` y `step-{1,2,3}/complete`;

Exclusiones explicitas fuera del tiering fino actual:

- `GET /users/:userId`;
- `PATCH /users/:userId`;
- `POST /users/:userId/profile-picture`;
- `DELETE /users/:userId/profile-picture`;
- `GET /users/:userId/age`;
- `GET /users/:userId/requires-legal-representative`.

Límites documentales:

- Los permisos finos dedicados vigentes son `health:*`, `emergency_contacts:*`, `guardianship:*` (antes `legal_representative:*`), `post_registration:read` y `registration:complete`.
- `GET /users/:userId/post-registration/status` permite lectura administrativa mínima de terceros con `post_registration:read` o fallback legacy `users:read_detail`.
- `POST /users/:userId/post-registration/step-{1,2,3}/complete` requiere `registration:complete` (permiso global dedicado, sin fallback a `users:update`). Roles asignados: super_admin, admin, assistant-lf, director-lf y equivalentes union/dia por herencia. El owner siempre puede completar su propio registro.
- Para terceros no owner, el backend debe devolver estado administrativo mínimo y respuestas saneadas, sin inferir datos sensibles ni causas detalladas del paso 2.

### Contrato Transicional Formativo FS-01 (`GET /api/v1/admin/users/:userId`)

Este endpoint mantiene envelope `{ status, data }` y añade semántica explícita para estado formativo:

- `data.current_operational_enrollment`
  - Nullable.
  - Fuente de verdad operativa anual **regular** (no cruzada): `enrollments` del año eclesiástico activo con `cross_type_enrollment = false`.
  - No usa `users_classes.current_class` para inferir presente.
- `data.current_cross_type_enrollment`
  - Nullable.
  - Clase cruzada del mismo año cuando un Guía Mayor investido cursa Aventureros o Conquistadores (`cross_type_enrollment = true`).
- `data.trajectory_classes`
  - Arreglo (puede ser vacío).
  - Fuente de verdad de trayectoria consolidada/histórica: **solo** `enrollments` con filtros por año eclesiástico/estado.
- `data.classes`
  - Alias legacy **deprecado** de `trajectory_classes` para compatibilidad.
  - Mantiene semántica de trayectoria (NO semántica operativa anual).

Reglas de nulidad para `current_operational_enrollment` / `current_cross_type_enrollment`:

- no hay año eclesiástico activo resoluble;
- no hay enrollment activo del slot correspondiente para el año activo;
- hay más de un enrollment **regular** activo, o más de uno **cruzado** activo, para el año activo (conflicto real; 1 regular + 1 cruzado es válido).

En esos casos el campo afectado se retorna `null` sin selección silenciosa ni inferencia desde trayectoria. Un par válido 1+1 no genera `formative_read_model_conflict`.

#### Nota de rollout

- Consumidores actualizados deben usar `current_operational_enrollment` para la clase anual regular, `current_cross_type_enrollment` para el cursado cruzado de GM investido, y `trajectory_classes` para histórico.
- Consumidores deben tolerar `current_operational_enrollment = null`.
- Durante FS-01 no se eliminan writes legacy ni se retira `classes`.
- Nota runtime 2026-05-29: `users_classes` y `users_classes_archive` ya no existen en el schema efectivo; cualquier consumidor nuevo debe leer trayectoria desde `enrollments`.

### Contrato Canónico: Instructor de especialidad, fecha de finalización y carga por certificado

Vigente en `development` desde 2026-10-12 (backend #471 a #480). Los endpoints están en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md) (`instructors`, `admin-honor-instructor-proposals`, `user-honors`, `certificate-bulk-imports`); el flujo, en [carga-masiva-certificados.md](../features/carga-masiva-certificados.md) y [honores.md](../features/honores.md).

**Bloque `instructor`** (respuestas de ítems de la carga por certificado, de `users_honors`, de propuestas y del detalle de `evidence-review`):

```json
{ "kind": "USER", "user_id": "uuid", "display_name": "Ana Pérez Gómez", "photo_url": "https://..." }
{ "kind": "EXTERNAL", "display_name": "Pr. Juan Soto" }
```

- `null` cuando no hay instructor. `kind: 'USER'` lee el nombre en vivo (cuenta anonimizada: «Usuario eliminado»); `kind: 'EXTERNAL'` es un nombre libre de 3 a 150 caracteres.
- Nunca incluye correo. `photo_url` (URL firmada de vida corta o `null`) solo aparece en respuestas del propio miembro (su lote, una sola especialidad, su propuesta); `GET /users/:userId/honors`, los paneles de revisión y la cola del Campo Local no la traen.
- Escritura: `instructor_user_id` / `instructor_name` (carga por certificado) o `instructorUserId` / `instructorName` (especialidades). **Como máximo uno** (ambos: 400 `HONOR_INSTRUCTOR_AMBIGUOUS`); `null` borra; mandar uno reemplaza al otro. Es opcional y no bloquea enviar. Solo filas HONOR (en CLASS: 400 `CERTIFICATE_IMPORT_HONOR_INSTRUCTOR_NOT_ALLOWED`).
- Un usuario del sistema debe ser del **mismo Campo Local que el dueño de la especialidad o del lote**, activo, aprobado y mayor de edad (`HONOR_INSTRUCTOR_INVALID`; el propio dueño: `HONOR_INSTRUCTOR_SELF`). El buscador `GET /instructor-candidates?q=` aplica la misma regla y no devuelve a quien consulta.

**Fecha de finalización.** `users_honors.date` sigue siendo la fecha de **inicio**; `users_honors.completed_at` (`date`, nullable) es la de **finalización**. PATCH, POST y bulk de `/users/:userId/honors` aceptan `completedAt` (`yyyy-mm-dd`, de 1960-01-01 a hoy; fuera de rango: 400 `HONOR_DATE_TOO_OLD` / `HONOR_DATE_IN_FUTURE`). Al enviar a revisión (`POST /validation/submit`), `completed_at` es **opcional mientras `REQUIRE_HONOR_COMPLETED_AT_ON_SUBMIT` sea `false`** (constante en `src/honors/honor-validation-workflow.service.ts`): las apps anteriores a S7 no lo mandan. Si llega, se revalida el rango. Con la constante en `true`, faltar responde 400 `VALIDATION_HONOR_COMPLETED_AT_REQUIRED`; se activará cuando la app con selector de fecha sea la versión mínima. En la carga por certificado, `completed_at` del ítem es la fecha de finalización (CLASS: investidura) y la aprobación la compara contra `completed_at ?? date` de la especialidad ya `APPROVED` (distinta: 400 `CERTIFICATE_IMPORT_FINAL_DATE_CONFLICT`).

**Mutabilidad de especialidades de usuario.** `PENDING_REVIEW` y `APPROVED` no se reescriben: PATCH, POST (alta), bulk, subida de archivos y abandono responden 400 `VALIDATION_HONOR_INVALID_STATUS` (con bulk, sin escrituras parciales). Reiniciar una especialidad inactiva `APPROVED`/`PENDING_REVIEW` solo restaura `active`. La **única** excepción es la propuesta de instructor.

**Propuesta de instructor** (solo especialidad `APPROVED` y activa; solo el dueño):

- `POST /users/:userId/honors/:honorId/instructor-proposal` (`user_honors:submit`, 10 por minuto) crea una propuesta `PENDING`; si había otra, queda `WITHDRAWN`. `DELETE` la retira. Estados: `PENDING | APPROVED | REJECTED | WITHDRAWN`.
- `GET /users/:userId/honors` agrega `instructor_proposal` por fila: `{ proposal_id, status, instructor, rejection_reason, created_at, reviewed_at }` solo si la última propuesta está `PENDING` o `REJECTED`; si no, `null`.
- El Campo Local resuelve en `/admin/honor-instructor-proposals` (listado, `approve`, `reject` con `reason` de 3 a 500 caracteres). Aprobar escribe únicamente `users_honors.instructor_*` y `modified_at`.
- Errores: 400 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED` (al proponer, la especialidad no está `APPROVED`/activa), `HONOR_INSTRUCTOR_REQUIRED`, `HONOR_INSTRUCTOR_AMBIGUOUS`, `HONOR_INSTRUCTOR_INVALID`, `HONOR_INSTRUCTOR_SELF`, `HONOR_INSTRUCTOR_UNCHANGED` (ya es el instructor vigente); 403 `HONOR_INSTRUCTOR_PROPOSAL_FORBIDDEN` (no es el dueño, o el revisor está fuera de su Campo Local); 404 `HONOR_INSTRUCTOR_PROPOSAL_NOT_FOUND`; 409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_PENDING` (resuelta, retirada o solicitud simultánea) y 409 `HONOR_INSTRUCTOR_PROPOSAL_NOT_APPROVED` (al **aprobar**, la especialidad ya no está `APPROVED`).

**Lote de carga por certificado.** Campos añadidos a las respuestas (todos aditivos): `ocr_state` (`null | pending | running | done | empty | failed`, derivado, sin tabla) y `ocr_error_code`; `files[].page_count`; `items[].source_file_id` y `items[].source_page`; `items[].honor.category` y `items[].class.{asset_code, club_type}` con nombres traducidos; `items[].instructor`; `items[].instructor_conflict` (solo admin y respuesta de aprobar). Fechas: `completed_at` entre 1960-01-01 y hoy (`CERTIFICATE_IMPORT_DATE_TOO_OLD` / `_IN_FUTURE` / `_INVALID`). `club_type_id` en una fila CLASS es solo una verificación de coherencia (`CERTIFICATE_IMPORT_CLASS_CLUB_TYPE_MISMATCH`), no se guarda. `DELETE /certificate-bulk-imports/:batchId` descarta un borrador propio. `GET /certificate-bulk-imports/catalog/classes` lista las clases elegibles y `GET /honors?search=` busca especialidades por nombre. Detalle de cada campo y de los códigos: ENDPOINTS-LIVE-REFERENCE, §«Estado de lectura, instructor y páginas».

**Certificaciones (mismo cierre de mutabilidad).** `DELETE /certifications/users/:userId/certifications/:certificationId` responde 409 `CERT_ENROLLMENT_NOT_ABANDONABLE` en `CERTIFIED`, `APPROVED` y `SUBMITTED_FOR_FINAL_REVIEW`; en los demás estados abandonables pasa a `WITHDRAWN` con `active=false`. Inscribir rechaza (409 `CERT_ALREADY_ENROLLED`) también una fila histórica inactiva en esos tres estados. Crear, editar o enviar requisitos y evidencias exige inscripción en `ENROLLED`, `IN_PROGRESS`, `CHANGES_REQUESTED` o `READY_FOR_CLOSEOUT` (si no, 409 `CERT_REQUIREMENT_LOCKED`). Un componente `FILE_EVIDENCE` solo cuenta con una evidencia `CONFIRMED` y activa. La revisión no decide requisitos de una inscripción abandonada.

---

## 🚀 Estado de Implementación

- API backend en `development` (aún no en producción; flujo `development` → `preproduction` → `main`) con contrato runtime centralizado en [ENDPOINTS-LIVE-REFERENCE.md](ENDPOINTS-LIVE-REFERENCE.md).
- El módulo legacy `folders` fue retirado; la carpeta anual vive en `annual-folders`.
- Para consumo por agentes (App + Panel Admin), usar siempre el documento canónico de endpoints en vivo.

## 📝 Recursos Adicionales

- **Contrato de roles de club**: [CLUB-ROLE-ASSIGNMENT-FIRST-CONTRACT.md](../features/auth/CLUB-ROLE-ASSIGNMENT-FIRST-CONTRACT.md)
- **Decisiones de arquitectura**: [ARCHITECTURE-DECISIONS.md](./ARCHITECTURE-DECISIONS.md)
- Los análisis de roles y queries de enero de 2026 se retiraron de `docs/history`; siguen en el historial de git.

---

**Generado**: 2026-01-29
**Actualizado**: 2026-10-13
**Versión**: 3.0.0 (contrato runtime unificado)
**Status**: ACTIVE en `development` (el producto aún no está en producción). Endpoints canónicos en ENDPOINTS-LIVE-REFERENCE.md
