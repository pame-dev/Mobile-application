Proyecto integrador de 5º semestre de Ingeniería de Software, Universidad de Colima. 

Funcionalidades

Visitantes

Explorar el catálogo de vehículos, buscar, filtrar y ordenar resultados.
Ver el detalle y la galería de fotos de cada vehículo.

Usuarios registrados (particulares y lotes)

Registro con verificación de correo por código de 6 dígitos y recuperación de contraseña.
Publicar un vehículo en 4 pasos (datos, fotos, detalles y confirmación).
Editar, marcar como vendido o retirar sus publicaciones.
Guardar favoritos, reportar publicaciones y contactar al vendedor (llamada o WhatsApp).
Perfil público y panel de estadísticas (vistas, contactos y favoritos).
Solicitar que una publicación aparezca como destacada.

Administración y moderación

Aprobar o rechazar publicaciones y sus cambios, siempre con un motivo obligatorio.
Suspender y reactivar cuentas, y atender o descartar reportes.
Roles de moderador para publicaciones y para verificaciones.
Registro de auditoría de todas las acciones administrativas.
Arquitectura
┌──────────────────────────────┐          ┌──────────────────────────────┐
│   App Android (Kotlin)       │          │          Supabase            │
│                              │  HTTPS   │                              │
│  Presentación (Compose)      │ ───────► │  Auth (sesión y códigos)     │
│  ViewModel                   │          │  Storage (fotos y videos)    │
│  Repository                  │ ◄─────── │  PostgreSQL + políticas RLS  │
└──────────────────────────────┘          └──────────────────────────────┘
               ▲                                         ▲
               └────── Versión web (React + Vite) ───────┘
La app Android está organizada en tres capas: presentación (Jetpack Compose), ViewModel y Repository.
La versión web usa el mismo proyecto de Supabase: mismas tablas, mismo inicio de sesión y mismas fotos. Lo que se hace en una se ve en la otra.
La seguridad no depende de la app: las políticas de Row Level Security (RLS) en PostgreSQL controlan qué puede ver o modificar cada rol.
Tecnologías
Parte	Tecnologías
App Android	Kotlin, Jetpack Compose, Gradle
Web	React, Vite, TypeScript
Backend	Supabase: PostgreSQL, Auth, Storage
Seguridad	Row Level Security (RLS), verificación de correo por código
Notificaciones	Firebase Cloud Messaging
Base de datos

Las decisiones de diseño principales:

Propuestas de cambio: cuando se edita una publicación ya aprobada, los cambios se guardan como una propuesta que pasa a moderación. La versión publicada no cambia hasta que se aprueba.
Auditoría inmutable: cada acción administrativa queda registrada con su motivo y no se puede editar ni borrar.
Roles por tabla: una cuenta puede tener varios roles (por ejemplo, usuario y administrador) sin crear otra cuenta.
Reglas en la base de datos: 1 reporte por cuenta y publicación, de 5 a 15 fotos por publicación, máximo 1 solicitud de destacado pendiente, y el modelo debe pertenecer a la marca.

Las migraciones están en supabase/migrations, y la estructura completa (tablas, funciones y triggers) en estructura_base_de_datos.txt.

Estructura del repositorio
app/        App Android (Kotlin + Jetpack Compose)
web/        Versión web (React + Vite + TypeScript)
supabase/   Migraciones y plantillas de correo, compartidas por las dos
Cómo ejecutarlo
Requisitos
Android Studio y un emulador o un celular con depuración USB.
Node.js 20 o más nuevo (para la web).
Un proyecto de Supabase con las migraciones aplicadas.
App Android
En local.properties (no se sube al repositorio) agrega los datos de tu proyecto de Supabase:
properties
SUPABASE_URL=https://<tu-proyecto>.supabase.co
SUPABASE_ANON_KEY=<tu-llave-publica-anon>
Con un emulador o celular conectado:
bash
./gradlew installDebug
Web
Copia web/.env.example como web/.env y llena los mismos valores:
properties
VITE_SUPABASE_URL=https://<tu-proyecto>.supabase.co
VITE_SUPABASE_ANON_KEY=<tu-llave-publica-anon>
Instala y ejecuta:
bash
cd web
npm install
npm run dev     # http://localhost:5173
Base de datos
bash
npx supabase link --project-ref <tu-project-ref>
npx supabase db push

