# PLAN DE PRUEBAS Y ACEPTACIÓN DEL REPOSITORIO EQUIPOSURI / MONICA

## 1. Análisis general del repositorio

El repositorio analizado corresponde a una aplicación web desarrollada con Laravel, orientada a la gestión de relaciones personales. La aplicación permite registrar contactos, administrar información personal asociada a ellos, crear recordatorios, registrar llamadas, conversaciones, actividades, tareas, regalos, deudas, documentos, fotos y entradas de diario. Además, cuenta con módulos de configuración de usuario, autenticación, seguridad, API REST, importación/exportación de información y sincronización DAV.

La arquitectura principal del proyecto está organizada de la siguiente forma:

| Carpeta / archivo | Función principal |
|---|---|
| `app/Http/Controllers` | Controladores web y API que reciben las peticiones del usuario. |
| `app/Models` | Modelos de datos principales: usuarios, cuentas, contactos, tareas, notas, regalos, deudas, diario, etc. |
| `app/Services` | Lógica de negocio separada por módulos. Aquí se crean, actualizan o eliminan contactos, tareas, actividades, recordatorios, fotos, documentos, etc. |
| `routes/web.php` | Rutas principales de la aplicación web. |
| `routes/api.php` | Rutas de la API REST protegidas por autenticación. |
| `resources/views` | Vistas Blade para la interfaz web. |
| `resources/js` | Componentes Vue y lógica del frontend. |
| `database/migrations` | Estructura de tablas de base de datos. |
| `tests` | Pruebas unitarias, de integración, API, comandos, navegador y Cypress. |
| `.github/workflows/phpunit.yml` | Flujo CI/CD para ejecutar pruebas automáticamente en GitHub Actions. |
| `docker-compose.dev.yml` | Configuración de entorno local con app, MySQL, phpMyAdmin y Mailhog. |

## 2. Tecnologías identificadas

| Categoría | Tecnología |
|---|---|
| Backend | PHP 8.1+, Laravel 9 |
| Base de datos | MySQL |
| Frontend | Blade, Vue 2, Bootstrap, Sass |
| API | Laravel API Resources, Laravel Passport |
| Autenticación | Laravel Auth, OAuth, Passport, 2FA, WebAuthn |
| Pruebas backend | PHPUnit |
| Pruebas navegador | Laravel Dusk |
| Pruebas E2E | Cypress |
| Análisis estático | PHPStan, Psalm, ESLint |
| Contenedores | Docker / Docker Compose |
| Correo de prueba | Mailhog |
| Pagos / suscripción | Laravel Cashier / Stripe |
| Sincronización externa | DAV, CardDAV, CalDAV |

## 3. Funcionalidades principales del sistema

El sistema permite realizar las siguientes acciones:

1. Registrar, iniciar sesión y cerrar sesión.
2. Gestionar contactos personales.
3. Marcar contactos como favoritos.
4. Archivar y eliminar contactos.
5. Registrar información laboral, alimentaria y de introducción del contacto.
6. Registrar direcciones, teléfonos, correos y otros campos personalizados.
7. Registrar relaciones entre contactos.
8. Registrar mascotas, llamadas, conversaciones, notas, tareas, regalos y deudas.
9. Crear actividades asociadas a uno o más contactos.
10. Crear recordatorios y reglas de recordatorio.
11. Subir documentos, fotos y avatares.
12. Registrar entradas de diario y calificación del día.
13. Exportar e importar información.
14. Administrar usuarios adicionales e invitaciones.
15. Configurar seguridad, contraseña, 2FA y códigos de recuperación.
16. Gestionar API, tokens, DAV y sincronización.
17. Consultar registros de auditoría.
18. Usar endpoints API para contactos, notas, tareas, regalos, deudas, diario, fotos, documentos, etiquetas, países, monedas y estadísticas.

## 4. Objetivo del plan de pruebas

El objetivo del plan de pruebas es verificar que el sistema funcione correctamente desde tres niveles.

Primero, validar que la lógica interna del sistema no presente errores en servicios, modelos y helpers. Segundo, comprobar que las rutas web y API respondan correctamente ante acciones reales del usuario. Tercero, confirmar que los flujos principales sean aceptables para el usuario final antes de considerar el sistema listo para entrega.

## 5. Alcance de las pruebas

