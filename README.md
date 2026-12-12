# Arquitectura del Sistema - RAG SYSTEM

## Visión General

Sistema e-commerce con arquitectura REST API en capas.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Frontend      │────▶│   API REST      │────▶│   SQL Server    │
│   (React/Next)  │     │   (Web API)     │     │   Database      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Capas de la Aplicación

### 1. Capa de Presentación (Controllers)
```
Controllers/
├── ClienteController.cs
├── ProductoController.cs
├── FacturaController.cs
└── ...
```
- Manejan solicitudes HTTP
- Validen datos de entrada
- Retornan respuestas JSON

### 2. Capa de Datos (Data)
```
Data/
├── ClienteData.cs
├── ConexionBD.cs
├── ProductoData.cs
└── ...
```
- Gestionan conexión a SQL Server
- Ejecutan procedimientos almacenados
- Retornan modelos al controller

### 3. Capa de Modelos (Models)
```
Models/
├── Cliente.cs
├── Producto.cs
├── Factura.cs
└── ...
```
- Definiciones de entidades
- Propiedades con tipos de datos

## Flujo de Datos

```
Solicitud HTTP
       │
       ▼
[Controller] ──▶ [Data Layer] ──▶ [Stored Procedure] ──▶ [SQL Server]
       │                                                     │
       ▼                                                     ▼
Respuesta JSON ◀── Modelo ◀── DataReader ◀── Resultado
```

## Base de Datos

### Tablas Principales
- CLIENTE - Gestión de usuarios
- PRODUCTO - Catálogo de productos
- CATEGORIA - Clasificación de productos
- FACTURA - Pedidos
- PAGO - Métodos de pago
- ENVIO - Logistics
- RESENA - Valoraciones de clientes

### Procedimientos Almacenados
- `usp_listar_*` - Obtener todos los registros
- `usp_consultar_*` - Obtener registro específico
- `usp_registrar_*` - Crear nuevo registro
- `usp_actualizar_*` - Modificar registro
- `usp_eliminar_*` - Eliminar registro lógico

## Seguridad

- CORS habilitado para todos los orígenes
- Contraseñas almacenadas en texto plano (mejorar con hash)
- Validación de datos en controllers

## Notas para Escalabilidad

1. **Backend**: Considerar migrar a .NET Core/.NET 8
2. **Frontend**: Usar Next.js con SSR para SEO
3. **Autenticación**: Implementar JWT
4. **Base de datos**: Normalizar más tablas, crear índices
5. **Testing**: Agregar pruebas unitarias y de integración