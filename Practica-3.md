# Práctica 3: Chat

# Índice
* [Especificaciones](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L9:-Practica-3_1#práctica-3-especifiaciones)

* [Manual de Usuario](#Manual-de-Usuario)
  * [Requisitos](#Requisitos)
  * [¿Cómo poner en marcha el proyecto?](#cómo-poner-en-marcha-el-proyecto)
  * [Acceso al Chat](#acceso-al-chat)
  * [Uso del chat](#uso-del-chat)
  * [Cierre del servidor](#cierre-del-servidor)

* [Documentación Técnica](#Documentación-Técnica)
  * [Estructura del Proyecto](#estructura-del-proyecto)
  * [Tecnologías Utilizadas](#tecnologías-utilizadas)
  * [Página Principal](#página-principal)
  * [Interfaz del Chat](#interfaz-del-chat)
  * [Flujo de Uso](#flujo-de-uso)

* [Mejoras](#mejoras)
* [Licencia](#Licencia)

---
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

  3. Si es la primera vez, instala dependencias con `npm install`.
  4. Ejecuta `node server.js`.

- **Terminal con NPM:**
  1. Abre una terminal en `P3`.
  2. Instala dependencias con `npm install` (si es necesario).
  3. Ejecuta `npm start`.


## Acceso al Chat

- Abre tu navegador y entra en `http://localhost:8000/` (o haz clic en la URL que aparece en la terminal).

## Uso del chat

- Ingresa un nombre de usuario único.
- Accede al chat general o inicia chats privados con otros usuarios conectados.
- Los mensajes se envían y reciben en tiempo real (WebSocket).
- Puedes cerrar sesión desde la interfaz.

## Cierre del servidor

- En terminal: pulsa `Ctrl + C`.
- En VS Code: pulsa el botón de stop (■) en la terminal integrada.

---

# Documentación Técnica

## Estructura del Proyecto










## 📚 **Licencia**

Este proyecto está licenciado bajo **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA)**.

[LTAW-Practicas](https://github.com/mfernandezn2021/LTAW-Practicas)© 2025 by [Mario Fernández Navarro](https://github.com/mfernandezn2021) is licensed under **Creative Commons Attribution-NoDerivatives 4.0 International**

[![Licencia](https://github.com/mfernandezn2021/LTAW-Practicas/blob/main/P0/wiki/by-nd.png)](https://creativecommons.org/licenses/by-sa/4.0/)