Las pruebas cubrirán los módulos más importantes del sistema:

| Módulo | Se probará |
|---|---|
| Autenticación | Registro, login, logout, recuperación de contraseña, 2FA. |
| Contactos | Crear, listar, editar, eliminar, archivar, buscar y marcar favorito. |
| Información del contacto | Teléfonos, correos, direcciones, trabajo, gustos, introducción. |
| Relaciones | Crear, editar y eliminar relaciones entre contactos. |
| Actividades | Crear, editar, eliminar y asociar actividades a contactos. |
| Notas | Crear, editar, fijar y eliminar notas. |
| Tareas | Crear, actualizar, completar y eliminar tareas. |
| Recordatorios | Crear, editar, eliminar y validar recordatorios próximos. |
| Llamadas | Registrar llamadas y verificar última fecha de contacto. |
| Conversaciones | Crear conversaciones y mensajes. |
| Regalos | Crear, editar, eliminar y asociar fotos. |
| Deudas | Crear, editar, eliminar y validar montos. |
| Diario | Crear entradas, editar, eliminar y calificar el día. |
| Documentos y fotos | Subir, visualizar y eliminar archivos. |
| Configuración | Perfil, idioma, moneda, módulos, campos personalizados, géneros. |
| Seguridad | Cambio de contraseña, 2FA, recuperación y permisos. |
| API | CRUD, autenticación, validaciones y respuestas JSON. |
| Importación / exportación | Exportar datos e importar archivos. |
| Rendimiento básico | Carga de dashboard, contactos y búsquedas. |

## 6. Tipos de prueba a realizar

| Tipo de prueba | Objetivo | Herramienta sugerida |
|---|---|---|
| Pruebas unitarias | Validar métodos, modelos, helpers y servicios individuales. | PHPUnit |
| Pruebas de integración | Verificar interacción entre controladores, servicios y base de datos. | PHPUnit |
| Pruebas API | Validar endpoints REST, permisos, JSON y errores. | PHPUnit / Postman |
| Pruebas funcionales | Validar flujos reales del usuario en la web. | PHPUnit Feature |
| Pruebas E2E | Simular navegación completa en navegador. | Cypress / Dusk |
| Pruebas de seguridad | Validar acceso, sesiones, CSRF, 2FA y permisos. | PHPUnit / revisión manual |
| Pruebas de regresión | Confirmar que cambios nuevos no rompan funciones existentes. | PHPUnit + Cypress |
| Pruebas de aceptación | Validar que el sistema cumple lo esperado por el usuario final. | Manual + Cypress |

## 7. Ambiente de pruebas recomendado

Para evitar errores por configuración, el ambiente de pruebas debe usar una configuración estable:

| Elemento | Configuración recomendada |
|---|---|
| PHP | 8.2 |
| Base de datos | MySQL 8 |
| Node.js | 20 |
| Gestor JS | Yarn |
| Backend | Laravel 9 |
| Navegador | Chrome |
| Servidor local | `http://localhost:8000` o Docker en `http://localhost:8080` |
| Base de datos test | `monica_test` |
| Correo de prueba | Mailhog |
| API auth | Laravel Passport |

Comandos sugeridos para levantar el entorno local:

```txt
cp .env.example .env
composer install
yarn install
yarn run dev
php artisan key:generate
php artisan passport:keys --force
php artisan migrate --seed
php artisan serve
```

Con Docker:

```txt
docker compose -f docker-compose.dev.yml up --build
```

Para ejecutar pruebas:

```txt
vendor/bin/phpunit
vendor/bin/phpunit --testsuite Api
vendor/bin/phpunit --testsuite Feature
vendor/bin/phpunit --testsuite Unit-Models
vendor/bin/phpunit --testsuite Unit-Services
yarn run e2e
```

## 8. Observaciones técnicas encontradas

Durante la revisión del repositorio se identificaron varios puntos importantes:

