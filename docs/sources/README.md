# Fuentes y trazabilidad

Fuentes localizadas el 27-11-2026:
- [AEAT: diseños de registro por modelo y ejercicio](https://sede.agenciatributaria.gob.es/Sede/ayuda/disenos-registro/modelos.html): índice oficial con ejercicios actuales y anteriores.
- [AEAT: diseño histórico 187, corrección de errores](https://sede.agenciatributaria.gob.es/static_files/Sede/Disenyo_registro/ant_100_199/archivos/Disenos_fisicos_logicos_OM_187_Correccion_errores_BOE.pdf): documento histórico, no asumir que aplica al ejercicio actual.
- [BOE](https://www.boe.es/): localizar órdenes, modificaciones y correcciones aplicables.
- [npm](https://www.npmjs.com/): investigar disponibilidad y bibliotecas existentes (pendiente).
- [GitHub](https://github.com/): investigar implementaciones existentes y licencias (pendiente).

## Procedimiento
Por cada modelo/ejercicio localizar diseño exacto, orden y modificaciones, validar vigencia y guardar URL, fecha de consulta, versión, hash SHA-256, páginas y responsable de revisión. Contrastar posiciones con el original, especialmente tablas PDF. Registrar discrepancias y detener implementación si no se resuelven. No inferir codificación ni reglas de otro ejercicio.

No se han descargado ni auditado íntegramente los diseños; no hay esquemas verificados todavía. Evitar redistribuir archivos de terceros hasta comprobar condiciones de reutilización. Enlazar fuentes oficiales; distinguir licencia del código de la documentación externa.

Reconocimiento preliminar posterior: [fuentes 187](../models/187-sources.md). La auditoría integral y los hashes siguen pendientes.
