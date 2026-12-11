# Routly 0.1.65 — Google Maps por ISP, buscador de direcciones e importación de inventario

## Mapa de clientes (Google Maps y buscador)

- Agrega el campo opcional **Google Maps API Key** en **Configuración → General → Preferencias generales**, con migración aditiva para conservar todos los datos existentes del ISP.
- Cuando se configura una clave válida, el mapa de clientes habilita las vistas oficiales de Google Maps (**Mapa**, **Satélite** e **Híbrido**) y un **buscador de direcciones** con sugerencias en vivo (Places API), geocodificación (Geocoding API), búsqueda directa por coordenadas y marcador temporal con acceso a Google Maps.
- Si no se configura una clave o si Google Maps rechaza la autenticación, el mapa conserva automáticamente el respaldo gratuito con OpenStreetMap y Esri Satélite con aviso visible.

## Almacén (Importación de inventario desde Excel)

- Agrega **Importar Excel** en **Almacén → Productos**, compatible con el listado exportado de Mikrowisp (`Producto`, `Proveedor`, `Nº Serie`, `Nº Mac`, `Costo`, `Estado`, `Cliente`, `Ingreso`, `Salida`).
- Crea automáticamente los tipos de producto y proveedores faltantes, vincula clientes existentes cuando el nombre coincide de forma única (conservando el nombre histórico si no hay coincidencia exacta) y omite duplicados por serie o MAC sin sobrescribir registros existentes.
- Permite revisar, filtrar y corregir filas con errores (por ejemplo, MACs incompletas) directamente en la vista previa antes de confirmar.

## Paquete y actualización

- Actualización acumulativa posterior a 0.1.64. Conserva la identidad, archivos, datos y credenciales propios de cada ISP.
- Conserva el respaldo previo y las comprobaciones de integridad del actualizador.
- Preparar este paquete y sus datos no registra ni publica automáticamente la versión en Routly Control ni inicia la instalación en ningún ISP.

## Límites de verificación

- La integridad del paquete, la instalación limpia, la actualización desde 0.1.64, el actualizador anterior y el arranque de la API extraída se comprueban de forma aislada, sin actualizar ningún ISP real.
- Las pantallas de Google Maps y Almacén se verificaron con pruebas automatizadas; no se realizó revisión visual con sesión iniciada ni con una API Key real de Google Cloud en producción.