| Observación | Impacto | Recomendación |
|---|---|---|
| El ZIP incluye `.env`, `vendor`, `node_modules` y `.git`. | Hace el proyecto más pesado y puede exponer configuración local. | No entregar ni subir `.env`, `vendor` ni `node_modules`; usar `.env.example`, `composer install` y `yarn install`. |
| `.gitignore` sí excluye `.env`, `vendor` y `node_modules`. | La regla existe, pero el ZIP los incluye. | Limpiar el paquete final antes de entregar. |
| Existen 305 pruebas PHPUnit aproximadamente. | Buena base de validación. | Ejecutarlas en ambiente correcto con MySQL y extensiones PHP. |
| Existen 13 pruebas Cypress. | Hay cobertura E2E básica. | Ampliar pruebas de recordatorios, documentos, fotos, regalos y seguridad. |
| El workflow de GitHub Actions usa PHP 8.2, Node 20 y MySQL. | La CI está orientada a validar automáticamente. | Alinear `.env.testing` y `phpunit.xml` con los datos reales del CI. |
| `phpunit.xml` define DB testing en puerto 3307 con usuario `homestead`. | Puede diferir del CI que usa puerto 3306 y usuario `root`. | Unificar configuración para evitar fallos entre local y GitHub Actions. |
| La app tiene muchos módulos críticos. | Puede haber riesgo de regresión. | Mantener suite de regresión mínima antes de cada entrega. |

## 9. Casos de prueba funcionales

### 9.1 Autenticación

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-01 | Login correcto | Ingresar email y contraseña válidos. | El usuario entra al dashboard. |
| CP-02 | Login incorrecto | Ingresar credenciales inválidas. | El sistema muestra mensaje de error y no permite entrar. |
| CP-03 | Logout | Iniciar sesión y presionar cerrar sesión. | El usuario sale del sistema y vuelve a login. |
| CP-04 | Registro con correo nuevo | Completar formulario de registro correctamente. | Se crea la cuenta y se permite el acceso. |
| CP-05 | Registro con correo repetido | Registrar un correo ya existente. | El sistema muestra error. |
| CP-06 | Recuperación de contraseña | Solicitar recuperación desde login. | El sistema procesa la solicitud sin exponer datos sensibles. |
| CP-07 | Acceso sin sesión | Entrar directamente a `/dashboard`. | El sistema redirige al login. |

### 9.2 Contactos

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-08 | Crear contacto | Ir a Personas, agregar nombre, apellido y género. | Se crea el contacto y se muestra su perfil. |
| CP-09 | Crear contacto solo con nombre | Ingresar únicamente nombre obligatorio. | El contacto se crea correctamente. |
| CP-10 | Crear contacto vacío | Guardar sin datos mínimos. | El sistema no permite guardar y muestra validación. |
| CP-11 | Editar contacto | Modificar nombre o apellido. | La información actualizada se visualiza en el perfil. |
| CP-12 | Eliminar contacto | Seleccionar contacto y eliminar. | El contacto desaparece del listado. |
| CP-13 | Marcar favorito | Activar estrella/favorito. | El contacto aparece marcado como favorito. |
| CP-14 | Quitar favorito | Desactivar favorito. | El contacto deja de estar marcado. |
| CP-15 | Archivar contacto | Archivar desde perfil. | El contacto pasa al listado de archivados. |
| CP-16 | Buscar contacto | Buscar por nombre existente. | El sistema muestra coincidencias correctas. |

### 9.3 Información adicional del contacto

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-17 | Agregar dirección | Registrar país, ciudad y dirección. | La dirección queda asociada al contacto. |
| CP-18 | Editar dirección | Cambiar datos de dirección. | Se muestra la dirección actualizada. |
| CP-19 | Eliminar dirección | Borrar una dirección guardada. | La dirección ya no aparece. |
| CP-20 | Agregar campo de contacto | Registrar teléfono, email o red social. | El dato queda guardado correctamente. |
| CP-21 | Editar información laboral | Agregar empresa u ocupación. | La información laboral se muestra en el perfil. |
| CP-22 | Guardar preferencias de comida | Registrar gustos o restricciones. | La información se guarda y se visualiza. |
| CP-23 | Guardar cómo conoció al contacto | Completar sección de introducción. | El texto queda visible en el perfil. |

