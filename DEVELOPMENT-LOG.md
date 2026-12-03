# Diario de evolución

## 2026-11-27 — Planificación y continuidad entre agentes
- Objetivo: librería abierta de lectura y validación de registros fiscales españoles, inicialmente privada.
- El propietario solicita que cualquier agente pueda retomar el trabajo sin depender del historial de chat y que las decisiones relevantes queden documentadas.
- Se mantiene la prohibición de implementar código hasta autorización.
- Pendiente: auditoría de especificaciones y revisión conjunta de arquitectura.

## Formato de nuevas entradas
Fecha, objetivo, decisiones (estado y motivo), archivos modificados, fuentes y verificaciones, pruebas realmente ejecutadas, bloqueos y siguiente paso. Referenciar commits e issues cuando existan. No registrar conversaciones completas, secretos ni datos fiscales reales. Conservar entradas anteriores; corregir mediante nuevas entradas. Registrar decisiones arquitectónicas en el documento de decisiones existente, con alternativas, consecuencias y estado (propuesta/aprobada/sustituida).

## 2026-11-27 — Revisión de alcance y sobreingeniería
El propietario aprueba diseñar para extender e implementar solo necesidades reales (KISS/YAGNI). Se registra en docs/decisions.md, AGENTS.md y PROJECT-STATE.md. No se modifica código ni se ejecutan pruebas; cambio exclusivamente documental. Próximo paso: continuar revisión de requisitos y arquitectura con el propietario.

## 2026-11-27 — Revisión de detección y errores
El propietario aprueba autodetección y modelo explícito, así como informar qué líneas no se procesaron y recuperar las válidas. Se actualizan decisiones, instrucciones y estado. Solo documentación; sin pruebas de código. Pendiente definir errores globales y contrato de salida.

## 2026-11-27 — Investigación de variantes de entrada
Priorizar antes de cerrar detector y catálogo: mapear formatos oficiales por ejercicio/revisión y posibles variantes por entidad (Inversis, Allfunds, Renta 4, letras referidas por el propietario). Distinguir formato de presentación AEAT de intercambio privado; no asumir equivalencia ni existencia de variantes sin evidencia. Buscar únicamente fuentes públicas o autorizadas, registrar procedencia y condiciones de reutilización; no usar datos reales ni documentación confidencial. No implementar adaptadores hasta verificar especificaciones. Aprobada la investigación, no una arquitectura concreta. Cambio documental, sin pruebas de código.

## 2026-11-27 — Esquemas externos (decisión aprobada)
El propietario aprueba permitir que consumidores carguen definiciones propias sin modificar el motor ni esperar una publicación npm. Validar estructuralmente antes de usar, distinguir origen externo de catálogo oficial verificado y no resolver colisiones o ambigüedades silenciosamente. No implica certificar exactitud fiscal de esquemas externos. Mantener solución sencilla; contrato y mecanismo concretos pendientes. Solo documentación; no autoriza código ni publicación.

## 2026-11-27 — Política de errores (decisión aprobada)
Modo estricto por defecto: cualquier registro inválido invalida el fichero completo; no entregar registros como resultado válido, sí diagnósticos. Modo tolerante únicamente por activación explícita: devolver registros válidos y rechazados identificados con diagnósticos y estado parcial inequívoco. En ambos modos, formato desconocido o ambiguo y errores globales impiden procesar. Esta decisión concreta la recuperación parcial aprobada anteriormente. Contrato API pendiente; solo documentación, sin implementación.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.
Actualizados README.md, PLANS.md, AGENTS.md, PROJECT-STATE.md, docs/decisions.md y este diario. Solo documentación; sin pruebas de código. Pendiente revisar arquitectura y API detalladas antes de implementar.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.
Actualizados docs/decisions.md, AGENTS.md, docs/api.md, docs/testing.md, PROJECT-STATE.md y este diario. Próximo paso: concretar contrato de respuesta con el propietario.

## 2026-11-27 — Consolidación de acuerdos posteriores
Registrados en docs/decisions.md los acuerdos sobre detalle normal/debug, lectura progresiva, tres niveles de validación, detección, revisiones, pruebas, alcance 187 y autonomía neutral de agentes. PLANS.md contiene las cinco tareas aprobadas de revisión documental; AGENTS.md, PROJECT-STATE.md y README.md reflejan la orientación vigente. Revisión integral de documentos detallados y verificación independiente aún pendientes. Solo documentación; no se ejecutaron pruebas de código ni se autorizó implementación.

