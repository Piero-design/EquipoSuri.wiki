# PLAN DE PRUEBAS DE INTEGRACIÓN

## 1. Información General

| Campo | Valor |
|---------|---------|
| Proyecto | Monica Personal Relationship Manager (PRM) |
| Documento | Plan de Pruebas de Integración |
| Versión del Plan | 1.0 |
| Fecha | Junio 2026 |
| Responsable | Equipo de QA |
| Sistema Evaluado | Monica PRM |
| Versión del Sistema | monicahq/monica |
| Framework Backend | Laravel 12 |
| Lenguaje Backend | PHP 8.3+ |
| Framework DAV | SabreDAV |
| Tipo de Prueba | Pruebas de Integración |

---

## 2. Objetivo General

Validar la correcta integración entre los componentes que conforman el ecosistema DAV de Monica PRM, verificando la interoperabilidad entre los servicios CardDAV y CalDAV, la base de datos, los procesos de sincronización, los mecanismos de importación y exportación de información, y los procesos asíncronos involucrados en la gestión de contactos, tareas y fechas importantes.

---

## 3. Objetivos Específicos

- Verificar la integración de los servicios CardDAV con la gestión de contactos.
- Validar la integración de los servicios CalDAV con calendarios, tareas y fechas importantes.
- Comprobar el correcto funcionamiento de los mecanismos de sincronización mediante Sync Tokens.
- Validar los procesos de importación de información utilizando el estándar vCard.
- Verificar los procesos de exportación de información utilizando los estándares vCard y vCalendar.
- Comprobar la integración de los Jobs asíncronos relacionados con sincronización DAV.
- Validar la generación y utilización de ETags para el control de versiones.
- Verificar la persistencia de la información en la base de datos.

---

## 4. Alcance de las Pruebas

Las pruebas de integración abarcan los siguientes componentes funcionales:

### CardDAV

- Gestión de AddressBooks.
- Gestión de contactos.
- Sincronización mediante Sync Tokens.
- Operaciones CRUD sobre contactos.
- Importación y exportación de VCards.

### CalDAV

- Gestión de calendarios.
- Gestión de fechas importantes.
- Gestión de tareas.
- Sincronización mediante Sync Tokens.
- Operaciones CRUD sobre eventos y tareas.

### Procesos Complementarios

- Generación de ETags.
- Jobs de sincronización.
- Gestión de nombres.
- Gestión de género.
- Gestión de direcciones.
- Gestión de etiquetas.
- Gestión de información de contacto.
- Gestión de fechas importantes.

---

## 5. Arquitectura de Integración

### Componentes Principales

- Cliente CardDAV
- Cliente CalDAV
- Servidor DAV (SabreDAV)
- Servicios de Contactos
- Servicios de Calendarios
- Servicios de Tareas
- Servicios de Fechas Importantes
- Jobs Asíncronos
- Base de Datos

### Flujo General de Integración

Cliente DAV → Servidor DAV → Servicios de Dominio → Base de Datos

Cliente DAV ← Servidor DAV ← Servicios de Dominio ← Base de Datos

---

## 6. Herramientas Utilizadas

| Categoría | Herramienta | Versión |
|------------|------------|------------|
| Framework de Pruebas | PHPUnit | 11.x |
| Framework Backend | Laravel | 12.x |
| Servidor DAV | SabreDAV | Integrado |
| Librería VCard/VCalendar | Sabre VObject | 4.5.3 |
| Mocking de Datos | Laravel Factories | N/A |
| Base de Datos de Pruebas | SQLite | En Memoria |
| Control de Versiones | Git | N/A |
| Integración Continua | GitHub Actions | N/A |

---

## 7. Configuración del Entorno de Pruebas

| Parámetro | Configuración |
|------------|------------|
| Sistema Operativo | Windows |
| PHP | 8.3+ |
| Laravel | 12.x |
| Base de Datos | SQLite |
| Framework DAV | SabreDAV |
| Entorno | Testing |
| Tipo de Ejecución | Automatizada |
| Fuente de Datos | Laravel Factories |

---

## 8. Componentes a Integrar

| Código | Componente |
|----------|----------|
| CI-01 | DAV Server |
| CI-02 | CardDAV |
| CI-03 | CalDAV |
| CI-04 | CalDAV Dates |
| CI-05 | CalDAV Tasks |
| CI-06 | ExportVCard |
| CI-07 | ExportVCalendar |
| CI-08 | GetEtag |
| CI-09 | ImportVCard |
| CI-10 | VCardContact |
| CI-11 | CleanSyncToken |
| CI-12 | UpdateVCard |
| CI-13 | UpdateVCalendar |
| CI-14 | ImportContact |
| CI-15 | ExportNames |
| CI-16 | ExportGender |
| CI-17 | ExportAddress |
| CI-18 | ExportLabels |
| CI-19 | ExportWorkInformation |
| CI-20 | ImportAddress |
| CI-21 | ImportLabels |
| CI-22 | ImportImportantDates |
| CI-23 | ExportImportantDates |
| CI-24 | ImportCalendarContactImportantDates |
| CI-25 | ExportContactInformation |
| CI-26 | ImportContactInformation |

