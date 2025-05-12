# Estructura del Proyecto - Práctica 4: Chat con Electron y Panel de Administración

Este proyecto implementa un chat multiusuario en tiempo real, con una interfaz de administración desarrollada en Electron. El panel de administración muestra información relevante del servidor, usuarios conectados, mensajes en tiempo real y un código QR para facilitar el acceso al chat desde otros dispositivos.

# Índice de la Wiki

1. [Descripción General](#descripción-general)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Funcionamiento](#funcionamiento)
    - [Inicio del Servidor](#1-inicio-del-servidor)
    - [Panel de Administración (Electron)](#2-panel-de-administración-electron)
    - [Interfaz de Usuario del Chat](#3-interfaz-de-usuario-del-chat)
4. [Instalación y Ejecución](#instalación-y-ejecución)
5. [Tecnologías Utilizadas](#tecnologías-utilizadas)
6. [Capturas de Pantalla](#capturas-de-pantalla)
7. [Posibles Mejoras](#posibles-mejoras)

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


## Descripción de los Componentes

- **main.js**  
  Inicia la aplicación Electron, lanza el servidor de chat como proceso hijo y gestiona la comunicación entre la ventana de administración y el backend.

- **preload.js**  
  Expone funciones seguras para la comunicación entre el frontend de Electron y el backend (IPC).

- **index.html / index.js / style.css**  
  Interfaz y lógica del panel de administración. Muestra:
  - Información del sistema (Node, Electron, plataforma, hostname)
  - Número de usuarios conectados (en tiempo real)
  - URL de acceso al chat y código QR
  - Mensajes enviados en el chat general
  - Botón para enviar mensajes de prueba a todos los usuarios

- **server.js**  
  Servidor HTTP y WebSocket (Socket.io) que gestiona:
  - Login de usuarios y control de nombres únicos
  - Envío y recepción de mensajes (generales y privados)
  - Lista de usuarios conectados
  - Comandos especiales (/help, /list, /hello, /date)
  - Notificaciones de conexión/desconexión

- **public/**  
  Archivos servidos a los usuarios del chat:
  - **index.html**: Página de login
  - **script.js**: Lógica para el login y carga dinámica del chat
  - **styles.css**: Estilos del login
  - **user.html**: Interfaz principal del chat
  - **user.js**: Lógica del chat (mensajes, usuarios, comandos)
  - **user.css**: Estilos del chat de usuario

## Flujo General
