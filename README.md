# Sistema de Autenticación Fullstack

Este proyecto es una aplicación fullstack de autenticación de usuarios.  
Incluye un backend desarrollado con Node.js, Express y MongoDB, y un frontend desarrollado con React y Vite.

## Descripción del proyecto

El sistema permite realizar un registro básico de usuarios y conectar la aplicación con una base de datos MongoDB local.  
El backend se encarga de recibir las peticiones del frontend, procesar los datos del usuario y almacenarlos en MongoDB.

Durante el desarrollo también se configuró una conexión con MongoDB Atlas, pero por restricciones de la red institucional se trabajó finalmente con MongoDB local mediante MongoDB Compass.

## Tecnologías utilizadas

### Backend

- Node.js
- Express
- MongoDB
- Mongoose
- CORS
- Dotenv
- Nodemon
- BcryptJS
- JSON Web Token

### Frontend

- React
- Vite
- Axios
- React Router DOM
- CSS

### Base de datos

- MongoDB local
- MongoDB Compass

## Estructura del proyecto

```txt
auth-fullstack/
│
├── backend/
│   ├── controllers/
│   │   └── auth.controller.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── auth.routes.js
│   ├── utils/
│   │   └── sendEmail.js
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   └── VerifyAccount.jsx
│   │   ├── services/
│   │   │   └── authService.js
│   │   ├── App.jsx
│   │   └── index.css
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
└── README.md