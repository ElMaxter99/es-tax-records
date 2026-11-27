# Requisitos

## Objetivo
Procesar ficheros fiscales financieros en backends Node.js, sin acoplamiento a Express/Hapi ni a una entidad concreta. El consumidor aporta el archivo; la biblioteca no obtiene declaraciones de Hacienda.

## Funcionales
R1 identificar formato, modelo, ejercicio y revisión cuando sea determinable. R2 admitir registros de detalle sin cabecera mediante un perfil explícito y verificado, distinguiéndolos de una declaración completa. R3 interpretar campos preservando valores exactos y procedencia. R4 validar estructura, campos y relaciones documentadas. R5 producir errores tipados, con línea/posición/código sin exponer datos sensibles. R6 permitir generación sintética reproducible. R7 mantener esquemas por ejercicio/revisión. R8 soportar entrada explícita sin saltarse las comprobaciones de identidad.

## No funcionales
Resultados deterministas, sin acceso a red en procesamiento, límites configurables, memoria auxiliar aproximadamente constante para lectura progresiva, salvo validaciones globales justificadas; respuesta completa proporcional al resultado, trazabilidad normativa, pruebas de regresión, compatibilidad de API y catálogo versionado.

## Fuera de alcance inicial
Presentación telemática, cálculo de impuestos, informes fiscales definitivos, conexión a bancos, datos reales, formatos propietarios no documentados, modelos CRS/FATCA (cartera futura no autorizada) y frontend Angular. No se promete cobertura de todos los modelos ni certificación de la AEAT.