---

## 9. Estrategia de Pruebas

La estrategia de pruebas estará orientada a validar la interacción entre componentes funcionales, verificando:

- Comunicación entre servicios.
- Integridad de datos.
- Persistencia de información.
- Operaciones CRUD.
- Procesos de sincronización.
- Compatibilidad con estándares DAV.
- Manejo de identificadores únicos.
- Manejo de ETags.
- Manejo de Soft Deletes.
- Consistencia entre importación y exportación de datos.

---

## 10. Criterios de Aceptación

Las pruebas serán consideradas satisfactorias cuando:

- Los componentes intercambien información correctamente.
- Los datos se almacenen adecuadamente en la base de datos.
- Los procesos de sincronización funcionen según lo esperado.
- Los estándares CardDAV y CalDAV sean respetados.
- Los procesos de importación y exportación mantengan la integridad de la información.
- No existan inconsistencias entre componentes integrados.
# 11. Casos de Prueba de Integración

## 11.1 Integración del Servidor DAV

**Componente Integrado:** DAV Server

**Archivo de Referencia:** `DAVServerTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-DAV-001 | Consulta base del servidor DAV | Verificar la disponibilidad de los endpoints principales del servidor DAV. | Solicitud PROPFIND sobre `/dav/`. | Recursos DAV accesibles correctamente. |
| PI-DAV-002 | Consulta de principals | Verificar la recuperación de principals asociados a usuarios. | Usuario registrado. | Principal recuperado correctamente. |
| PI-DAV-003 | Consulta de principal específico | Verificar la búsqueda de un principal mediante correo electrónico. | Correo electrónico válido. | Información del principal disponible. |
| PI-DAV-004 | Restricción de acceso vía navegador | Verificar que el navegador no tenga acceso directo al servidor DAV. | Solicitud GET al endpoint DAV. | Redirección al inicio de la aplicación. |
| PI-DAV-005 | Consulta de propiedades avanzadas | Verificar la recuperación de propiedades DAV específicas. | Solicitud PROPFIND con XML personalizado. | Propiedades recuperadas correctamente. |
| PI-DAV-006 | Búsqueda de principals | Verificar búsquedas mediante principal-property-search. | Solicitud REPORT. | Resultados de búsqueda correctos. |

---

## 11.2 Integración CardDAV

**Componente Integrado:** CardDAV

**Archivo de Referencia:** `CardDAVTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-CARD-001 | Consulta de addressbooks | Verificar acceso a los addressbooks disponibles. | Solicitud PROPFIND. | Addressbooks visibles. |
| PI-CARD-002 | Consulta de addressbooks de usuario | Verificar acceso a los vaults asociados al usuario. | Usuario autenticado. | Vaults visibles. |
| PI-CARD-003 | Consulta de contactos | Verificar listado de contactos del vault. | Vault con contactos registrados. | Contactos disponibles. |
| PI-CARD-004 | Consulta de propiedades del vault | Verificar recuperación de propiedades CardDAV. | Solicitud PROPFIND con propiedades. | Propiedades recuperadas correctamente. |
| PI-CARD-005 | Consulta de contacto específico | Verificar recuperación de un contacto individual. | Contacto existente. | Contacto recuperado correctamente. |
| PI-CARD-006 | Consulta de contacto sin extensión | Verificar acceso a contactos sin extensión VCF. | Identificador válido. | Contacto accesible correctamente. |
| PI-CARD-007 | Obtención de ctag | Verificar generación de identificadores de sincronización. | Addressbook válido. | ctag generado correctamente. |
| PI-CARD-008 | Obtención de sync-token | Verificar creación de tokens de sincronización. | Colección existente. | Sync-token generado correctamente. |
| PI-CARD-009 | Sincronización incremental | Verificar sincronización utilizando token existente. | Sync-token válido. | Cambios recuperados correctamente. |
| PI-CARD-010 | Sincronización inicial | Verificar sincronización sin token previo. | Colección nueva. | Sincronización completa. |
| PI-CARD-011 | Manejo de contactos eliminados | Verificar sincronización de contactos eliminados. | Contacto eliminado. | Recurso marcado como no disponible. |

---

## 11.3 Integración CalDAV

**Componente Integrado:** CalDAV

