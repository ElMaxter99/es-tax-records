# Plan de ejecución

Estado: desarrollo autorizado el 28-11-2026; revisión documental inicial en curso; ninguna fase de código iniciada.

| Fase | Entregable | Criterio de aceptación |
|---|---|---|
| 0 | Inventario de fuentes, búsqueda npm/GitHub, decisiones técnicas | Fuentes y revisiones verificadas; propietario aprueba alcance, licencia y runtime |
| 1 | Contrato de esquema y primer esquema 187 para un ejercicio elegido | Todos los campos trazables al documento oficial; revisión independiente de posiciones y reglas |
| 2 | Detección y resolución de versiones | Fixtures con/sin cabecera, esquemas incompatibles, desconocidos y colisiones producen resultados esperados |
| 3 | Lector genérico y validación estructural | Lectura exacta, errores localizados, límites y codificación comprobados |
| 4 | Generador sintético y validación semántica | Casos válidos y mutaciones reproducibles; comprobaciones entre registros solo cuando documentadas |
| 5 | Incorporar un segundo formato documentado | Mismo núcleo; diferencias expresadas en esquemas o extensiones justificadas |
| 6 | API pública, documentación de uso y rendimiento | Pruebas de integración Node, streaming, tipos y compatibilidad |
| 7 | Preparación OSS | Auditoría de datos, licencias, dependencias, nombre npm y paquete local; publicación requiere aprobación expresa |

Por fase: respetar alcance autorizado, implementar solo tras autorización, probar, registrar evidencia y revisar diff; consultar cambios de alcance o decisiones fiscales ambiguas. No dar por verificada una prueba no ejecutada.

## Encargo anterior (sustituido por la revisión documental inicial)
Realiza un análisis de solo lectura de este repo. Revisa las fuentes de docs/sources, confirma formatos y revisiones del 187, comprueba posibles paquetes existentes y propone decisiones para fase 0. No escribas código ni publiques nada.

## 2026-11-27 — Investigación de variantes de entrada
Priorizar antes de cerrar detector y catálogo: mapear formatos oficiales por ejercicio/revisión y posibles variantes por entidad (Inversis, Allfunds, Renta 4, letras referidas por el propietario). Distinguir formato de presentación AEAT de intercambio privado; no asumir equivalencia ni existencia de variantes sin evidencia. Buscar únicamente fuentes públicas o autorizadas, registrar procedencia y condiciones de reutilización; no usar datos reales ni documentación confidencial. No implementar adaptadores hasta verificar especificaciones. Aprobada la investigación, no una arquitectura concreta. Cambio documental, sin pruebas de código.


## 2026-11-27 — Lenguaje y precisión fiscal (decisión aprobada)
Primera versión en TypeScript, compilada a JavaScript para Node.js, sin dependencia de Express ni otros frameworks. Núcleo independiente, esquemas declarativos independientes del lenguaje y contrato compatible con JSON. Exactitud decimal obligatoria: representar importes, participaciones, valores liquidativos y porcentajes mediante cadenas decimales exactas en la API, respetando escala y signo del esquema; no usar coma flotante ni redondeos silenciosos para estos valores. Si se requieren operaciones, usar aritmética exacta (por ejemplo, enteros de precisión arbitraria con escala explícita). Pruebas específicas de precisión obligatorias. Rust se aplaza: su coste de compilación, distribución y mantenimiento no se justifica con Node/Express como único entorno de uso manual actual. Reevaluar ante demanda real o límites medidos; una CLI interoperable es una posibilidad futura, no compromiso. No autoriza implementación ni publicación.

