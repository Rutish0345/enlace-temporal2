# 🔐 Sistema de Enlace Temporal y Recuperación de Contraseña

Sistema completo de autenticación con enlaces temporales, registro, inicio de sesión y recuperación de contraseña.

## ✨ Características

- ✅ Registro de usuarios
- ✅ Inicio de sesión con contraseña
- ✅ Enlace mágico temporal (sin contraseña) - expira en 15 minutos
- ✅ Recuperación de contraseña por email
- ✅ Tokens JWT para sesiones
- ✅ Interfaz moderna y responsive

## 📁 Estructura del Proyecto

```
enlace-temporal/
├── api/                    # Backend Serverless (Vercel)
│   ├── index.js           # Handler principal
│   └── models/            # Modelos MongoDB
│       ├── Usuario.js
│       └── EnlaceTemporal.js
├── backend/                # Backend local (desarrollo)
│   ├── server.js
│   └── models/
├── frontend/               # Frontend React + Vite
│   ├── src/
│   └── dist/              # Build (generado)
├── vercel.json            # Configuración Vercel
└── package.json           # Dependencias
```

## 🚀 Despliegue Rápido en Vercel

### 1. Conectar Repositorio

1. Ve a [vercel.com](https://vercel.com)
2. Importa tu repositorio de GitHub
3. Vercel detectará automáticamente la configuración

### 2. Variables de Entorno

En **Settings → Environment Variables**, agrega:

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `MONGO_URI` | URI de MongoDB Atlas | `mongodb+srv://user:pass@cluster.mongodb.net/db` |
| `EMAIL_USER` | Email de Gmail | `tu-email@gmail.com` |
| `EMAIL_PASS` | App Password de Gmail | `xxxx xxxx xxxx xxxx` |
| `JWT_SECRET` | Clave secreta JWT | `tu-clave-secreta-super-segura` |
| `FRONTEND_URL` | URL de tu app en Vercel | `https://tu-app.vercel.app` |

**⚠️ Importante:**
- `EMAIL_PASS` debe ser una **App Password** de Gmail, no tu contraseña normal
- Para obtenerla: Google Account → Seguridad → Verificación en 2 pasos → Contraseñas de aplicaciones
- `FRONTEND_URL` debe ser la URL que Vercel te asigne

### 3. Desplegar

Vercel desplegará automáticamente cuando hagas push a `main`.

## 💻 Desarrollo Local

### Backend

```bash
cd backend
npm install

# Crear .env con:
# MONGO_URI=tu_uri_mongodb
# EMAIL_USER=tu_email@gmail.com
# EMAIL_PASS=tu_app_password
# JWT_SECRET=tu_secret_key
# FRONTEND_URL=http://localhost:5173

npm start
# Servidor en http://localhost:3001
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# App en http://localhost:5173
```

## 🔧 Tecnologías

- **Frontend:** React 19, Vite, React Router
- **Backend:** Node.js, Express, MongoDB, Mongoose
- **Autenticación:** JWT, bcryptjs
- **Email:** Nodemailer (Gmail)
- **Deploy:** Vercel (Serverless)

## 📝 Rutas de la API

- `POST /api/auth/registro` - Registrar nuevo usuario
- `POST /api/auth/login` - Iniciar sesión con contraseña
- `POST /api/auth/generar-enlace` - Generar enlace mágico
- `POST /api/auth/validar-enlace` - Validar enlace mágico
- `POST /api/auth/recuperar-password` - Solicitar recuperación
- `POST /api/auth/verificar-token-recuperacion` - Verificar token
- `POST /api/auth/cambiar-password` - Cambiar contraseña

## 🐛 Solución de Problemas

### Error 404 en Vercel
- Verifica que `vercel.json` esté en la raíz
- Revisa los Build Logs en Vercel
- Asegúrate de que `outputDirectory` sea `frontend/dist`

### Error de MongoDB
- Verifica `MONGO_URI` en variables de entorno
- Asegúrate de que MongoDB Atlas permita conexiones (0.0.0.0/0)

### Emails no se envían
- Usa **App Password** de Gmail, no contraseña normal
- Verifica `EMAIL_USER` y `EMAIL_PASS`

## 📄 Licencia

MIT

---

**Hecho con ❤️ para autenticación segura**
