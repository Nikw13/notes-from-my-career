# Guion de Presentación — NovaMart

  

---

  

## 1. Introducción

  

> **Pregunta:** ¿Qué es NovaMart?

>

> **Respuesta:** NovaMart es una solución integral de comercio electrónico desarrollada con ASP.NET Web API en el back-end y HTML, CSS y JavaScript vanilla en el front-end. Está diseñada para tres tipos de usuarios: **clientes** que compran productos, **administradores** que gestionan todo el sistema, y **empleados** que apoyan en la operación con permisos de solo lectura más algunas funciones específicas como agregar stock y gestionar imágenes.

  

---

  

## 2. Front-End — Flujo del Cliente

  

> *(Abrir el navegador en `front-end/users/cliente/cliente-catalogo.html`)*

  

**Escena 1 — Catálogo de productos**

- Acá tenemos el catálogo, donde se ven todos los productos traídos desde la API.

- Cada producto tiene nombre, precio, categoría y una imagen real desde la base de datos.

- El grid se adapta a dispositivos móviles.

- Si hacemos clic en un producto...

  

**Escena 2 — Detalle del producto** *(navegar a `cliente-detalle-producto.html`)*

- ...vemos la información completa: descripción, precio, stock disponible.

- Podemos seleccionar cantidad y agregar al carrito.

  

**Escena 3 — Carrito de compras** *(navegar a `cliente-carrito.html`)*

- Acá se acumulan los productos que vamos agregando.

- Se puede modificar la cantidad o eliminar items.

- Al hacer clic en "Proceder al pago", si no has iniciado sesión, te redirige al login.

  

**Escena 4 — Registro e inicio de sesión** *(navegar a `cliente-registro.html` y `cliente-login.html`)*

- El registro solicita nombres, apellidos, email, teléfono y contraseña.

- La contraseña se hashea con SHA-256 antes de enviarse al servidor, por lo que nunca viaja en texto plano.

- El login verifica credenciales contra la API y guarda la sesión en `localStorage`.

  

**Escena 5 — Perfil del cliente** *(navegar a `cliente-perfil.html`)*

- Una vez logueado, el cliente puede ver y editar sus datos personales.

- También puede cambiar su contraseña, siempre solicitando la contraseña actual por seguridad.

  

**Escena 6 — Checkout y pedidos** *(navegar a `cliente-checkout.html` y `cliente-mis-pedidos.html`)*

- El checkout captura dirección de envío y procesa el pago.

- En "Mis pedidos" el cliente consulta el historial de sus compras y su estado.

  

---

  

## 3. Front-End — Panel de Administración

  

> *(Abrir `front-end/users/admin/admin-login.html`, iniciar sesión con `admin@novamart.com` / `admin123`)*

  

**Escena 7 — Login de administradores**

- El login detecta automáticamente si el usuario es **Admin** o **Empleado** y redirige al panel correspondiente.

- Si es Admin, va al dashboard de administración.

  

**Escena 8 — Dashboard** *(mostrar `admin-dashboard.html`)*

- Resumen con tarjetas de clientes, productos, pedidos, ingresos totales.

- Todos los datos se cargan en tiempo real desde la API.

  

**Escena 9 — CRUD de productos** *(navegar a `admin-productos.html`)*

- Tabla paginada con 50 registros por página.

- Botones de búsqueda, crear, editar y eliminar.

- Los botones de acción solo aparecen si el rol es Admin; si es Empleado, se muestra "Solo lectura".

- Al hacer clic en una página, la vista vuelve al inicio automáticamente.

  

**Escena 10 — Gestión de imágenes** *(navegar a `admin-imagenes-producto.html`)*

- Cada producto puede tener múltiples imágenes.

- Se pueden agregar y eliminar imágenes desde este panel.

  

**Escena 11 — Pedidos, facturas, pagos, envíos**

- *(Mostrar rápidamente `admin-pedidos.html`, `admin-facturas.html`, `admin-pagos.html`, `admin-envios.html`)*

- Todos los paneles siguen el mismo patrón: tabla paginada, búsqueda, CRUD para admin, solo lectura para empleado.

  

