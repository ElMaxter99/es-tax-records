# Registro de decisiones

Confirmado por conversación: un solo repo es-tax-records, privado durante PoC, futura intención OSS/npm, TypeScript para Node, implementación autorizada el 28-11-2026 tras las puertas documentales, evitar confusiones de identificación, no usar ficheros reales iniciales.

Las propuestas iniciales sobre ESM, Node LTS, licencia, idioma, versionado y alcance quedan sustituidas por los acuerdos aprobados posteriores. Los detalles internos de API y empaquetado se concretarán durante ejecución.

Pendientes de investigación: disponibilidad exacta npm y nombres/marcas; proyectos similares y licencias; diseños exactos y encoding por ejercicio; reglas de extractos bancarios; reutilización de fuentes oficiales. No afirmar unicidad del proyecto ni disponibilidad del nombre.

Registrar decisiones futuras con contexto, alternativas, decisión, consecuencias, fecha y estado. Mantener el repo privado y no publicar hasta autorización.

## 2026-11-27 — Extensibilidad pragmática (aprobada)
Contexto: varios modelos y ejercicios, futura contribución abierta. Alternativas: motor específico financiero o plataforma universal anticipada. Decisión: núcleo agnóstico del dominio, lectura genérica por posiciones y esquemas separados; aplicar KISS/YAGNI. Implementar solo necesidades demostradas; no anticipar plugins, DSL de validación ni formatos innecesarios. Validar abstracciones progresivamente con 187, 189 y 198; el ejercicio concreto sigue pendiente. Consecuencia: ampliar cuando exista evidencia, sin comprometer exactitud ni detección segura. No autoriza implementación.

## 2026-11-27 — Identificación y resultados parciales (aprobada)
Admitir autodetección y selección explícita del modelo; validar compatibilidad en ambos casos y no adivinar ante ambigüedad. Permitir recuperar registros válidos e identificar cada registro no procesado con número de línea y diagnóstico; informar totales de procesados y rechazados. Un resultado parcial nunca equivale a éxito completo ni a declaración fiscal válida. API y límites de diagnóstico pendientes; modos y errores globales concretados en acuerdos posteriores. No autoriza código.

## 2026-11-27 — Investigación de variantes de entrada
Priorizar antes de cerrar detector y catálogo: mapear formatos oficiales por ejercicio/revisión y posibles variantes por entidad (Inversis, Allfunds, Renta 4, letras referidas por el propietario). Distinguir formato de presentación AEAT de intercambio privado; no asumir equivalencia ni existencia de variantes sin evidencia. Buscar únicamente fuentes públicas o autorizadas, registrar procedencia y condiciones de reutilización; no usar datos reales ni documentación confidencial. No implementar adaptadores hasta verificar especificaciones. Aprobada la investigación, no una arquitectura concreta. Cambio documental, sin pruebas de código.

## 2026-11-27 — Esquemas externos (decisión aprobada)
El propietario aprueba permitir que consumidores carguen definiciones propias sin modificar el motor ni esperar una publicación npm. Validar estructuralmente antes de usar, distinguir origen externo de catálogo oficial verificado y no resolver colisiones o ambigüedades silenciosamente. No implica certificar exactitud fiscal de esquemas externos. Mantener solución sencilla; contrato y mecanismo concretos pendientes. Solo documentación; no autoriza código ni publicación.

## 2026-11-27 — Política de errores (decisión aprobada)
Modo estricto por defecto: cualquier registro inválido invalida el fichero completo; no entregar registros como resultado válido, sí diagnósticos. Modo tolerante únicamente por activación explícita: devolver registros válidos y rechazados identificados con diagnósticos y estado parcial inequívoco. En ambos modos, formato desconocido o ambiguo impide procesar; el tratamiento de fallos globales se concreta en los acuerdos posteriores. Esta decisión concreta la recuperación parcial aprobada anteriormente. Contrato API pendiente; solo documentación, sin implementación.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.


## 2026-11-27 — Privacidad y trazabilidad (decisiones aprobadas)
Procesamiento íntegramente local al entorno de ejecución, sin comunicaciones externas, telemetría ni persistencia automática de entradas o resultados. No incluir valores fiscales sensibles en logs ni diagnósticos. El consumidor controla el uso y almacenamiento posterior de los resultados. Conservar el texto original de cada campo y proporcionar su interpretación normalizada solo cuando el esquema sea inequívoco y la validación correspondiente sea correcta; no adivinar ni corregir silenciosamente. Respetar el modo estricto y el tolerante explícito; la forma exacta de la doble representación queda pendiente. La conservación del original en el resultado no implica persistencia ni exposición en diagnósticos. Solo documentación, sin implementación ni pruebas ejecutadas.

