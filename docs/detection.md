# Detección y contrato de esquema

## Algoritmo
1. Identificar transporte sin destruir bytes; BOM, separadores y codificación solo según perfiles admitidos.
2. Obtener candidatos del catálogo y comprobar discriminadores documentados (tipo, modelo, ejercicio), no únicamente de la primera línea.
3. Verificar longitud, posiciones, caracteres y consistencia entre registros para todos los candidatos relevantes.
4. Si exactamente un esquema es compatible, devolver identidad y evidencias; si ninguno, UNKNOWN_FORMAT o INVALID_STRUCTURE según evidencia; si varios, AMBIGUOUS_SCHEMA. Si modelo conocido pero ejercicio/revisión no disponibles, UNSUPPORTED_SCHEMA.
5. Validar resto del fichero; la inspección parcial nunca equivale a validación completa. Detectar cambios de modelo/ejercicio o registros fuera de orden cuando sean incompatibles.
6. Selección explícita del usuario permite resolver revisiones indistinguibles, pero no contradicciones. No elegir la revisión más reciente automáticamente.

## Cabeceras
Una declaración completa y un extracto de detalles no son equivalentes. El perfil de extracto no declara cumplimiento formal y reporta reglas no evaluables. La hipótesis de prefijo tipo+modelo+ejercicio del 187 debe confirmarse por ejercicio y documento antes de codificar. Los formatos bancarios sin discriminadores requieren perfil explícito y documentación.

## Metadatos de esquema
Identificador estable, modelo, ejercicio(s), revisión, vigencia, fuente URL/fecha/hash/página, transporte, encoding y unidad de posición, tipos de registro, longitudes, discriminadores, campos (inicio/fin inclusivos según fuente, tipo, escala, signo, relleno, catálogo, obligatoriedad), reglas interregistro y estado de revisión. Validar solapamientos, huecos, límites, referencias y unicidad de IDs. Diferenciar desconocido, vacío, cero y no aplicable. Usar precisión exacta y preservar identificadores como cadenas.

Los esquemas externos aportados por consumidores requieren validación estructural y procedencia diferenciada; no certifican exactitud fiscal. Ver [decisiones](decisions.md).