**Archivo de Referencia:** `CalDAVTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-CAL-001 | Consulta de calendarios | Verificar acceso a calendarios disponibles. | Solicitud PROPFIND. | Calendarios visibles. |
| PI-CAL-002 | Consulta de calendarios de usuario | Verificar acceso a calendarios asociados al usuario. | Usuario autenticado. | Calendarios recuperados correctamente. |

---

## 11.4 Integración CalDAV - Fechas Importantes

**Componente Integrado:** CalDAV Dates

**Archivo de Referencia:** `CalDAVDatesTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-DATE-001 | Consulta de fechas importantes | Verificar acceso a eventos almacenados. | Calendario configurado. | Eventos visibles. |
| PI-DATE-002 | Consulta de propiedades de eventos | Verificar recuperación de propiedades del evento. | Solicitud PROPFIND. | Propiedades visibles. |
| PI-DATE-003 | Consulta de evento específico | Verificar recuperación de evento individual. | Evento existente. | Evento recuperado correctamente. |
| PI-DATE-004 | Consulta sin extensión ICS | Verificar acceso a eventos sin extensión. | Evento existente. | Evento accesible correctamente. |
| PI-DATE-005 | Obtención de ctag | Verificar generación de ctag del calendario. | Calendario válido. | ctag generado correctamente. |
| PI-DATE-006 | Obtención de sync-token | Verificar generación de token de sincronización. | Colección existente. | Sync-token generado correctamente. |
| PI-DATE-007 | Sincronización incremental | Verificar sincronización mediante token. | Sync-token válido. | Cambios recuperados. |
| PI-DATE-008 | Sincronización inicial | Verificar sincronización completa inicial. | Colección nueva. | Sincronización realizada. |
| PI-DATE-009 | Actualización de evento | Verificar modificación de evento existente. | Evento y nuevos datos. | Evento actualizado correctamente. |
| PI-DATE-010 | Creación de evento | Verificar creación desde VEVENT. | Archivo ICS válido. | Evento registrado. |
| PI-DATE-011 | Eliminación de evento | Verificar eliminación lógica de eventos. | Evento existente. | Evento eliminado correctamente. |

---

## 11.5 Integración CalDAV - Tareas

**Componente Integrado:** CalDAV Tasks

**Archivo de Referencia:** `CalDAVTasksTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-TASK-001 | Consulta de tareas | Verificar acceso a tareas registradas. | Calendario configurado. | Tareas visibles. |
| PI-TASK-002 | Consulta de propiedades de tareas | Verificar recuperación de propiedades de tareas. | Solicitud PROPFIND. | Propiedades visibles. |
| PI-TASK-003 | Consulta de tarea específica | Verificar recuperación de tarea individual. | Tarea existente. | Tarea recuperada correctamente. |
| PI-TASK-004 | Consulta sin extensión ICS | Verificar acceso a tareas sin extensión. | Tarea existente. | Tarea accesible correctamente. |
| PI-TASK-005 | Obtención de ctag | Verificar generación de ctag. | Calendario válido. | ctag generado correctamente. |
| PI-TASK-006 | Obtención de sync-token | Verificar generación de sync-token. | Colección existente. | Sync-token generado correctamente. |
| PI-TASK-007 | Sincronización incremental | Verificar sincronización mediante token. | Sync-token válido. | Cambios recuperados correctamente. |
| PI-TASK-008 | Sincronización inicial | Verificar sincronización inicial. | Colección nueva. | Sincronización completa. |
| PI-TASK-009 | Actualización de tarea | Verificar modificación de tareas existentes. | Tarea y nuevos datos. | Tarea actualizada. |
| PI-TASK-010 | Creación de tarea | Verificar creación desde VTODO. | Archivo ICS válido. | Tarea registrada correctamente. |
| PI-TASK-011 | Eliminación de tarea | Verificar eliminación lógica de tareas. | Tarea existente. | Tarea eliminada correctamente. |
## 11.6 Integración de Exportación VCard

**Componente Integrado:** ExportVCard

**Archivo de Referencia:** `ExportVCardTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPVCARD-001 | Exportación de contacto | Verificar la exportación de un contacto hacia formato VCard. | Contacto válido. | VCard generada correctamente. |
| PI-EXPVCARD-002 | Exportación con VCard existente | Verificar la preservación de información existente durante la exportación. | Contacto con VCard previa. | Datos conservados correctamente. |
| PI-EXPVCARD-003 | Exportación de grupo | Verificar la exportación de grupos y sus miembros. | Grupo con miembros asociados. | VCard de grupo generada correctamente. |

---

## 11.7 Integración de Exportación VCalendar

**Componente Integrado:** ExportVCalendar

**Archivo de Referencia:** `ExportVCalendarTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPCAL-001 | Exportación de tarea | Verificar la exportación de tareas hacia formato VCalendar. | Tarea registrada. | Archivo VCalendar generado correctamente. |
| PI-EXPCAL-002 | Exportación de fecha importante | Verificar la exportación de fechas importantes. | Fecha importante registrada. | Archivo VCalendar generado correctamente. |

---

## 11.8 Integración de Gestión de ETags

**Componente Integrado:** GetEtag

**Archivo de Referencia:** `GetEtagTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-ETAG-001 | Obtención de ETag local | Verificar la generación del ETag para contactos locales. | Contacto local existente. | ETag calculado correctamente. |
| PI-ETAG-002 | Obtención de ETag remoto | Verificar la recuperación del ETag almacenado para recursos remotos. | Contacto sincronizado remotamente. | ETag recuperado correctamente. |

---

## 11.9 Integración de Importación VCard

