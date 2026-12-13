# Karsy

Plataforma de compraventa de autos para Manzanillo y Colima, con **app Android** y **versión web**. Particulares y lotes publican sus vehículos; los visitantes exploran, filtran y contactan al vendedor; un equipo de administración modera las publicaciones.

Proyecto integrador de 5º semestre de Ingeniería de Software, Universidad de Colima. **Seleccionado para la ExpoFIE 2026.**

---

## Funcionalidades

**Visitantes**
- Explorar el catálogo de vehículos, buscar, filtrar y ordenar resultados.
- Ver el detalle y la galería de fotos de cada vehículo.

**Usuarios registrados (particulares y lotes)**
- Registro con verificación de correo por código de 6 dígitos y recuperación de contraseña.
- Publicar un vehículo en 4 pasos (datos, fotos, detalles y confirmación).
- Editar, marcar como vendido o retirar sus publicaciones.
- Guardar favoritos, reportar publicaciones y contactar al vendedor (llamada o WhatsApp).
- Perfil público y panel de estadísticas (vistas, contactos y favoritos).
- Solicitar que una publicación aparezca como destacada.

**Administración y moderación**
- Aprobar o rechazar publicaciones y sus cambios, siempre con un motivo obligatorio.
- Suspender y reactivar cuentas, y atender o descartar reportes.
- Roles de moderador para publicaciones y para verificaciones.
- Registro de auditoría de todas las acciones administrativas.

---

## Arquitectura

```
┌──────────────────────────────┐          ┌──────────────────────────────┐
│   App Android (Kotlin)       │          │          Supabase            │
│                              │  HTTPS   │                              │
│  Presentación (Compose)      │ ───────► │  Auth (sesión y códigos)     │
│  ViewModel                   │          │  Storage (fotos y videos)    │
│  Repository                  │ ◄─────── │  PostgreSQL + políticas RLS  │
└──────────────────────────────┘          └──────────────────────────────┘
               ▲                                         ▲
               └────── Versión web (React + Vite) ───────┘
```

- La **app Android** está organizada en tres capas: presentación (Jetpack Compose), ViewModel y Repository.
- La **versión web** usa el mismo proyecto de Supabase: mismas tablas, mismo inicio de sesión y mismas fotos. Lo que se hace en una se ve en la otra.
- **La seguridad no depende de la app:** las políticas de Row Level Security (RLS) en PostgreSQL controlan qué puede ver o modificar cada rol.

---

## Tecnologías

| Parte | Tecnologías |
| --- | --- |
| App Android | Kotlin, Jetpack Compose, Gradle |
| Web | React, Vite, TypeScript |
| Backend | Supabase: PostgreSQL, Auth, Storage |
| Seguridad | Row Level Security (RLS), verificación de correo por código |
| Notificaciones | Firebase Cloud Messaging |

---

## Base de datos

Las decisiones de diseño principales:

- **Propuestas de cambio:** cuando se edita una publicación ya aprobada, los cambios se guardan como una propuesta que pasa a moderación. La versión publicada no cambia hasta que se aprueba.
- **Auditoría inmutable:** cada acción administrativa queda registrada con su motivo y no se puede editar ni borrar.
- **Roles por tabla:** una cuenta puede tener varios roles (por ejemplo, usuario y administrador) sin crear otra cuenta.
- **Reglas en la base de datos:** 1 reporte por cuenta y publicación, de 5 a 15 fotos por publicación, máximo 1 solicitud de destacado pendiente, y el modelo debe pertenecer a la marca.

Las migraciones están en `supabase/migrations`, y la estructura completa (tablas, funciones y triggers) en `estructura_base_de_datos.txt`.

---

## Estructura del repositorio

```
app/        App Android (Kotlin + Jetpack Compose)
web/        Versión web (React + Vite + TypeScript)
supabase/   Migraciones y plantillas de correo, compartidas por las dos
```

---

## Cómo ejecutarlo

### Requisitos

- Android Studio y un emulador o un celular con depuración USB.
- Node.js 20 o más nuevo (para la web).
- Un proyecto de Supabase con las migraciones aplicadas.

### App Android

1. En `local.properties` (no se sube al repositorio) agrega los datos de tu proyecto de Supabase:

   ```properties
   SUPABASE_URL=https://<tu-proyecto>.supabase.co
   SUPABASE_ANON_KEY=<tu-llave-publica-anon>
   ```

2. Con un emulador o celular conectado:

   ```bash
   ./gradlew installDebug
   ```

### Web

1. Copia `web/.env.example` como `web/.env` y llena los mismos valores:

   ```properties
   VITE_SUPABASE_URL=https://<tu-proyecto>.supabase.co
   VITE_SUPABASE_ANON_KEY=<tu-llave-publica-anon>
   ```

2. Instala y ejecuta:

   ```bash
   cd web
   npm install
   npm run dev     # http://localhost:5173
   ```

### Base de datos

```bash
npx supabase link --project-ref <tu-project-ref>
npx supabase db push
```

> **Importante:** solo se usa la llave pública (`anon`). Nunca subas la llave `service_role` ni contraseñas al repositorio.

### Códigos por correo

En el panel de Supabase:

- **Authentication → Sign In / Providers → Email:** activar *Confirm email* y dejar *Email OTP Length* en 6.
- **Authentication → Emails:** cambiar dos plantillas para que se envíe el código (`{{ .Token }}`) en lugar de un enlace:
  - *Confirm signup:* asunto "Tu código de verificación de Karsy", contenido de `supabase/templates/confirmacion.html`.
  - *Reset Password:* asunto "Tu código para restablecer tu contraseña de Karsy", contenido de `supabase/templates/recuperacion.html`.
- **Authentication → Emails → SMTP Settings:** para usuarios reales, configurar un SMTP propio (Resend, Gmail, etc.), porque el correo integrado de Supabase solo envía a los miembros del equipo y muy pocos correos por hora.

`supabase/config.toml` tiene la misma configuración para el entorno local.

---

## Equipo

- [@pame-dev](https://github.com/pame-dev)
- [@nancyDev1005](https://github.com/nancyDev1005)
- [@Jahir1225](https://github.com/Jahir1225)
