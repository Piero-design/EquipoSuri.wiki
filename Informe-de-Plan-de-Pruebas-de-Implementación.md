# Plan de Pruebas de Integración — Monica CRM

## Equipo Suri

---

## 1. Introducción

### 1.1 Propósito

Este documento define el plan para las Pruebas de Integración del sistema Monica CRM. Su objetivo es validar la correcta comunicación entre los componentes internos del sistema: controladores HTTP, capa de servicios de negocio (`App\Services`) y la persistencia en Base de Datos (Eloquent/MySQL).

Las pruebas unitarias del Hito 2 verificaron cada componente de forma aislada. Las pruebas de integración validan que esos componentes **funcionen correctamente cuando trabajan juntos**, simulando el flujo real que experimenta un usuario al interactuar con la aplicación.

### 1.2 Alcance

Las pruebas de integración cubren los módulos funcionales definidos en el Catálogo de Requisitos (RF-001 a RF-010):

| Codigo | Modulo | Prioridad |
|---|---|---|
| RF-001 | Gestion de Usuarios y Autenticacion | Alta |
| RF-002 | Personalizacion y Ajustes | Media |
| RF-003 | Gestion de Contactos | Alta |
| RF-004 | Gestion de Recordatorios | Alta |
| RF-005 | Gestion de Actividades | Alta |
| RF-006 | Gestion de Relaciones | Media |
| RF-007 | Gestion de Tareas | Media |
| RF-008 | Gestion de Notas | Media |
| RF-009 | Gestion de Diarios (Journal) | Media |
| RF-010 | Panel Principal y Notificaciones | Alta |

### 1.3 Fuera de Alcance

- Pruebas de interfaz grafica (se cubren en Hito 3 con Cypress).
- Pruebas de aceptacion del usuario (se cubren en Hito 3 con UAT).
- Integracion con servicios externos de terceros (APIs de clima, geolocalizacion).
- Protocolo DAV (CardDAV/CalDAV), que corresponde a un modulo de sincronizacion independiente.

### 1.4 Relacion con el Hito 3

De acuerdo a los lineamientos del proyecto, este documento (Hito 2) abarca la fase de **planificacion**. La ejecucion tecnica de las pruebas y la elaboracion del informe de resultados se realizaran en el **Hito 3**, segun la siguiente distribucion:

| Tarea Hito 3 | Responsable | Dependencia |
|---|---|---|
| S2: Implementar pruebas de integracion — Contactos | Sebastian Diaz | Este plan |
| S3: Implementar pruebas de integracion — Recordatorios y Actividades | Christian Venero | Este plan |
| S6: Extender pipeline CI/CD para integracion | Max Soncco | S2 y S3 |
| S8: Redactar informe de pruebas de integracion | Christian Venero | S2, S3 y S6 |

---

## 2. Arquitectura de Integracion

### 2.1 Componentes del Sistema

El sistema Monica CRM sigue la arquitectura MVC de Laravel con una capa de servicios intermedia:

```text
[Peticion HTTP del Usuario]
        |
        v
[Rutas (routes/web.php)]
        |
        v
[Middleware de Autenticacion]
        |
        v
[Controlador (app/Http/Controllers)]
        |
        v
[Servicio de Negocio (app/Services)]
        |
        v
[Modelo Eloquent (app/Models)]
        |
        v
[Base de Datos MySQL]
```

### 2.2 Flujo de Integracion por Modulo

| Modulo | Controlador | Servicio | Modelo |
|---|---|---|---|
| Contactos (RF-003) | ContactsController | CreateContact, UpdateContact, DestroyContact | Contact |
| Recordatorios (RF-004) | ReminderController | CreateReminder, UpdateReminder, DestroyReminder | Reminder |
| Actividades (RF-005) | ActivitiesController | CreateActivity, UpdateActivity, DestroyActivity | Activity |
| Relaciones (RF-006) | RelationshipsController | CreateRelationship, DestroyRelationship | Relationship |
| Tareas (RF-007) | TasksController | CreateTask, UpdateTask, DestroyTask | Task |
| Notas (RF-008) | NotesController | CreateNote, UpdateNote, DestroyNote | Note |
| Diarios (RF-009) | JournalController | CreateJournalEntry, UpdateJournalEntry | JournalEntry |
| Configuracion (RF-002) | SettingsController | Multiples servicios de configuracion | User, Account |

