# 🛒 Tienda Online de Electrónica — Wiki

## Índice

1. [Descripción General](#descripción-general)
2. [Estructura del Proyecto](#estructura-del-proyecto)
3. [Instalación y Ejecución](#instalación-y-ejecución)
4. [Funcionamiento](#funcionamiento)
    - [Página principal](#página-principal)
    - [Carrito de compras](#carrito-de-compras)
    - [Procesar pedido](#procesar-pedido)
    - [Login](#login)
    - [Búsqueda de productos](#búsqueda-de-productos)
5. [Gestión de Productos y Pedidos](#gestión-de-productos-y-pedidos)
6. [Personalización y Estilos](#personalización-y-estilos)
7. [Notas de Seguridad](#notas-de-seguridad)
8. [Extensiones y Mejoras](#extensiones-y-mejoras)

---

## 1. Descripción General

Este proyecto es una **tienda online de electrónica** desarrollada en Node.js puro, HTML, CSS y JavaScript. Permite a los usuarios navegar productos, añadirlos al carrito, realizar pedidos y gestionar el stock automáticamente.

---

## 2. Estructura del Proyecto
```
P2/
├── tienda.js                # Servidor Node.js
├── public/
│   ├── index.html           # Página principal
│   ├── carrito.html         # Carrito de compras
│   ├── procesar-pedido.html # Confirmación y pago del pedido
│   ├── login.html           # Login de usuario
│   ├── producto1.html       # Página de producto individual
│   ├── producto2.html
│   ├── producto3.html
│   ├── tienda.json          # Base de datos de productos, usuarios y pedidos
│   ├── css/
│   │   └── styles.css       # Estilos principales
│   ├── js/
│   │   ├── script.js        # Lógica de la tienda y buscador
│   │   ├── carrito.js       # Lógica del carrito
│   │   ├── procesar-pedido.js # Lógica de confirmación de pedido
│   │   └── login.js         # Lógica de login
│   └── img/
│       ├── producto1.jpg
│       ├── producto2.jpg
│       ├── producto3.jpg
│       └── favicon.ico
└── README.md
```

---

## 3. Instalación y Ejecución

1. **Requisitos:**  
   - Node.js instalado (versión 12+)
   - Navegador web moderno (preferiblemente Chrome)

2. **Instalación:**  
   No requiere dependencias externas.

3. **Ejecución:**  
   Desde la carpeta `P2`, ejecuta:
   ```bash
   node tienda.js
   ```

---

## 4. Funcionamiento

### Página principal

- Muestra todos los productos disponibles.
- Incluye un **buscador con autocompletado** (desde la primera letra).
- Cada producto tiene botón para añadir al carrito, siempre desde la pagina principal.

### Carrito de compras

- Accesible desde el menú superior.
- Muestra productos añadidos, cantidades, precios y total.
- Permite eliminar productos individualmente.
- Botón para **finalizar compra**.

### Procesar pedido

- Muestra resumen del carrito y total.
- Solicita dirección de envío y número de tarjeta.
- Al confirmar, guarda el pedido y descuenta el stock de cada producto según la cantidad.
- Muestra mensaje de éxito y vacía el carrito.
- Vuelta a página principal

### Login

- Permite iniciar sesión con nombre de usuario.
- El usuario debe estar logueado para añadir productos al carrito.

### Búsqueda de productos

- Caja de búsqueda en la página principal.
- Sugerencias automáticas a partir de la primera letra.
- Al seleccionar o buscar, redirige a la página del producto si existe.

---

## 5. Gestión de Productos y Pedidos

### Base de datos: `tienda.json`

- **Productos:**  
  Cada producto tiene nombre, descripción, precio y stock.
- **Pedidos:**  
  Cada pedido almacena dirección, tarjeta, productos (con cantidad), total y fecha.
- **Usuarios:**  
  (Opcional) Lista de usuarios registrados.
**NOTA IMPORTANTE: Se debe iniciar sesión con uno de los dos usuarios registrados (root / usuario1).**
** Si se introduce otro nombre de usuario no se podrá iniciar sesión**

### Stock

- Al procesar un pedido, el stock de cada producto se descuenta según la cantidad comprada.
- Si el stock llega a 0, el producto no puede ser añadido al carrito.

---

## 6. Personalización y Estilos

- Todos los estilos están en `public/css/styles.css`.
- Paleta de colores elegante y formal (tonos azulados y dorados).
- Botones y elementos interactivos con transiciones suaves.

---

## 7. Notas de Seguridad

* **No se almacena la tarjeta de forma segura** (solo para pruebas).
* No hay autenticación real ni cifrado.
**¡OJO!** Se recomienda no usar en producción sin añadir medidas de seguridad.

---

## 8. Posibles mejoras

1. Añadir autenticación real y cifrado de datos sensibles.
2. Panel de administración para gestionar productos y pedidos.
3. Mejorar la gestión de usuarios y roles.
4. Integrar pasarela de pago real.

---

## 9. Créditos

Desarrollado por [Mario Fernández Navarro].  
Curso: LTAW - Prácticas.



## 📚 **Licencia**

Este proyecto está licenciado bajo **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA)**.

[LTAW-Practicas](https://github.com/mfernandezn2021/LTAW-Practicas)© 2025 by [Mario Fernández Navarro](https://github.com/mfernandezn2021) is licensed under **Creative Commons Attribution-NoDerivatives 4.0 International**

![Licencia](https://github.com/mfernandezn2021/LTAW-Practicas/blob/main/P0/wiki/Logo-cc-by-sa.svg)