## Revisión documental inicial aprobada — seguimiento único
- [x] Inventario (véase tabla de revisión a continuación): tabla mínima de documento, propósito, decisiones y solapes; permite localizar información sin abrir todos los archivos.
- [ ] Consolidación: comprobar todas las decisiones aprobadas contra docs/decisions.md; cada una tiene referencia principal y ninguna queda solo en chat.
- [ ] Coherencia: eliminar contradicciones conocidas, duplicidades y requisitos obsoletos sin perder acuerdos; enlaces a referencias principales.
- [x] AGENTS.md: cualquier agente entiende autonomía, límites, prohibiciones y cuándo consultar; sin contradicciones.
- [ ] Verificación final: revisión independiente usando solo el repositorio; describir alcance, restricciones, valores por defecto y estado correctamente.
Registrar aquí tareas terminadas, pendientes, bloqueadas y evidencia real de pruebas. Las cinco tareas están aprobadas, no certificadas como completadas. Después, investigar el 187 y preparar tareas de implementación con criterios verificables. No escribir código antes de superar la revisión y D1–D5.

## Modelo 187 — preparación documental aprobada, pendiente de ejecución
Alcance: ejercicios 2020 hasta el más reciente con especificación oficial disponible. Investigar todos, implementar primero el más reciente documentado y después hacia atrás, reutilizando esquemas solo con equivalencia verificada. Completar todo el alcance antes del segundo modelo.
- [ ] 187-D1 Auditoría oficial: ficha por ejercicio con fuentes, fecha de consulta, cambios, copias si reutilización permitida y matriz de diferencias (posiciones, longitudes, tipos, signos, decimales, codificación y reglas). Agrupar equivalencias verificadas; señalar incertidumbres sin asumirlas. Aceptación: trazabilidad suficiente para implementar sin inventar reglas; dudas bloqueantes resueltas antes de implementar lo afectado.
- [ ] 187-D2 Borradores de esquemas: por revisión distinta, campos, posiciones, longitudes, tipos, signos, escala y validaciones con referencia exacta a fuente. Aceptación: borradores legibles y cobertura de cada ejercicio, sin código de motor.
- [ ] 187-D3 Contrato JSON común: estructura y ejemplos mínimos para todos los ejercicios; decimales exactos como cadenas, metadatos, modos y trazabilidad conforme a decisiones y privacidad. Aceptación: contrato documentado coherente con esquemas y acuerdos.
- [ ] 187-D4 Catálogo de diagnósticos: código estable, mensaje, nivel, posición, regla y referencia al esquema; ejemplos y mapeo a campos, sin valores sensibles en diagnósticos. Aceptación: coherencia con contrato y modos estricto/tolerante.
- [ ] 187-D5 Casos de prueba documentales: por ejercicio al menos un válido, inválido y límite, sintéticos, resultados exactos esperados y referencias oficiales; incluir signos, escala y totales cuando proceda. Aceptación: casos reproducibles coherentes con contrato y reglas, todavía sin tests ejecutables.
Estas cinco tareas son una base reutilizable para futuros modelos, adaptada a sus fuentes y formatos; no autorizan implementar ni ampliar catálogo automáticamente.

## Ampliación inmediata tras completar el 187 — aprobada
Los siguientes 15 modelos forman parte del plan de desarrollo, no de una aspiración a largo plazo. Tras completar y verificar el 187 (2020 en adelante), continuar con 189, 198, 193, 194, 192, 196, 188, 181, 171, 170, 174, 195, 199, 172 y 173. Orden inicial propuesto según afinidad financiera; revisar dependencias y disponibilidad de fuentes sin excluir modelos unilateralmente. Para cada modelo repetir D1 auditoría oficial, D2 esquemas, D3 contrato JSON, D4 diagnósticos y D5 casos sintéticos; después implementar, integrar y ejecutar regresiones cuando esté autorizado. Determinar ejercicios aplicables y formato oficial individualmente; no asumir compatibilidad ni existencia de diseños históricos. Validar reutilización del núcleo con el segundo modelo antes de ampliar sucesivamente. La ejecución está autorizada tras superar las puertas documentales.

## Alcance temporal común aprobado
Los 16 modelos abarcarán desde el ejercicio 2020 (o su primer ejercicio aplicable si es posterior) hasta el último ejercicio con especificación oficial disponible. Verificar individualmente vigencia, revisiones y posibles sustituciones; no inventar ejercicios ni formatos. Este alcance prevalece sobre cualquier propuesta temporal anterior.