### 2.3 Puntos de Integracion Criticos

Los puntos de integracion que requieren mayor atencion son:

1. **Controlador a Servicio**: Validacion de datos de entrada, autorizacion del usuario, transformacion de parametros.
2. **Servicio a Base de Datos**: Persistencia correcta, manejo de transacciones, integridad referencial entre tablas.
3. **Relaciones entre Modelos**: Un contacto tiene recordatorios, actividades, notas, tareas y relaciones. La eliminacion de un contacto debe propagar correctamente a todos sus registros dependientes.
4. **Autenticacion y Autorizacion**: Cada operacion debe verificar que el usuario autenticado sea propietario de la cuenta asociada al recurso.

---

## 3. Estrategia de Pruebas

### 3.1 Enfoque Bottom-Up

Se utiliza un enfoque **Bottom-Up** (de abajo hacia arriba):

1. **Nivel 1 (Completado en Hito 2)**: Pruebas unitarias de servicios individuales (1,954 pruebas, 100% de exito).
2. **Nivel 2 (Este plan)**: Pruebas de integracion Servicio + Base de Datos y Controlador + Servicio + Base de Datos.
3. **Nivel 3 (Hito 3)**: Pruebas de sistema End-to-End con Cypress (navegador real).
4. **Nivel 4 (Hito 3)**: Pruebas de aceptacion del usuario (UAT manual).

### 3.2 Tipos de Pruebas de Integracion

| Tipo | Descripcion | Ejemplo |
|---|---|---|
| **Servicio-BD** | Ejecutar un servicio y verificar que los datos se persistan correctamente en MySQL | Llamar a `CreateContact::execute()` y verificar con `assertDatabaseHas()` |
| **HTTP-Servicio-BD** | Simular una peticion HTTP completa y verificar la respuesta y la persistencia | Hacer `$this->post('/contacts')` y verificar respuesta 302 + datos en BD |
| **Cascada** | Verificar que operaciones en un modulo afecten correctamente a sus dependencias | Eliminar un contacto y verificar que sus recordatorios tambien se eliminen |
| **Autorizacion** | Verificar que un usuario no pueda acceder a recursos de otra cuenta | Usuario A intenta editar el contacto del Usuario B y recibe error 403 |

### 3.3 Tecnicas Aplicadas

- **RefreshDatabase**: Cada prueba comienza con la base de datos limpia (migraciones frescas) para garantizar aislamiento total.
- **Factories de Laravel**: Generacion de datos realistas y consistentes usando las factorias del proyecto.
- **Assertions HTTP**: Uso de `assertStatus()`, `assertRedirect()`, `assertSessionHas()` para verificar respuestas.
- **Assertions de Base de Datos**: Uso de `assertDatabaseHas()`, `assertDatabaseMissing()`, `assertDatabaseCount()` para verificar persistencia.
- **Mocking selectivo**: Simulacion de servicios externos (email, almacenamiento) usando Mockery, sin mockear la base de datos.

---

## 4. Entorno de Pruebas

### 4.1 Requisitos del Entorno

| Componente | Especificacion |
|---|---|
| **Framework de Pruebas** | PHPUnit 9.6.19 |
| **Lenguaje** | PHP 8.2+ |
| **Framework Backend** | Laravel (version del proyecto) |
| **Base de Datos** | MySQL 8.0 (real, no SQLite) |
| **Ejecucion Local** | Docker con contenedor MySQL dedicado |
| **Ejecucion CI/CD** | GitHub Actions con servicio MySQL 8.0 |
| **Driver de Cobertura** | Xdebug (CI/CD) / PCOV (local) |
| **Datos de Prueba** | Laravel Factories y Seeders |

### 4.2 Justificacion de MySQL sobre SQLite

Se utiliza MySQL real en lugar de SQLite en memoria porque:

- Las pruebas de integracion deben validar el comportamiento real del motor de base de datos.
- MySQL maneja de forma diferente las restricciones de clave foranea, los tipos de datos y las transacciones.
- SQLite no soporta algunas funciones SQL utilizadas por Monica CRM.
- El entorno de pruebas debe ser lo mas cercano posible al entorno de produccion.

### 4.3 Estructura de Archivos

