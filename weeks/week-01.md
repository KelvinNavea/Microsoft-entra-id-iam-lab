# Semana 1 — Base de directorio, Break-Glass y Joiner

## Objetivo técnico
Establecer los cimientos del tenant de Microsoft Entra ID con separación clara entre administración de emergencia, cuentas operativas y segmentación inicial de identidades.

## Implementación
- **Dominio personalizado:** Verificación del dominio en el tenant para estandarizar UPNs y evitar operar únicamente sobre el sufijo inicial.
- **Cuenta de contingencia (Break-Glass):** Creación de `bg-admin` con rol de Administrador global, aislada de la cuenta de uso diario para contar con una vía de recuperación ante bloqueos de políticas o incidentes de autenticación.
- **Alta inicial (Joiner) y grupos:** Creación de usuarios de prueba y segmentación mediante grupos de seguridad (`GRP-Finanzas-Base` y `GRP-IT-Soporte`) como base para futuras asignaciones de acceso.

## Criterios de validación
- Dominio verificado y activo en el directorio.
- `bg-admin` diferenciada de la cuenta administrativa cotidiana.
- Grupos `GRP-Finanzas-Base` y `GRP-IT-Soporte` creados y listos para membresías.

## Evidencias (`evidence/`)
- Captura sanitizada de la vista de grupos de seguridad (`GRP-Finanzas-Base` y `GRP-IT-Soporte`).
