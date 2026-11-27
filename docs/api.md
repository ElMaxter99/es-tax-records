# API propuesta (no implementada)

La API inicial será una función asíncrona que recibe un stream y devuelve una respuesta JSON completa. D3 concretará nombres, tipos y estructura; las operaciones adicionales son candidatas, no compromisos. Selección explícita opcional, detección automática por defecto, límites y perfiles documentados.

Modo estricto y detalle normal por defecto; tolerante y debug son opciones independientes. Normal incluye datos normalizados, diagnósticos y procedencia mínima; debug añade originales y posiciones. Fallos técnicos/configuración: excepciones tipadas; errores de datos: resultados estructurados. Importes exactos como cadenas. Sin logs sensibles, red ni persistencia automática. Fallos globales nunca producen éxito; recuperar registros seguros únicamente conforme a la decisión vigente.

Códigos candidatos para D4: UNKNOWN_FORMAT, AMBIGUOUS_SCHEMA, UNSUPPORTED_SCHEMA, INVALID_STRUCTURE, INVALID_FIELD, INCONSISTENT_RECORDS, LIMIT_EXCEEDED. ESM y declaraciones TypeScript aprobados; integración Express obligatoria sin acoplar núcleo. Ver [decisiones](decisions.md).
