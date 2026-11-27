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
