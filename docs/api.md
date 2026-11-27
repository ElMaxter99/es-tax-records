# API propuesta (no implementada)

Operaciones candidatas: detect(input, options), parse(input, options), validate(input, options), parseStream(input, options), listSchemas(filter), generateSynthetic(schemaId, options). Los nombres y firmas se revisarán antes de estabilizar.

Entrada: bytes o stream; texto solo con semántica de codificación explícita. Opciones: modelo/ejercicio/revisión, perfil completo o extracto, límites. Salidas: identidad de esquema, revisión, evidencias, registros, diagnósticos, estado completo/parcial/no válido. Valores monetarios como cadenas decimales exactas; identificadores como cadenas; fechas sin conversiones de zona horaria implícitas.

Errores estables: UNKNOWN_FORMAT, AMBIGUOUS_SCHEMA, UNSUPPORTED_SCHEMA, INVALID_STRUCTURE, INVALID_FIELD, INCONSISTENT_RECORDS, LIMIT_EXCEEDED. Distinguir errores de uso/I/O y errores de datos. No devolver éxito silencioso ni incluir contenido fiscal en mensajes por defecto. Diseñar compatibilidad TypeScript mediante declaraciones; decidir ESM/CJS y runtimes en fase 0.

## 2026-11-27 — Política de errores (decisión aprobada)
Modo estricto por defecto: cualquier registro inválido invalida el fichero completo; no entregar registros como resultado válido, sí diagnósticos. Modo tolerante únicamente por activación explícita: devolver registros válidos y rechazados identificados con diagnósticos y estado parcial inequívoco. En ambos modos, formato desconocido o ambiguo y errores globales impiden procesar. Esta decisión concreta la recuperación parcial aprobada anteriormente. Contrato API pendiente; solo documentación, sin implementación.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.
