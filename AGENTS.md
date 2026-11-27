# Instrucciones de trabajo

Leer README.md, PLANS.md y los documentos relevantes antes de actuar. Actualmente solo está aprobada la planificación; no implementar hasta autorización del propietario.

- TypeScript compilado a JavaScript para Node.js, independiente de frameworks. ESM y declaraciones TypeScript incluidas están aprobados.
- No inventar posiciones, codificaciones, formatos ni reglas fiscales. Cada esquema debe tener fuente oficial verificable y revisión humana.
- No identificar por longitud o nombre únicamente. No resolver ambigüedad por puntuación, fecha más reciente o primer candidato.
- Conservar exactitud de importes, ceros iniciales y procedencia; no usar Number para importes decimales arbitrarios.
- Nunca introducir datos fiscales reales, credenciales ni datos personales en repositorio, fixtures, logs o servicios externos.
- Trabajar por fases, con pruebas negativas y evidencia reproducible. Informar de decisiones, riesgos, cambios y resultados reales.
- No publicar en npm, cambiar visibilidad, introducir dependencias sin aprobación.
- No dar una fase por terminada si faltan fuentes o pruebas. No iniciar fases fuera del alcance autorizado.

## Protocolo de continuidad obligatorio para todos los agentes

- Al empezar, leer PROJECT-STATE.md, DEVELOPMENT-LOG.md, README.md, PLANS.md y las decisiones relevantes; contrastar con Git y no asumir que el diario sustituye la evidencia.
- Registrar acuerdos relevantes del propietario, motivos, alternativas y pendientes. No convertir propuestas en decisiones aprobadas sin autorización explícita.
- Al cerrar una sesión con cambios materiales, actualizar PROJECT-STATE.md y añadir una entrada a DEVELOPMENT-LOG.md en el mismo conjunto de cambios; actualizar también documentación afectada. Indicar pruebas ejecutadas o no ejecutadas y bloqueos.
- Mantener AGENTS.md como fuente común; CLAUDE.md es solo un puente. Si otro agente necesita un archivo propio, debe remitir aquí sin duplicar reglas.
- No depender de memoria privada ni de chats anteriores. No almacenar datos sensibles ni transcripciones completas. Resolver contradicciones históricas mediante acuerdos posteriores explícitos; consultar conflictos reales no resueltos.

- Aplicar la decisión aprobada de extensibilidad pragmática en docs/decisions.md: KISS/YAGNI, núcleo agnóstico y esquemas separados; no introducir plugins, DSL ni soporte especulativo. Justificar abstracciones con necesidades reales.

- Respetar la decisión de identificación explícita o automática y resultados parciales trazables (docs/decisions.md). Nunca ocultar registros rechazados ni presentar resultados parciales como completos.

## 2026-11-27 — Esquemas externos (decisión aprobada)
El propietario aprueba permitir que consumidores carguen definiciones propias sin modificar el motor ni esperar una publicación npm. Validar estructuralmente antes de usar, distinguir origen externo de catálogo oficial verificado y no resolver colisiones o ambigüedades silenciosamente. No implica certificar exactitud fiscal de esquemas externos. Mantener solución sencilla; contrato y mecanismo concretos pendientes. Solo documentación; no autoriza código ni publicación.

## 2026-11-27 — Política de errores (decisión aprobada)
Modo estricto por defecto: cualquier registro inválido invalida el fichero completo; no entregar registros como resultado válido, sí diagnósticos. Modo tolerante únicamente por activación explícita: devolver registros válidos y rechazados identificados con diagnósticos y estado parcial inequívoco. En ambos modos, formato desconocido o ambiguo y errores globales impiden procesar. Esta decisión concreta la recuperación parcial aprobada anteriormente. Contrato API pendiente; solo documentación, sin implementación.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.

## Acuerdos vigentes posteriores
Leer [decisiones aprobadas](docs/decisions.md) y [plan único](PLANS.md). Estas instrucciones son neutrales al proveedor. Autonomía para decisiones internas dentro del alcance autorizado; consultar ambigüedades fiscales, cambios de acuerdos o requisitos inviables. No dar por terminado sin evidencia y documentación. Estricto y detalle normal por defecto; debug no cambia resultados, solo añade trazabilidad, sin logs sensibles. Validar campo, registro y fichero; nunca declarar válido un fichero con fallo global obligatorio. Lectura progresiva interna, respuesta completa inicial. No inventar reglas ni perder precisión. Completar 187 antes de un segundo formato. Revisión documental aprobada; código aún no autorizado.

## Autonomía de ejecución aprobada
Una vez autorizada la implementación, avanzar sucesivamente por los 16 modelos aprobados sin pedir autorización por modelo, tras superar pruebas, actualizar documentación y resolver dudas fiscales del anterior. Detenerse ante ambigüedad fiscal, cambio de arquitectura o impedimento para cumplir requisitos. Mantener las restricciones de privacidad, publicación y alcance ya aprobadas.

