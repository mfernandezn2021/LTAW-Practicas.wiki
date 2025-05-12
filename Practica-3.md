# Práctica 3: Chat
Con esta práctica se pretende programar una aplicación Web de chat utilizando websockets a través de la biblioteca Socket.io

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L9:-Practica-3_1#práctica-3-especifiaciones)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requisitos](#Requisitos)
  * [¿Cómo poner en marcha el proyecto?](#cómo-poner-en-marcha-el-proyecto)
  * [Acceso al Chat](#acceso-al-chat)
  * [Uso del chat](#uso-del-chat)
  * [Comandos Disponibles](#comandos-disponibles)
  * [Cierre del servidor](#cierre-del-servidor)

* [Documentacióhttps://github.com/mfernandezn2021/LTAW-Practicas/wiki/_newn Técnica](#Documentación-Técnica)
  * [Estructura del Proyecto](#estructura-del-proyecto)
  * [Tecnologías Utilizadas](#tecnologías-utilizadas)
  * [Página Principal](#página-principal)
  * [Interfaz del Chat](#interfaz-del-chat)
  * [Flujo de Uso](#flujo-de-uso)

* [Mejoras implementadas](#mejoras-implementadas)
* [Posibles mejoras](#posibles-mejoras)
* [Licencia](#Licencia)


# Manual de Usuario

## Requisitos
- Tener instalado Node.js (recomendado versión 14 o superior). Para este proyecto se ha utilizado la versión **v.22.14.0**
- Acceso a la carpeta `P3` del proyecto (descargada o clonada desde el repositorio).
  Para clonar el repositorio haz lo siguiente: 
```bash
git clone https://github.com/mfernandezn2021/LTAW-Practicas.git
```
## ¿Cómo poner en marcha el proyecto?
Puedes ejecutar el chat de dos formas:

- **Terminal con Node.js:**
  1. Abre un terminal mediante `ctrl + alt + t`
  2. Accede a la carpeta con lo siguiente:
```bash
cd LTAW-Practicas/P3/
``` 
  3. Si es la primera vez, instala **dependencias** que necesites con `npm install`.

> [!WARNING]  
> Si es la **primera** vez **arrancando** el proyecto es **necesario instalar** todas las [**dependencias**](#dependencias). Para instalar estas dependencias debes utilizar `npm install <dependencia>`

  4. Ejecuta en el terminal lo siguiente: 
```bash
node server.js
```

- **Terminal con NPM:**
  1. Abre una terminal en `P3`.
  2. Instala dependencias con `npm install` (si es necesario).
  3. Ejecuta `npm start`.


## Acceso al Chat
Una vez instaladas las dependencias y ejecutado el último paso de las dos formas que tenemos de poner en marcha el proyecto, se hará lo siguiente. 
- Abre tu navegador y entra en `http://localhost:8000/` (o haz clic en la URL que aparece en la terminal).

> [!WARNING]
> En caso de que haya un error con el puerto puedes cambiarlo en el fichero `server.js`. En caso de que salga algún otro error como (module not found), entonces verifica que se hayan instalado las dependencias correctamente. Probablemente tengas que ejecutar el comando con `npm install <dependenciaQueHaDadoError>`

## Uso del chat
- Ingresa un nombre de usuario único. El que quieras, no hay restricción alguna, simplemente que no exista el nombre de usuario desde que se ha ejecutado.
- Accede al chat general o inicia chats privados con otros usuarios conectados. Verás que los usuarios conectados aparecen en la columna ubicada en la parte de la izquierda de la pantalla.
- Los mensajes se envían y reciben en tiempo real (WebSocket).
- Puedes cerrar sesión cerrando la pestaña del navegador.

### Comandos Disponibles
- `/help`: Muestra todos los comandos.
- `/list`: Muestra los usuarios conectados.
- `/hello`: Recibe un saludo del servidor.
- `/date`: Muestra la fecha y hora actuales.

## Cierre del servidor
- En terminal: pulsa `Ctrl + C`.

# Documentación Técnica

## Estructura del Proyecto
```
P3/
server.js # Servidor principal
└── public/
├── favicon.ico       # Icono página web
├── index.html        # Página de inicio
├── user.html         # Interfaz del chat
├── styles.css        # Estilos página principal
├── user.css          # Estilos del chat
├── script.js         # Funcionalidad inicio de sesión (página de inicio)
└── user.js           # Funcionalidad del chat
```


## Tecnologías Utilizadas
 Para la parte **Backend** se ha utilizado lo siguiente: Node.js, Express, Socket.io, fs, path, colors.
 Para la parte **Frontend** se ha utilizado: HTML, CSS, JavaScript.

## Página Principal
- Permite ingresar y validar un nombre de usuario único.
- Redirige al chat tras el registro (haz click en el botón o presiona la tecla de **enter**.

## Interfaz del Chat
- Barra lateral: lista de usuarios conectados, chat general para comunicación grupal y chats privados.
- Área principal: mensajes y entrada de texto.

## Flujo de Uso
1. Acceso a la página principal y registro de usuario.
2. Redirección al chat e inicio de sesión.
3. Envío/recepción de mensajes en tiempo real, ya sea por chat general o por chat privado.
4. Posibilidad de chats privados.

# Mejoras implementadas
- Mejorar la gestión de usuarios y la persistencia de mensajes.
- Añadir autenticación y cifrado de mensajes.
- Mejorar la interfaz y experiencia de usuario.

## Posibles mejoras
 * Añadir sonido a modo de notificación, algo se encuentra comentado en el código para que sea algo más orientativo.
 * Número de mensajes no leídos.
 * Añadir boton de cierre de sesión y vuelta a página principal.


## 📚 **Licencia**

Este proyecto está licenciado bajo **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA)**.

[LTAW-Practicas](https://github.com/mfernandezn2021/LTAW-Practicas)© 2025 by [Mario Fernández Navarro](https://github.com/mfernandezn2021) is licensed under **Creative Commons Attribution-NoDerivatives 4.0 International**

[![Licencia](https://github.com/mfernandezn2021/LTAW-Practicas/blob/main/P0/wiki/by-nd.png)](https://creativecommons.org/licenses/by-sa/4.0/)