## Autonomía de ejecución aprobada
Una vez autorizada la implementación, avanzar sucesivamente por los 16 modelos aprobados sin pedir autorización por modelo, tras superar pruebas, actualizar documentación y resolver dudas fiscales del anterior. Detenerse ante ambigüedad fiscal, cambio de arquitectura o impedimento para cumplir requisitos. Mantener las restricciones de privacidad, publicación y alcance ya aprobadas.

## Catálogo futuro — propuesta pendiente de aprobación específica
Solo después de completar los 16 modelos comprometidos. Candidatos: 180 alquileres urbanos, 182 donativos, 184 atribución de rentas, 190 trabajo y actividades económicas, 345 previsión social, 347 terceros, 349 intracomunitarias, 390 resumen IVA, 296 no residentes, 291 cuentas de no residentes, 720 patrimonio exterior, 721 criptoactivos exterior, 233 guarderías, 270 premios, 282 ayudas Canarias, 185 cotizaciones, 186 nacimientos y defunciones, 179 alquiler turístico (histórico sujeto a vigencia), 231 información país por país, 289 CRS, 290 FATCA, 379 pagos transfronterizos. Fuente de inventario: https://sede.agenciatributaria.gob.es/Sede/ayuda/disenos-registro/modelos.html y https://sede.agenciatributaria.gob.es/Sede/impuestos-tasas/declaraciones-informativas.html . Verificar disponibilidad, vigencia y formato por ejercicio; XML y otros formatos requieren evaluar arquitectura antes de implementar. Reutilizar D1-D5 más implementación y regresión; no autoriza ejecución ni altera alcance actual. Objetivo eventual: inventariar todos los modelos AEAT con formatos documentados y clasificar los restantes, sin prometer compatibilidad universal.

## Visión y límites de ampliación aprobados
Objetivo a corto/medio plazo: completar íntegramente los 16 modelos comprometidos y sus ejercicios acordados, con pruebas y documentación. Los 22 candidatos futuros quedan aprobados como cartera de planificación, no autorizados para comenzar hasta orden expresa del propietario, incluso después de completar los 16. Visión final: cubrir progresivamente el ecosistema de formatos documentados de la AEAT con una biblioteca mantenible y escalable; inventariar y evaluar formatos y límites antes de ampliar, sin prometer cobertura universal no verificada. Reutilizar el ciclo documental, implementación y regresión por modelo; evitar duplicación y cambios arquitectónicos sin aprobación.

## Puerta de aceptación arquitectónica
Aplicar los principios aprobados en docs/decisions.md a cada modelo. Antes de avanzar, comprobar reutilización del núcleo, trazabilidad de esquemas, ausencia de duplicación innecesaria y regresión de modelos previos. Completar revisión documental inicial y D1–D5 antes de iniciar código.

## Criterios globales de aceptación aprobados
- [ ] Alcance: los 16 modelos comprometidos y todos sus ejercicios aplicables desde 2020 hasta el último oficialmente documentado, con matriz de cobertura explícita, fuentes y esquemas trazables.
- [ ] Calidad: precisión decimal exacta, pruebas de regresión completas y satisfactorias para el alcance, documentación coherente y evidencia de ejecución; no declarar cobertura no verificada.
- [ ] Operatividad: modo estricto por defecto, tolerante opcional, contrato JSON estable, procesamiento local y ausencia de datos sensibles en salidas automáticas (logs, telemetría y diagnósticos no solicitados); respetar el detalle debug explícito y las reglas de privacidad aprobadas.
La aceptación global exige cumplir los tres bloques; los 22 candidatos futuros quedan excluidos. No equivale a autorización de implementación o publicación.

## Rendimiento provisional aprobado
Lectura progresiva, sin cargar el fichero completo ni mantener copias innecesarias. Objetivo: memoria auxiliar del lector aproximadamente constante respecto al número de registros, con excepciones justificadas para validaciones globales; la API inicial devuelve resultados completos, cuya memoria sí crece con los registros y diagnósticos acumulados. Medir ambas magnitudes por separado con fixtures sintéticos crecientes, además de tiempo y bloqueo del event loop. No fijar umbrales numéricos hasta disponer de mediciones y volúmenes representativos. Pendiente de implementación y verificación.

