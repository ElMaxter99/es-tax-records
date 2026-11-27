# Estado vivo del proyecto

Actualizado: 2026-11-27.

## Estado confirmado
- Proyecto privado, orientado a futura distribución abierta en npm.
- TypeScript/Node.js independiente de frameworks. Solo planificación autorizada; no implementar ni publicar.
- Prioridad: detección inequívoca, esquemas versionados, exactitud fiscal y datos sintéticos.
- Modelo 187 como primer formato aprobado; segundo formato documentado por elegir. Especificaciones aún pendientes de auditoría campo a campo.

## Pendientes
- Auditar fuentes oficiales, revisiones, formatos y codificaciones.
- Investigar paquetes existentes, disponibilidad del nombre y licencia.
- Resolver decisiones técnicas propuestas en la documentación antes de implementar.

## Próxima acción
Ejecutar y verificar las cinco tareas de revisión documental de PLANS.md; después investigar el 187 y planificar implementación. No iniciar código sin autorización.

## Continuidad
Consultar DEVELOPMENT-LOG.md y el historial Git; actualizar este archivo al cerrar cada sesión con cambios materiales. Distinguir hechos verificados, propuestas, decisiones aprobadas y bloqueos.

## Decisión aprobada en la revisión
Extensibilidad pragmática: motor agnóstico por posiciones, esquemas separados, alcance inicial financiero; evitar abstracciones especulativas. Secuencia vigente: 187 y después un segundo formato documentado. Véase docs/decisions.md. Sigue pendiente la auditoría y autorización de código.

## Identificación y resultados parciales
Aprobados: autodetección o modelo explícito, verificación de compatibilidad, recuperación de registros válidos y diagnóstico por línea rechazada. Pendiente concretar API y tratamiento de errores globales. Sin autorización de implementación.

## 2026-11-27 — Investigación de variantes de entrada
Priorizar antes de cerrar detector y catálogo: mapear formatos oficiales por ejercicio/revisión y posibles variantes por entidad (Inversis, Allfunds, Renta 4, letras referidas por el propietario). Distinguir formato de presentación AEAT de intercambio privado; no asumir equivalencia ni existencia de variantes sin evidencia. Buscar únicamente fuentes públicas o autorizadas, registrar procedencia y condiciones de reutilización; no usar datos reales ni documentación confidencial. No implementar adaptadores hasta verificar especificaciones. Aprobada la investigación, no una arquitectura concreta. Cambio documental, sin pruebas de código.

## 2026-11-27 — Esquemas externos (decisión aprobada)
El propietario aprueba permitir que consumidores carguen definiciones propias sin modificar el motor ni esperar una publicación npm. Validar estructuralmente antes de usar, distinguir origen externo de catálogo oficial verificado y no resolver colisiones o ambigüedades silenciosamente. No implica certificar exactitud fiscal de esquemas externos. Mantener solución sencilla; contrato y mecanismo concretos pendientes. Solo documentación; no autoriza código ni publicación.

## 2026-11-27 — Política de errores (decisión aprobada)
Modo estricto por defecto: cualquier registro inválido invalida el fichero completo; no entregar registros como resultado válido, sí diagnósticos. Modo tolerante únicamente por activación explícita: devolver registros válidos y rechazados identificados con diagnósticos y estado parcial inequívoco. En ambos modos, formato desconocido o ambiguo y errores globales impiden procesar. Esta decisión concreta la recuperación parcial aprobada anteriormente. Contrato API pendiente; solo documentación, sin implementación.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.

## Estado vigente de acuerdos
Los acuerdos posteriores están registrados en docs/decisions.md; seguimiento de tareas en PLANS.md. Revisión documental autorizada, todavía no certificada como completa. Sin autorización de código ni publicación.

## Alcance histórico aprobado
187: ejercicios 2020 en adelante hasta el último oficialmente documentado; completar este alcance antes de otro modelo. Cinco tareas documentales pendientes en PLANS.md. Sin código autorizado.

Ampliación aprobada: tras completar 187, continuar con los 15 modelos de PLANS.md. Pendiente preparar y ejecutar sus tareas; sin código autorizado.

## Visión y límites de ampliación aprobados
Objetivo a corto/medio plazo: completar íntegramente los 16 modelos comprometidos y sus ejercicios acordados, con pruebas y documentación. Los 22 candidatos futuros quedan aprobados como cartera de planificación, no autorizados para comenzar hasta orden expresa del propietario, incluso después de completar los 16. Visión final: cubrir progresivamente el ecosistema de formatos documentados de la AEAT con una biblioteca mantenible y escalable; inventariar y evaluar formatos y límites antes de ampliar, sin prometer cobertura universal no verificada. Reutilizar el ciclo documental, implementación y regresión por modelo; evitar duplicación y cambios arquitectónicos sin aprobación.

Principios arquitectónicos incrementales aprobados y registrados en docs/decisions.md. Pendiente revisión documental de coherencia, auditoría oficial y preparación de esquemas; no hay implementación autorizada por estos acuerdos.

Criterios globales de aceptación aprobados en PLANS.md; pendientes de cumplimiento y verificación. Sin implementación ni pruebas ejecutadas por este cambio.
