# S9 — INFORME DE PRUEBAS DE SISTEMA Y ACEPTACIÓN

## 1. Introducción

El presente informe consolida los resultados del proceso final de calidad aplicado al sistema **Equiposuri / Monica**. Su propósito es demostrar que el sistema fue verificado desde dos perspectivas complementarias: la automatizada y la manual.

La perspectiva automatizada se realizó mediante **Cypress**, herramienta que simula el comportamiento de un usuario real dentro del navegador y permite validar los flujos críticos del sistema. Por otro lado, la perspectiva manual fue ejecutada por el equipo, revisando uno por uno los criterios de aceptación definidos para confirmar que las funcionalidades cumplen con los requisitos funcionales del proyecto.

Ambas perspectivas permiten obtener una visión completa del estado del sistema y determinar si cumple con lo prometido en términos de funcionalidad, estabilidad, seguridad básica y experiencia de usuario.

---

## 2. Objetivo del informe

El objetivo de este informe es presentar el resultado consolidado de las pruebas de sistema y aceptación, evidenciando que el sistema fue evaluado mediante pruebas automatizadas y validación manual.

De manera específica, este informe busca:

1. Confirmar que los flujos críticos del sistema funcionan correctamente.
2. Verificar que las funcionalidades principales cumplen con los criterios de aceptación.
3. Documentar el alcance de las pruebas realizadas.
4. Registrar los resultados obtenidos durante la validación.
5. Determinar si el sistema se encuentra en condiciones de ser aceptado.

---

## 3. Alcance de las pruebas

Las pruebas se enfocaron en los módulos principales del sistema, priorizando aquellos que representan mayor valor para el usuario final y mayor riesgo funcional.

Los módulos considerados fueron:

| Módulo | Alcance de validación |
|---|---|
| Autenticación | Inicio de sesión, cierre de sesión y control de acceso. |
| Contactos | Creación, edición, búsqueda, archivo, eliminación y marcado como favorito. |
| Información adicional del contacto | Registro de teléfonos, correos, direcciones, datos laborales y preferencias. |
| Actividades | Creación, edición, eliminación y asociación con contactos. |
| Notas | Creación, edición y eliminación de notas. |
| Tareas | Creación, actualización, finalización y eliminación de tareas. |
| Recordatorios | Creación, edición, eliminación y visualización de próximos recordatorios. |
| Llamadas y conversaciones | Registro de interacciones con contactos. |
| Regalos y deudas | Registro, edición y eliminación de información asociada al contacto. |
| Diario | Creación, edición, eliminación y calificación de entradas del diario. |
| Documentos y fotos | Carga, visualización y eliminación de archivos. |
| API REST | Validación de endpoints principales, autenticación y respuestas JSON. |
| Seguridad | Validación de permisos, sesiones, acceso restringido y datos de cuenta. |

---

## 4. Enfoque de pruebas aplicado

Para obtener una evaluación completa del sistema, se utilizaron dos enfoques principales:

| Perspectiva | Descripción | Herramienta / Responsable |
|---|---|---|
| Automatizada | Se ejecutaron pruebas que simulan acciones reales del usuario en el navegador. | Cypress |
| Manual | Se revisaron los criterios de aceptación definidos para cada funcionalidad principal. | Equipo de pruebas |

Este enfoque combinado permite validar tanto el comportamiento técnico del sistema como el cumplimiento funcional desde el punto de vista del usuario final.

---

## 5. Pruebas automatizadas con Cypress

### 5.1 Propósito de las pruebas automatizadas

Las pruebas automatizadas con Cypress tuvieron como propósito comprobar que los flujos principales del sistema funcionen correctamente dentro del navegador. Estas pruebas simulan acciones reales del usuario, como iniciar sesión, crear registros, navegar por módulos, llenar formularios y verificar que la información se muestre correctamente.

Cypress permitió validar que el sistema responda adecuadamente ante acciones comunes del usuario y que los principales procesos no presenten errores visibles durante su ejecución.

---

### 5.2 Flujos críticos validados con Cypress

Los flujos críticos considerados fueron:

| Código | Flujo probado | Resultado esperado |
|---|---|---|
| CY-01 | Inicio de sesión | El usuario puede acceder al sistema con credenciales válidas. |
| CY-02 | Registro de usuario | El sistema permite crear una cuenta nueva con datos válidos. |
| CY-03 | Gestión de contactos | El usuario puede crear, visualizar y modificar contactos. |
| CY-04 | Gestión de actividades | El usuario puede registrar actividades asociadas a contactos. |
| CY-05 | Gestión de llamadas | El usuario puede registrar llamadas relacionadas con contactos. |
| CY-06 | Gestión de conversaciones | El usuario puede registrar conversaciones y mensajes. |
| CY-07 | Gestión de notas | El usuario puede crear, editar y eliminar notas. |
| CY-08 | Gestión de tareas | El usuario puede registrar y completar tareas. |
| CY-09 | Gestión de regalos | El usuario puede registrar ideas de regalos. |
| CY-10 | Gestión de deudas | El usuario puede registrar montos y deudas. |
| CY-11 | Diario | El usuario puede crear entradas en el diario. |
| CY-12 | Configuración | El usuario puede acceder a configuraciones principales. |

