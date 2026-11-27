# es-tax-records

Proyecto independiente con intención de código abierto, actualmente privado y en revisión documental de arranque. Biblioteca TypeScript para Node.js destinada a identificar, leer y validar ficheros de declaraciones informativas españolas, inicialmente del ámbito financiero. No es un producto oficial de la AEAT ni asesoramiento fiscal.

Desarrollo autorizado el 28-11-2026; aún no existe implementación ni paquete npm publicado. No usar con datos de producción.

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



Estado vigente: [PROJECT-STATE.md](PROJECT-STATE.md). Decisiones normativas: [docs/decisions.md](docs/decisions.md).
