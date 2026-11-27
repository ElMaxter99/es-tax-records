# Pruebas, privacidad y seguridad

Pruebas negativas prioritarias: dos esquemas de igual longitud, discriminadores contradictorios, versión desconocida, dos revisiones indistinguibles, mezcla de ejercicios/modelos, cabecera ausente, truncamiento, línea extra, BOM, CRLF/LF, ausencia de salto final, caracteres no representables, campo inválido, importes extremos, ceros iniciales, signo, totales discrepantes y entrada enorme.

Fixtures exclusivamente sintéticos, semilla reproducible, manifiesto de esquema y esperado. Incluir casos independientes construidos a partir del documento oficial para evitar que generador y parser compartan el mismo error. No utilizar identificadores reales; los identificadores formalmente válidos sintéticos pueden coincidir accidentalmente y no deben transmitirse.

Pruebas unitarias de campos y esquema, integración de archivo, regresión por revisión, propiedades y fuzzing acotado, streaming y consumo de memoria. Verificar que errores no contienen PII. Validar límites de bytes, registros y longitud; para XML futuro deshabilitar entidades externas y limitar expansión. Prohibir comunicaciones externas y persistencia automática de entradas y resultados.

No se han ejecutado pruebas: no hay implementación. Objetivos cuantitativos de rendimiento y cobertura pendientes de acordar con benchmarks representativos.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.
