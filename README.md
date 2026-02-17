# The Reserve Web site

> Website para el sistema de login y pasarela de pagos del videojuego 3D multijugador "The Reserve".

## Descripción

Aplicación Node.js/Express que maneja registro, inicio de sesión (JWT) y la integración con una pasarela de pagos (soporte para Stripe incluido). Está pensada como backend para el juego multijugador "The Reserve" — gestiona usuarios, validaciones y procesos de pago.

## Características

- Registro de usuarios con validación de datos.
- Inicio de sesión con JSON Web Tokens (JWT).
- Integración con pasarela de pagos (dependencias incluyen `stripe`).
- API REST simple para frontend estático (carpeta `public`).

## Estructura del proyecto (resumen)

- `app.js` — punto de entrada.
- `controllers/` — lógica de controladores (`get_controller.js`, `sign_controller.js`).
- `routes/` — rutas de la API (`routes.js`, `Sign.js`).
- `models/` — modelos y servidor (`Server.js`, `Users.js`).
- `db/` — configuración de la base de datos (`config.js`).
- `helpers/` — validadores y utilidades (`db-validators.js`, `generateJWT.js`).
- `middlewares/` — middlewares (`validar_campos.js`, `validarJWT.js`).
- `public/` — frontend estático (HTML/CSS/JS/assets).

## Requisitos

- Node.js >= 16
- npm
- MongoDB (o la base de datos que configures en `db/config.js`)

## Instalación

1. Clona el repositorio y entra en la carpeta del proyecto.

```powershell
git clone <repo-url>
cd reserve-site
```

2. Instala dependencias:

```powershell
npm install
```

3. Ejecuta en desarrollo:

```powershell
npm start
```

El script `start` usa `nodemon app.js` (ver `package.json`).

## Configuración (.env)

Crea un archivo `.env` en la raíz con las variables necesarias. Ejemplo mínimo:

```
PORT=4000
MONGODB_URI=mongodb://localhost:27017/the-reserve
JWT_SECRET=tu_secreto_jwt
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLIC_KEY=pk_test_...
```

Notas:
- Si utilizas otra pasarela (PayPal), añade las credenciales correspondientes.
- Protege las claves privadas y no las subas a repositorios públicos.

## Rutas principales (documentadas desde el código)

- [routes/routes.js](routes/routes.js):
  - `GET /` — obtiene datos por defecto desde `get_controller`.
  - `POST /` — crea nuevo usuario (`nuevo_usuario`) con validaciones: `nombre`, `correo`, `password`, `rol`.

- [routes/Sign.js](routes/Sign.js):
  - `POST /` — endpoint de login (`sign`) que espera `correo` y `password`.

Observación: las rutas montadas en el servidor pueden estar prefijadas (revisa `app.js` para el prefijo real de la API).

## Pagos

Dependencias incluyen `stripe` y hay espacio para integrar pasarelas adicionales. En `.env` guarda las claves de Stripe (`STRIPE_SECRET_KEY`) y en los controladores añade las llamadas a la API de Stripe para crear sesiones o cargos.

## Seguridad

- Usa HTTPS en producción.
- Mantén `JWT_SECRET` y claves de pago fuera del repositorio.
- Valida y sanitiza entradas (ya se usan `express-validator` y middlewares personalizados).

## Despliegue

- Ajusta `MONGODB_URI` a la instancia de producción.
- Establece variables de entorno en el servidor (PORT, JWT_SECRET, claves de la pasarela).
- Usa un proceso manager como `pm2` o despliega en servicios que soporten Node.js.

## Contribuciones

Si quieres contribuir, abre un issue o PR. Indica claramente si tu cambio afecta a la API pública o a la integración de pagos.

## Preguntas / Siguientes pasos

- ¿Deseas que incluya ejemplos concretos de integración con Stripe o PayPal (código de ejemplo para crear una sesión de pago)?
- ¿Quieres que documente en detalle los endpoints (payloads de petición/respuesta)?

---

Proyecto: The Reserve — Backend