## 2026-11-27 — Acuerdos posteriores aprobados (prevalecen sobre propuestas anteriores)
- Respuesta: separar datos normalizados, originales y metadatos. Detalle normal por defecto: normalizados, diagnósticos y procedencia mínima; debug opcional añade originales, posiciones, esquema y reglas aplicadas. Independiente del modo estricto/tolerante; no altera validaciones, precisión ni resultados. Sin logs sensibles ni persistencia automática, tampoco en debug. Recuperar originales reprocesando la entrada si es necesario.
- Lectura progresiva interna desde V1; API inicial devuelve resultado completo, no streaming público obligatorio. No entregar resultados definitivos estrictos antes de validar todo. El resultado completo puede consumir memoria proporcional a su tamaño.
- Validación de campo, registro y fichero según fuentes verificadas; recuentos, totales y coherencia cuando proceda. Fallo global obligatorio impide declarar válido el fichero incluso en tolerante; recuperar registros individuales cuando sea seguro, marcados como parciales. No inventar reglas.
- Detección automática por defecto de modelo, ejercicio y variante cuando inequívocos; selección explícita opcional, siempre verificar compatibilidad. Ambigüedad exige selección explícita, nunca aproximación.
- Versionado básico: revisiones de esquema independientes e inmutables, identificador, fuente y fecha de verificación; devolver revisión utilizada y permitir fijarla. Reproducibilidad con misma revisión, motor y configuración. Distinguir oficial, variante documentada y externo. Sin gestor avanzado, actualizaciones automáticas ni investigación histórica exhaustiva inicial.
- Cada formato oficial requiere fuentes identificables y fixtures sintéticos válidos, inválidos y límite; resultados esperados independientes, exactitud de signos, escala, importes y totales; regresión de formatos previos obligatoria.
- Completar 187 de extremo a extremo antes de un segundo formato documentado que demuestre reutilización. Orden posterior y alcance sustituidos por las ampliaciones aprobadas más abajo; ejercicio inicial: el más reciente oficialmente documentado.
- Agentes neutrales al proveedor: autonomía en implementación interna, organización, refactorización y optimización dentro de requisitos y alcance autorizado. Consultar al propietario ante ambigüedad fiscal no resuelta, cambio de decisión aprobada o requisito inviable. No declarar terminado sin pruebas, resultados verificados y documentación. GitHub es fuente de verdad; AGENTS.md central, archivos específicos solo referencias.
- Documentación KISS: una referencia principal por decisión, enlaces en otros documentos; reglas críticas visibles en AGENTS.md. Reutilizar documentos existentes. Un único plan de seguimiento con tareas pendientes, terminadas, bloqueadas y evidencia de pruebas. No añadir marcas especulativas de revisión futura.
- Aprobada revisión documental completa antes de planificar implementación del 187; cinco tareas y criterios en PLANS.md. No autoriza código todavía.

## 2026-11-27 — Alcance histórico del 187 y preparación (aprobado)
Soportar desde ejercicio 2020 hasta el más reciente oficialmente documentado; investigar diferencias, empezar por el más reciente y añadir anteriores con regresión, completar 187 antes de otro modelo. Conservar copias de fuentes oficiales cuando sus condiciones de reutilización lo permitan, siempre con procedencia y fecha de consulta. Cinco tareas documentales aprobadas en PLANS.md; ninguna ejecutada todavía.

## 2026-11-27 — Ampliación aprobada
Los 15 modelos adicionales enumerados en PLANS.md se desarrollarán inmediatamente después de completar el 187, no como objetivo remoto. Alcance total: 16 modelos. Aplicar las cinco tareas documentales por modelo y verificar fuentes y ejercicios. Sin autorización de código todavía.

## Alcance temporal común aprobado
Los 16 modelos abarcarán desde el ejercicio 2020 (o su primer ejercicio aplicable si es posterior) hasta el último ejercicio con especificación oficial disponible. Verificar individualmente vigencia, revisiones y posibles sustituciones; no inventar ejercicios ni formatos. Este alcance prevalece sobre cualquier propuesta temporal anterior.

## Autonomía de ejecución aprobada
Una vez autorizada la implementación, avanzar sucesivamente por los 16 modelos aprobados sin pedir autorización por modelo, tras superar pruebas, actualizar documentación y resolver dudas fiscales del anterior. Detenerse ante ambigüedad fiscal, cambio de arquitectura o impedimento para cumplir requisitos. Mantener las restricciones de privacidad, publicación y alcance ya aprobadas.

## Visión y límites de ampliación aprobados
Objetivo a corto/medio plazo: completar íntegramente los 16 modelos comprometidos y sus ejercicios acordados, con pruebas y documentación. Los 22 candidatos futuros quedan aprobados como cartera de planificación, no autorizados para comenzar hasta orden expresa del propietario, incluso después de completar los 16. Visión final: cubrir progresivamente el ecosistema de formatos documentados de la AEAT con una biblioteca mantenible y escalable; inventariar y evaluar formatos y límites antes de ampliar, sin prometer cobertura universal no verificada. Reutilizar el ciclo documental, implementación y regresión por modelo; evitar duplicación y cambios arquitectónicos sin aprobación.

