# ADR-001 — Arquitectura segura para MORENO Business Desk

- **Estado:** Propuesta para revisión; no autoriza despliegue ni migración.
- **Fecha:** 2026-12-03
- **Contexto:** Issue #112.
- **Alcance:** separar inteligencia territorial pública de gestión comercial confidencial.

## 1. Decisión propuesta

Mantener VILANOVA AI MAP y el sitio público como contenido estático. Implementar MORENO Business Desk como aplicación independiente detrás de autenticación gestionada y una API/backend con autorización en servidor. Usar una base de datos relacional administrada con aislamiento por organización/espacio de trabajo y almacenamiento de objetos privado para documentos.

No implementar autenticación artesanal en frontend, no guardar secretos en el bundle público y no usar `localStorage` como repositorio de expedientes. La interfaz estática actual no debe considerarse CRM privado.

La elección de proveedor queda **pendiente** hasta validar presupuesto, jurisdicción y residencia de datos, requisitos contractuales, recuperación de cuenta, soporte, exportabilidad y costos de operación. No se afirma que exista backend o persistencia actualmente.

## 2. Límites de confianza y componentes

1. **Web pública:** mapa, fuentes públicas, metodología y formularios informativos. No contiene datos privados ni tokens privilegiados.
2. **Identidad:** proveedor gestionado compatible con OIDC/OAuth 2.0 Authorization Code + PKCE. MFA obligatorio para administración y recomendado para todo usuario con acceso a expedientes.
3. **API de negocio:** valida sesión, autorización y esquema en cada solicitud. El cliente nunca decide permisos.
4. **Base relacional privada:** oportunidades, etapas, tareas, participantes y registro de auditoría.
5. **Almacenamiento privado de documentos:** acceso temporal firmado y de corta duración, emitido después de autorización en servidor.
6. **Auditoría y operaciones:** eventos append-only para accesos sensibles, altas, cambios, exportaciones y cambios de permisos; alertas ante actividad anómala.

## 3. Roles mínimos

| Rol | Permisos propuestos |
|---|---|
| Administrador | Gestiona usuarios, roles, configuración y todos los expedientes del espacio autorizado. |
| Originación | Crea y actualiza oportunidades asignadas; registra contactos y seguimientos; no administra usuarios ni políticas. |
| Consulta | Lectura de expedientes expresamente autorizados; sin exportación masiva ni cambios. |

Los permisos se aplican en servidor por recurso y acción. Denegar por defecto. Evitar roles globales implícitos. Toda operación debe comprobar pertenencia al espacio de trabajo y asignación del expediente cuando corresponda.

## 4. Modelo mínimo de datos

- `workspaces`: entidad/ámbito de aislamiento.
- `users` y `workspace_memberships`: identidad externa vinculada a roles.
- `opportunities`: identificador interno, tipo, estado, origen, responsable, ubicación general necesaria y timestamps.
- `evidence_sources`: URL original, tipo de evidencia, fecha de consulta, estado de acceso, fecha de revalidación y vínculo con oportunidad.
- `activities`: reuniones, tareas y próximos pasos.
- `documents`: metadatos y clave de objeto privado; nunca URL pública permanente.
- `commercial_terms`: honorarios acordados, moneda, hitos y estado de facturación/cobro, con permisos restringidos.
- `audit_events`: actor, acción, recurso, fecha, resultado y metadatos mínimos; no copiar secretos ni contenido documental.

Separar evidencia pública de afirmaciones de terceros, declaraciones no verificadas e hipótesis analíticas. Ningún estado de evidencia implica disponibilidad comercial, titularidad, zonificación ni factibilidad urbanística.

## 5. Controles obligatorios

- Sesiones seguras: cookies `HttpOnly`, `Secure`, `SameSite` cuando la arquitectura web lo permita; protección CSRF para operaciones con cookies.
- MFA, recuperación segura, revocación de sesiones y política de baja de usuarios.
- Validación de entrada en servidor, límites de tamaño/tipo para archivos y protección contra malware antes de habilitar descargas.
- Cifrado en tránsito y en reposo administrado por el proveedor; gestión y rotación de secretos fuera del repositorio.
- Autorización por recurso en cada endpoint; consultas siempre acotadas al workspace.
- Rate limiting, límites de exportación, registro de exportaciones y redacción de datos en logs.
- Política documentada de retención, eliminación, backup, restauración y respuesta a incidentes.
- URLs firmadas de corta duración para documentos, sin enlaces públicos indexables.
- No importar CSV locales hasta inventariar columnas, clasificar datos, validar duplicados y acordar conciliación. No subir datos personales reales a pruebas.

