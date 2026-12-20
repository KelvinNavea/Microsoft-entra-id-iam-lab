# Semana 3 — Flujo Leaver, revocación de tokens y forense en logs

## Objetivo técnico
Ejecutar un offboarding completo que no dependa solo del bloqueo de cuenta, asegurando el corte de sesiones activas, la limpieza de RBAC/grupos y la correlación entre impacto funcional y registros.

## Implementación
- **Bloqueo de cuenta (Leaver):** Deshabilitación del inicio de sesión en `Soporte Uno` para cortar nuevos accesos interactivos.
- **Invalidación de sesiones y limpieza:** Revocación de sesiones activas y tokens de actualización (`Update StsRefreshTokensValidFrom`), seguida del retiro de `GRP-IT-Soporte` y del rol *Administrador del departamento de soporte técnico*.
- **Auditoría y correlación:** Contraste entre la pérdida de acceso en el portal de aplicaciones, los eventos de *Audit Logs* (deshabilitación, revocación de tokens, baja de grupo y `RoleManagement` / `Remove member from role`) y el rechazo en *Sign-in Logs* con código `50057` (*The user account is disabled*).

## Criterios de validación
- Pérdida efectiva de acceso sobre datos/aplicaciones tras revocar tokens.
- Trazabilidad completa en *Audit Logs* y *RoleManagement*.
- Intento posterior registrado en *Sign-in Logs* con error `50057`.

## Evidencias (`evidence/`)
- Secuencia numerada (1 a 6): sesión inicial, pérdida de acceso, rechazo de login, *Audit Logs*, *RoleManagement* y *Sign-in Logs* (`50057`).