**Escena 12 — Clientes, reseñas, geografía**

- *(Mostrar `admin-clientes.html`, `admin-resenas.html`, `admin-departamentos.html`, `admin-ciudades.html`, `admin-codigos-postales.html`)*

- Gestión completa de todas las entidades del sistema.

  

**Escena 13 — Cierre de sesión**

- Al cerrar sesión se limpia `sessionStorage` y se redirige al login.

  

---

  

## 4. Front-End — Panel de Empleado

  

> *(Ir a `front-end/users/admin/admin-login.html`, iniciar sesión con `empleado@novamart.com` / `empleado123`)*

  

**Escena 14 — Dashboard del empleado**

- El empleado ve su propio dashboard con las mismas tarjetas resumen.

  

**Escena 15 — Funcionalidad de solo lectura**

- *(Navegar por `empleado-productos.html`, `empleado-clientes.html`, etc.)*

- Todos los paneles del empleado son réplicas exactas de los de administración, pero sin botones de crear, editar ni eliminar.

- No existe ninguna clase CSS `admin-only` en las páginas del empleado, por lo que es imposible que vean funcionalidad administrativa aunque se manipule el DOM.

  

**Escena 16 — Excepciones: Stock e imágenes**

- *(Mostrar `empleado-productos.html` y hacer clic en "Stock")*

- El empleado sí puede agregar stock a los productos.

- *(Mostrar `empleado-editar-imagenes.html`)*

- También puede agregar y eliminar imágenes de productos.

- Estas dos funciones son las únicas operaciones de escritura permitidas para el empleado.

  

---

  

## 5. Back-End — Arquitectura

  

> *(Mostrar Visual Studio con el proyecto `proyecto_api_grado`)*

  

**Escena 17 — Estructura del proyecto**

- El back-end es una **ASP.NET Web API** en C#.

- Estructura: `Controllers/`, `Models/`, `Data/`.

  

**Escena 18 — Controladores**

- *(Abrir `Controllers/ClienteController.cs`)*

- Cada entidad tiene un controlador con endpoints REST: `GET`, `POST`, `PUT`, `DELETE`.

- Los endpoints aceptan y devuelven JSON.

  

**Escena 19 — Modelos**

- *(Abrir `Models/Cliente.cs`)*

- Los modelos reflejan las tablas de la base de datos.

- Se usa `ShouldSerialize` para ocultar campos sensibles como la contraseña en las respuestas.

  

**Escena 20 — Capa de datos**

- *(Abrir `Data/ClienteData.cs`)*

- Todos los accesos a base de datos se hacen mediante **procedimientos almacenados** con **parámetros SQL** para prevenir inyección SQL.

- Cada método ejecuta su SP, lee el `SqlDataReader` y construye la lista de objetos.

  

**Escena 21 — Seguridad: SHA-256**

- *(Mostrar el flujo)*

- La contraseña se hashea en el front-end con `sha256()` antes de enviarse.

- En el servidor, se hashea nuevamente con `Sha256()` antes de almacenarse.

- Esto significa que la BD almacena un **doble hash**, y la contraseña en texto plano **nunca** viaja por la red ni se almacena.

  

**Escena 22 — Base de datos**

- *(Abrir SSMS con la BD)*

- Base de datos SQL Server con 15 tablas.

- Los scripts de arquitectura y semillas están en `back-end/db-architecture/`.

- Incluye datos de prueba para más de 150 clientes, 100 productos, 200 pedidos, etc.

  

---

  

## 6. Cierre

  

**Escena 23 — Resumen**

> NovaMart demuestra un flujo completo de comercio electrónico:

> - **Cliente:** catálogo, carrito, compras, perfil.

> - **Admin:** gestión total del sistema con CRUD en todas las entidades.

> - **Empleado:** acceso de solo lectura con excepciones controladas para stock e imágenes.

> - **Seguridad:** doble hash SHA-256, parámetros SQL, validación en front-end y back-end, control de acceso por roles.

>

> Todo el código fuente está disponible en el repositorio del proyecto.