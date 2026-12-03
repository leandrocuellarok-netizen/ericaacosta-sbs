# Anexo ADR-001 — Gobierno de datos para MORENO Business Desk

- **Estado:** propuesta de diseño; requiere validación legal, de privacidad y seguridad antes de producción.
- **Fecha:** 2026-12-03
- **Ámbito:** tratamiento de datos personales y comerciales en Argentina.
- **No constituye:** dictamen jurídico, evaluación de impacto concluida ni autorización para migrar datos reales.

## 1. Marco de referencia y regla de decisión

El diseño debe evaluarse frente a la Ley 25.326, su Decreto reglamentario 1558/2001 y las disposiciones/resoluciones vigentes de la Agencia de Acceso a la Información Pública (AAIP). La aplicabilidad concreta, las bases legales y los deberes del responsable deben ser confirmados por asesoría jurídica antes de recopilar o migrar información.

Las transferencias internacionales requieren un análisis específico conforme al artículo 12 de la Ley 25.326 y su reglamentación. No alcanza con elegir una región de hosting: deben relevarse destino efectivo, réplicas, backups, telemetría, soporte, subencargados y acceso remoto. Cuando corresponda, evaluar adecuación y garantías contractuales reconocidas por la AAIP. No presumir que un proveedor o país cumple sin revisar la configuración y los contratos vigentes.

Referencias oficiales:
- Ley 25.326: https://www.argentina.gob.ar/normativa/nacional/ley-25326-64790
- Decreto 1558/2001 (texto actualizado): https://www.argentina.gob.ar/normativa/nacional/70368/actualizacion
- AAIP — transferencias internacionales: https://www.argentina.gob.ar/transferencias-internacionales
- Resolución AAIP 198/2023: https://www.boletinoficial.gov.ar/detalleAviso/primera/296189/20231018
- Disposición DNPDP 60-E/2016: https://www.argentina.gob.ar/normativa/nacional/disposici%C3%B3n-60-2016-267922/actualizacion

## 2. Clasificación y tratamiento mínimo

| Clase | Ejemplos funcionales | Regla de minimización | Acceso propuesto |
|---|---|---|---|
| Pública | Normas, URLs oficiales, datos territoriales publicados | Conservar fuente, fecha de consulta y contexto; no enriquecer con datos personales innecesarios | Sitio público |
| Contacto operativo | Nombre, correo o teléfono de una contraparte que inicia o participa en una oportunidad | Recoger solo lo necesario para responder y gestionar la relación; registrar origen y finalidad | Originación asignada; administrador autorizado |
| Comercial confidencial | Interés, presupuesto declarado, estrategia, propuesta, honorarios y estado de negociación | Separar de la evidencia pública; evitar copiar contenido en logs o analítica | Originación asignada y roles expresamente autorizados |
| Documental restringida | Mandatos, contratos, documentación dominial o identificatoria | No solicitar por defecto. Requerir necesidad documentada, canal seguro y aprobación previa | Acceso puntual, justificado y auditado |
| Seguridad/auditoría | Actor, acción, recurso, fecha, resultado | Metadatos mínimos; no registrar tokens, contraseñas, DNI, teléfonos ni cuerpos documentales | Administradores de seguridad autorizados |

La clasificación es una política interna propuesta, no una declaración de que toda información de una categoría tenga idéntico tratamiento jurídico.

## 3. Finalidad, base y transparencia por campo

Antes de habilitar cada campo, mantener un inventario con:
- dato y categoría;
- finalidad específica y necesidad comercial;
- fuente y método de obtención;
- base jurídica validada para ese uso;
- información entregada al titular y, cuando corresponda, consentimiento;
- roles que pueden acceder;
- destinatarios/proveedores y transferencias;
- plazo o criterio de conservación;
- mecanismo de acceso, rectificación, actualización y supresión.

No inferir consentimiento por el mero envío de una consulta. No reutilizar contactos para campañas o finalidades distintas sin evaluación específica. Los datos de titulares de dominio, documentos de identidad y antecedentes registrales no deben incorporarse al CRM por conveniencia: exigir necesidad, proporcionalidad y revisión legal.

## 4. Retención, rectificación y eliminación

No fijar plazos arbitrarios en código. Antes del piloto con datos reales, aprobar una tabla de retención por clase y finalidad, con responsable y evento que inicia el cómputo.

