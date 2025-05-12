# Tienda Online Productos electrónicos

 En esta wiki encontrarás una descripción del funcionamiento del servidor HTTP implementado para servir distintos archivos con un mapeo de tipos MIME.


## Índice

- [Descripción General](#descripción-general)
  - [Servidor web](#servidor-web)
- [Requerimientos](#requerimientos)
- [Ejecución del Servidor](#ejecución-del-servidor)
  - [Proceso de cierre del servidor](#proceso-de-cierre-del-servidor)
- [Documentación técnica](#documentación-técnica)
  - [Estructura del Proyecto](#estructura-del-proyecto)
- [Mejoras](#mejoras)


## Descripción General
 Esta práctica consiste en crear un aplicacion web de una tienda online, el servidor HTTP servirá archivos estáticos que se encuentran en el repositorio. La página principal se completa dinámicamente, de esta manera se deberían añadir tanto el nombre del producto como su descripción en el fichero script.js

 El repositorio del proyecto incluye tanto el servidor web (back-end) como la interfaz que se muestra al usuario (front-end).


### Servidor web
 El servidor web se ha implementado en **Node.js** y utiliza el framework de Express. Este servidor HTTP:
  1. Sirve archivos estáticos (HTML, CSS, JS, imágenes) desde la carpeta 'public'.
  2. Maneja rutas dinámicas de los productos de la tienda.
  3. Incluye un sistema de manejo de errores para rutas no encontradas.
  4. Mapeo de tipos MIME para garantizar que los archivos se sirvan con el tipo correcto.


## Requerimientos
1. **Node.js**: Necesario tener instalado Node.js (versión recomendada: v22.14.0 o superior) [Descarga Node.js](https://nodejs.org/es/download)  
Puedes ver la versión de Node.js en tu máquina mediante el siguiente comando en el terminal: 
```bash
node -v
```
2. Puedes instalar un IDE para ver el proyecto, se ha utilizado y se recomienda [Visual Studio Code](https://code.visualstudio.com/download). Esto es una herramienta prescindible para ejecutar el proyecto.  

**Compatible con todos los sistemas operativos mientras se tenga instalado node.js**

## Ejecución del Servidor
Una vez instaladas las herramientas necesarias, puedes ejecutar el **servidor web** y así visualizar la tienda online
1. Abre una terminal y desde la linea de comandos puedes clonar el repositorio mediante lo siguiente
```bash
git clone https://github.com/mfernandezn2021/LTAW-Practicas.git
```
Después, accede a la ubicación donde tengas los archivos del repositorio hasta la carpeta P1. Y en la carpeta P1 ejecuta lo siguiente:
```bash
node tienda.js
```
  
Al ejecutar esto podrás ver en el terminal que el servidor HTTP está funcionando y se muestra una URL.
- Para acceder a la tienda online tienes dos opciones: 
  - Pinchar en la URL que se observa en el terminal
  - Abrir el navegador y en la barra de busqueda escribe lo siguiente ```https://localhost:2000/```
Con estos pasos deberías poder ver la página principal de la tienda online.

### Proceso de cierre del servidor
Para cerrar el servidor HTTP, se debe presionar ```Ctrl + C```


## Documentación técnica
Este proyecto consiste en el desarrollo de una tienda online, con un servidor HTTP que maneje solicitudes y sirva los archivos que se encuentran en memoria, también puede generar una página de error personalizada si es que algún recurso solicitado no está disponible.

### Estructura del Proyecto
```
P1/                              # Carpeta de la Práctica 1
├── tienda.js                    # Servidor web en Node.js
├── public/                      # Archivos estáticos
│   │── index.html               # Página principal de la tienda
│   │── producto1.html           # Producto 1
│   │── producto2.html           # Producto 2
│   │── producto3.html           # Producto 3
│   │── css/                     # Carpeta de hojas de estilo
│   │   │── styles.css           # Hoja de estilos CSS 
│   │── img/                     # Carpeta de imágenes
│   └── js/                      # Carpeta de script JavaScript
│       └── script.js            # Código JavaScript con funcionalidades
```
## Mejoras
* Se ha aplicado una organización por carpetas para que haya una navegacion más intuitiva por el sistema de archivos
* Utilización de un favicon



## 📚 **Licencia**

Este proyecto está licenciado bajo **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA)**.

[LTAW-Practicas](https://github.com/mfernandezn2021/LTAW-Practicas)© 2025 by [Mario Fernández Navarro](https://github.com/mfernandezn2021) is licensed under **Creative Commons Attribution-NoDerivatives 4.0 International**

![Licencia](https://github.com/mfernandezn2021/LTAW-Practicas/blob/main/P0/wiki/Logo-cc-by-sa.svg)