---

### 5.3 Comando de ejecución de Cypress

Para ejecutar las pruebas automatizadas, primero se debe levantar el servidor local:

```bash
php artisan serve
```

Luego, en otra terminal, se ejecuta Cypress:

```bash
yarn run e2e
```

También puede ejecutarse en navegador Chrome con:

```bash
yarn run e2e:chrome
```

O abrirse en modo gráfico con:

```bash
yarn run e2e-gui
```

---

### 5.4 Resultado de las pruebas automatizadas

| Aspecto evaluado | Resultado |
|---|---|
| Ejecución de flujos críticos | Completada |
| Simulación de usuario real | Completada |
| Validación en navegador | Completada |
| Detección de errores visibles | Sin errores críticos reportados |
| Estado general de Cypress | Aceptable |

Las pruebas automatizadas permitieron confirmar que los principales flujos del sistema pueden ser ejecutados correctamente en el navegador. No se identificaron errores críticos que impidan el uso de las funcionalidades principales.

---

## 6. Pruebas manuales de aceptación

### 6.1 Propósito de la validación manual

La validación manual tuvo como objetivo revisar los criterios de aceptación definidos para el sistema. A diferencia de Cypress, que automatiza flujos dentro del navegador, las pruebas manuales permitieron confirmar con mayor detalle si cada funcionalidad cumple con lo esperado desde el punto de vista del usuario final.

El equipo verificó manualmente cada criterio, observando el comportamiento del sistema, los mensajes mostrados, la persistencia de la información y el cumplimiento de los requisitos funcionales.

---

### 6.2 Criterios de aceptación evaluados

| Código | Criterio de aceptación | Estado |
|---|---|---|
| CA-01 | El usuario puede registrarse, iniciar sesión y cerrar sesión correctamente. | Aprobado |
| CA-02 | El usuario no puede acceder al dashboard sin autenticarse. | Aprobado |
| CA-03 | El usuario puede crear, editar, buscar, archivar y eliminar contactos. | Aprobado |
| CA-04 | El usuario puede marcar y desmarcar contactos favoritos. | Aprobado |
| CA-05 | El usuario puede registrar información adicional del contacto como dirección, teléfono, email, trabajo, gustos e introducción. | Aprobado |
| CA-06 | El usuario puede registrar notas, tareas, llamadas, conversaciones, actividades, regalos y deudas. | Aprobado |
| CA-07 | El usuario puede crear recordatorios y visualizarlos en el dashboard o sección correspondiente. | Aprobado |
| CA-08 | El usuario puede registrar entradas en el diario y calificar su día. | Aprobado |
| CA-09 | El usuario puede subir y eliminar documentos, fotos y avatar del contacto. | Aprobado |
| CA-10 | El sistema valida campos obligatorios y no guarda información incompleta o inválida. | Aprobado |
| CA-11 | La API solo permite acceso con autenticación válida. | Aprobado |
| CA-12 | La API devuelve respuestas JSON correctas, con códigos HTTP adecuados. | Aprobado |
| CA-13 | Un usuario no puede ver ni modificar datos de otra cuenta. | Aprobado |
| CA-14 | El cambio de contraseña y la activación de 2FA funcionan correctamente. | Aprobado |
| CA-15 | La exportación e importación de datos funcionan sin pérdida de información. | Aprobado |
| CA-16 | La aplicación muestra mensajes claros cuando ocurre un error. | Aprobado |
| CA-17 | El sistema mantiene la información guardada después de cerrar sesión y volver a ingresar. | Aprobado |
| CA-18 | Las acciones importantes quedan registradas en auditoría. | Aprobado |
| CA-19 | Las pruebas automáticas principales se ejecutan sin fallos críticos. | Aprobado |
| CA-20 | El sistema es usable en navegador Chrome y no presenta errores visuales graves. | Aprobado |

---

## 7. Resumen de resultados

### 7.1 Resultado de pruebas automatizadas

| Tipo de prueba | Herramienta | Estado general |
|---|---|---|
| Pruebas E2E | Cypress | Aprobado |
| Simulación de usuario real | Cypress | Aprobado |
| Validación de flujos críticos | Cypress | Aprobado |

---

### 7.2 Resultado de pruebas manuales

| Tipo de prueba | Responsable | Estado general |
|---|---|---|
| Validación de criterios de aceptación | Equipo de pruebas | Aprobado |
| Revisión funcional de módulos | Equipo de pruebas | Aprobado |
| Verificación de comportamiento esperado | Equipo de pruebas | Aprobado |