| Clase | Evento de revisión | Resultado requerido |
|---|---|---|
| Contacto operativo | Consulta resuelta, relación cerrada o inactividad definida por política | Eliminar, anonimizar o conservar con fundamento documentado |
| Comercial confidencial | Oportunidad descartada o negociación concluida | Aplicar plazo aprobado; restringir acceso durante retención |
| Documental restringida | Finalización de la finalidad contractual/legal | Eliminar copias de trabajo y programar purga de backups según ciclo documentado |
| Auditoría | Vencimiento del plazo aprobado para seguridad y rendición de cuentas | Eliminar o anonimizar sin destruir evidencia que deba conservarse legalmente |

El procedimiento debe permitir localizar datos por titular y oportunidad, registrar solicitudes, verificar identidad proporcionalmente, rectificar datos inexactos y ejecutar supresión cuando corresponda. Las copias de seguridad deben tener ciclo de expiración y restauración que no reintroduzca indefinidamente datos ya eliminados; documentar excepciones legales y controles compensatorios.

## 5. Proveedores y transferencias: matriz obligatoria

Completar la matriz con evidencia contractual y técnica para cada proveedor finalista, antes de cargar datos reales.

| Dimensión | Evidencia a obtener | Criterio de no-go |
|---|---|---|
| Entidad contratante y roles | DPA/contrato, responsable, encargado y subencargados | Roles o instrucciones de tratamiento ambiguos |
| Ubicación efectiva | Región primaria, réplicas, backups, logs, soporte y acceso remoto | Destinos desconocidos o transferencia sin mecanismo validado |
| Transferencias | País de destino, evaluación de adecuación y salvaguardas aplicables | No poder justificar jurídicamente el flujo |
| Seguridad | MFA, cifrado, gestión de secretos, incidentes, certificaciones y reportes | Controles críticos no demostrables |
| Aislamiento | Prueba RLS/API por workspace y por recurso | Lectura o modificación cruzada entre organizaciones |
| Ciclo de vida | Exportación íntegra, rectificación, borrado y tratamiento de backups | No poder recuperar o eliminar datos de forma verificable |
| Costos | Usuarios, almacenamiento, egreso, auditoría, soporte, backups y crecimiento | Costo total no presupuestado |
| Salida/portabilidad | Formatos, APIs, asistencia de salida, borrado certificado | Lock-in que impida una migración razonable |

La comparación debe incluir al menos BaaS, backend propio administrado y CRM SaaS. Registrar fecha de consulta, versión de términos y evidencia para cada respuesta; los precios y regiones pueden cambiar.

## 6. Responsabilidades y respuesta a incidentes

Antes de producción, nombrar:
- responsable del tratamiento y punto de contacto para titulares;
- responsable técnico de seguridad;
- responsable operativo de altas, bajas y permisos;
- contacto de privacidad/legal;
- responsables de proveedores y subencargados.

Definir un procedimiento para detectar, contener, preservar evidencia, evaluar impacto, remediar y documentar incidentes. La evaluación legal determinará obligaciones y plazos de comunicación aplicables; no codificar plazos sin esa revisión.

## 7. Pruebas de aceptación adicionales

1. Un usuario solo puede consultar datos necesarios para su función y workspace.
2. Los logs no contienen valores de campos personales ni contenido documental.
3. La exportación de un expediente aplica el mismo control de acceso que su lectura y deja evento auditable.
4. Una solicitud de rectificación actualiza las vistas y evita que una importación antigua restaure silenciosamente el dato previo.
5. Una eliminación se propaga a índices, archivos derivados y backups según la política aprobada.
6. Un inventario de subencargados y destinos puede reconstruirse para cada proveedor.
7. El procedimiento de incidente se ensaya en entorno sintético y deja evidencia.
8. El backup se restaura en un entorno aislado y se verifica integridad y permisos.

## 8. Puertas de aprobación

No habilitar datos personales reales hasta que se cumplan todas:
- asesoría jurídica valida finalidades, bases, avisos y transferencias;
- responsable y encargados están identificados contractualmente;
- retención y ejercicio de derechos están aprobados;
- matriz de proveedor está completa con evidencia;
- aislamiento, autorización, MFA, auditoría y restauración pasan pruebas;
- existe responsable operativo e incidente de contacto;
- la interfaz informa de forma veraz qué datos se recogen, para qué y dónde se gestionan.

Hasta entonces, usar únicamente datos sintéticos y mantener la Mesa Operativa estática como herramienta local no autenticada, sin secretos ni expedientes confidenciales.
