# Routly 0.1.63 — Caja, Cobros y conservación de tráfico

## Caja y Cobros

- Habilita por defecto la creación y edición de clientes, datos de contacto y configuración de sus servicios para Caja y Pagos/Cobros.
- Permite cambiar el plan y guardar desde la ficha del cliente, y acceder a las herramientas de servicio existentes.
- Habilita la gestión de facturación del cliente, incluida la edición de partidas y descuentos cuando el estado de la factura lo permite.
- Corrige la carga de facturas y la información financiera del perfil para Cobros; deja de depender de una comprobación exclusiva del nombre del rol.
- Permite crear y editar registros de instalación recibidos por llamada, sin necesitar un vendedor.
- No concede eliminación de clientes ni de instalaciones, administración de empleados, cambios globales de configuración ni administración de la red.
- Mantiene el alcance por router y las restricciones de cada operación. Los permisos personalizados explícitos de cada empleado se conservan.

## Conservación del detalle NetFlow

- Conserva los acumulados históricos utilizados por las estadísticas del cliente y el historial independiente de conexiones.
- Limita el detalle individual de flujos a una hora desde su recepción, con limpieza automática por lotes cortos en el colector del Node.
- La limpieza funciona aunque ningún router tenga NetFlow habilitado; no desactiva por sí misma la recepción ni cambia el MikroTik.
- Mantiene la protección contra duplicados y rechaza los paquetes vencidos también al guardar, para que una cola antigua o un reintento no vuelva a sumar consumo.
- Los destinos IP/puerto y el detalle de consumo por sesión dejan de ser históricos completos: solo conservan el detalle temporal disponible.
- La limpieza deja espacio reutilizable por PostgreSQL. No ejecuta VACUUM FULL ni promete que el tamaño mostrado por el sistema operativo disminuya inmediatamente.
- Incluye una migración aditiva para el índice de limpieza; no cambia ni borra los acumulados, sesiones, clientes, facturas ni pagos.

## Estadísticas y cobros

- Los gráficos de consumo muestran días en rangos de hasta 62 días y meses en rangos mayores.
- La agrupación diaria utiliza todo el rango filtrado, no solo las filas de la página visible.
- Efectivo inicia seleccionado al agregar un pago, si está habilitado; editar un pago conserva su forma de pago.
- El portal de clientes mantiene su presentación clara y ya no cambia al activar el modo oscuro de la administración.

## Paquete y actualización

- Corrige el terminador de línea de la regla sudoers del actualizador para evitar el aviso de sintaxis mostrado en Ubuntu.
- Actualización acumulativa posterior a 0.1.62. Conserva la identidad, credenciales y archivos propios de cada ISP.
- Conserva el respaldo previo y las comprobaciones de integridad del actualizador.
- Preparar el paquete y sus datos no registra ni publica automáticamente la versión en Routly Control.
- La instalación no se inicia automáticamente: cada administrador del ISP decide cuándo actualizar desde su panel.

## Límites de verificación

- Los permisos, guardados y restricciones se comprueban con pruebas automatizadas y datos aislados.
- La validación del paquete incluye instalación limpia, actualización desde la versión anterior y arranque de la API extraída, sin actualizar ningún ISP real.
- Las pruebas simuladas de RouterOS no certifican una operación contra un MikroTik real ni capacidad sostenida para una cantidad determinada de clientes.
