# Práctica 1: Tienda Online Productos electrónicos

 En esta wiki encontrarás una descripción del funcionamiento del servidor HTTP implementado para servir distintos archivos con un mapeo de tipos MIME.

## Índice

- [Especificaciones](#especificaciones)
  - [Servidor web](#servidor-web)
- [Manual de Usuario](#manual-de-usuario)
- [Documentación Técnica](#documentación-técnica)
- [Mejoras](#mejoras)
- [Licencia](#licencia)


## Especificaciones
 Esta práctica consiste en crear un aplicacion web de una tienda online, el servidor HTTP servirá archivos estáticos que se encuentran en el repositorio. La página principal se completa dinámicamente, de esta manera se deberían añadir tanto el nombre del producto como su descripción en el fichero script.js

 El repositorio del proyecto incluye tanto el servidor web (back-end) como la interfaz que se muestra al usuario (front-end).


### Servidor web
 El servidor web se ha implementado en **Node.js** y utiliza el framework de Express. Este servidor HTTP:
  1. Sirve archivos estáticos (HTML, CSS, JS, imágenes) desde la carpeta 'public'.
  2. Maneja rutas dinámicas de los productos de la tienda.
  3. Incluye un sistema de manejo de errores para rutas no encontradas.
  4. Mapeo de tipos MIME para garantizar que los archivos se sirvan con el tipo correcto.