## Escenarios de rendimiento aprobados
Generar exclusivamente datos sintéticos conformes a los esquemas, con 1.000, 10.000, 100.000 y 1.000.000 de registros. Medir tiempo, pico de memoria y bloqueo del event loop de Node.js; documentar entorno y resultados reproducibles. Son escenarios de prueba, no límites de capacidad ni garantías de rendimiento. No solicitar ficheros reales al propietario. Pendiente de ejecución.

## Compatibilidad y distribución aprobadas
Node.js: versión mínima LTS mantenida al iniciar desarrollo, concretar y documentar entonces. ESM principal, declaraciones TypeScript incluidas, evitar dependencias innecesarias respetando autorización previa. Compatibilidad con Express obligatoria para aceptación inicial: demostrar mediante ejemplo documentado y pruebas de integración ejecutables en una aplicación Express, incluyendo procesamiento y errores. El núcleo sigue independiente de Express; no confundir independencia con compatibilidad opcional. Navegadores, CommonJS y otros entornos fuera del alcance obligatorio inicial. Preparar paquete local; publicación requiere autorización expresa. Pendiente de implementación y pruebas.

## Base de API pública aprobada
Función asíncrona independiente de Express que recibe un stream de entrada y admite identificador de formato opcional (detección automática por defecto, según acuerdo previo). Devuelve resultado completo compatible con JSON con estado, datos, errores, advertencias y estadísticas. Preservar modos estricto/tolerante y normal/debug independientes, exactitud decimal, privacidad y validaciones globales. Nombres, tipos y estructura definitiva pendientes del contrato documental D3; verificar integración Express. La implementación queda condicionada a las puertas de arranque.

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

## Evidencia de revisión inicial — 28-11-2026

| Documento | Propósito / referencia principal | Solapes |
|---|---|---|
| README | Entrada y enlaces | Decisiones técnicas |
| AGENTS / CLAUDE | Reglas de ejecución / puente | Decisiones y estado |
| PLANS | Seguimiento y aceptación | Alcance y decisiones |
| PROJECT-STATE | Estado actual | Plan |
| DEVELOPMENT-LOG | Historial de sesiones | Decisiones históricas |
| docs/decisions | Referencia normativa | Todos los anteriores |
| docs/requirements | Requisitos | Alcance y rendimiento |
| docs/architecture | Diseño incremental | Detección y API |
| docs/detection | Identificación y esquemas | API y decisiones |
| docs/api | Contrato preliminar | Modos, privacidad |
| docs/testing | Estrategia de pruebas | Seguridad y rendimiento |
| docs/models/README | Catálogo | Alcance de plan |
| docs/sources/README | Inventario y método de fuentes | D1 |
| CONTRIBUTING | Normas de contribución | Seguridad y licencia |

Inventario contrastado con árbol Git de master. Primera corrección de incoherencias: autorización de arranque, catálogo, ESM, modos, detalle, esquemas externos y memoria de respuesta. Consolidación completa y revisión independiente no certificadas; quedan abiertas. No se han ejecutado pruebas ni verificado fuentes fiscales.

## Segunda revisión — 28-11-2026

Revisadas las instrucciones y referencias normativas; AGENTS.md explicita alcance, autonomía y límites. Consolidación y coherencia avanzadas, no certificadas completas. Verificación independiente pendiente: requiere otra revisión que no dependa del agente autor. Se ha localizado documentación pública del 187 como reconocimiento preliminar, sin cerrar D1 ni iniciar D2–D5. Véase [inventario preliminar 187](docs/models/187-sources.md). Node.js 22 es la línea LTS mínima mantenida a fecha de arranque según https://nodejs.org/en/about/previous-releases (verificado 28-11-2026). No hay pruebas de código ejecutadas.
