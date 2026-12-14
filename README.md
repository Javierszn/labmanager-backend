# LabManager — Backend

API REST en Node.js, Express y MongoDB para gestionar inventario de equipo de laboratorio, solicitudes de préstamo, categorías, usuarios y sanciones.

Frontend del proyecto: [labmanager-front](https://github.com/Javierszn/labmanager-front).

## Stack

- Node.js y Express 5
- MongoDB con Mongoose
- Autenticación con JSON Web Tokens (`jsonwebtoken`) y `bcryptjs`
- Envío de correos para recuperación de contraseña con `nodemailer`

## Endpoints principales

- `/api/auth` — registro, inicio de sesión, recuperación y cambio de contraseña, perfil del alumno (`/me`) y gestión de alumnos.
- `/api/equipos` — consulta pública del catálogo y administración de equipos (solo administrador).
- `/api/categorias` — listado y mantenimiento de categorías de equipo.
- `/api/prestamos` — creación, consulta personal (`/mis-prestamos`), cancelación y aprobación/seguimiento (`/admin`).
- `/api/sanciones` — consulta de sanciones del alumno (`/mis-sanciones`) y gestión administrativa.

Las rutas protegidas reciben el token en el encabezado `x-token` (`middlewares/validarJWT.js`) y verifican el rol `admin` cuando corresponde.

## Ejecución en local

1. Instala dependencias:

```bash
npm install
```

2. Crea un archivo `.env` a partir de [`.env.example`](.env.example):

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/labmanager
JWT_SECRET=tu-secreto-jwt
EMAIL_USER=tu-correo
EMAIL_PASS=tu-password-de-aplicacion
```

3. Inicia el servidor:

```bash
npm run dev
```

También puedes usar `npm start` para ejecutar `node server.js` directamente.