Las pruebas de integracion se ubicaran en el directorio `tests/Integration/`:

```text
tests/
├── Integration/
│   ├── ContactIntegrationTest.php           (S2 - Sebastian Diaz)
│   ├── ReminderIntegrationTest.php          (S3 - Christian Venero)
│   ├── ActivityIntegrationTest.php          (S3 - Christian Venero)
│   └── ...
├── Feature/                                 (pruebas existentes)
├── Unit/                                    (pruebas existentes)
└── TestCase.php
```

---

## 5. Casos de Prueba Planificados

### 5.1 Modulo de Contactos (RF-003) — Responsable: Sebastian Diaz

**Flujo de integracion**: ContactsController -> CreateContact/UpdateContact/DestroyContact -> Contact (Eloquent) -> MySQL

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-CONT-001 | Crear contacto con datos validos via HTTP | POST /contacts -> CreateContact -> BD | Redireccion exitosa, contacto persistido en tabla `contacts` |
| PI-CONT-002 | Crear contacto con campos opcionales vacios | POST /contacts -> CreateContact -> BD | Contacto creado con `last_name = null`, `gender_id = null` |
| PI-CONT-003 | Rechazar creacion sin nombre (first_name vacio) | POST /contacts -> Validacion -> Error | Redireccion con error de validacion en sesion |
| PI-CONT-004 | Editar contacto existente via HTTP | PUT /contacts/{id} -> UpdateContact -> BD | Datos actualizados en tabla `contacts` |
| PI-CONT-005 | Rechazar edicion de contacto de otra cuenta | PUT /contacts/{id} -> Autorizacion | Error 403 o redireccion con error |
| PI-CONT-006 | Eliminar contacto y verificar cascada | DELETE /contacts/{id} -> DestroyContact -> BD | Contacto eliminado, registros dependientes eliminados |
| PI-CONT-007 | Verificar que contacto eliminado no aparezca en listado | DELETE + GET /contacts -> BD | Contacto ausente del listado |

### 5.2 Modulo de Recordatorios (RF-004) — Responsable: Christian Venero

**Flujo de integracion**: ReminderController -> CreateReminder/UpdateReminder/DestroyReminder -> Reminder (Eloquent) -> MySQL

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-REM-001 | Crear recordatorio con frecuencia mensual | POST -> CreateReminder -> BD | Recordatorio persistido con `frequency_type = month` |
| PI-REM-002 | Crear recordatorio con frecuencia anual | POST -> CreateReminder -> BD | Recordatorio persistido con `frequency_type = year` |
| PI-REM-003 | Crear recordatorio de una sola vez | POST -> CreateReminder -> BD | Recordatorio persistido con `frequency_type = one_time` |
| PI-REM-004 | Rechazar recordatorio sin titulo | POST -> Validacion -> Error | Error de validacion retornado |
| PI-REM-005 | Editar frecuencia de recordatorio existente | PUT -> UpdateReminder -> BD | Frecuencia actualizada en BD |
| PI-REM-006 | Eliminar recordatorio via HTTP | DELETE -> DestroyReminder -> BD | Recordatorio eliminado de la tabla `reminders` |
| PI-REM-007 | Verificar que recordatorio pertenezca al contacto correcto | POST -> CreateReminder -> BD | `contact_id` correcto en la tabla |

### 5.3 Modulo de Actividades (RF-005) — Responsable: Christian Venero

**Flujo de integracion**: ActivitiesController -> CreateActivity/UpdateActivity/DestroyActivity -> Activity (Eloquent) -> MySQL

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-ACT-001 | Registrar actividad con categoria valida | POST -> CreateActivity -> BD | Actividad persistida con `activity_type_id` correcto |
| PI-ACT-002 | Registrar actividad con descripcion y fecha | POST -> CreateActivity -> BD | Descripcion y fecha almacenadas correctamente |
| PI-ACT-003 | Rechazar actividad sin categoria seleccionada | POST -> Validacion -> Error | Error de validacion retornado |
| PI-ACT-004 | Editar actividad preservando fecha original | PUT -> UpdateActivity -> BD | Fecha cronologica original conservada |
| PI-ACT-005 | Eliminar actividad y verificar timeline | DELETE -> DestroyActivity -> BD | Actividad removida de la linea de tiempo del contacto |
| PI-ACT-006 | Asociar actividad a multiples contactos | POST -> AttachContactToActivity -> BD | Relacion many-to-many persistida en tabla pivote |

