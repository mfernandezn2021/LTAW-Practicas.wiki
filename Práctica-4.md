# Chat con Electron y Panel de Administración

Este proyecto implementa un chat multiusuario en tiempo real, con una interfaz de administración desarrollada en Electron. El panel de administración muestra información relevante del servidor, usuarios conectados, mensajes en tiempo real y un código QR para facilitar el acceso al chat desde otros dispositivos.


# Índice de la Wiki

1. [Descripción General](#descripción-general)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Descripción de los Componentes](#descripción-de-los-componentes)
4. [Instalación y Ejecución](#instalación-y-ejecución)
5. [Tecnologías Utilizadas](#tecnologías-utilizadas)
6. [Posibles Mejoras](#posibles-mejoras)


## Descripción General

> **Chat multiusuario en tiempo real**  
> Aplicación de escritorio multiplataforma desarrollada con Electron, que integra un servidor de chat (Node.js + Express + Socket.io) y un panel de administración visual para monitorear y gestionar la actividad del chat.  
>  
> El panel de administración permite visualizar información del sistema, usuarios conectados, mensajes en tiempo real y facilita el acceso al chat mediante un código QR. También se tiene un botón para realizar el envío de mensajes de prueba.


## Estructura del proyecto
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


## Instalación y Ejecución

### ⚡ Requisitos Previos

- [Node.js](https://nodejs.org/) (recomendado LTS)
- npm (gestor de paquetes de Node.js)

### 🛠️ Instalación

1. **Clona el repositorio:**
```bash
git clone https://github.com/mfernandezn2021/LTAW-Practicas.git
cd P4
```
2. **Instala las dependencias:**
```bash
npm install
```
3. **(OPCIONAL) Instala Electron de otra manera si no se instaló automaticamente**
```bash
npm install electron --save-dev
```

### 🚀 Ejecución

- **Desde npm:** ```bash npm start```
Debes asegurarte que tu `package.json` contenga lo siguiente:
```
"scripts":{
"start":"electron ."
}
```

 * El panel de administración se abrirá automáticamente y el servidor de chat quedará disponible para conexiones desde otros dispositivos en la red local.

## Tecnologías Utilizadas

| Tecnología   | Descripción                                                                                  |
|--------------|---------------------------------------------------------------------------------------------|
| **Electron** | Framework para crear aplicaciones de escritorio multiplataforma con HTML, CSS y JavaScript. |
| **Node.js**  | Entorno de ejecución para JavaScript en el servidor.                                        |
| **Express**  | Framework minimalista para servidores HTTP con Node.js.                                      |
| **Socket.io**| Comunicación en tiempo real basada en WebSockets.                                           |
| **HTML/CSS/JS** | Lenguajes estándar para el desarrollo de interfaces web.                                 |


## Posibles Mejoras

- 🔒 **Autenticación avanzada:** Soporte para contraseñas o login social (Google, GitHub, etc.).
- 💾 **Persistencia de mensajes:** Almacenamiento en base de datos (MongoDB, SQLite, etc.).
- 📎 **Envío de archivos:** Permitir compartir imágenes y documentos.
- 🔔 **Notificaciones push:** Avisos de nuevos mensajes en escritorio.
- 🌐 **Soporte multilingüe:** Interfaz disponible en varios idiomas.
- 🛡️ **Herramientas de administración:** Expulsión/bloqueo de usuarios, reportes y estadísticas.
- 📱 **Optimización móvil:** Mejorar la experiencia en dispositivos móviles.
- 🔗 **Integración con APIs externas:** Conexión con sistemas CRM, bots, etc.



## 📚 **Licencia**

Este proyecto está licenciado bajo **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA)**.

[LTAW-Practicas](https://github.com/mfernandezn2021/LTAW-Practicas)© 2025 by [Mario Fernández Navarro](https://github.com/mfernandezn2021) is licensed under **Creative Commons Attribution-NoDerivatives 4.0 International**

![Licencia](https://github.com/mfernandezn2021/LTAW-Practicas/blob/main/P0/wiki/Logo-cc-by-sa.svg)
