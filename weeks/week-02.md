# Semana 2 — Flujo Mover, RBAC (PoLP) y enrolamiento MFA

## Objetivo técnico
Simular una reasignación interna de área sin arrastrar privilegios innecesarios, delegar soporte bajo mínimo privilegio y comprobar la exigencia de MFA en el primer acceso.

## Implementación
- **Transferencia interna (Mover):** Reubicación de una cuenta de prueba desde Finanzas hacia `GRP-IT-Soporte`, removiendo la membresía anterior para evitar acumulación de accesos por antigüedad o cambios de rol.
- **Delegación RBAC (PoLP):** Asignación del rol *Administrador del departamento de soporte técnico* a `Soporte Uno` para tareas acotadas, descartando el uso de Administrador global en tareas operativas.
- **Primer inicio de sesión y MFA:** Cambio de contraseña obligatorio en el primer acceso y enrolamiento de MFA mediante aplicación autenticadora bajo los valores predeterminados de seguridad del tenant, verificando el ingreso posterior al portal de aplicaciones.

## Criterios de validación
- Membresía reflejada únicamente en el grupo destino (`GRP-IT-Soporte`).
- Permisos limitados al alcance del rol de soporte asignado.
- MFA activa y verificada en el acceso al portal de usuario.