### 5.4 Modulo de Relaciones (RF-006)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-REL-001 | Vincular dos contactos con tipo valido | POST -> CreateRelationship -> BD | Relacion creada en tabla `relationships` |
| PI-REL-002 | Verificar vinculo bidireccional | POST -> CreateRelationship -> BD | Relacion visible en ambos perfiles |
| PI-REL-003 | Eliminar vinculo y verificar ambos perfiles | DELETE -> DestroyRelationship -> BD | Relacion eliminada de ambos contactos |

### 5.5 Modulo de Tareas (RF-007)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-TASK-001 | Crear tarea con titulo valido | POST -> CreateTask -> BD | Tarea persistida con `completed = false` |
| PI-TASK-002 | Rechazar tarea con titulo vacio | POST -> Validacion -> Error | Error de validacion retornado |
| PI-TASK-003 | Marcar tarea como completada | PUT -> UpdateTask -> BD | Campo `completed` actualizado a `true` |

### 5.6 Modulo de Notas (RF-008)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-NOTE-001 | Agregar nota a contacto | POST -> CreateNote -> BD | Nota persistida con fecha automatica |
| PI-NOTE-002 | Rechazar nota con cuerpo vacio | POST -> Validacion -> Error | Error de validacion retornado |
| PI-NOTE-003 | Editar nota preservando texto parcial | PUT -> UpdateNote -> BD | Texto actualizado en BD |
| PI-NOTE-004 | Eliminar nota con confirmacion | DELETE -> DestroyNote -> BD | Nota eliminada de la tabla |

### 5.7 Modulo de Diarios (RF-009)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-JOUR-001 | Crear entrada de diario | POST -> CreateJournalEntry -> BD | Entrada persistida con fecha actual |
| PI-JOUR-002 | Rechazar entrada con texto vacio | POST -> Validacion -> Error | Error de validacion retornado |
| PI-JOUR-003 | Editar entrada existente | PUT -> UpdateJournalEntry -> BD | Modificacion persistida inmediatamente |

### 5.8 Modulo de Autenticacion (RF-001)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-AUTH-001 | Registro con datos validos | POST /register -> RegisterController -> BD | Usuario creado, sesion iniciada, redireccion al dashboard |
| PI-AUTH-002 | Registro con email duplicado | POST /register -> Validacion -> BD | Error de validacion: email ya existe |
| PI-AUTH-003 | Login con credenciales correctas | POST /login -> LoginController -> BD | Sesion iniciada, redireccion al dashboard |
| PI-AUTH-004 | Login con clave incorrecta | POST /login -> LoginController -> BD | Acceso denegado, error en sesion |
| PI-AUTH-005 | Acceso a ruta protegida sin autenticacion | GET /contacts -> Middleware -> Redireccion | Redireccion a /login |

### 5.9 Modulo de Configuracion (RF-002)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-CONF-001 | Cambiar idioma del usuario | POST /settings -> SettingsController -> BD | Idioma actualizado en tabla `users` |
| PI-CONF-002 | Cambiar zona horaria | POST /settings -> SettingsController -> BD | Zona horaria actualizada en tabla `users` |

### 5.10 Modulo de Dashboard y Notificaciones (RF-010)

| Codigo | Caso de Prueba | Flujo Integrado | Resultado Esperado |
|---|---|---|---|
| PI-DASH-001 | Visualizar dashboard con recordatorios proximos | GET /dashboard -> DashboardController -> BD | Recordatorios de los proximos 7 dias visibles |
| PI-DASH-002 | Dashboard sin registros | GET /dashboard -> DashboardController -> BD | Mensaje de "sin registros" mostrado |

---

## 6. Resumen de Casos Planificados

| Modulo | Codigo RF | Casos Planificados | Prioridad |
|---|---|---|---|
| Contactos | RF-003 | 7 | Alta |
| Recordatorios | RF-004 | 7 | Alta |
| Actividades | RF-005 | 6 | Alta |
| Relaciones | RF-006 | 3 | Media |
| Tareas | RF-007 | 3 | Media |
| Notas | RF-008 | 4 | Media |
| Diarios | RF-009 | 3 | Media |
| Autenticacion | RF-001 | 5 | Alta |
| Configuracion | RF-002 | 2 | Media |
| Dashboard | RF-010 | 2 | Alta |
| **Total** | **RF-001 a RF-010** | **42** | --- |