## Principios generales de arquitectura aprobados (2026-11-27)
Núcleo común independiente de modelos fiscales; esquemas declarativos versionados por ejercicio o revisión cuando corresponda; lectores reutilizables por formato (longitud fija, XML u otros cuando sean necesarios y estén autorizados); validaciones específicas por modelo sin duplicar reglas comunes; regresión obligatoria antes de avanzar al siguiente modelo. Diseñar incrementalmente, sin construir infraestructura anticipada para los 38 modelos ni imponer estructura técnica concreta. Preservar extensibilidad, exactitud decimal y privacidad. Los cambios arquitectónicos materiales requieren consulta. Alcance comprometido: 16 modelos desde 2020 o primer ejercicio aplicable; 22 candidatos futuros no autorizados para ejecución. Las tareas documentales y la revisión de coherencia siguen pendientes; no se autoriza código por este acuerdo.

## Aceptación global aprobada
Los tres bloques de aceptación de PLANS.md (alcance, calidad y operatividad) son obligatorios para declarar completa la biblioteca en su alcance comprometido. No incluyen los 22 candidatos futuros.

## Rendimiento provisional aprobado
Lectura progresiva, sin cargar el fichero completo ni mantener copias innecesarias. Objetivo: memoria auxiliar del lector aproximadamente constante respecto al número de registros, con excepciones justificadas para validaciones globales; la API inicial devuelve resultados completos, cuya memoria sí crece con los registros y diagnósticos acumulados. Medir ambas magnitudes por separado con fixtures sintéticos crecientes, además de tiempo y bloqueo del event loop. No fijar umbrales numéricos hasta disponer de mediciones y volúmenes representativos. Pendiente de implementación y verificación.

## Escenarios de rendimiento aprobados
Generar exclusivamente datos sintéticos conformes a los esquemas, con 1.000, 10.000, 100.000 y 1.000.000 de registros. Medir tiempo, pico de memoria y bloqueo del event loop de Node.js; documentar entorno y resultados reproducibles. Son escenarios de prueba, no límites de capacidad ni garantías de rendimiento. No solicitar ficheros reales al propietario. Pendiente de ejecución.

## Compatibilidad y distribución aprobadas
Node.js: versión mínima LTS mantenida al iniciar desarrollo, concretar y documentar entonces. ESM principal, declaraciones TypeScript incluidas, evitar dependencias innecesarias respetando autorización previa. Compatibilidad con Express obligatoria para aceptación inicial: demostrar mediante ejemplo documentado y pruebas de integración ejecutables en una aplicación Express, incluyendo procesamiento y errores. El núcleo sigue independiente de Express; no confundir independencia con compatibilidad opcional. Navegadores, CommonJS y otros entornos fuera del alcance obligatorio inicial. Preparar paquete local; publicación requiere autorización expresa. Pendiente de implementación y pruebas.

## Base de API pública aprobada
Función asíncrona independiente de Express que recibe un stream de entrada y admite identificador de formato opcional (detección automática por defecto, según acuerdo previo). Devuelve resultado completo compatible con JSON con estado, datos, errores, advertencias y estadísticas. Preservar modos estricto/tolerante y normal/debug independientes, exactitud decimal, privacidad y validaciones globales. Nombres, tipos y estructura definitiva pendientes del contrato documental D3; verificar integración Express. No autoriza implementación todavía.

## Gestión de errores de API aprobada
Errores fiscales o de formato de entrada: resultado estructurado con reglas incumplidas; advertencias separadas según reglas oficiales. Fallos técnicos (lectura, interrupción del stream, configuración incorrecta): excepciones tipadas (rechazo de la promesa). No cerrar el proceso Node.js, no registrar automáticamente datos sensibles ni imponer códigos HTTP; la aplicación Express decide la respuesta. Documentar y probar ambos caminos, preservando modos y privacidad acordados. Pendiente de implementación y verificación.

## Versionado y mantenimiento aprobados
Versionado semántico de la biblioteca, independiente de las revisiones fiscales. Esquemas históricos inmutables; nuevas revisiones sin sobrescribir anteriores. Regresión histórica obligatoria y catálogo de modelos, ejercicios y revisiones por versión. Consultar fuentes oficiales durante mantenimiento, nunca automáticamente durante el procesamiento de ficheros. Cartera futura aprobada: evaluar automatización de detección de cambios oficiales y actualización de esquemas una vez completado el proyecto inicial de 16 modelos; no iniciar sin autorización expresa. Diseñar entonces controles de procedencia, revisión fiscal, pruebas y aprobación antes de incorporar cambios; mantener procesamiento local sin comunicaciones externas. No autoriza publicación ni implementación ahora.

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

## 2026-11-28 — Concreción del runtime y autonomía
Node.js 22 como mínimo inicial, por ser la línea LTS más antigua mantenida según https://nodejs.org/en/about/previous-releases (consulta 28-11-2026). Mantener ESM y declaraciones; verificar compatibilidad en CI. El propietario reitera autonomía para avanzar todos los pasos posibles; no modifica puertas documentales, requisitos de revisión humana, dependencias ni publicación. Las prohibiciones de implementación en entradas históricas describen su fecha, no una prohibición vigente tras la orden de arranque.