### 9.4 Actividades, llamadas y conversaciones

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-24 | Crear actividad | Agregar actividad con resumen. | La actividad aparece en el perfil del contacto. |
| CP-25 | Editar actividad | Cambiar el resumen de una actividad. | El nuevo resumen se guarda. |
| CP-26 | Eliminar actividad | Borrar actividad existente. | La actividad desaparece. |
| CP-27 | Registrar llamada | Agregar llamada a un contacto. | La llamada aparece y actualiza la última interacción. |
| CP-28 | Eliminar llamada | Borrar llamada registrada. | La llamada desaparece y se actualiza el estado. |
| CP-29 | Crear conversación | Registrar conversación con mensaje. | La conversación queda asociada al contacto. |
| CP-30 | Agregar mensaje | Añadir mensaje a conversación existente. | El mensaje aparece en la conversación. |

### 9.5 Notas, tareas, regalos y deudas

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-31 | Crear nota | Escribir y guardar nota. | La nota aparece en el perfil. |
| CP-32 | Editar nota | Modificar contenido de nota. | El nuevo contenido se visualiza. |
| CP-33 | Eliminar nota | Borrar nota existente. | La nota desaparece. |
| CP-34 | Crear tarea | Registrar tarea con título. | La tarea aparece en el módulo de tareas. |
| CP-35 | Completar tarea | Marcar tarea como completada. | La tarea cambia de estado. |
| CP-36 | Eliminar tarea | Borrar tarea existente. | La tarea ya no aparece. |
| CP-37 | Crear regalo | Registrar idea de regalo. | El regalo aparece asociado al contacto. |
| CP-38 | Asociar foto a regalo | Subir foto y asociarla. | La foto queda vinculada al regalo. |
| CP-39 | Crear deuda | Registrar monto de deuda. | La deuda aparece con el monto correcto. |
| CP-40 | Editar deuda | Cambiar monto. | El monto se actualiza. |
| CP-41 | Eliminar deuda | Borrar deuda. | La deuda desaparece. |

### 9.6 Recordatorios

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-42 | Crear recordatorio | Registrar fecha, tipo y contacto. | El recordatorio se guarda correctamente. |
| CP-43 | Editar recordatorio | Cambiar fecha o descripción. | Los cambios quedan registrados. |
| CP-44 | Eliminar recordatorio | Borrar recordatorio. | El recordatorio desaparece. |
| CP-45 | Ver próximos recordatorios | Ir a dashboard o endpoint de próximos. | Se muestran recordatorios ordenados por fecha. |
| CP-46 | Recordatorio con fecha inválida | Ingresar fecha no válida. | El sistema muestra validación. |

### 9.7 Diario

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-47 | Crear entrada de diario | Ir a Journal y agregar entrada. | La entrada se guarda correctamente. |
| CP-48 | Editar entrada | Modificar texto de entrada. | Se muestra el texto actualizado. |
| CP-49 | Eliminar entrada | Borrar entrada existente. | La entrada desaparece. |
| CP-50 | Calificar el día | Seleccionar emoción o calificación. | El día queda registrado con la calificación. |
| CP-51 | Crear actividad y reflejarla en diario | Crear actividad asociada a fecha. | La actividad se refleja en la línea de tiempo. |

### 9.8 Documentos, fotos y avatar

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-52 | Subir documento válido | Cargar archivo permitido. | El documento se guarda. |
| CP-53 | Eliminar documento | Borrar archivo existente. | El documento desaparece. |
| CP-54 | Subir foto válida | Cargar imagen. | La foto aparece en la galería del contacto. |
| CP-55 | Eliminar foto | Borrar imagen existente. | La foto desaparece. |
| CP-56 | Cambiar avatar | Subir avatar o usar foto existente. | El perfil muestra el nuevo avatar. |
| CP-57 | Subir archivo inválido | Subir archivo no permitido o muy pesado. | El sistema rechaza el archivo y muestra error. |

### 9.9 Configuración y seguridad

| ID | Caso de prueba | Pasos | Resultado esperado |
|---|---|---|---|
| CP-58 | Cambiar datos de cuenta | Editar preferencias de usuario. | Los cambios se guardan. |
| CP-59 | Cambiar contraseña correctamente | Ingresar contraseña actual y nueva válida. | La contraseña se actualiza. |
| CP-60 | Cambiar contraseña incorrecta | Ingresar contraseña actual errónea. | El sistema rechaza el cambio. |
| CP-61 | Activar 2FA | Escanear QR y validar código. | 2FA queda activado. |
| CP-62 | Desactivar 2FA | Confirmar desactivación. | 2FA queda desactivado. |
| CP-63 | Generar códigos de recuperación | Solicitar códigos. | El sistema genera códigos válidos. |
| CP-64 | Ver logs de auditoría | Ir a configuración/auditoría. | Se listan acciones importantes. |
| CP-65 | Activar/desactivar módulos | Cambiar módulos visibles. | La interfaz refleja los cambios. |

