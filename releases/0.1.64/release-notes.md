# Routly 0.1.64 — Mapa inalámbrico, tablas móviles y permisos de Técnico

## Mapa de clientes

- Agrega el tipo de punto **Enlace inalámbrico** en **Nuevo punto de red**, con icono de torre/antena en el mapa y capa independiente en el inventario.
- Incluye una migración aditiva que amplía la restricción de tipos permitidos en puntos de red sin modificar ni borrar puntos ni trazos existentes.

## Tablas en móvil y PC

- Desancla la columna **Acciones** en el directorio de clientes y en registros de instalación (junto con la columna **Estado** en Instalaciones) para permitir desplazamiento horizontal completo en móvil y escritorio.

## Permisos de roles

- Habilita por defecto en **Técnico** el alta de clientes (con las lecturas auxiliares de planes, plantillas y redes necesarias para el formulario) y la creación de tickets.
- Mantiene bloqueada la eliminación de clientes, instalaciones y tickets para Soporte, Técnico, Caja y Cobros.
- Conserva el acceso completo de Administrador, el alcance por router y los permisos personalizados explícitos de cada empleado.

## Paquete y actualización

- Actualización acumulativa posterior a 0.1.63. Conserva la identidad, archivos, datos y credenciales propios de cada ISP.
- Conserva el respaldo previo y las comprobaciones de integridad del actualizador.
- Preparar este paquete y sus datos no registra ni publica automáticamente la versión en Routly Control ni inicia la instalación en ningún ISP.

## Límites de verificación

- La integridad del paquete, la instalación limpia, la actualización desde 0.1.63, el actualizador anterior y el arranque de la API extraída se comprueban de forma aislada, sin actualizar ningún ISP real.
- Los permisos y vistas web se comprobaron mediante pruebas automatizadas; no se realizó revisión visual con sesión iniciada ni operación contra un MikroTik real.
