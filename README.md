# es-tax-records

Proyecto independiente con intención de código abierto, actualmente privado y en fase de diseño. Biblioteca TypeScript para Node.js destinada a identificar, leer y validar ficheros de declaraciones informativas españolas, inicialmente del ámbito financiero. No es un producto oficial de la AEAT ni asesoramiento fiscal.

No existe implementación ni paquete npm publicado. No usar con datos de producción.

## Documentación
- [Requisitos y alcance](docs/requirements.md)
- [Arquitectura](docs/architecture.md)
- [Detección y esquemas](docs/detection.md)
- [Fuentes oficiales](docs/sources/README.md)
- [Catálogo de modelos](docs/models/README.md)
- [API propuesta](docs/api.md)
- [Pruebas y seguridad](docs/testing.md)
- [Registro de decisiones](docs/decisions.md)
- [Plan de ejecución](PLANS.md)
- [Instrucciones para agentes de IA](AGENTS.md)
- [Contribuciones](CONTRIBUTING.md)

Principio fundamental: ante incertidumbre, fallar explícitamente; nunca interpretar silenciosamente un registro bajo un esquema incorrecto.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.