## 2026-11-27 — Alcance histórico y preparación del 187
Aprobado alcance desde 2020, completar 187 antes de ampliar, conservar fuentes cuando esté permitido y cinco tareas documentales en PLANS.md (auditoría, esquemas, contrato JSON, diagnósticos y casos sintéticos). Actualizados PLANS.md, docs/decisions.md, PROJECT-STATE.md y este diario. No se ejecutaron las tareas ni pruebas; solo planificación.

## 2026-11-27 — Ampliación del catálogo
El propietario aprueba los 15 modelos adicionales como continuación inmediata del 187. Registrado en PLANS.md, docs/decisions.md y PROJECT-STATE.md. Solo documentación; sin pruebas ni auditoría de formatos adicionales.

## 2026-11-27 — Consolidación de acuerdos de planificación
Registrados principios de arquitectura incremental, alcance de 16 modelos, límite histórico común, autonomía condicionada y cartera futura de 22 modelos no autorizados. Actualizados documentos de decisiones, plan, instrucciones y estado. Solo cambios documentales; sin pruebas ejecutadas ni revisión integral certificada.

## 2026-11-27 — Aceptación global
Registrados criterios de alcance, calidad y operatividad aprobados en PLANS.md y referencias en decisiones y estado. Cambio documental únicamente; sin pruebas ejecutadas.


## Arranque de desarrollo por el propietario
La orden expresa del propietario en una nueva sesión («empieza», «empieza a programar» o equivalente, referida a este plan) activa la ejecución de los 16 modelos aprobados. No hace falta otra confirmación general. Primero completar las cinco tareas de revisión documental de PLANS.md, incluida verificación independiente; después D1–D5 del 187, implementación y pruebas, y continuar por el orden aprobado. Las prohibiciones históricas de código corresponden a la etapa anterior a esa orden. Los acuerdos posteriores aprobados en docs/decisions.md prevalecen sobre propuestas antiguas; resolver contradicciones documentales inequívocas sin consultar, y consultar solo conflictos reales no resueltos. Mantener estado y diario, evidencias y commits. No publicar npm, cambiar visibilidad, añadir dependencias sin aprobación ni iniciar los 22 candidatos o automatización futura. Auditoría previa a apertura pública pendiente; no afirmar que es segura hasta verificarla.
Preparación de distribución: verificar titular y año de copyright antes de crear LICENSE MIT; no inventarlos. Preparar metadatos SPDX MIT, ESM, tipos, engines, contenido mínimo y paquete local; comprobar nombre npm, instalación desde tarball y ejemplo Express. No publicar. Las decisiones técnicas menores de empaquetado quedan delegadas dentro de los acuerdos.

## 2026-11-28 — Arranque autorizado y revisión inicial
El propietario ordena empezar a programar siguiendo el plan. Se contrasta el árbol Git y se leen los 15 documentos existentes. Se inventarían documentos en PLANS.md y se corrigen incoherencias iniciales de catálogo, autorización, API, modos, memoria y referencias normativas. Se mantiene la revisión independiente pendiente y no se inicia código ni D1–D5 antes de superar la puerta documental. No se ejecutan pruebas, no se verifican diseños oficiales ni se cambia visibilidad. Próximo paso: finalizar consolidación y verificación independiente, luego D1 del 187. Rama de trabajo separada de master para revisión.

## 2026-11-28 — Segunda revisión y reconocimiento preliminar del 187
El propietario reitera avanzar autónomamente. Se concretan Node.js 22 mínimo con fuente oficial y actualización de instrucciones, se corrigen referencias de arranque y contribuciones. Se localizan PDFs AEAT 2021/2022, se inspeccionan visualmente portada 2021 y página 2 de 2022, se contrastan referencias BOE de cambios 2020/2021/2022. La etiqueta histórica 2018 no coincide con portada 2021: documentado sin asumir equivalencia. Se añade docs/models/187-sources.md. No se obtuvieron hashes, no hay auditoría exhaustiva, revisión independiente ni pruebas de código. Siguiente paso: cerrar revisión documental y D1–D5. Sin publicación ni cambios de visibilidad.
