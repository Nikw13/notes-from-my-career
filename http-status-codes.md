# Guía rápida de Códigos de Estado HTTP

## 1xx Informativos

  -----------------------------------------------------------------------
  Código                  Significado             Uso
  ----------------------- ----------------------- -----------------------
  100 Continue            El servidor acepta      Uploads grandes.
                          continuar la petición.  

  102 Processing          La petición sigue       Operaciones largas.
                          procesándose.           
  -----------------------------------------------------------------------

## 2xx Éxito

\|Código\|Cuándo aparece\|Qué hacer\| \|200 OK\|GET exitoso.\|Consumir
respuesta.\| \|201 Created\|POST creó recurso.\|Guardar ID devuelto.\|
\|202 Accepted\|Aceptada pero aún procesa.\|Consultar estado luego.\|
\|204 No Content\|Éxito sin cuerpo.\|Esperar body vacío.\| \|206 Partial
Content\|Contenido parcial.\|Descargas por rangos.\|

## 3xx Redirección

\|Código\|Descripción\| \|301\|Redirección permanente.\|
\|302\|Temporal.\| \|304\|Recurso sin cambios (cache).\|
\|307\|Redirección temporal preservando método.\| \|308\|Redirección
permanente preservando método.\|

## 4xx Error del cliente

\|Código\|Causa típica\|Acción\| \|400\|JSON/parámetros
inválidos.\|Validar payload.\| \|401\|No autenticado.\|Revisar token.\|
\|403\|Sin permisos.\|Revisar roles.\| \|404\|Recurso
inexistente.\|Verificar URL.\| \|405\|Método no permitido.\|Usar verbo
correcto.\| \|409\|Conflicto.\|Revisar estado del recurso.\|
\|410\|Recurso eliminado.\|No reintentar.\| \|415\|Media Type no
soportado.\|Content-Type correcto.\| \|422\|Validación
fallida.\|Corregir datos.\| \|429\|Demasiadas peticiones.\|Aplicar
backoff y Retry-After.\|

## 5xx Error del servidor

\|Código\|Descripción\| \|500\|Error interno.\| \|501\|No
implementado.\| \|502\|Bad Gateway.\| \|503\|Servicio no disponible.\|
\|504\|Gateway Timeout.\|

## Métodos HTTP

\|Método\|Uso\|Idempotente\| \|GET\|Leer recursos\|Sí\|
\|POST\|Crear\|No\| \|PUT\|Reemplazar completamente\|Sí\|
\|PATCH\|Actualizar parcialmente\|No (depende)\|
\|DELETE\|Eliminar\|Sí\| \|HEAD\|Como GET sin body\|Sí\|
\|OPTIONS\|Métodos soportados/CORS\|Sí\|

## Checklist QA/API

-   Revisar Status Code.
-   Validar body.
-   Validar headers (Content-Type, Authorization, Cache-Control,
    Location, Retry-After).
-   Verificar tiempos de respuesta.
-   Confirmar esquema JSON.
-   Registrar request, response y pasos para reproducir.

## Regla rápida

-   1xx: información.
-   2xx: éxito.
-   3xx: redirección.
-   4xx: problema del cliente.
-   5xx: problema del servidor.
