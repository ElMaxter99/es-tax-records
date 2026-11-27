# Registro de decisiones

Confirmado por conversación: un solo repo es-tax-records, privado durante PoC, futura intención OSS/npm, TypeScript para Node, no implementar en esta etapa, evitar confusiones de identificación, no usar ficheros reales iniciales.

Propuestas pendientes de aprobación: ESM, estrategia de documentación de tipos, Node LTS mínimo, licencia MIT o Apache-2.0, idioma de documentación (español inicial, inglés para publicación), cero dependencias cuando sea razonable, catálogo JSON declarativo, política SemVer para API y revisiones de catálogo, streaming, primer ejercicio concreto del 187 y orden 189/198.

Pendientes de investigación: disponibilidad exacta npm y nombres/marcas; proyectos similares y licencias; diseños exactos y encoding por ejercicio; reglas de extractos bancarios; reutilización de fuentes oficiales. No afirmar unicidad del proyecto ni disponibilidad del nombre.

Registrar decisiones futuras con contexto, alternativas, decisión, consecuencias, fecha y estado. Mantener el repo privado y no publicar hasta autorización.

## 2026-11-27 — Extensibilidad pragmática (aprobada)
Contexto: varios modelos y ejercicios, futura contribución abierta. Alternativas: motor específico financiero o plataforma universal anticipada. Decisión: núcleo agnóstico del dominio, lectura genérica por posiciones y esquemas separados; aplicar KISS/YAGNI. Implementar solo necesidades demostradas; no anticipar plugins, DSL de validación ni formatos innecesarios. Validar abstracciones progresivamente con 187, 189 y 198; el ejercicio concreto sigue pendiente. Consecuencia: ampliar cuando exista evidencia, sin comprometer exactitud ni detección segura. No autoriza implementación.

## 2026-11-27 — Identificación y resultados parciales (aprobada)
Admitir autodetección y selección explícita del modelo; validar compatibilidad en ambos casos y no adivinar ante ambigüedad. Permitir recuperar registros válidos e identificar cada registro no procesado con número de línea y diagnóstico; informar totales de procesados y rechazados. Un resultado parcial nunca equivale a éxito completo ni a declaración fiscal válida. Pendiente definir API, modo estricto, errores globales y límites de diagnóstico. No autoriza código.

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