## Diseño incremental
Aplicar los principios arquitectónicos aprobados en docs/decisions.md: núcleo independiente, esquemas declarativos versionados, lectores por formato, validaciones reutilizables y regresión obligatoria. No anticipar infraestructura ni iniciar los 22 candidatos futuros sin autorización expresa.

## Compatibilidad y distribución aprobadas
Node.js: versión mínima LTS mantenida al iniciar desarrollo, concretar y documentar entonces. ESM principal, declaraciones TypeScript incluidas, evitar dependencias innecesarias respetando autorización previa. Compatibilidad con Express obligatoria para aceptación inicial: demostrar mediante ejemplo documentado y pruebas de integración ejecutables en una aplicación Express, incluyendo procesamiento y errores. El núcleo sigue independiente de Express; no confundir independencia con compatibilidad opcional. Navegadores, CommonJS y otros entornos fuera del alcance obligatorio inicial. Preparar paquete local; publicación requiere autorización expresa. Pendiente de implementación y pruebas.

## Documentación de desarrolladores aprobada
Código y API en inglés; documentación de usuario bilingüe español/inglés en Markdown dentro del repositorio. Entregables obligatorios: guía de inicio rápido, ejemplo funcional Express (recepción, procesamiento y errores), referencia API (funciones, parámetros, tipos, resultados y excepciones), catálogo de compatibilidad por modelo/ejercicio/revisión, guía de mantenimiento (modelos, esquemas y pruebas) e historial de cambios. Mantener ambas versiones lingüísticas sincronizadas con el código y verificar ejemplos mediante pruebas automatizadas cuando sea posible. No crear web documental independiente inicialmente. Pendiente de elaboración y verificación; no autoriza implementación ni publicación.

## Integración continua aprobada
GitHub Actions para comprobación de tipos, compilación, pruebas unitarias, integración Express y regresión fiscal en pushes y pull requests. Corregir fallos antes de cerrar tareas o avanzar de modelo. Pruebas de rendimiento costosas en ejecuciones específicas. Usar datos sintéticos y permisos mínimos. El propietario manifiesta intención de hacer público el repositorio personalmente; no cambiar visibilidad ni publicar paquetes por este acuerdo. Antes de abrirlo, revisar secretos, datos sensibles, historial y derechos de reutilización. Pendiente de implementación y verificación.

## Auditorías de seguridad obligatorias aprobadas
Antes de hacer público el repositorio, auditar archivos e historial accesible, credenciales, datos fiscales/personales y derechos de redistribución; resolver hallazgos antes de apertura. Antes de aceptar la biblioteca, auditar seguridad de entradas, consumo de recursos, dependencias, privacidad, logs y comunicaciones externas; documentar evidencia y resolver hallazgos bloqueantes. Ambas auditorías pendientes; no cambiar visibilidad ni publicar por este acuerdo.

## Licencia aprobada
MIT para el código original de la biblioteca. Preparar LICENSE y metadatos SPDX MIT con titular y año verificados; respetar por separado licencias de dependencias y condiciones de reutilización de fuentes oficiales, sin relicenciar material de terceros. La decisión de licencia no autoriza cambiar visibilidad ni publicar en npm. Pendiente materializar y verificar los archivos de licencia durante la preparación de distribución.


## Arranque de desarrollo por el propietario
La orden expresa del propietario en una nueva sesión («empieza», «empieza a programar» o equivalente, referida a este plan) activa la ejecución de los 16 modelos aprobados. No hace falta otra confirmación general. Primero completar las cinco tareas de revisión documental de PLANS.md, incluida verificación independiente; después D1–D5 del 187, implementación y pruebas, y continuar por el orden aprobado. Las prohibiciones históricas de código corresponden a la etapa anterior a esa orden. Los acuerdos posteriores aprobados en docs/decisions.md prevalecen sobre propuestas antiguas; resolver contradicciones documentales inequívocas sin consultar, y consultar solo conflictos reales no resueltos. Mantener estado y diario, evidencias y commits. No publicar npm, cambiar visibilidad, añadir dependencias sin aprobación ni iniciar los 22 candidatos o automatización futura. Auditoría previa a apertura pública pendiente; no afirmar que es segura hasta verificarla.
Preparación de distribución: verificar titular y año de copyright antes de crear LICENSE MIT; no inventarlos. Preparar metadatos SPDX MIT, ESM, tipos, engines, contenido mínimo y paquete local; comprobar nombre npm, instalación desde tarball y ejemplo Express. No publicar. Las decisiones técnicas menores de empaquetado quedan delegadas dentro de los acuerdos.