### 9.10 API REST

| ID | Caso de prueba | Endpoint | Resultado esperado |
|---|---|---|---|
| CP-66 | Acceso API sin token | `/api/contacts` | Respuesta 401 no autorizado. |
| CP-67 | Consultar usuario actual | `/api/me` | Retorna datos del usuario autenticado. |
| CP-68 | Crear contacto por API | `POST /api/contacts` | Retorna JSON del contacto creado. |
| CP-69 | Listar contactos | `GET /api/contacts` | Retorna lista paginada o colección. |
| CP-70 | Actualizar contacto | `PUT /api/contacts/{id}` | Retorna datos actualizados. |
| CP-71 | Eliminar contacto | `DELETE /api/contacts/{id}` | El contacto queda eliminado. |
| CP-72 | Crear nota por API | `POST /api/notes` | Nota creada correctamente. |
| CP-73 | Crear tarea por API | `POST /api/tasks` | Tarea creada correctamente. |
| CP-74 | Crear deuda por API | `POST /api/debts` | Deuda creada con monto válido. |
| CP-75 | Crear regalo por API | `POST /api/gifts` | Regalo creado correctamente. |
| CP-76 | Subir foto/documento por API | `/api/photos` o `/api/documents` | Archivo registrado correctamente. |
| CP-77 | Consultar países | `/api/countries` | Retorna lista de países. |
| CP-78 | Consultar monedas | `/api/currencies` | Retorna lista de monedas. |
| CP-79 | Validar datos incorrectos | Enviar campos vacíos o inválidos. | Respuesta 422 con errores de validación. |
| CP-80 | Acceder a datos de otra cuenta | Usar ID externo no perteneciente al usuario. | El sistema bloquea el acceso. |

## 10. Pruebas de aceptación

Las pruebas de aceptación se realizarán desde el punto de vista del usuario final. El sistema será aceptado si cumple los siguientes criterios:

| ID | Criterio de aceptación |
|---|---|
| CA-01 | El usuario puede registrarse, iniciar sesión y cerrar sesión correctamente. |
| CA-02 | El usuario no puede acceder al dashboard sin autenticarse. |
| CA-03 | El usuario puede crear, editar, buscar, archivar y eliminar contactos. |
| CA-04 | El usuario puede marcar y desmarcar contactos favoritos. |
| CA-05 | El usuario puede registrar información adicional del contacto como dirección, teléfono, email, trabajo, gustos e introducción. |
| CA-06 | El usuario puede registrar notas, tareas, llamadas, conversaciones, actividades, regalos y deudas. |
| CA-07 | El usuario puede crear recordatorios y visualizarlos en el dashboard o sección correspondiente. |
| CA-08 | El usuario puede registrar entradas en el diario y calificar su día. |
| CA-09 | El usuario puede subir y eliminar documentos, fotos y avatar del contacto. |
| CA-10 | El sistema valida campos obligatorios y no guarda información incompleta o inválida. |
| CA-11 | La API solo permite acceso con autenticación válida. |
| CA-12 | La API devuelve respuestas JSON correctas, con códigos HTTP adecuados. |
| CA-13 | Un usuario no puede ver ni modificar datos de otra cuenta. |
| CA-14 | El cambio de contraseña y la activación de 2FA funcionan correctamente. |
| CA-15 | La exportación e importación de datos funcionan sin pérdida de información. |
| CA-16 | La aplicación muestra mensajes claros cuando ocurre un error. |
| CA-17 | El sistema mantiene la información guardada después de cerrar sesión y volver a ingresar. |
| CA-18 | Las acciones importantes quedan registradas en auditoría. |
| CA-19 | Las pruebas automáticas principales se ejecutan sin fallos críticos. |
| CA-20 | El sistema es usable en navegador Chrome y no presenta errores visuales graves. |

## 11. Criterios de entrada para iniciar pruebas

Antes de iniciar las pruebas, se debe cumplir lo siguiente:

