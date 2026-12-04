# Routly 0.1.62 — Apariencia, tráfico Multi-WAN y diagnóstico Torch

## Apariencia y navegación

- Mejoras del tema oscuro y de la legibilidad de gráficas en modo claro.
- Indicador lateral de selección en menús y submenús: azul en claro y turquesa en oscuro, incluidos Gestión de red y Configuración.
- Ajustes de las gráficas y de su presentación en pantallas pequeñas.
- Conserva la preferencia de apariencia por navegador.

## Tráfico Multi-WAN y Torch

- Widget de tráfico en tiempo real con selección de router e interfaces autorizados.
- Cada operador conserva su propia selección; permite añadir y quitar interfaces, pausar y reanudar y alternar la presentación apilada o comparativa.
- Muestra descarga RX y subida TX en Mbps; distingue lecturas ausentes o antiguas de consumo cero.
- Disponible por defecto para Soporte y Técnico, y opcional para el administrador desde Personalizar Widgets, respetando los permisos de cada empleado.
- Cada interfaz incluye Ver Torch / Detalle para abrir directamente ese router y esa interfaz.
- Torch inicia la captura al abrir y la mantiene hasta detenerla o cerrar la vista; libera la conexión al perder acceso o cambiar de contexto.
- No modifica la configuración del MikroTik ni activa NetFlow automáticamente.

## Estadísticas del cliente

- Gráficos como primera vista y Lista de tráfico como segunda pestaña.
- Selección del servicio del cliente y fechas Desde y Hasta también en Gráficos.
- Retira la búsqueda por IP o MAC de esta vista limitada al cliente.

## Actualizador y recuperación

- Comprobaciones locales de exclusión y recuperación del agente ante registros de proceso inválidos o reinicios.
- Mejor presentación del diagnóstico y del estado de recuperación en las operaciones de Control y en Actualizaciones.
- La recuperación no autoriza procesos desconocidos ni sustituye las comprobaciones del paquete firmado.
- Las mejoras centrales requieren que Routly Control ejecute también el código actualizado; el paquete del ISP no actualiza el servidor de Control.

## Conservación y disponibilidad

- Actualización acumulativa posterior a 0.1.61, sin nuevas migraciones de base de datos respecto a esa versión.
- Conserva la identidad, datos, archivos y credenciales propios de cada ISP.
- No limpia históricos NetFlow, no reduce su retención y no elimina el respaldo previo del actualizador.
- Preparar el paquete y sus datos no registra ni publica automáticamente la versión en Routly Control.
- Después de publicarla en Control, cada administrador del ISP decide cuándo actualizar desde su panel.

## Límites de verificación

- La integridad del paquete, migraciones y arranque se comprueban de forma aislada, sin actualizar ISP.
- Las pruebas del tráfico Multi-WAN y Torch utilizan datos y conexiones simulados; no certifican una captura en un MikroTik real.
- Las revisiones visuales aisladas no equivalen a probar todos los recorridos con sesión iniciada.
