# MANUAL DE USUARIO

## Sistema de Comercio Electrónico (Tienda Online)

---

**Proyecto:** Tienda Online - Plataforma de E-Commerce  
**Nombre del Manual:** Manual de Usuario del Sistema de Comercio Electrónico  
**Fecha:** Mayo 2026  
**Versión del Sistema:** 1.0  

---

## TABLA DE CONTENIDO

1. [INTRODUCCIÓN](#1-introducción)
2. [DESCRIPCIÓN GENERAL DEL SISTEMA](#2-descripción-general-del-sistema)
3. [REQUISITOS DE USO](#3-requisitos-de-uso)
4. [INSTRUCCIONES DE INGRESO](#4-instrucciones-de-ingreso)
5. [GUÍA DE USO DEL SISTEMA - MÓDULO CLIENTE](#5-guía-de-uso-del-sistema---módulo-cliente)
6. [GUÍA DE USO DEL SISTEMA - MÓDULO ADMINISTRADOR](#6-guía-de-uso-del-sistema---módulo-administrador)
7. [INSTRUCCIONES DE REGISTRO Y CONSULTA](#7-instrucciones-de-registro-y-consulta)
8. [FLUJOS DE TRABAJO](#8-flujos-de-trabajo)
9. [CONCLUSIONES](#9-conclusiones)
10. [REFERENCIAS](#10-referencias)

---

## 1. INTRODUCCIÓN

### 1.1 Descripción General del Sistema

El presente sistema constituye una plataforma de comercio electrónico (e-commerce) desarrollada para gestionar de manera integral las operaciones de una tienda en línea. El software permite la gestión completa del catálogo de productos, la administración de pedidos, el control de inventario, la gestión de clientes, el procesamiento de pagos, el seguimiento de envíos y la generación de facturas.

El sistema está diseñado con una arquitectura cliente-servidor que separa las responsabilidades entre un frontend basado en HTML, CSS y JavaScript, y un backend implementado como una API RESTful utilizando la tecnología ASP.NET Web API de Microsoft. La comunicación entre ambas partes se realiza mediante servicios web JSON sobre el protocolo HTTPS.

### 1.2 Objetivo del Software

El objetivo principal de este sistema es proporcionar una solución tecnológica completa para la gestión de una tienda en línea, permitiendo a los clientes navegar por el catálogo de productos, realizar compras en línea, gestionar sus perfiles y realizar seguimiento de sus pedidos. Simultáneamente, proporciona al administrador de la tienda herramientas suficientes para gestionar el inventario, procesar pedidos, administrar clientes y generar reportes de venta.

### 1.3 Alcance del Manual

Este manual abarca todas las funcionalidades disponibles en el sistema para los dos roles de usuario definidos: el **cliente** (usuario final que realiza compras) y el **administrador** (usuario que gestiona la tienda). El documento describe los procedimientos para el acceso al sistema, la navegación entre módulos, la gestión de datos, los flujos de trabajo principales y las validaciones implementadas.

---

## 2. DESCRIPCIÓN GENERAL DEL SISTEMA

### 2.1 Tecnologías Utilizadas

El sistema está construido utilizando las siguientes tecnologías y herramientas:

**Frontend (Interfaz de Usuario):**
- **HTML5:** Lenguaje de marcado para la estructura de las páginas web.
- **CSS3 con Bootstrap 5.3:** Framework de estilos para el diseño responsivo y componentes visuales.
- **JavaScript (ES6):** Lenguaje de programación del lado del cliente para la lógica de interacción.
- **Tailwind CSS:** Framework de estilos alternativo utilizado en algunas páginas del sistema.

**Backend (Lógica del Servidor):**
- **ASP.NET Web API:** Framework de Microsoft para la creación de servicios RESTful.
- **C# (.NET Framework):** Lenguaje de programación del lado del servidor.
- **IIS (Internet Information Services):** Servidor web para el despliegue de la API.

**Base de Datos:**
- **SQL Server:** Sistema gestor de bases de datos relacional (no incluido en el repositorio, debe configurarse externamente).

### 2.2 Arquitectura del Sistema

El sistema sigue una arquitectura de tres capas:

1. **Capa de Presentación (Frontend):** Compuesta por páginas HTML con JavaScript embebido que se ejecutan en el navegador del usuario. Esta capa consume los servicios de la API mediantefetch` para actualizar la interfaz dinámicamente.

2. **Capa de Lógica de Negocio (Backend):** Implementada mediante controladores ASP.NET Web API que procesan las solicitudes de los clientes, ejecutan la lógica de negocio y gestionan el acceso a los datos.

3. **Capa de Datos:** Compuesta por clases Data Access (DAO) que interactúan con la base de datos SQL Server para realizar operaciones CRUD (Create, Read, Update, Delete) sobre las entidades del sistema.

### 2.3 Tipo de Aplicación

El sistema es una **aplicación web de comercio electrónico** que opera en dos modalidades:
- **Aplicación web tradicional:** Acceso mediante navegador web en cualquier dispositivo con conexión a Internet.
- **Arquitectura SPA (Single Page Application) parcial:** Algunas páginas permiten interacción sin recarga completa, mejorando la experiencia del usuario.

### 2.4 Entidades del Sistema

El sistema gestiona las siguientes entidades principales:

| Entidad | Descripción |
|---------|-------------|
| **Cliente** | Usuarios registrados que pueden realizar compras en la tienda. |
| **Producto** | Artículos disponibles para la venta con nombre, precio, stock y descripción. |
| **Categoría** | Clasificación de productos para organizar el catálogo. |
| **Pedido** | Solicitud de compra realizada por un cliente, contiene detalles de productos. |
| **DetallePedido** | Línea individual dentro de un pedido que especifica producto, cantidad y precio. |
| **Factura** | Documento fiscal generado a partir de un pedido con totales e impuestos. |
| **Pago** | Registro del pago realizado asociado a una factura. |
| **Envío** | Información de logística y seguimiento del pedido. |
| **DirecciónCliente** | Direcciones de envío registradas por los clientes. |
| **Reseña** | Comentarios y calificaciones de productos realizados por clientes. |

---

## 3. REQUISITOS DE USO

### 3.1 Navegadores Recomendados

El sistema está diseñado para funcionar correctamente en los siguientes navegadores web:

- **Google Chrome** (versión 90 o superior)
- **Mozilla Firefox** (versión 88 o superior)
- **Microsoft Edge** (versión 90 o superior)
- **Safari** (versión 14 o superior)

Se recomienda utilizar la versión más reciente del navegador para garantizar la compatibilidad completa con todas las funcionalidades del sistema.

### 3.2 Requisitos del Sistema

**Para el cliente:**
- Conexión a Internet estable.
- Navegador web moderno con soporte para JavaScript y cookies habilitadas.
- Resolución de pantalla mínima de 1024x768 píxeles (recomendado 1280x720 o superior).

**Para el servidor (configuración del administrador):**
- IIS 7.0 o superior.
- .NET Framework 4.5 o superior.
- SQL Server 2012 o superior.
- Configuración de certificados SSL para HTTPS.

### 3.3 Configuración Necesaria

Para el correcto funcionamiento del sistema, se requiere:

1. **Configuración de la API:** El backend debe estar desplegado y accesible en la URL configurada (por defecto `https://localhost:44362/api`).

2. **Configuración de CORS:** El sistema debe tener habilitado Cross-Origin Resource Sharing (CORS) para permitir las peticiones desde el frontend.

3. **Base de datos:** La base de datos SQL Server debe estar configurada con las tablas del esquema del sistema.

**Nota importante:** La URL de la API está hardcodeada en el código JavaScript de las páginas. Si el servidor se muda a otra URL, debe actualizarse en todos los archivos HTML.

---

## 4. INSTRUCCIONES DE INGRESO

### 4.1 Acceso al Sistema

#### 4.1.1 Acceso como Cliente

1. Abra el navegador web y navegue a la página principal de la tienda (`new-front-end/usuario/index.html`).
2. En la barra de navegación superior, haga clic en el botón **"Login"**.
3. Se mostrará la página de autenticación con dos pestañas: "Login" y "Registrarse".

#### 4.1.2 Acceso como Administrador

1. Navegue a la página de administración (`new-front-end/admin/index.html`).
2. El panel de administración no requiere autenticación en la versión actual del sistema, aunque en un entorno de producción debería implementarse un sistema de login seguro.

### 4.2 Roles de Usuario

El sistema define dos roles principales:

| Rol | Descripción | Acceso |
|-----|-------------|--------|
| **Cliente** | Usuario final que compra productos | Panel de tienda, carrito, checkout, perfil, pedidos |
| **Administrador** | Gestor de la tienda | Panel completo de administración |

### 4.3 Proceso de Inicio de Sesión (Cliente)

1. En la página de login, ingrese su **correo electrónico** en el campo correspondiente.
2. Ingrese su **contraseña** en el campo de contraseña.
3. Haga clic en el botón **"Entrar"**.
4. Si las credenciales son correctas, será redirigido a la página principal de la tienda con su nombre de usuario visible en la barra de navegación.
5. Si las credenciales son incorrectas, se mostrará un mensaje de error: "Usuario no encontrado" o "Contraseña incorrecta".

### 4.4 Proceso de Registro de Nuevo Cliente

1. En la página de login, haga clic en la pestaña **"Registrarse"**.
2. Complete los siguientes campos:
   - **Nombres:** Ingrese su nombre completo.
   - **Apellidos:** Ingrese sus apellidos.
   - **Email:** Ingrese un correo electrónico válido (este será su identificador de usuario).
   - **Teléfono:** (Opcional) Ingrese su número de teléfono.
   - **Contraseña:** Cree una contraseña segura.
   - **Confirmar:** Repita la contraseña ingresada.
3. Haga clic en el botón **"Registrarse"**.
4. Si el registro es exitoso, se mostrará un mensaje y deberá cambiar a la pestaña "Login" para acceder al sistema.
5. **Validación:** Las contraseñas deben coincidir exactamente; de lo contrario, se mostrará el mensaje "Contraseñas no coinciden".

---

## 5. GUÍA DE USO DEL SISTEMA - MÓDULO CLIENTE

### 5.1 Estructura de Navegación del Cliente

El módulo del cliente está organizado en las siguientes páginas accesibles desde el menú de navegación:

| Página               | Archivo            | Descripción                                                           |
| -------------------- | ------------------ | --------------------------------------------------------------------- |
| **Inicio/Tienda**    | `index.html`       | Muestra el catálogo de productos con búsqueda y filtros por categoría |
| **Carrito**          | `carrito.html`     | Muestra los productos seleccionados para compra                       |
| **Checkout**         | `checkout.html`    | Formulario de pago y confirmación del pedido                          |
| **Login**            | `login.html`       | Autenticación y registro de usuarios                                  |
| **Mi Perfil**        | `perfil.html`      | Gestión de datos personales y contraseña                              |
| **Mis Pedidos**      | `mis-pedidos.html` | Historial de pedidos realizados                                       |
| **Detalle Producto** | `producto.html`    | Información detallada de un producto específico                       |
| **Seguimiento**      | `seguimiento.html` | Tracking del envío de un pedido                                       |

### 5.2 Página Principal - Catálogo de Productos

La página de inicio (`index.html`) constituye el punto de entrada principal para los clientes de la tienda.

**Elementos de la interfaz:**

1. **Barra de navegación superior:**
   - Logo/Nombre de la tienda (enlace al inicio)
   - Botón de carrito con contador de items
   - Botón de Login (si no está autenticado) o nombre del usuario (si está autenticado)

2. **Barra de búsqueda:**
   - Campo de texto para filtrar productos por nombre
   - La búsqueda se ejecuta en tiempo real mientras se escribe

3. **Filtros de categoría:**
   - Botón "Todos" para mostrar todos los productos
   - Botones por cada categoría activa del sistema
   - Al hacer clic en una categoría, se filtran los productos correspondientes

4. **Grilla de productos:**
   - Tarjetas con imagen (placeholder), nombre, precio, stock y botones de acción

**Funcionalidades disponibles:**

- **Búsqueda de productos:** Escriba en el campo de búsqueda para filtrar productos cuyo nombre contenga el texto digitado. La búsqueda es sensible a mayúsculas/minúsculas.
- **Filtro por categoría:** Haga clic en el botón de la categoría deseada para mostrar únicamente los productos de esa categoría.
- **Agregar al carrito:** Haga clic en el botón "Agregar" para añadir el producto al carrito de compras. Se mostrará una alerta de confirmación.
- **Ver detalle:** Haga clic en el botón "Ver" para ir a la página de detalle del producto.

### 5.3 Página de Carrito de Compras

La página de carrito (`carrito.html`) permite gestionar los productos seleccionados antes de proceder al pago.

**Elementos de la interfaz:**

- Lista de productos agregados con nombre, precio unitario, cantidad y subtotal
- Controles para modificar la cantidad (+) y (-)
- Botón para eliminar un producto (X)
- Total general de la compra
- Botón "Proceder al pago" para continuar con el checkout

**Funcionalidades:**

- **Modificar cantidad:** Use los botones +/- para incrementar o decrementar la cantidad de cada producto. Si la cantidad llega a 0, el producto se elimina automáticamente.
- **Eliminar producto:** Haga clic en el botón "X" para eliminar un producto del carrito.
- **Ver total:** El sistema calcula automáticamente el subtotal por producto y el total general de la compra.

### 5.4 Página de Checkout (Pago)

La página de checkout (`checkout.html`) es el paso final para confirmar una compra.

**Elementos del formulario:**

1. **Resumen del pedido:** Lista de productos con cantidades y subtotales, más el total general.

2. **Dirección de envío:**
   - Campo de texto para ingresar la dirección de entrega
   - **Validación:** Este campo es obligatorio; si está vacío, el sistema mostrará "Ingresa dirección".

3. **Método de pago:**
   - Lista desplegable con opciones: Efectivo, Tarjeta, Transferencia

4. **Botón de confirmación:**
   - "Confirmar pedido" para procesar la compra

**Proceso de compra:**

Al confirmar el pedido, el sistema realiza las siguientes operaciones automáticamente:
1. Crea un registro de pedido con estado "Pendiente"
2. Registra los detalles del pedido (productos, cantidades, precios)
3. Genera la factura con subtotal, IVA (19%) y total
4. Registra el pago con estado inicial "Pendiente"
5. Crea el registro de envío con estado "Preparando"
6. Limpia el carrito de compras

Si todo es exitoso, se muestra el número de pedido asignado y se redirige a "Mis Pedidos".

### 5.5 Página de Mi Perfil

La página de perfil (`perfil.html`) permite al cliente gestionar su información personal.

**Elementos de la interfaz:**

1. **Datos del cliente (editables):**
   - Nombre
   - Apellido
   - Email (solo lectura, no modificable)
   - Teléfono
   - Botón "Guardar" para guardar cambios

2. **Cambio de contraseña:**
   - Campo para nueva contraseña
   - Botón "Cambiar" para actualizar la contraseña

3. **Cerrar sesión:**
   - Botón "Salir" en la barra de navegación

**Funcionalidades:**

- **Actualizar datos:** Modifique los campos y haga clic en "Guardar" para actualizar la información en la base de datos.
- **Cambiar contraseña:** Ingrese la nueva contraseña y haga clic en "Cambiar" para actualizarla.
- **Cerrar sesión:** Haga clic en "Salir" para limpiar la sesión y volver al inicio.

### 5.6 Página de Mis Pedidos

La página de pedidos (`mis-pedidos.html`) muestra el historial de pedidos del cliente.

**Elementos de la interfaz:**

- Lista de tarjetas, una por cada pedido
- Cada tarjeta muestra:
  - Número de pedido
  - Estado del pedido (etiqueta de color)
  - Fecha de creación

**Estados posibles del pedido:**
- **Pendiente:** Amarillo - Pedido recibido, en espera de procesamiento
- **En proceso:** Azul - Pedido siendo preparado
- **Enviado:** Azul - Pedido en camino
- **Entregado:** Verde - Pedido entregado al cliente
- **Cancelado:** Rojo - Pedido cancelado

### 5.7 Página de Detalle de Producto

La página de producto (`producto.html`) muestra la información detallada de un producto específico.

**Elementos de la interfaz:**

- Imagen del producto (placeholder)
- Nombre del producto
- Descripción del producto
- Precio
- Stock disponible
- Selector de cantidad (con validación: mínimo 1, máximo igual al stock)
- Botón "Agregar al carrito"

**Funcionalidades:**

- **Seleccionar cantidad:** Use el campo numérico para elegir la cantidad deseada (entre 1 y el stock disponible).
- **Agregar al carrito:** Añade la cantidad seleccionada del producto al carrito de compras.

### 5.8 Página de Seguimiento de Envío

La página de seguimiento (`seguimiento.html`) permite rastrear el estado de un envío.

**Elementos de la interfaz:**

1. **Campo de búsqueda:**
   - Input para ingresar el número de pedido
   - Botón "Rastrear"

2. **Resultado del seguimiento:**
   - Número de pedido
   - Estado del envío (etiqueta de color)
   - Empresa de transporte
   - Número de guía
   - Método de envío
   - Costo de envío
   - Timeline visual con los pasos del envío

**Estados del envío:**
- **Preparando:** Gris - El pedido está siendo preparado
- **Despachado:** Azul - El pedido ha sido enviado
- **En tránsito:** Índigo - El pedido está en camino
- **Entregado:** Verde - El pedido fue entregado
- **Devuelto:** Rojo - El pedido fue devuelto

---

## 6. GUÍA DE USO DEL SISTEMA - MÓDULO ADMINISTRADOR

### 6.1 Estructura de Navegación del Administrador

El panel de administración está organizado en las siguientes páginas:

| Página | Archivo | Descripción |
|--------|---------|-------------|
| **Dashboard** | `index.html` | Estadísticas generales de la tienda |
| **Productos** | `productos.html` | Gestión del catálogo de productos |
| **Categorías** | `categorias.html` | Gestión de categorías de productos |
| **Pedidos** | `pedidos.html` | Gestión y seguimiento de pedidos |
| **Clientes** | `clientes.html` | Administración de clientes registrados |
| **Facturas** | `facturas.html` | Consulta de facturas generadas |
| **Envíos** | `envios.html` | Gestión y seguimiento de envíos |
| **Pagos** | `pagos.html` | Gestión y control de pagos |

### 6.2 Dashboard - Panel de Control

La página de inicio del admin (`index.html`) muestra un resumen estadístico del estado de la tienda.

**Elementos de la interfaz:**

1. **Barra de navegación:**
   - Título "Admin Panel"
   - Enlace "Ver tienda" para acceder al frontend del cliente

2. **Menú lateral de navegación:**
   - Dashboard
   - Productos
   - Categorías
   - Pedidos
   - Clientes
   - Facturas
   - Envíos

3. **Tarjetas de estadísticas:**
   - **Productos:** Total de productos en el catálogo
   - **Pedidos:** Total de pedidos registrados
   - **Clientes:** Total de clientes registrados
   - **Pendientes:** Número de pedidos con estado "Pendiente"

**Carga de datos:** Las estadísticas se cargan automáticamente al acceder a la página mediante llamadas a la API.

### 6.3 Gestión de Productos

La página de productos (`productos.html`) permite administrar el catálogo de la tienda.

**Elementos de la interfaz:**

1. **Tabla de productos:**
   - Columnas: ID, Nombre, Precio, Stock, Acciones

2. **Botón "Nuevo":** Abre el formulario para agregar un nuevo producto

3. **Modal de producto (nuevo/editar):**
   - Campos del formulario:
     - Nombre (texto)
     - Precio (número)
     - Stock (número)
     - SKU (texto)
     - Descripción (textarea)
   - Campo oculto: ID del producto (para edición)

4. **Botones de acción por producto:**
   - **Edit:** Abre el modal con los datos del producto para modificar
   - **X (Eliminar):** Elimina el producto (con confirmación)

**Funcionalidades:**

- **Crear producto:** Haga clic en "+ Nuevo", complete los campos y guarde.
- **Editar producto:** Haga clic en "Edit", modifique los campos y guarde.
- **Eliminar producto:** Haga clic en "X", confirme la eliminación en el diálogo.
- **Validaciones:** Los campos de nombre, precio y stock son obligatorios.

### 6.4 Gestión de Categorías

La página de categorías (`categorias.html`) permite organizar el catálogo.

**Elementos de la interfaz:**

1. **Tabla de categorías:**
   - Columnas: ID, Nombre, Acciones

2. **Botón "Nueva":** Abre el formulario para crear categoría

3. **Modal de categoría:**
   - Nombre de la categoría
   - Descripción de la categoría

4. **Botón de eliminar por categoría:**
   - **X:** Elimina la categoría (con confirmación)

**Funcionalidades:**

- **Crear categoría:** Ingrese nombre y descripción, guarde.
- **Eliminar categoría:** Confirme la eliminación. **Nota:** Esto puede afectar productos asociados.

### 6.5 Gestión de Pedidos

La página de pedidos (`pedidos.html`) permite administrar todos los pedidos de la tienda.

**Elementos de la interfaz:**

1. **Tabla de pedidos:**
   - Columnas: ID, Fecha, Cliente, Estado, Acción

2. **Selector de estado por pedido:**
   - Opciones: Pendiente, En proceso, Enviado, Entregado, Cancelado

**Cambio de estado:**

Al seleccionar un nuevo estado en el dropdown, el sistema:
1. Envía la actualización a la API
2. Recarga la página para reflejar el cambio
3. Actualiza el color de la etiqueta del estado:
   - Pendiente → Amarillo
   - En proceso/Enviado → Azul
   - Entregado → Verde
   - Cancelado → Rojo

### 6.6 Gestión de Clientes

La página de clientes (`clientes.html`) permite administrar los usuarios registrados.

**Elementos de la interfaz:**

1. **Tabla de clientes:**
   - Columnas: ID, Nombre, Email, Teléfono, Estado, Acciones

2. **Modal de edición de cliente:**
   - Nombres
   - Apellidos
   - Teléfono
   - Estado (Activo/Inactivo)

3. **Botones de acción:**
   - **Edit:** Abre el modal con los datos del cliente
   - **X (Eliminar):** Elimina el cliente (con confirmación)

**Funcionalidades:**

- **Editar cliente:** Modifique los datos y guarde.
- **Cambiar estado:** Active o desactive clientes desde el formulario.
- **Eliminar cliente:** Confirme la eliminación.

### 6.7 Consulta de Facturas

La página de facturas (`facturas.html`) permite visualizar las facturas generadas.

**Elementos de la interfaz:**

- **Tabla de facturas:**
  - Columnas: Nro (número de factura), Fecha, Total, Pedido

**Funcionalidades:**
- La tabla muestra todas las facturas generadas automáticamente por el sistema.
- Las facturas se crean automáticamente al confirmar un pedido en el checkout.
- Muestra el número de factura, fecha de emisión, total y número de pedido asociado.

### 6.8 Gestión de Envíos

La página de envíos (`envios.html`) permite gestionar la logística.

**Elementos de la interfaz:**

1. **Tabla de envíos:**
   - Columnas: ID, Pedido, Estado, Actualizar

2. **Selector de estado por envío:**
   - Opciones: Preparando, Despachado, En tránsito, Entregado, Devuelto

**Cambio de estado del envío:**

- Al seleccionar un nuevo estado, el sistema actualiza automáticamente el registro del envío.
- Los colores de las etiquetas corresponden a:
  - Entregado → Verde
  - Devuelto → Rojo
  - Otros → Azul

### 6.9 Gestión de Pagos

La página de pagos (`pagos.html`) permite administrar los pagos realizados.

**Elementos de la interfaz:**

1. **Tabla de pagos:**
   - Columnas: ID, Método, Monto, Estado, Referencia, Fecha, Factura, Acción

2. **Modal de actualización de estado:**
   - Selector de estado del pago

3. **Estados disponibles:**
   - Pendiente
   - Completado
   - Fallido
   - Reembolsado

**Funcionalidades:**

- **Ver pagos:** La tabla muestra todos los pagos ordenados por fecha (más reciente primero).
- **Actualizar estado:** Haga clic en "Estado" para abrir el modal y cambiar el estado del pago.
- **Información mostrada:** ID del pago, método utilizado, monto, estado actual, referencia externa, fecha, factura asociada.

---

## 7. INSTRUCCIONES DE REGISTRO Y CONSULTA

### 7.1 Cómo Crear Registros

#### 7.1.1 Crear Nuevo Cliente (Frontend)

1. Acceda a la página de login (`login.html`).
2. Haga clic en la pestaña "Registrarse".
3. Complete los campos obligatorios: Nombres, Apellidos, Email, Contraseña.
4. Confirme la contraseña.
5. Haga clic en "Registrarse".
6. El sistema crea el cliente con estado "Activo" por defecto.

#### 7.1.2 Crear Nuevo Producto (Backend Admin)

1. Acceda al panel de administración, sección "Productos".
2. Haga clic en el botón "+ Nuevo".
3. Complete los campos del formulario:
   - Nombre (obligatorio)
   - Precio (obligatorio)
   - Stock (obligatorio)
   - SKU (opcional)
   - Descripción (opcional)
4. Haga clic en "Guardar".
5. El producto se crea con estado "Activo" por defecto.

#### 7.1.3 Crear Nueva Categoría

1. Acceda al panel de administración, sección "Categorías".
2. Haga clic en el botón "+ Nueva".
3. Ingrese el nombre y la descripción.
4. Haga clic en "Guardar".

### 7.2 Cómo Editar Registros

#### 7.2.1 Editar Perfil de Cliente

1. Inicie sesión como cliente.
2. Acceda a "Mi Perfil".
3. Modifique los campos deseados (nombre, apellido, teléfono).
4. Haga clic en "Guardar".

#### 7.2.2 Cambiar Contraseña

1. Inicie sesión como cliente.
2. Acceda a "Mi Perfil".
3. En la sección "Cambiar contraseña", ingrese la nueva contraseña.
4. Haga clic en "Cambiar".

#### 7.2.3 Editar Producto

1. Acceda al panel de administración, sección "Productos".
2. Haga clic en el botón "Edit" del producto deseado.
3. Modifique los campos en el modal.
4. Haga clic en "Guardar".

#### 7.2.4 Editar Cliente (Admin)

1. Acceda al panel de administración, sección "Clientes".
2. Haga clic en "Edit" del cliente deseado.
3. Modifique los campos en el modal (nombres, apellidos, teléfono, estado).
4. Haga clic en "Guardar".

### 7.3 Cómo Eliminar Registros

#### 7.3.1 Eliminar Producto

1. Acceda al panel de administración, sección "Productos".
2. Haga clic en el botón "X" del producto deseado.
3. Confirme la eliminación en el diálogo.

#### 7.3.2 Eliminar Categoría

1. Acceda al panel de administración, sección "Categorías".
2. Haga clic en el botón "X" de la categoría.
3. Confirme la eliminación.

#### 7.3.3 Eliminar Cliente

1. Acceda al panel de administración, sección "Clientes".
2. Haga clic en el botón "X" del cliente.
3. Confirme la eliminación.

### 7.4 Cómo Consultar Información

#### 7.4.1 Búsqueda de Productos (Cliente)

1. En la página de inicio de la tienda, use el campo de búsqueda.
2. Escriba el nombre o parte del nombre del producto.
3. Los resultados se filtran automáticamente en tiempo real.

#### 7.4.2 Filtrar por Categoría (Cliente)

1. En la página de inicio, haga clic en el botón de la categoría deseada.
2. Solo se mostrarán los productos de esa categoría.

#### 7.4.3 Consultar Pedidos Propios (Cliente)

1. Inicie sesión.
2. Acceda a "Mis Pedidos".
3. Visualice el historial de pedidos con sus estados.

#### 7.4.4 Seguimiento de Envío

1. Acceda a la página "Seguimiento".
2. Ingrese el número de pedido.
3. Haga clic en "Rastrear".
4. Visualice el estado del envío y el timeline.

---

## 8. FLUJOS DE TRABAJO

### 8.1 Flujo de Compra del Cliente

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. NAVEGACIÓN POR EL CATÁLOGO                                              │
│    ├── Ver productos en la página de inicio                               │
│    ├── Buscar productos por nombre                                        │
│    └── Filtrar productos por categoría                                    │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. SELECCIÓN DE PRODUCTOS                                                  │
│    ├── Agregar productos al carrito desde el catálogo                     │
│    ├── O agregar desde la página de detalle                               │
│    └── Especificar cantidad (1 hasta el stock disponible)                │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. GESTIÓN DEL CARRITO                                                    │
│    ├── Ver carrito de compras                                             │
│    ├── Modificar cantidades (+/-)                                         │
│    ├── Eliminar productos                                                 │
│    └── Ver total de la compra                                            │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 4. CHECKOUT (PAGO)                                                        │
│    ├── Ver resumen del pedido                                             │
│    ├── Ingresar dirección de envío (obligatorio)                          │
│    ├── Seleccionar método de pago (efectivo/tarjeta/transferencia)        │
│    └── Confirmar pedido                                                   │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 5. PROCESAMIENTO AUTOMÁTICO                                               │
│    ├── Crear pedido con estado "Pendiente"                                │
│    ├── Registrar detalles del pedido                                      │
│    ├── Generar factura (subtotal + IVA 19%)                               │
│    ├── Registrar pago con estado "Pendiente"                              │
│    └── Crear envío con estado "Preparando"                                │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 6. CONFIRMACIÓN Y SEGUIMIENTO                                             │
│    ├── Mostrar número de pedido                                           │
│    ├── Redirigir a "Mis Pedidos"                                          │
│    └── Usuario puede rastrear envío por número de pedido                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Flujo de Gestión del Administrador

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. GESTIÓN DEL CATÁLOGO                                                   │
│    ├── Crear/editar/eliminar categorías                                   │
│    └── Crear/editar/eliminar productos                                    │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. GESTIÓN DE PEDIDOS                                                      │
│    ├── Ver lista de pedidos                                               │
│    └── Cambiar estado (Pendiente → En proceso → Enviado → Entregado)     │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. GESTIÓN DE ENVÍOS                                                       │
│    ├── Ver lista de envíos                                                │
│    └── Actualizar estado (Preparando → Despachado → En tránsito → ...)   │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 4. GESTIÓN DE PAGOS                                                        │
│    ├── Ver lista de pagos                                                 │
│    └── Actualizar estado (Pendiente → Completado/Fallido/Reembolsado)    │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 5. GESTIÓN DE CLIENTES                                                    │
│    ├── Ver lista de clientes                                              │
│    ├── Editar información del cliente                                    │
│    ├── Cambiar estado (Activo/Inactivo)                                   │
│    └── Eliminar cliente                                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 6. CONSULTA DE FACTURAS                                                   │
│    └── Ver historial de facturas generadas                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 8.3 Flujo de Autenticación del Cliente

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. LOGIN                                                                  │
│    ├── Ingresar email                                                     │
│    ├── Ingresar contraseña                                                │
│    └── Hacer clic en "Entrar"                                            │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. VALIDACIÓN                                                             │
│    ├── Buscar cliente por email en la base de datos                      │
│    ├── Verificar contraseña                                              │
│    └── Si es válido: guardar cliente en localStorage y redirigir        │
│       Si es inválido: mostrar mensaje de error                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 3. SESIÓN ACTIVA                                                          │
│    ├── Mostrar nombre del usuario en la barra de navegación              │
│    ├── Permitir acceso a zonas privadas (perfil, pedidos, checkout)     │
│    └── Mantener sesión hasta que el usuario haga logout                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 8.4 Flujo de Seguimiento de Envío

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. CONSULTA POR NÚMERO DE PEDIDO                                         │
│    ├── Usuario ingresa número de pedido                                   │
│    ├──Hace clic en "Rastrear"                                             │
│    └── Sistema consulta el envío relacionado                             │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2. VISUALIZACIÓN DE RESULTADO                                             │
│    ├── Si existe: mostrar información del envío y timeline               │
│    ├── Si no existe: mostrar "No se encontró información del envío"      │
│    └── El timeline muestra los pasos completados vs pendientes          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 9. CONCLUSIONES

El sistema de comercio electrónico desarrollado proporciona una solución integral para la gestión de una tienda en línea. A través de sus dos módulos (cliente y administrador), el software cubre todas las necesidades operativas de un e-commerce moderno.

**Principales características del sistema:**

- **Catálogo de productos:** Navegación, búsqueda y filtrado por categorías.
- **Carrito de compras:** Gestión completa del proceso de compra.
- **Checkout:** Formulario de pago con múltiples métodos y generación automática de facturas.
- **Gestión de clientes:** Registro, autenticación y perfil de usuario.
- **Administración:** Panel completo para gestionar productos, pedidos, envíos, pagos y clientes.
- **Seguimiento:** Sistema de tracking de envíos para clientes.

El sistema ha sido desarrollado siguiendo las mejores prácticas de desarrollo web, utilizando tecnologías modernas y bien establecidas en la industria. La arquitectura API RESTful permite una fácil integración y expansión futura del sistema.

Para un despliegue en producción, se recomienda:
- Implementar autenticación segura con JWT o sesiones firmadas.
- Configurar HTTPS con certificados válidos.
- Implementar validación de datos tanto en frontend como backend.
- Añadir logs de auditoría para operaciones sensibles.
- Implementar tests automatizados.
- Configurar copias de seguridad de la base de datos.

---

## 10. REFERENCIAS

### Tecnologías y Frameworks

1. **Bootstrap 5.3** - Framework CSS para diseño responsivo
   - Sitio oficial: https://getbootstrap.com/

2. **Tailwind CSS** - Framework de estilos CSS
   - Sitio oficial: https://tailwindcss.com/

3. **ASP.NET Web API** - Framework de Microsoft para APIs REST
   - Documentación: https://docs.microsoft.com/aspnet/web-api/

4. **C# y .NET Framework** - Lenguaje y plataforma de desarrollo
   - Documentación: https://docs.microsoft.com/dotnet/

5. **SQL Server** - Sistema gestor de bases de datos
   - Documentación: https://docs.microsoft.com/sql/

### Estándares y Protocolos

6. **HTTP/HTTPS** - Protocolo de comunicación web

7. **JSON** - Formato de intercambio de datos

8. **REST** - Estilo de arquitectura para servicios web

### Recursos Adicionales

9. **JavaScript ES6** - Estándar de JavaScript moderno

10. **HTML5** - Lenguaje de marcado para la web

---

**Nota:** Este manual refleja las funcionalidades implementadas en la versión actual del sistema. Cualquier modificación o expansión del software deberá actualizar este documento соответственно.

---

*Manual generado para fines académicos - Proyecto de Tienda Online*