1. El proyecto debe instalar dependencias correctamente con Composer y Yarn.
2. El archivo `.env` debe estar configurado correctamente.
3. La base de datos de prueba debe estar creada.
4. Las migraciones deben ejecutarse sin errores.
5. Las claves de Laravel Passport deben estar generadas.
6. El servidor local debe estar activo.
7. El navegador debe poder acceder a la aplicación.
8. Los usuarios de prueba deben estar disponibles.

## 12. Criterios de salida para cerrar pruebas

Las pruebas se consideran finalizadas cuando:

1. Los módulos principales fueron probados.
2. No existen errores críticos abiertos.
3. Las pruebas unitarias y funcionales principales pasan.
4. Los flujos de usuario más importantes funcionan correctamente.
5. Los errores encontrados fueron documentados.
6. El sistema cumple los criterios de aceptación.
7. El equipo aprueba la entrega final.

## 13. Priorización de pruebas

| Prioridad | Módulos |
|---|---|
| Alta | Login, contactos, API, seguridad, base de datos, creación/edición/eliminación. |
| Media | Notas, tareas, recordatorios, llamadas, diario, archivos. |
| Baja | Personalización visual, módulos secundarios, reportes, suscripciones, DAV avanzado. |

## 14. Riesgos principales

| Riesgo | Descripción | Mitigación |
|---|---|---|
| Configuración inconsistente de base de datos | Local, Docker y CI usan valores diferentes. | Unificar `.env.testing`, `phpunit.xml` y workflow. |
| Dependencias pesadas | `vendor` y `node_modules` aumentan tamaño del proyecto. | No incluirlos en entregas; instalar dependencias por comandos. |
| Fallos por extensiones PHP | Laravel requiere varias extensiones. | Usar Docker o PHP 8.2 con extensiones completas. |
| Cobertura E2E incompleta | Cypress cubre solo algunos flujos. | Agregar pruebas para recordatorios, documentos, fotos y seguridad. |
| Seguridad de `.env` | El ZIP incluye `.env`. | No subir ni compartir `.env` con claves reales. |
| Regresión por cambios | La app tiene muchos módulos conectados. | Ejecutar suite mínima antes de cada entrega. |

## 15. Evidencias de prueba recomendadas

Para sustentar la entrega, se recomienda guardar:

1. Captura del login exitoso.
2. Captura de creación de contacto.
3. Captura de edición de contacto.
4. Captura de nota/tarea/actividad creada.
5. Captura del dashboard con datos.
6. Captura de una prueba API en Postman.
7. Captura de PHPUnit ejecutado correctamente.
8. Captura de Cypress ejecutado correctamente.
9. Registro de errores encontrados y corregidos.
10. Captura del workflow de GitHub Actions en verde, si se usa CI/CD.

## 16. Suite mínima obligatoria antes de entregar

Antes de presentar el proyecto, se recomienda ejecutar como mínimo:

```txt
php artisan migrate:fresh --seed
vendor/bin/phpunit --testsuite Api
vendor/bin/phpunit --testsuite Feature
vendor/bin/phpunit --testsuite Unit-Models
yarn run e2e
```

Si no se usa Cypress, se debe hacer manualmente al menos:

1. Login.
2. Crear contacto.
3. Editar contacto.
4. Crear nota.
5. Crear tarea.
6. Crear actividad.
7. Crear recordatorio.
8. Subir foto o documento.
9. Probar un endpoint API.
10. Cerrar sesión.

## 17. Conclusión

El repositorio presenta una arquitectura amplia y ordenada, con separación clara entre controladores, modelos, servicios, vistas, componentes Vue, rutas web, rutas API y pruebas automatizadas. El sistema ya cuenta con una base importante de pruebas unitarias, funcionales, API, comandos, navegador y Cypress. Sin embargo, para una aceptación sólida, se recomienda reforzar las pruebas E2E de módulos como recordatorios, documentos, fotos, regalos, seguridad y exportación/importación.

El sistema puede considerarse aceptable cuando los flujos principales del usuario funcionen sin errores críticos, la API responda correctamente, los datos se mantengan persistentes, los permisos sean respetados y las pruebas automáticas principales se ejecuten correctamente en un ambiente configurado con PHP 8.2, MySQL, Composer, Yarn y las extensiones necesarias.