---

## 7. Criterios de Entrada

La ejecucion de las pruebas de integracion podra iniciar cuando se cumplan las siguientes condiciones:

| ID | Criterio |
|---|---|
| CE-01 | Las pruebas unitarias del Hito 2 han pasado al 100% (1,954 pruebas, 0 fallos). |
| CE-02 | El entorno de pruebas (MySQL 8.0) esta operativo y accesible. |
| CE-03 | Las migraciones de base de datos se ejecutan sin errores. |
| CE-04 | Las dependencias del proyecto estan instaladas correctamente (Composer, Node.js). |
| CE-05 | El codigo fuente esta integrado en la rama designada para pruebas. |
| CE-06 | Las factorias de Laravel generan datos validos para todos los modelos involucrados. |

---

## 8. Criterios de Salida

La fase de pruebas de integracion se considerara finalizada cuando:

| ID | Criterio |
|---|---|
| CS-01 | El 100% de los casos de prueba planificados han sido ejecutados. |
| CS-02 | La tasa de exito es igual o superior al 95%. |
| CS-03 | Los defectos criticos encontrados han sido resueltos y re-testeados. |
| CS-04 | El pipeline de CI/CD ejecuta las pruebas de integracion automaticamente. |
| CS-05 | El informe de resultados (Documentos_Hito3/2_Informe_Pruebas_Integracion.md) esta completo. |

---

## 9. Gestion de Riesgos

| Riesgo | Probabilidad | Impacto | Mitigacion |
|---|---|---|---|
| Base de datos MySQL no disponible en CI/CD | Baja | Alto | Servicio MySQL configurado como dependencia en GitHub Actions |
| Datos de prueba inconsistentes | Media | Medio | Uso exclusivo de Factories con RefreshDatabase |
| Pruebas lentas por uso de BD real | Media | Bajo | Limitar el numero de registros creados por test |
| Conflictos de migraciones entre ramas | Baja | Medio | Merge frecuente de la rama principal |

---

## 10. Cronograma de Ejecucion (Hito 3)

| Semana | Actividad | Responsable |
|---|---|---|
| Semana 1 | Codificacion de pruebas de integracion para Contactos (S2) | Sebastian Diaz |
| Semana 1 | Codificacion de pruebas de integracion para Recordatorios y Actividades (S3) | Christian Venero |
| Semana 2 | Integracion de pruebas en pipeline CI/CD (S6) | Max Soncco |
| Semana 2 | Elaboracion del informe de pruebas de integracion (S8) | Christian Venero |
| Semana 3 | Pruebas de sistema E2E con Cypress (S4) | Sebastian Diaz |
| Semana 3 | Pruebas de aceptacion UAT (S5) | Christian Venero |
| Semana 4 | Informe final, documentacion tecnica y release (S9, S10, S11) | Cristian Saya, Piero Bernahola |

---

## 11. Herramientas

| Herramienta | Rol |
|---|---|
| **PHPUnit 9.6.19** | Motor de ejecucion de pruebas de integracion. |
| **Laravel Factories** | Generacion de datos de prueba realistas y consistentes. |
| **MySQL 8.0** | Base de datos real para validar la integracion con el motor de produccion. |
| **GitHub Actions** | Pipeline de CI/CD para ejecucion automatizada. |
| **Mockery** | Simulacion de servicios externos (email, almacenamiento). |
| **PCOV / Xdebug** | Drivers de cobertura de codigo. |

---

## 12. Referencias

| Documento | Ubicacion |
|---|---|
| Catalogo de Requisitos (RF-001 a RF-010) | `Documentos_Hito2/Catalogo_SubRequisitos.md` |
| Plan de Pruebas Unitarias (Hito 1) | `Documentos_Hito2/1_Plan_de_Pruebas.md` |
| Informe de Pruebas Unitarias (Hito 2) | Informe final del Sprint 2 |
| Pipeline CI/CD | `.github/workflows/phpunit.yml` |

---

*Documento elaborado por el Equipo Suri — Sprint de Aseguramiento de Calidad (QA)*
*Fecha: Junio 2026*