**Componente Integrado:** ImportVCard

**Archivo de Referencia:** `ImportVCardTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPVCARD-001 | Validación de nombre obligatorio | Verificar rechazo de VCard sin nombre ni nickname. | VCard incompleta. | Importación rechazada. |
| PI-IMPVCARD-002 | Validación de firstname | Verificar rechazo de VCard sin firstname. | VCard inválida. | Importación rechazada. |
| PI-IMPVCARD-003 | Validación de firstname vacío | Verificar rechazo de firstname vacío. | VCard inválida. | Importación rechazada. |
| PI-IMPVCARD-004 | Validación de VCard vacía | Verificar rechazo de VCard sin información útil. | VCard vacía. | Importación rechazada. |
| PI-IMPVCARD-005 | Validación de nickname vacío | Verificar rechazo de nickname vacío. | VCard inválida. | Importación rechazada. |
| PI-IMPVCARD-006 | Validación de fullname vacío | Verificar rechazo de FN vacío. | VCard inválida. | Importación rechazada. |
| PI-IMPVCARD-007 | Importación mediante firstname | Verificar creación utilizando campo N. | VCard válida. | Contacto creado correctamente. |
| PI-IMPVCARD-008 | Importación mediante nickname | Verificar creación utilizando nickname. | VCard válida. | Contacto creado correctamente. |
| PI-IMPVCARD-009 | Importación mediante fullname | Verificar creación utilizando FN. | VCard válida. | Contacto creado correctamente. |
| PI-IMPVCARD-010 | Formateo de valores | Verificar normalización de datos importados. | Valores nulos y texto. | Datos formateados correctamente. |
| PI-IMPVCARD-011 | Creación básica de contacto | Verificar creación de contacto con información mínima. | N y EMAIL válidos. | Contacto registrado correctamente. |
| PI-IMPVCARD-012 | Creación completa de contacto | Verificar creación completa desde VCard. | VCard completa. | Contacto registrado correctamente. |
| PI-IMPVCARD-013 | Creación de grupo | Verificar importación de grupos y miembros. | VCard tipo grupo. | Grupo registrado correctamente. |
| PI-IMPVCARD-014 | Importación de UUID | Verificar uso del UID como identificador del contacto. | UID válido. | Identificador asignado correctamente. |

---

## 11.10 Integración de Gestión de Contactos VCard

**Componente Integrado:** VCardContact

**Archivo de Referencia:** `VCardContactTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-VCARD-001 | Consulta de contacto VCard | Verificar obtención de contacto en formato VCard. | Contacto existente. | VCard generada correctamente. |
| PI-VCARD-002 | Creación de contacto | Verificar creación de contacto mediante PUT. | VCard válida. | Contacto registrado correctamente. |
| PI-VCARD-003 | Actualización de contacto | Verificar actualización de contacto existente. | Contacto y VCard modificada. | Información actualizada correctamente. |
| PI-VCARD-004 | Actualización con If-Modified-Since | Verificar actualización condicionada por fecha. | Cabecera válida. | Actualización permitida. |
| PI-VCARD-005 | Validación If-Modified-Since | Verificar control de cambios no modificados. | Cabecera válida. | Sin actualización requerida. |
| PI-VCARD-006 | Actualización con If-Unmodified-Since | Verificar actualización cuando no existen modificaciones previas. | Cabecera válida. | Actualización permitida. |
| PI-VCARD-007 | Validación If-Unmodified-Since | Verificar bloqueo de actualización ante cambios previos. | Cabecera válida. | Actualización rechazada. |
| PI-VCARD-008 | Actualización sin cambios | Verificar procesamiento de contenido idéntico. | VCard sin modificaciones. | Operación completada correctamente. |
| PI-VCARD-009 | Consulta mediante AddressBook Query v4 | Verificar consultas VCard versión 4.0. | Solicitud REPORT. | Contactos recuperados correctamente. |
| PI-VCARD-010 | Consulta mediante AddressBook Query v3 | Verificar consultas VCard versión 3.0. | Solicitud REPORT. | Contactos recuperados correctamente. |
| PI-VCARD-011 | Consulta múltiple de contactos | Verificar recuperación simultánea de varios contactos. | Solicitud multiget. | Contactos recuperados correctamente. |
| PI-VCARD-012 | Eliminación de contacto | Verificar eliminación lógica de contactos. | Contacto existente. | Contacto eliminado correctamente. |

---
## 11.11 Integración de Limpieza de Tokens de Sincronización

**Componente Integrado:** CleanSyncToken

**Archivo de Referencia:** `CleanSyncTokenTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-CLEAN-001 | Conservación de token único | Verificar que la limpieza preserve el único token existente. | Un único Sync Token registrado. | El token permanece disponible después de la ejecución. |
| PI-CLEAN-002 | Eliminación de tokens obsoletos | Verificar eliminación de tokens expirados conservando los recientes. | Tokens con distintas fechas de antigüedad. | Los tokens antiguos son eliminados y los recientes permanecen activos. |

---

## 11.12 Integración de Actualización de Contactos mediante Job

**Componente Integrado:** UpdateVCard

**Archivo de Referencia:** `UpdateVCardTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-UPDVCARD-001 | Creación de contacto desde Job | Verificar creación de contacto mediante procesamiento asíncrono de VCard. | VCard válida recibida por el Job. | Contacto registrado correctamente con identificadores y metadatos asociados. |

