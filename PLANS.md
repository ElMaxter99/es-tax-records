# Plan de ejecución

Estado: diseño inicial; ninguna fase de implementación iniciada.

| Fase | Entregable | Criterio de aceptación |
|---|---|---|
| 0 | Inventario de fuentes, búsqueda npm/GitHub, decisiones técnicas | Fuentes y revisiones verificadas; propietario aprueba alcance, licencia y runtime |
| 1 | Contrato de esquema y primer esquema 187 para un ejercicio elegido | Todos los campos trazables al documento oficial; revisión independiente de posiciones y reglas |
| 2 | Detección y resolución de versiones | Fixtures con/sin cabecera, esquemas incompatibles, desconocidos y colisiones producen resultados esperados |
| 3 | Lector genérico y validación estructural | Lectura exacta, errores localizados, límites y codificación comprobados |
| 4 | Generador sintético y validación semántica | Casos válidos y mutaciones reproducibles; comprobaciones entre registros solo cuando documentadas |
| 5 | Incorporar 189 y 198 | Mismo núcleo; diferencias expresadas en esquemas o extensiones justificadas |
| 6 | API pública, documentación de uso y rendimiento | Pruebas de integración Node, streaming, tipos y compatibilidad |
| 7 | Preparación OSS | Auditoría de datos, licencias, dependencias, nombre npm y paquete local; publicación requiere aprobación expresa |

Por fase: leer contexto, proponer cambios y alcance, obtener aprobación, implementar, probar, registrar evidencia, revisar diff y detenerse. No dar por verificada una prueba no ejecutada.

## Primer encargo para Codex
Realiza un análisis de solo lectura de este repo. Revisa las fuentes de docs/sources, confirma formatos y revisiones del 187, comprueba posibles paquetes existentes y propone decisiones para fase 0. No escribas código ni publiques nada.

## 2026-11-27 — Investigación de variantes de entrada
Priorizar antes de cerrar detector y catálogo: mapear formatos oficiales por ejercicio/revisión y posibles variantes por entidad (Inversis, Allfunds, Renta 4, letras referidas por el propietario). Distinguir formato de presentación AEAT de intercambio privado; no asumir equivalencia ni existencia de variantes sin evidencia. Buscar únicamente fuentes públicas o autorizadas, registrar procedencia y condiciones de reutilización; no usar datos reales ni documentación confidencial. No implementar adaptadores hasta verificar especificaciones. Aprobada la investigación, no una arquitectura concreta. Cambio documental, sin pruebas de código.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.
