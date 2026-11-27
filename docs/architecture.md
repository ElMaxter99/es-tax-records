# Arquitectura propuesta

Entrada bytes/stream -> inspección y framing -> detección -> registro de esquemas -> decodificación -> validación -> salida tipada.

Separar transporte (longitud fija, futuros XML), motor y catálogo declarativo. No normalizar espacios ni saltos antes de verificar el diseño; distinguir posiciones en caracteres y bytes según fuente. No asumir UTF-8 ni longitud uniforme. La vista de dominio es opcional, separada del registro fiscal original.

## Árbol futuro (no creado como código)
- src/core/: detección, resolución, lectura, validación, errores.
- src/formats/: adaptadores de transporte.
- src/catalog/: acceso local a esquemas.
- src/synthetic/: generadores.
- schemas/{modelo}/{ejercicio}/{revision}/: definiciones y metadatos.
- test/{unit,integration,fixtures,regression}/.
- examples/: ejemplos ficticios.
- docs/: requisitos y decisiones.
- package.json, exports, tipos, CI: fase de implementación.

Propuesta: núcleo puro, sin dependencias cuando sea razonable; adaptadores justificados. Procesamiento de streams con backpressure y límites. No emitir una validación de fichero completo hasta comprobar fin de entrada y totales cuando apliquen. Catálogos inmutables por revisión; cambios incompatibles requieren migración y pruebas.