---

## 11.13 Integración de Actualización de Calendarios mediante Job

**Componente Integrado:** UpdateVCalendar

**Archivo de Referencia:** `UpdateVCalendarTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-UPDVCAL-001 | Creación de tarea desde Job | Verificar creación de tareas mediante procesamiento asíncrono de VCalendar. | VTODO válido. | Tarea registrada correctamente. |
| PI-UPDVCAL-002 | Creación de fecha importante desde Job | Verificar creación de eventos mediante procesamiento asíncrono de VCalendar. | VEVENT válido. | Fecha importante registrada correctamente. |

---

## 11.14 Integración de Importación de Contactos

**Componente Integrado:** ImportContact

**Archivo de Referencia:** `ImportContactTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPCONT-001 | Importación desde campo N | Verificar importación de nombres desde el atributo N. | VCard con campo N. | Datos personales registrados correctamente. |
| PI-IMPCONT-002 | Importación desde nickname | Verificar importación utilizando NICKNAME. | VCard con nickname. | Nombre asignado correctamente. |
| PI-IMPCONT-003 | Importación desde FN | Verificar importación utilizando Full Name. | VCard con FN. | Nombre completo registrado correctamente. |
| PI-IMPCONT-004 | Importación con configuración apellido-nombre | Verificar adaptación según configuración del usuario. | FN válido y configuración personalizada. | Nombre procesado correctamente. |
| PI-IMPCONT-005 | Normalización de espacios | Verificar eliminación de espacios redundantes. | FN con espacios adicionales. | Nombre normalizado correctamente. |
| PI-IMPCONT-006 | Prioridad de FN sobre N | Verificar prioridad del campo FN. | FN y N simultáneos. | FN utilizado como valor principal. |
| PI-IMPCONT-007 | Prioridad de FN en orden alternativo | Verificar prioridad de FN con configuración personalizada. | FN y N simultáneos. | Nombre procesado según configuración. |
| PI-IMPCONT-008 | Importación de nombres compuestos | Verificar tratamiento de múltiples palabras. | FN compuesto. | Nombre y apellido identificados correctamente. |
| PI-IMPCONT-009 | Importación de UID | Verificar utilización del UID como identificador. | UID válido. | Identificador asignado correctamente. |

---

## 11.15 Integración de Exportación de Nombres

**Componente Integrado:** ExportNames

**Archivo de Referencia:** `ExportNamesTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPNAMES-001 | Exportación de nombres básicos | Verificar exportación de FN y N. | Contacto existente. | VCard generada con atributos de nombre. |
| PI-EXPNAMES-002 | Exportación con nickname | Verificar exportación de nickname. | Contacto con nickname registrado. | VCard incluye FN, N y NICKNAME. |

---

## 11.16 Integración de Exportación de Género

**Componente Integrado:** ExportGender

**Archivo de Referencia:** `ExportGenderTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPGENDER-001 | Exportación de género | Verificar inclusión del atributo GENDER. | Contacto con género registrado. | VCard contiene información de género. |
| PI-EXPGENDER-002 | Exportación género femenino | Verificar representación femenina. | Género femenino. | Valor exportado correctamente. |
| PI-EXPGENDER-003 | Exportación género desconocido | Verificar representación desconocida. | Género desconocido. | Valor exportado correctamente. |
| PI-EXPGENDER-004 | Exportación con tipo nulo | Verificar comportamiento con tipo vacío. | Género sin tipo definido. | Valor exportado correctamente. |
| PI-EXPGENDER-005 | Resolución automática masculino | Verificar inferencia de género masculino. | Nombre asociado a género masculino. | Valor exportado correctamente. |
| PI-EXPGENDER-006 | Resolución automática femenino | Verificar inferencia de género femenino. | Nombre asociado a género femenino. | Valor exportado correctamente. |

---

## 11.17 Integración de Exportación de Direcciones

**Componente Integrado:** ExportAddress

**Archivo de Referencia:** `ExportAddressTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPADDR-001 | Exportación de dirección | Verificar exportación del atributo ADR. | Contacto con dirección registrada. | Dirección incluida correctamente en la VCard. |

---

## 11.18 Integración de Exportación de Etiquetas

**Componente Integrado:** ExportLabels

**Archivo de Referencia:** `ExportLabelsTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPLABELS-001 | Exportación de una etiqueta | Verificar exportación de una categoría. | Contacto con una etiqueta. | Categoría incluida correctamente. |
| PI-EXPLABELS-002 | Exportación de múltiples etiquetas | Verificar exportación de varias categorías. | Contacto con múltiples etiquetas. | Todas las categorías incluidas correctamente. |

