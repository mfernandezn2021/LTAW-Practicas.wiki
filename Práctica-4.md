# Estructura del Proyecto - Práctica 4: Chat con Electron y Panel de Administración

Este proyecto implementa un chat multiusuario en tiempo real, con una interfaz de administración desarrollada en Electron. El panel de administración muestra información relevante del servidor, usuarios conectados, mensajes en tiempo real y un código QR para facilitar el acceso al chat desde otros dispositivos.

## Estructura de Carpetas y Archivos
```
P4/ 
│ 
├── main.js              # Lógica principal de Electron: lanza el servidor y la ventana de administración 
├── preload.js           # Preload para exponer APIs seguras a la ventana de Electron 
├── index.html           # Interfaz HTML del panel de administración (Electron) 
├── index.js             # Lógica JS del panel de administración (Electron) 
├── style.css            # Estilos del panel de administración 
├── server.js            # Servidor de chat (Node.js + Express + Socket.io) 
├── package.json         # Dependencias y scripts del proyecto 
│
└── public/              # Archivos estáticos servidos para los usuarios del chat 
│   ├── favicon.ico      # Icono del chat 
│   ├── index.html       # Página de login del chat 
│   ├── script.js        # Lógica JS para el login y carga dinámica del chat 
│   ├── styles.css       # Estilos para la página de login 
│   ├── user.html        # Interfaz principal del chat para usuarios 
│   ├── user.js          # Lógica JS del chat (envío/recepción de mensajes, gestión de usuarios, etc.) 
│   └── user.css         # Estilos del chat de usuario
│
└── README.md  

```

