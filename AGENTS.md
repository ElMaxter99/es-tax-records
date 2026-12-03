# Instrucciones de trabajo

Leer PROJECT-STATE.md, DEVELOPMENT-LOG.md, README.md, PLANS.md y docs/decisions.md antes de actuar; contrastar con Git. Desarrollo autorizado por el propietario el 28-11-2026. Seguir las puertas de aceptación del plan: revisión documental e independiente, D1–D5 del 187, implementación y pruebas, después los restantes 15 modelos en orden. Los 22 candidatos futuros no están autorizados.

- TypeScript para Node.js 22 o superior (mínimo inicial), ESM y declaraciones; núcleo independiente de Express, cuya integración debe probarse. KISS/YAGNI; esquemas declarativos versionados y externos validados, sin plugins especulativos.
- No inventar posiciones, codificaciones ni reglas fiscales: fuente oficial verificable y revisión humana. No identificar por longitud o nombre únicamente ni elegir por puntuación, fecha o primer candidato. Selección explícita también exige compatibilidad.
- Estricto y detalle normal por defecto; tolerante explícito con rechazos identificados y estado parcial; debug añade originales y trazabilidad sin cambiar resultados. Ambigüedad y fallos globales impiden éxito; ver decisiones para recuperación segura ante fallos globales.
- Preservar precisión decimal como cadenas, ceros iniciales y procedencia. Lectura progresiva interna, respuesta completa; validar campo, registro y fichero.
- Procesamiento local, sin red, telemetría ni persistencia automática. Nunca introducir datos fiscales reales, credenciales ni datos personales en repositorio, fixtures, logs o servicios externos.
- Autonomía para decisiones internas; consultar ambigüedad fiscal no resuelta, cambio arquitectónico o requisito inviable. No añadir dependencias sin aprobación, publicar npm ni cambiar visibilidad. Auditorías obligatorias según plan; verificar titular/año antes de LICENSE MIT.
- Código/API en inglés, documentación de usuario bilingüe. Pruebas negativas, regresión y evidencia reproducible; no avanzar de modelo sin superar criterios. No dar por terminada una fase sin fuentes, revisión y pruebas requeridas.
- Al cerrar cambios materiales actualizar PROJECT-STATE.md y DEVELOPMENT-LOG.md en el mismo conjunto de cambios; registrar decisiones, pruebas reales, bloqueos y próximo paso. Mantener PLANS.md como seguimiento único y docs/decisions.md como referencia normativa. No depender de chats ni memoria privada; CLAUDE.md solo remite aquí.