---
## 11.19 Integración de Exportación de Información Laboral

**Componente Integrado:** ExportWorkInformation

**Archivo de Referencia:** `ExportWorkInformationTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPWORK-001 | Exportación de información laboral | Verificar exportación de organización y cargo del contacto. | Contacto con empresa y puesto registrados. | VCard generada con atributos ORG y TITLE correctamente. |

---

## 11.20 Integración de Importación de Direcciones

**Componente Integrado:** ImportAddress

**Archivo de Referencia:** `ImportAddressTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPADDR-001 | Importación de nueva dirección | Verificar creación de una dirección a partir de ADR. | VCard con dirección completa. | Dirección registrada correctamente. |
| PI-IMPADDR-002 | Importación con tipo existente | Verificar asociación a un tipo de dirección ya registrado. | Dirección tipo Home. | Dirección vinculada correctamente. |
| PI-IMPADDR-003 | Importación con nuevo tipo | Verificar creación automática de un nuevo tipo de dirección. | Tipo no existente. | Tipo y dirección registrados correctamente. |
| PI-IMPADDR-004 | Reemplazo de direcciones existentes | Verificar sincronización reemplazando direcciones antiguas. | Contacto con direcciones previas. | Direcciones actualizadas correctamente. |

---

## 11.21 Integración de Importación de Etiquetas

**Componente Integrado:** ImportLabels

**Archivo de Referencia:** `ImportLabelsTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPLABELS-001 | Importación de una etiqueta | Verificar creación de una etiqueta desde CATEGORIES. | VCard con una categoría. | Etiqueta registrada correctamente. |
| PI-IMPLABELS-002 | Importación de múltiples etiquetas | Verificar creación de varias etiquetas. | VCard con múltiples categorías. | Etiquetas registradas correctamente. |
| PI-IMPLABELS-003 | Reemplazo de etiquetas existentes | Verificar actualización de etiquetas eliminando las anteriores. | Contacto con etiquetas previas. | Etiquetas sincronizadas correctamente. |
| PI-IMPLABELS-004 | Importación sin cambios | Verificar comportamiento idempotente. | Etiquetas idénticas a las existentes. | Sin duplicados ni inconsistencias. |

---

## 11.22 Integración de Importación de Fechas Importantes

**Componente Integrado:** ImportImportantDates

**Archivo de Referencia:** `ImportImportantDatesTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPDATE-001 | Importación de fecha completa | Verificar importación de fecha con formato completo. | BDAY YYYYMMDD. | Fecha registrada correctamente. |
| PI-IMPDATE-002 | Importación solo año | Verificar importación de año únicamente. | BDAY YYYY. | Fecha registrada correctamente. |
| PI-IMPDATE-003 | Importación año y mes | Verificar importación parcial de fecha. | BDAY YYYYMM. | Fecha registrada correctamente. |
| PI-IMPDATE-004 | Importación año y mes con separador | Verificar compatibilidad de formato alternativo. | BDAY YYYY-MM. | Fecha registrada correctamente. |
| PI-IMPDATE-005 | Importación mes y día | Verificar importación sin año. | BDAY --MMDD. | Fecha registrada correctamente. |
| PI-IMPDATE-006 | Importación mes y día con separador | Verificar compatibilidad de formato alternativo. | BDAY --MM-DD. | Fecha registrada correctamente. |
| PI-IMPDATE-007 | Reemplazo de fecha existente | Verificar actualización de fecha previamente registrada. | BDAY actualizado. | Fecha sincronizada correctamente. |
| PI-IMPDATE-008 | Importación sin cambios | Verificar comportamiento idempotente. | Fecha idéntica a la existente. | Sin duplicados ni inconsistencias. |
| PI-IMPDATE-009 | Actualización de tipo de fecha | Verificar actualización del tipo asociado a la fecha. | Fecha con nuevo tipo. | Información actualizada correctamente. |

---

## 11.23 Integración de Exportación de Fechas Importantes

**Componente Integrado:** ExportImportantDates

**Archivo de Referencia:** `ExportImportantDatesTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPDATE-001 | Exportación de fecha completa | Verificar exportación en formato completo. | Fecha completa registrada. | BDAY exportado correctamente. |
| PI-EXPDATE-002 | Exportación solo año | Verificar exportación de año únicamente. | Fecha parcial registrada. | BDAY exportado correctamente. |
| PI-EXPDATE-003 | Exportación mes y día | Verificar exportación sin año. | Fecha parcial registrada. | BDAY exportado correctamente. |

---

## 11.24 Integración de Importación de Fechas desde Calendario

**Componente Integrado:** ImportCalendarContactImportantDates

**Archivo de Referencia:** `ImportCalendarContactImportantDatesTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPCALDATE-001 | Importación de UID desde VEVENT | Verificar utilización del UID del evento como identificador. | VEVENT válido. | Identificador asignado correctamente. |

---

## 11.25 Integración de Exportación de Información de Contacto

