# es-tax-records

Proyecto independiente con intención de código abierto, actualmente privado y en fase de diseño. Biblioteca JavaScript para Node.js destinada a identificar, leer y validar ficheros de declaraciones informativas españolas, inicialmente del ámbito financiero. No es un producto oficial de la AEAT ni asesoramiento fiscal.

No existe implementación ni paquete npm publicado. No usar con datos de producción.

## Documentación
- [Requisitos y alcance](docs/requirements.md)
- [Arquitectura](docs/architecture.md)
- [Detección y esquemas](docs/detection.md)
- [Fuentes oficiales](docs/sources/README.md)
- [Catálogo de modelos](docs/models/README.md)
- [API propuesta](docs/api.md)
- [Pruebas y seguridad](docs/testing.md)
- [Decisiones pendientes](docs/decisions.md)
- [Plan de ejecución](PLANS.md)
- [Instrucciones para Codex](AGENTS.md)
- [Contribuciones](CONTRIBUTING.md)

Principio fundamental: ante incertidumbre, fallar explícitamente; nunca interpretar silenciosamente un registro bajo un esquema incorrecto.