## 6. Alternativas consideradas

| Alternativa | Ventajas | Riesgos / criterio |
|---|---|---|
| Backend propio con identidad gestionada + PostgreSQL administrado | Control del modelo de permisos, auditoría y portabilidad. | Mayor esfuerzo de implementación y operación; requiere responsable de seguridad y backups probados. |
| Plataforma integrada BaaS con Auth + Postgres + Storage | Menor tiempo inicial y políticas de acceso integradas. | Verificar RLS, aislamiento multi-tenant, exportación, residencia, límites, costos y dependencia del proveedor. |
| CRM SaaS existente | Funciones comerciales maduras y menor mantenimiento de infraestructura. | Validar personalización territorial, exportabilidad, permisos granulares, costo por usuario y tratamiento de documentos. |
| Mantener la Mesa Operativa estática | Sin costo de backend inmediato. | Rechazada para datos confidenciales: no provee autenticación ni autorización de servidor. Puede permanecer solo como herramienta local no confidencial con advertencias claras. |

**Recomendación provisional:** evaluar primero BaaS gestionado frente a backend propio administrado, con una prueba de concepto de aislamiento por workspace y exportación completa. No elegir proveedor por conveniencia de frontend ni por precio inicial aislado.

## 7. Pruebas de aceptación antes de producción

1. Acceso anónimo a rutas y API privadas: denegado.
2. Usuario de consulta intentando crear, editar o exportar: denegado.
3. Usuario de un workspace intentando leer IDs de otro: denegado.
4. Usuario sin asignación intentando abrir un expediente: denegado.
5. Revocación de sesión y baja de usuario: acceso posterior denegado.
6. Exportación masiva: permiso explícito, límite, auditoría y registro de actor.
7. Documentos: almacenamiento privado, URL firmada expirada/revocada y validación de tipo/tamaño.
8. Recuperación desde backup en entorno aislado: restauración comprobada.
9. Logs: sin contraseñas, tokens, DNI, teléfonos ni contenido documental.
10. Pruebas de migración: conteo antes/después, detección de duplicados y conciliación; sin pérdida silenciosa.

## 8. Secuencia de entrega

**Fase A — Descubrimiento:** confirmar número de usuarios, presupuesto, jurisdicción, clasificación de datos, retención y responsable operativo.

**Fase B — Prueba técnica:** comparar dos proveedores finalistas; demostrar login, MFA, aislamiento entre workspaces, permisos de expediente, auditoría y exportación de datos sintéticos.

**Fase C — MVP privado:** usuarios y roles, oportunidades, actividades, fuentes y documentos privados; pruebas de seguridad automatizadas.

**Fase D — Migración controlada:** inventario de CSV locales, mapeo de campos, deduplicación, consentimiento/base legal cuando corresponda, importación por lotes y conciliación firmada.

**Fase E — Producción:** revisión de seguridad, backup/restore, monitoreo, política de incidentes, capacitación y aceptación explícita.

## 9. Condiciones de no-go

No pasar a producción si falta cualquiera de estos elementos: autorización server-side, aislamiento probado entre workspaces, MFA para administradores, recuperación y revocación de cuenta, backup restaurable, auditoría de exportaciones, política de retención, revisión de exposición de datos y responsable de incidentes.

## 10. Estado actual y limitaciones

Este ADR es documentación de diseño. No crea usuarios, APIs, base de datos, autenticación, almacenamiento ni persistencia. No migrar expedientes ni datos personales a esta arquitectura hasta aprobar proveedor, presupuesto, jurisdicción y controles. La Mesa Operativa estática permanece no autenticada y no debe usarse para secretos comerciales.

## Referencias técnicas para evaluación

- OpenID Foundation, OpenID Connect Core 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- IETF, OAuth 2.0 Security Best Current Practice (RFC 9700): https://www.rfc-editor.org/rfc/rfc9700
- OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
