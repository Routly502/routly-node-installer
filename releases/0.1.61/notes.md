# Routly 0.1.61 — Estadísticas del cliente y conservación fiscal

## Estadísticas de cada cliente

- Lista de tráfico y gráficos dentro de la pestaña Estadísticas del cliente.
- Sustituye la auditoría anterior y retira la sección independiente Registro de tráfico del menú.
- Lista diaria con servicio, IP y MAC actuales, router, descarga, subida, tiempo observado y sesiones.
- Gráfico mensual de descarga y subida, con selección de año.
- Filtros por servicio y fechas; búsqueda por IP o MAC y paginación.
- Usa el tema predeterminado de Routly: controles en azul cobalto, cabeceras neutras y colores de gráficas definidos por el producto.
- Cada consulta queda limitada al cliente abierto y a los routers autorizados del operador.
- Conserva los datos de tráfico existentes y el protocolo de recolección. No elimina flujos ni reduce su retención.
- Tiempo y sesiones son observaciones del router, no horas exactas de cortes. La ausencia de flujos no demuestra consumo cero.

## Ficha fiscal para Caja y Pagos

- Los operadores con permiso de registrar pagos pueden configurar y guardar la ficha fiscal del cliente.
- No necesitan permiso general de edición de clientes para cambiar únicamente esa ficha.
- Se conservan las opciones Solo recibo, Recibo + Factura y Recibo + CCF al cobrar.
- Este permiso no concede edición de otros datos del cliente ni acceso a configuración fiscal del ISP.

## Documentos tributarios después de borrar pagos

- Borrar un pago o su factura interna conserva el documento tributario en el historial de Routly.
- Conserva los datos históricos necesarios y el acceso autorizado a los documentos emitidos.
- No solicita anulación ni eliminación del documento en Digifact.
- Un nuevo cobro puede emitir otra Factura o CCF, aunque exista un documento de un cobro eliminado.
- Los reintentos de una misma operación mantienen su protección contra duplicados.
- No recupera documentos que se hubieran eliminado antes de instalar esta versión.

## Instalación y conservación

- Actualización acumulativa posterior a 0.1.60; incluye una migración fiscal nueva.
- Conserva los datos y la identidad propios de cada ISP. El paquete no incluye bases de datos, archivos ni credenciales de clientes.
- No cambia automáticamente MikroTik, firewall ni destinos de Traffic Flow.
- Esta versión no realiza una limpieza del disco ni resuelve por sí sola el crecimiento del almacenamiento NetFlow.
- Preparar el paquete no publica su disponibilidad en Routly Control ni asigna instalaciones.
- Después de publicarla en Control, cada administrador del ISP decide cuándo actualizar desde su panel.

## Límites de verificación

- Las comprobaciones de migración y del paquete se realizan con datos sintéticos y PostgreSQL aislado, sin tocar servidores de ISP.
- Las comprobaciones fiscales no emiten documentos reales en Digifact.
- La pantalla de Estadísticas se comprobó mediante pruebas de componentes; no se realizó una revisión visual con sesión iniciada.
