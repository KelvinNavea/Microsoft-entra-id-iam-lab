# Semana 4 — Gobernanza, auditoría de privilegios y cierre

## Objetivo técnico
Verificar el estado final del directorio tras el ciclo JML completo, confirmar que no queden privilegios huérfanos ni cuentas operativas activas y dejar el acceso elevado cerrado.

## Implementación
- **Auditoría de roles críticos:** Revisión de *Administrador global* para confirmar que el rol quede restringido a la cuenta principal y a `BreakGlass` (`bg-admin`), sin cuentas de prueba ni operativas con privilegios elevados.
- **Cierre de cuentas de prueba (Leaver):** Deshabilitación de `Finanzas Uno` y `Soporte Uno`, revocación de sesiones/tokens y verificación de membresías residuales.
- **Trazabilidad de cierre:** Validación en *Audit Logs* de `Disable account`, `Update user`, `Update StsRefreshTokenValidFrom Timestamp` y `Remove member from group`.
- **Contención de acceso elevado:** Desactivación de *Administración del acceso para los recursos de Azure* (`OFF`) al finalizar la gestión.

## Criterios de validación
- Cero cuentas de prueba habilitadas o con membresías activas.
- Roles privilegiados acotados y auditados.
- Acceso elevado en `OFF`.

## Evidencias
- Auditoría de asignaciones de *Administrador global* restringida a `BreakGlass` y `Kelvin Navea` en el ámbito de directorio.
- Revocación de sesiones y verificación de cuenta deshabilitada en `Finanzas Uno` (con 0 roles y 0 aplicaciones asignadas).
- Revocación de sesiones y verificación de cuenta deshabilitada en `Soporte Uno` (con 0 grupos, 0 aplicaciones y 0 roles asignados).
- Confirmación de baja de `Finanzas Uno` en los miembros de `GRP-IT-Soporte`.
- Registros de auditoría de cierre con eventos `Disable account`, `Update user`, `Update StsRefreshTokenValidFrom Timestamp` y `Remove member from group`.