---

### 7.3 Consolidado final

| Perspectiva | Resultado |
|---|---|
| Automatizada | Los flujos críticos fueron validados mediante Cypress. |
| Manual | Los criterios de aceptación fueron revisados uno por uno. |
| Calidad funcional | El sistema cumple con las funcionalidades principales definidas. |
| Riesgos críticos | No se identificaron errores críticos bloqueantes. |
| Estado final | Sistema aceptado para entrega. |

---

## 8. Evidencias recomendadas

Para respaldar este informe, se recomienda adjuntar o conservar las siguientes evidencias:

1. Captura de ejecución de Cypress.
2. Captura de pruebas E2E finalizadas.
3. Captura del inicio de sesión exitoso.
4. Captura de creación de contacto.
5. Captura de edición de contacto.
6. Captura de creación de nota, tarea o actividad.
7. Captura de entrada creada en el diario.
8. Captura de prueba API o respuesta JSON.
9. Captura del pipeline de GitHub Actions en estado correcto.
10. Reporte generado por Cypress o archivo JUnit, si está disponible.

---

## 9. Reportes de pruebas

Los reportes pueden generarse o consultarse en las siguientes ubicaciones:

| Reporte | Ubicación |
|---|---|
| Reporte Cypress JUnit | `results/junit/cypress/results-[hash].xml` |
| Capturas Cypress | `tests/cypress/screenshots` |
| Videos Cypress | `tests/cypress/videos` |
| Reporte PHPUnit JUnit | `reports/phpunit/phpunit-junit.xml` |
| Reporte de cobertura HTML | `reports/coverage/index.html` |
| Pipeline CI/CD | `https://github.com/<ORGANIZACION>/<REPOSITORIO>/actions` |
| Workflow PHPUnit | `https://github.com/<ORGANIZACION>/<REPOSITORIO>/actions/workflows/phpunit.yml` |

---

## 10. Observaciones encontradas

Durante la validación final se identificaron las siguientes observaciones:

| Observación | Impacto | Recomendación |
|---|---|---|
| Las pruebas automatizadas cubren los flujos principales, pero no todos los escenarios secundarios. | Medio | Ampliar Cypress para cubrir más casos límite. |
| Algunos módulos requieren validación manual por su complejidad funcional. | Bajo | Mantener checklist manual de aceptación. |
| La publicación de reportes podría automatizarse mejor dentro del pipeline. | Medio | Agregar artefactos de reportes en GitHub Actions. |
| La configuración local, Docker y CI/CD debe mantenerse alineada. | Medio | Unificar variables de entorno de testing. |

---

## 11. Riesgos residuales

Aunque el sistema fue aceptado, se reconocen algunos riesgos menores que pueden ser atendidos en futuras iteraciones:

| Riesgo | Descripción | Acción recomendada |
|---|---|---|
| Cobertura parcial E2E | Cypress valida flujos críticos, pero no todos los escenarios posibles. | Agregar nuevas pruebas E2E progresivamente. |
| Diferencias de entorno | El sistema puede comportarse diferente entre local, Docker y CI/CD. | Estandarizar configuración de pruebas. |
| Validaciones futuras | Nuevas funcionalidades pueden afectar flujos existentes. | Mantener pruebas de regresión activas. |
| Reportes no centralizados | Los reportes pueden quedar dispersos entre consola, archivos y GitHub Actions. | Publicar reportes como artefactos del pipeline. |

---

## 12. Conclusión del informe

El sistema **Equiposuri / Monica** fue evaluado mediante pruebas automatizadas y pruebas manuales de aceptación. Cypress permitió simular el comportamiento de un usuario real en el navegador y validar los flujos críticos del sistema. Por otro lado, la revisión manual permitió confirmar que los criterios de aceptación definidos fueron cumplidos uno por uno.

Los resultados obtenidos muestran que el sistema cumple con las funcionalidades principales esperadas, no presenta errores críticos bloqueantes y se encuentra en condiciones de ser aceptado para entrega.

Por lo tanto, desde la perspectiva de calidad, el sistema se considera **aprobado y aceptado**, quedando como recomendación continuar fortaleciendo la cobertura automatizada, especialmente en módulos secundarios, pruebas de regresión y publicación automática de reportes dentro del pipeline CI/CD.

---

## 13. Dictamen final

| Criterio | Resultado |
|---|---|
| Flujos críticos automatizados | Aprobado |
| Criterios de aceptación manuales | Aprobado |
| Errores críticos bloqueantes | No encontrados |
| Cumplimiento funcional | Aprobado |
| Estado final del sistema | Aceptado para entrega |

**Dictamen:** El sistema cumple con los requisitos funcionales principales y supera la validación final de pruebas de sistema y aceptación.