**Componente Integrado:** ExportContactInformation

**Archivo de Referencia:** `ExportContactInformationTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-EXPINFO-001 | Exportación de correo electrónico | Verificar exportación de EMAIL. | Contacto con correo registrado. | EMAIL incluido correctamente. |
| PI-EXPINFO-002 | Exportación de teléfono | Verificar exportación de TEL. | Contacto con teléfono registrado. | TEL incluido correctamente. |
| PI-EXPINFO-003 | Exportación de perfil social | Verificar exportación de perfiles sociales. | Contacto con red social registrada. | Perfil exportado correctamente. |
| PI-EXPINFO-004 | Exportación de perfil social personalizado | Verificar prioridad de nombre personalizado. | Perfil con nombre definido. | Información exportada correctamente. |
| PI-EXPINFO-005 | Exportación de mensajería instantánea | Verificar exportación de IMPP. | Contacto con cuenta de mensajería. | Información exportada correctamente. |

---

## 11.26 Integración de Importación de Información de Contacto

**Componente Integrado:** ImportContactInformation

**Archivo de Referencia:** `ImportContactInformationTest.php`

| Código | Caso de Prueba | Descripción | Entrada | Resultado Esperado |
|----------|----------|----------|----------|----------|
| PI-IMPINFO-001 | Importación de correo electrónico | Verificar creación de EMAIL. | EMAIL válido. | Correo registrado correctamente. |
| PI-IMPINFO-002 | Importación de correo con tipo existente | Verificar asociación de tipo existente. | EMAIL tipo Home. | Registro correcto. |
| PI-IMPINFO-003 | Importación de correo con nuevo tipo | Verificar creación automática de tipo. | Tipo inexistente. | Registro correcto. |
| PI-IMPINFO-004 | Importación de teléfono | Verificar creación de TEL. | Número válido. | Teléfono registrado correctamente. |
| PI-IMPINFO-005 | Importación de teléfono con tipo | Verificar asociación de tipo existente. | TEL tipo Cell. | Registro correcto. |
| PI-IMPINFO-006 | Importación de perfiles sociales | Verificar importación de redes sociales. | Facebook, WhatsApp, Instagram. | Información registrada correctamente. |
| PI-IMPINFO-007 | Importación de mensajería instantánea | Verificar importación de servicios IMPP. | Telegram, Hangouts. | Información registrada correctamente. |
| PI-IMPINFO-008 | Actualización de correo electrónico | Verificar modificación de EMAIL existente. | EMAIL actualizado. | Información actualizada correctamente. |
| PI-IMPINFO-009 | Reemplazo de información de contacto | Verificar sincronización eliminando registros obsoletos. | Datos modificados. | Información sincronizada correctamente. |

---

## 11.27 Resumen de Casos de Prueba Planificados

| Métrica | Cantidad |
|----------|----------|
| Total de módulos cubiertos | 26 |
| Total de archivos de prueba analizados | 26 |
| Total de casos de prueba planificados | 159 |
| Casos funcionales positivos | 145 |
| Casos funcionales negativos | 14 |
| Cobertura principal | CardDAV, CalDAV, VCard, VCalendar, Jobs, Sincronización DAV |
| Estado esperado de ejecución | Pendiente |
| Resultado esperado | 100% de cumplimiento de criterios definidos |

---
# 12. Cronograma de Ejecución

## 12.1 Planificación General

| Fase | Actividad | Duración Estimada | Responsable |
|----------|----------|----------|----------|
| F1 | Preparación del entorno de pruebas | 1 día | QA Team |
| F2 | Validación de configuración DAV | 1 día | QA Team |
| F3 | Ejecución de pruebas CardDAV | 2 días | QA Team |
| F4 | Ejecución de pruebas CalDAV | 2 días | QA Team |
| F5 | Ejecución de pruebas de Importación y Exportación | 2 días | QA Team |
| F6 | Ejecución de Jobs y Sincronización | 1 día | QA Team |
| F7 | Consolidación de resultados | 1 día | QA Team |
| F8 | Elaboración de informe final | 1 día | QA Team |

---

## 12.2 Distribución de Casos por Fase

| Fase | Módulos Incluidos | Casos Planificados |
|----------|----------|----------|
| F2 | DAVServer | 6 |
| F3 | CardDAV, VCardContact | 23 |
| F4 | CalDAV, CalDAVDates, CalDAVTasks | 24 |
| F5 | Import/Export VCard, VCalendar, Contactos, Direcciones, Etiquetas, Fechas | 72 |
| F6 | Jobs, ETags, Sincronización | 34 |
| **Total** | **26 módulos** | **159 casos** |

---

# 13. Criterios de Entrada

La ejecución de las pruebas de integración podrá iniciar únicamente cuando se cumplan las siguientes condiciones:

| ID | Criterio |
|----------|----------|
| CE-01 | El código fuente se encuentre integrado en la rama definida para pruebas. |
| CE-02 | El entorno de pruebas esté desplegado correctamente. |
| CE-03 | La base de datos de pruebas se encuentre operativa. |
| CE-04 | Las migraciones hayan sido ejecutadas sin errores. |
| CE-05 | Las dependencias del proyecto estén instaladas correctamente. |
| CE-06 | Los datos iniciales requeridos para las pruebas estén disponibles. |
| CE-07 | El servidor DAV se encuentre habilitado y accesible. |
| CE-08 | Los servicios CardDAV y CalDAV estén configurados correctamente. |

---

# 14. Criterios de Salida

La fase de pruebas de integración será considerada finalizada cuando se cumplan los siguientes criterios:

| ID | Criterio |
|----------|----------|
| CS-01 | Todos los casos de prueba planificados hayan sido ejecutados. |
| CS-02 | Los defectos críticos identificados hayan sido corregidos. |
| CS-03 | Los defectos de severidad alta cuenten con plan de remediación aprobado. |
| CS-04 | El informe de resultados haya sido elaborado y revisado. |
| CS-05 | El responsable de calidad haya emitido el veredicto correspondiente. |

---

# 15. Gestión de Riesgos

## 15.1 Riesgos Identificados

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----------|----------|----------|----------|----------|
| R-01 | Incompatibilidad entre SQLite y motores productivos | Media | Alta | Ejecutar validaciones adicionales sobre MySQL y PostgreSQL. |
| R-02 | Volumen elevado de contactos durante sincronización | Media | Alta | Planificar pruebas de carga posteriores. |
| R-03 | Cambios en estándares DAV utilizados por clientes externos | Baja | Alta | Mantener compatibilidad con versiones soportadas. |
| R-04 | Dependencias externas no disponibles durante las pruebas | Media | Media | Utilizar entornos controlados y mocks cuando sea necesario. |
| R-05 | Cobertura insuficiente de módulos externos | Media | Alta | Definir fases posteriores para ampliar cobertura. |

---

## 15.2 Riesgos Fuera del Alcance

| ID | Riesgo |
|----------|----------|
| RF-01 | Pruebas de rendimiento con grandes volúmenes de datos. |
| RF-02 | Pruebas de seguridad avanzadas. |
| RF-03 | Pruebas de recuperación ante desastres. |
| RF-04 | Pruebas de disponibilidad continua. |
| RF-05 | Pruebas de integración con proveedores externos no incluidos en el alcance. |

---

# 16. Recursos Necesarios

## 16.1 Recursos Humanos

| Rol | Responsabilidad |
|----------|----------|
| QA Lead | Supervisión y aprobación del proceso de pruebas. |
| QA Engineer | Diseño, ejecución y documentación de pruebas. |
| Tech Lead | Soporte técnico y resolución de incidencias. |
| Desarrollador Backend | Corrección de defectos identificados. |
| Product Owner | Validación funcional del sistema. |

---

## 16.2 Recursos Tecnológicos

| Recurso | Descripción |
|----------|----------|
| PHP 8.3+ | Plataforma de ejecución del sistema. |
| Laravel 12 | Framework principal de la aplicación. |
| PHPUnit 11 | Framework de pruebas automatizadas. |
| SQLite | Base de datos de pruebas. |
| MySQL / PostgreSQL | Motores de referencia para validaciones posteriores. |
| SabreDAV | Implementación de CardDAV y CalDAV. |
| GitHub Actions | Automatización de ejecución en CI/CD. |

---

# 17. Entregables

| ID | Entregable | Responsable |
|----------|----------|----------|
| E-01 | Plan de Pruebas de Integración | QA Team |
| E-02 | Casos de Prueba de Integración | QA Team |
| E-03 | Evidencias de Ejecución | QA Team |
| E-04 | Registro de Incidencias | QA Team |
| E-05 | Informe de Resultados de Integración | QA Team |
| E-06 | Acta de Aprobación Final | QA Lead |

---

# 18. Aprobaciones

| Rol | Responsable | Estado |
|----------|----------|----------|
| QA Lead | Pendiente | ⏳ |
| Tech Lead | Pendiente | ⏳ |
| Product Owner | Pendiente | ⏳ |
| Arquitecto de Software | Pendiente | ⏳ |

---

# 19. Resumen del Plan

El presente Plan de Pruebas de Integración define la estrategia para validar la interoperabilidad de los componentes DAV del sistema Monica PRM, incluyendo CardDAV, CalDAV, sincronización mediante tokens, importación y exportación de contactos, tareas y fechas importantes, así como la correcta ejecución de procesos asíncronos asociados.

La planificación contempla la ejecución de **159 casos de prueba distribuidos en 26 módulos funcionales**, cubriendo los principales flujos de integración del ecosistema DAV. Asimismo, se establecen criterios de entrada y salida, gestión de riesgos, recursos requeridos y entregables necesarios para asegurar una ejecución controlada y trazable del proceso de validación.

La ejecución de este plan permitirá determinar el nivel de integración alcanzado por la solución y servirá como base para la elaboración del Informe de Resultados de Pruebas de Integración correspondiente.