<<<<<<< HEAD
Cuentas de prueba (la contraseña se comparte por privado con el equipo):
=======
Importante: solo se usa la llave pública (anon). Nunca subas la llave service_role ni contraseñas al repositorio.
>>>>>>> c67542c (Ajustando readme)

Códigos por correo

En el panel de Supabase:

<<<<<<< HEAD
## Códigos por correo

La app pide un código de 6 dígitos en dos casos:

- **Verificar el correo**: al registrarse, o al iniciar sesión con un correo sin verificar.
- **¿Olvidaste tu contraseña?**: correo → código → contraseña nueva y su confirmación.

Supabase Auth genera el código, lo manda por correo y lo valida. En el proyecto
de Supabase (Dashboard) hay que configurar:

1. **Authentication → Sign In / Providers → Email**: activar **Confirm email** y
   dejar **Email OTP Length** en 6.
2. **Authentication → Emails**: cambiar dos plantillas para que manden el código
   (`{{ .Token }}`) en lugar del enlace:
   - **Confirm signup**: asunto `Tu código de verificación de Karsy`, contenido de
     `supabase/templates/confirmacion.html`.
   - **Reset Password**: asunto `Tu código para restablecer tu contraseña de Karsy`,
     contenido de `supabase/templates/recuperacion.html`.
3. **Authentication → Emails → SMTP Settings**: el correo integrado de Supabase
   solo envía a los miembros del equipo del proyecto y muy pocos correos por hora.
   Para usuarios reales hay que configurar un SMTP propio (Resend, Gmail, etc.).

`supabase/config.toml` tiene la misma configuración para el entorno local.




Para instalarlo
.\gradlew.bat installDebug


bajar db:
npx supabase link --project-ref rkuikrlejybrxrlmzsms

subir db:
npx supabase db push


para correrla en cel:

~/Android/Sdk/platform-tools/adb devices


./gradlew installDebug

correr el emulador:
rm -f ~/.android/avd/Pixel_9.avd/*.lock
~/Android/Sdk/emulator/emulator -avd Pixel_9 -cores 2 -feature -Vulkan -no-boot-anim &


hacer respaldos de la db manuales (sin Docker, con pg_dump 17):

# una sola vez: instalar el cliente de Postgres 17 (repo de Ubuntu 24.04 "noble", base de Mint 22)
sudo apt install -y curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc
echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt noble-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
sudo apt update && sudo apt install -y postgresql-client-17

# cada respaldo (la contraseña es la de la BD: Project Settings → Database; no la guardes en el repo)
export PGPASSWORD='CONTRASEÑA_DE_LA_BD'
PGURL="postgresql://postgres.rkuikrlejybrxrlmzsms@aws-0-us-west-2.pooler.supabase.com:5432/postgres"
/usr/lib/postgresql/17/bin/pg_dump "$PGURL" --schema=public -f respaldos/esquema_$(date +%F).sql
/usr/lib/postgresql/17/bin/pg_dump "$PGURL" --data-only --schema=public --schema=auth -f respaldos/datos_$(date +%F).sql
unset PGPASSWORD

estructura completa de la bd (tablas, funciones, triggers...): estructura_base_de_datos.txt



Moderador	Correo	Contraseña
Publicaciones, reportes y usuarios	modpub@karsy.com	qZfzmAscuEcovn
Destacados y verificaciones	modver@karsy.com	ekTkMjV5FkQZb9
=======
Authentication → Sign In / Providers → Email: activar Confirm email y dejar Email OTP Length en 6.
Authentication → Emails: usar las plantillas de supabase/templates/ para que se envíe el código ({{ .Token }}) en lugar de un enlace.
Para usuarios reales, configurar un SMTP propio, porque el correo integrado de Supabase tiene un límite muy bajo.
>>>>>>> c67542c (Ajustando readme)
