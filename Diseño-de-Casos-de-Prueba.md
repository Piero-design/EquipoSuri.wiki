# Diseño de Casos de Pruebas Funcionales – Suri CRM

## 2. Requisitos Funcionales a Cubrir

A continuación, se detallan los requisitos funcionales cubiertos por el conjunto de pruebas elaborado:

| Código | Nombre | Descripción Resumida | Prioridad | Requisitos Asociados |
|----------|----------|----------|----------|----------|
| RF-001 | Gestión de Usuarios y Autenticación | Registro de nuevas cuentas, inicio de sesión y recuperación de contraseña. | Alta | RF-001.1, RF-001.2, RF-001.3 |
| RF-002 | Personalización y Ajustes | Configuración de idioma, zona horaria y administración de categorías del sistema. | Media | RF-002.1, RF-002.2 |
| RF-003 | Gestión de Contactos | Añadir, editar, ver el perfil detallado y eliminar contactos del sistema. | Alta | RF-003.1, RF-003.2, RF-003.3 |
| RF-004 | Gestión de Recordatorios | Programar alertas con fechas recurrentes o únicas asociadas a contactos. | Alta | RF-004.1, RF-004.2 |
| RF-005 | Gestión de Actividades | Registrar interacciones o encuentros en el historial del contacto. | Alta | RF-005.1, RF-005.2 |
| RF-006 | Gestión de Relaciones | Vincular contactos entre sí (ej. "es hermano de", "es jefe de"). | Media | RF-006.1, RF-006.2 |
| RF-007 | Gestión de Tareas | Crear listas de tareas pendientes (To-Do) asociadas a contactos. | Media | RF-007.1, RF-007.2 |
| RF-008 | Gestión de Notas | Añadir notas de texto libre y comentarios privados en el perfil del contacto. | Media | RF-008.1, RF-008.2 |
| RF-009 | Gestión de Diarios (Journal) | Crear y gestionar entradas de diario personal del usuario. | Media | RF-009.1, RF-009.2 |
| RF-010 | Panel Principal y Notificaciones | Visualización del Dashboard (próximos eventos) y alertas del sistema. | Alta | RF-010.1, RF-010.2 |

---

# 3. Metodología de Diseño

## 3.1 Técnicas de Caja Negra Utilizadas

Para garantizar una cobertura eficaz de las funcionalidades críticas de Suri CRM, se emplean las siguientes técnicas:

### 3.1.1 Partición de Equivalencia

**Justificación:**

Se utiliza la técnica de Partición de Equivalencia para validar funcionalidades que involucran entradas estructuradas como registros, creación de contactos, actividades, tareas y recordatorios.

Esta técnica permite dividir los datos de entrada en clases válidas e inválidas, reduciendo la cantidad de casos necesarios para lograr una cobertura significativa.

Por ejemplo, al probar el registro de una cuenta, se considera como clase válida el ingreso correcto de todos los campos requeridos y como clase inválida la ausencia de información obligatoria o formatos incorrectos.

### 3.1.2 Análisis de Valores Límite

**Justificación:**

Suri CRM contiene múltiples campos con restricciones específicas de longitud y formato, como nombres, correos electrónicos, descripciones, notas y entradas de diario.

Por ello se aplica la técnica de Análisis de Valores Límite para validar que dichos campos cumplan con sus restricciones justo en los extremos permitidos.

Por ejemplo, se verifica que un nombre de 255 caracteres sea aceptado y uno de 256 caracteres sea rechazado.

Esta técnica ayuda a detectar errores relacionados con validaciones insuficientes o incorrectas.

### 3.1.3 Tabla de Decisión

**Justificación:**

Algunas funcionalidades dependen de múltiples condiciones que interactúan simultáneamente.

La técnica de Tabla de Decisión se utiliza para modelar y verificar estas combinaciones de reglas.

Por ejemplo, durante el proceso de registro se valida que todos los campos obligatorios sean válidos para permitir la creación exitosa de la cuenta.

Esta técnica permite representar y evaluar sistemáticamente escenarios complejos.

### 3.1.4 Transición de Estados

**Justificación:**

Varias entidades del sistema presentan cambios de estado durante su ciclo de vida.

Por ejemplo:

- Tareas pendientes que pasan a completadas.
- Notificaciones no leídas que pasan a leídas.
- Relaciones activas que son eliminadas.
- Recordatorios que son modificados o eliminados.

La técnica de Transición de Estados permite verificar que estos cambios ocurran correctamente y que el sistema mantenga la coherencia de la información.

---

# 4. Casos de Prueba

## 4.1 Estructura de Casos de Prueba

Cada caso de prueba será descrito siguiendo una estructura estandarizada que facilita su comprensión, ejecución y trazabilidad.

La estructura adoptada es la siguiente:

- **ID:** Código identificador único del caso de prueba.
- **Funcionalidad:** Título de la funcionalidad evaluada.
- **Descripción:** Objetivo del caso de prueba.
- **Requisito Asociado:** Requerimiento funcional relacionado.
- **Precondiciones:** Condiciones previas necesarias.
- **Datos de Entrada:** Información requerida para ejecutar la prueba.
- **Pasos de Ejecución:** Secuencia de acciones a realizar.
- **Técnicas de Pruebas:** Técnica de caja negra utilizada.
- **Prioridad:** Nivel de importancia del caso.

## 4.2 Desarrollo de los Casos de Prueba

### 4.2.1 Registro de Cuenta

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0001 |
| Funcionalidad | Registro de cuenta |
| Descripción | Formulario que permite a un usuario nuevo registrarse en la plataforma para crear su base de datos personal. |
| Requisito Asociado | RF-001.1 |
| Precondiciones | Acceder a la página de registro (Register) sin estar autenticado. |
| Datos de Entrada | First Name, Last Name, Email, Password |
| Pasos de Ejecución | 1. Ingresar a la página principal. 2. Hacer clic en Register. 3. Completar los datos. 4. Confirmar el registro. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite, Tabla de Decisión |
| Prioridad | Alta |

#### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN1-PE-001 | First Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN1-PE-002 | Last Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN1-PE-003 | Email | ≤254 caracteres y formato válido | >254 caracteres, formato inválido o vacío |
| FN1-PE-004 | Password | ≥8 caracteres | <8 caracteres o vacío |
#### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN1-VL-001 | First Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN1-VL-002 | Last Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN1-VL-003 | Email | 5 caracteres | 0 caracteres | 254 caracteres | 255 caracteres |
| FN1-VL-004 | Password | 8 caracteres | 7 caracteres | 255 caracteres | 256 caracteres |

#### Tabla de Decisión

| Condición | Regla 1 | Regla 2 | Regla 3 | Regla 4 |
|------------|----------|----------|----------|----------|
| First Name válido | Sí | No | Sí | Sí |
| Last Name válido | Sí | Sí | No | Sí |
| Email válido | Sí | Sí | Sí | No |
| Password válido | Sí | Sí | Sí | Sí |
| Registro exitoso | Sí | No | No | No |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN1-CP-001 | Datos válidos en todos los campos | Usuario registrado exitosamente |
| FN1-CP-002 | First Name vacío | Error: Nombre obligatorio |
| FN1-CP-003 | Last Name vacío | Error: Apellido obligatorio |
| FN1-CP-004 | Email inválido | Error: Correo electrónico inválido |
| FN1-CP-005 | Password menor a 8 caracteres | Error: Contraseña demasiado corta |

---

### 4.2.2 Inicio de Sesión (Login)

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0002 |
| Funcionalidad | Inicio de Sesión |
| Descripción | Permite al usuario autenticarse para acceder a su información personal dentro del sistema. |
| Requisito Asociado | RF-001.2 |
| Precondiciones | Existir una cuenta registrada y activa. |
| Datos de Entrada | Email, Password |
| Pasos de Ejecución | 1. Acceder a Login. 2. Ingresar credenciales. 3. Presionar Sign In. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN2-PE-001 | Email | Cuenta existente | Cuenta inexistente o vacía |
| FN2-PE-002 | Password | Contraseña correcta | Contraseña incorrecta o vacía |

#### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN2-VL-001 | Email | 5 caracteres | 0 caracteres | 254 caracteres | 255 caracteres |
| FN2-VL-002 | Password | 8 caracteres | 0 caracteres | 255 caracteres | 256 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN2-CP-001 | Email y Password correctos | Inicio de sesión exitoso |
| FN2-CP-002 | Email inexistente | Error de autenticación |
| FN2-CP-003 | Password incorrecta | Error de autenticación |
| FN2-CP-004 | Email vacío | Error: Campo obligatorio |
| FN2-CP-005 | Password vacía | Error: Campo obligatorio |

---

### 4.2.3 Recuperación de Contraseña

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0003 |
| Funcionalidad | Recuperación de Contraseña |
| Descripción | Permite solicitar un enlace para restablecer la contraseña. |
| Requisito Asociado | RF-001.3 |
| Precondiciones | Contar con una cuenta registrada. |
| Datos de Entrada | Email |
| Pasos de Ejecución | 1. Seleccionar Forgot Password. 2. Ingresar correo electrónico. 3. Confirmar solicitud. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN3-PE-001 | Email | Correo registrado | Correo inexistente, inválido o vacío |

#### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN3-VL-001 | Email | 5 caracteres | 0 caracteres | 254 caracteres | 255 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN3-CP-001 | Email registrado | Envío exitoso de enlace de recuperación |
| FN3-CP-002 | Email inexistente | Mensaje informativo de validación |
| FN3-CP-003 | Email inválido | Error de formato |
| FN3-CP-004 | Campo vacío | Error: Campo obligatorio |

---

### 4.2.4 Configuración de Idioma y Zona Horaria

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0004 |
| Funcionalidad | Configuración de Idioma y Zona Horaria |
| Descripción | Permite personalizar idioma y zona horaria del usuario. |
| Requisito Asociado | RF-002.1 |
| Precondiciones | Usuario autenticado. |
| Datos de Entrada | Idioma, Zona Horaria |
| Pasos de Ejecución | 1. Acceder a Settings. 2. Modificar idioma y/o zona horaria. 3. Guardar cambios. |
| Técnicas de Prueba | Partición de Equivalencia |
| Prioridad | Media |
#### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN4-PE-001 | Idioma | Valor existente en la lista | Valor inexistente o vacío |
| FN4-PE-002 | Zona Horaria | Valor existente en la lista | Valor inexistente o vacío |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN4-CP-001 | Idioma = Español, Zona Horaria = America/Lima | Configuración guardada correctamente |
| FN4-CP-002 | Idioma vacío | Error: Seleccione un idioma |
| FN4-CP-003 | Zona horaria vacía | Error: Seleccione una zona horaria |
| FN4-CP-004 | Idioma inexistente (manipulación DOM) | Error de validación |
| FN4-CP-005 | Zona horaria inexistente | Error de validación |

---

### 4.2.5 Gestión de Categorías

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0005 |
| Funcionalidad | Gestión de Categorías |
| Descripción | Permite crear y administrar categorías utilizadas dentro del sistema. |
| Requisito Asociado | RF-002.2 |
| Precondiciones | Usuario autenticado con acceso a configuración. |
| Datos de Entrada | Nombre de Categoría |
| Pasos de Ejecución | 1. Acceder a Settings. 2. Seleccionar Categories. 3. Crear una nueva categoría. 4. Guardar cambios. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN5-PE-001 | Nombre Categoría | ≤255 caracteres y no vacío | >255 caracteres o vacío |

#### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN5-VL-001 | Nombre Categoría | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN5-CP-001 | Categoría = Familia | Categoría creada correctamente |
| FN5-CP-002 | Categoría vacía | Error: Campo obligatorio |
| FN5-CP-003 | Categoría con 256 caracteres | Error: Longitud excedida |
| FN5-CP-004 | Categoría con 255 caracteres | Categoría creada correctamente |
| FN5-CP-005 | Categoría duplicada | Error: Categoría ya existe |

---

### 4.2.6 Añadir Nuevo Contacto

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0006 |
| Funcionalidad | Añadir Nuevo Contacto |
| Descripción | Permite registrar un nuevo contacto en la base de datos personal del usuario. |
| Requisito Asociado | RF-003.1 |
| Precondiciones | Usuario autenticado. |
| Datos de Entrada | First Name, Last Name, Email, Birthdate |
| Pasos de Ejecución | 1. Acceder a Contacts. 2. Seleccionar Add Contact. 3. Completar información. 4. Guardar contacto. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN6-PE-001 | First Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN6-PE-002 | Last Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN6-PE-003 | Email | Formato válido | Formato inválido o vacío |
| FN6-PE-004 | Birthdate | Fecha válida | Fecha inexistente o formato inválido |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN6-VL-001 | First Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN6-VL-002 | Last Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN6-VL-003 | Email | 5 caracteres | 0 caracteres | 254 caracteres | 255 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN6-CP-001 | Datos válidos en todos los campos | Contacto registrado exitosamente |
| FN6-CP-002 | Nombre vacío | Error: Nombre obligatorio |
| FN6-CP-003 | Apellido vacío | Error: Apellido obligatorio |
| FN6-CP-004 | Correo inválido | Error de formato |
| FN6-CP-005 | Fecha inexistente (30-Feb) | Error de fecha inválida |
| FN6-CP-006 | Nombre con 256 caracteres | Error: Límite excedido |
| FN6-CP-007 | Correo duplicado | Error de validación |
### 4.2.7 Editar Información del Contacto

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0007 |
| Funcionalidad | Editar Información del Contacto |
| Descripción | Permite modificar los datos previamente registrados de un contacto. |
| Requisito Asociado | RF-003.2 |
| Precondiciones | Que exista al menos un contacto registrado. |
| Datos de Entrada | First Name, Last Name, Email, Birthdate (modificados) |
| Pasos de Ejecución | 1. Ingresar a Contacts. 2. Seleccionar un contacto existente. 3. Hacer clic en Edit. 4. Modificar información. 5. Guardar cambios. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN7-PE-001 | First Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN7-PE-002 | Last Name | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN7-PE-003 | Email | Formato válido | Formato inválido o vacío |
| FN7-PE-004 | Birthdate | Fecha válida | Fecha inválida |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN7-VL-001 | First Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN7-VL-002 | Last Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN7-VL-003 | Email | 5 caracteres | 0 caracteres | 254 caracteres | 255 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN7-CP-001 | Modificar nombre correctamente | Información actualizada |
| FN7-CP-002 | Nombre vacío | Error: Campo obligatorio |
| FN7-CP-003 | Correo inválido | Error de formato |
| FN7-CP-004 | Fecha inválida | Error de validación |
| FN7-CP-005 | Datos válidos en todos los campos | Contacto actualizado exitosamente |

---

### 4.2.8 Eliminar Contacto

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0008 |
| Funcionalidad | Eliminar Contacto |
| Descripción | Permite eliminar permanentemente un contacto registrado. |
| Requisito Asociado | RF-003.3 |
| Precondiciones | Que exista un contacto registrado. |
| Datos de Entrada | Contact ID |
| Pasos de Ejecución | 1. Ingresar a Contacts. 2. Seleccionar un contacto. 3. Hacer clic en Delete. 4. Confirmar eliminación. |
| Técnicas de Prueba | Partición de Equivalencia |
| Prioridad | Alta |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN8-PE-001 | Contact ID | ID existente | ID inexistente |
| FN8-PE-002 | Confirmación | Confirmar eliminación | Cancelar o manipular solicitud |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN8-CP-001 | Eliminar contacto existente | Contacto eliminado |
| FN8-CP-002 | ID inexistente | Error: Contacto no encontrado |
| FN8-CP-003 | Cancelar eliminación | No se realizan cambios |
| FN8-CP-004 | Confirmar eliminación | Eliminación exitosa |
| FN8-CP-005 | Intentar eliminar dos veces | Error de inexistencia |

---

### 4.2.9 Añadir Recordatorio a Contacto

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0009 |
| Funcionalidad | Añadir Recordatorio a Contacto |
| Descripción | Permite crear recordatorios asociados a un contacto. |
| Requisito Asociado | RF-004.1 |
| Precondiciones | Existir un contacto registrado. |
| Datos de Entrada | Title, Date, Frequency |
| Pasos de Ejecución | 1. Abrir perfil del contacto. 2. Ir a Reminders. 3. Completar formulario. 4. Guardar recordatorio. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN09-PE-001 | Title | ≤255 caracteres, no vacío | >255 caracteres o vacío |
| FN09-PE-002 | Date | Fecha válida | Fecha inexistente o vacía |
| FN09-PE-003 | Frequency | Valor permitido | Valor inexistente |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN09-VL-001 | Title | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN09-CP-001 | Title: "Llamar", Date válida, Frequency: "One time" | Recordatorio creado exitosamente |
| FN09-CP-002 | Title vacío | Error: El título es obligatorio |
| FN09-CP-003 | Title de 256 caracteres | Error: El título excede los caracteres permitidos |
| FN09-CP-004 | Fecha 30-Feb | Error: La fecha ingresada no existe |
| FN09-CP-005 | Fecha vacía | Error: La fecha es obligatoria |
### 4.2.10 Editar y Eliminar Recordatorio

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0010 |
| Funcionalidad | Editar y Eliminar recordatorio |
| Descripción | Permite modificar el título/fecha de un recordatorio o borrarlo por completo. |
| Requisito Asociado | RF-004.2 |
| Precondiciones | Que el contacto tenga al menos 1 recordatorio previamente creado. |
| Datos de Entrada | Title modificado, Reminder ID (parámetro para borrar) |
| Pasos de Ejecución | 1. Ir a la pestaña Reminders. 2. Click en Edit para modificar título o Delete para borrar. 3. Guardar cambios o confirmar borrado. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo / Acción | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN10-PE-001 | Title (Edición) | ≤ 255 caracteres, no vacío | > 255 caracteres, vacío |
| FN10-PE-002 | Reminder ID (Eliminar) | ID existente en la BD | ID inexistente o manipulado |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN10-VL-001 | Title (Edición) | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |
| FN10-VL-002 | Reminder ID (Eliminar) | 1 | 0 o negativo | 9999999 | Overflow |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN10-CP-001 | Editar Title: "Cita médica" | El recordatorio se actualiza correctamente |
| FN10-CP-002 | Editar Title: "" | Error: No se puede guardar sin título |
| FN10-CP-003 | Editar Title: 256 caracteres | Error: El texto excede el límite permitido |
| FN10-CP-004 | Click Delete → ID válido | El recordatorio desaparece de la lista |
| FN10-CP-005 | Inyectar ID = 0 para Delete | Error 404: Recordatorio no encontrado |

---

### 4.2.11 Registrar Nueva Actividad

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0011 |
| Funcionalidad | Registrar nueva actividad |
| Descripción | Permite guardar el registro de una interacción con el contacto (ej. llamada). |
| Requisito Asociado | RF-005.1 |
| Precondiciones | Acceder al perfil del contacto estando autenticado. |
| Datos de Entrada | Activity Type, Summary / Description |
| Pasos de Ejecución | 1. Ingresar al perfil del contacto. 2. Ir a Activities. 3. Seleccionar el tipo de actividad. 4. Escribir el resumen. 5. Click en Log activity. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Alta |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN11-PE-001 | Activity Type | Selección de opción existente en la lista | Opción inexistente o vacío |
| FN11-PE-002 | Summary | ≤ 1000 caracteres, no vacío | > 1000 caracteres, vacío |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN11-VL-001 | Summary | 1 carácter | 0 caracteres | 1000 caracteres | 1001 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN11-CP-001 | Type: Call, Summary: "Hablamos del proyecto" | La actividad se registra en el historial del contacto |
| FN11-CP-002 | Type vacío, Summary válido | Error: Debes seleccionar un tipo de actividad |
| FN11-CP-003 | Type válido, Summary vacío | Error: El resumen de la actividad es obligatorio |
| FN11-CP-004 | Type válido, Summary de 1001 caracteres | Error: El texto excede el límite permitido |

---

### 4.2.12 Editar y Eliminar Actividad

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0012 |
| Funcionalidad | Editar y Eliminar actividad |
| Descripción | Permite corregir el resumen de una actividad o eliminar el registro del historial. |
| Requisito Asociado | RF-005.2 |
| Precondiciones | Que el contacto tenga al menos 1 actividad registrada. |
| Datos de Entrada | Summary modificado, Activity ID |
| Pasos de Ejecución | 1. Ir a Activities. 2. Click en Edit para modificar o Delete para borrar. 3. Guardar cambios o confirmar borrado. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo / Acción | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN12-PE-001 | Summary (Edición) | ≤ 1000 caracteres, no vacío | > 1000 caracteres, vacío |
| FN12-PE-002 | Activity ID (Eliminar) | ID numérico existente en la BD | ID inexistente o letras |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN12-VL-001 | Summary (Edición) | 1 carácter | 0 caracteres | 1000 caracteres | 1001 caracteres |
| FN12-VL-002 | Activity ID (Eliminar) | 1 | 0 o negativo | 9999999 | Overflow |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN12-CP-001 | Editar Summary: "Hablamos del proyecto B" | La actividad se actualiza en el historial |
| FN12-CP-002 | Editar Summary vacío | Error: El campo no puede quedar vacío |
| FN12-CP-003 | Editar Summary de 1001 caracteres | Error: Texto excede el límite permitido |
| FN12-CP-004 | Click Delete → ID válido | La actividad desaparece del historial |
| FN12-CP-005 | Inyectar ID = "abc" para Delete | Error de formato numérico |
### 4.2.13 Vincular Contacto con Relación

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0013 |
| Funcionalidad | Vincular contacto con relación |
| Descripción | Permite establecer un vínculo familiar o laboral entre dos contactos. |
| Requisito Asociado | RF-006.1 |
| Precondiciones | Tener al menos 2 contactos creados en el sistema. |
| Datos de Entrada | Relationship Type, Target Contact |
| Pasos de Ejecución | 1. Ingresar al perfil del contacto A. 2. Ir a Relationships. 3. Seleccionar el tipo de relación. 4. Buscar y seleccionar al contacto B. 5. Click en Add. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN13-PE-001 | Relationship Type | Valor existente en la lista | Valor inyectado no existente o vacío |
| FN13-PE-002 | Target Contact | ID de contacto existente en BD | ID de contacto inexistente o vacío |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN13-VL-001 | Target Contact ID | 1 | 0 o negativo | 9999999 | Overflow |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN13-CP-001 | Type: Brother, Contact ID 2 | La relación se crea y se refleja en ambos perfiles |
| FN13-CP-002 | Type vacío, Contact válido | Error: El tipo de relación es obligatorio |
| FN13-CP-003 | Type válido, Contact vacío | Error: Debes seleccionar a una persona |
| FN13-CP-004 | Type válido, Contact ID 9999999 | Error: El contacto seleccionado no existe |

---

### 4.2.14 Eliminar Vínculo de Relación

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0014 |
| Funcionalidad | Eliminar vínculo de relación |
| Descripción | Permite desvincular a dos contactos. |
| Requisito Asociado | RF-006.2 |
| Precondiciones | Que exista una relación activa entre dos contactos. |
| Datos de Entrada | Relationship ID |
| Pasos de Ejecución | 1. Ir a Relationships. 2. Hacer click en Delete sobre el vínculo deseado. 3. Confirmar la acción. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Baja |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo / Acción | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN14-PE-001 | Relationship ID | ID existente de la relación | ID inexistente o letras |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN14-VL-001 | Relationship ID | 1 | 0 o negativo | 9999999 | Overflow |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN14-CP-001 | Click Delete → ID válido | Se elimina la relación de los perfiles de ambos contactos |
| FN14-CP-002 | Inyectar ID = 0 para Delete | Error 404: Relación no encontrada |
| FN14-CP-003 | Inyectar ID = "abc" para Delete | Error: Formato de parámetro inválido |

---

### 4.2.15 Crear Tarea Pendiente

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0015 |
| Funcionalidad | Crear tarea pendiente |
| Descripción | Permite añadir un ítem a la lista de tareas (To-Dos) asociadas a un contacto. |
| Requisito Asociado | RF-007.1 |
| Precondiciones | Acceder al perfil del contacto estando autenticado en el sistema. |
| Datos de Entrada | Task Name |
| Pasos de Ejecución | 1. Ingresar al perfil del contacto. 2. Ir a Tasks. 3. Escribir el nombre de la tarea. 4. Hacer click en Add task. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN15-PE-001 | Task Name | ≤ 255 caracteres, no vacío | > 255 caracteres o vacío |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN15-VL-001 | Task Name | 1 carácter | 0 caracteres | 255 caracteres | 256 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN15-CP-001 | Task Name: "Comprar regalo" | La tarea se añade exitosamente a la lista de pendientes |
| FN15-CP-002 | Task Name vacío | Error: El nombre de la tarea no puede estar vacío |
| FN15-CP-003 | Task Name de 256 caracteres | Error: El texto excede el límite de caracteres permitido |

---

### 4.2.16 Marcar Tarea como Completada

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0016 |
| Funcionalidad | Marcar tarea como completada |
| Descripción | Permite cambiar el estado de la tarea a finalizada, ocultándola de las pendientes. |
| Requisito Asociado | RF-007.2 |
| Precondiciones | Que exista al menos una tarea pendiente asociada al contacto. |
| Datos de Entrada | Task ID |
| Pasos de Ejecución | 1. Ir a Tasks. 2. Hacer click en el checkbox junto al nombre de la tarea. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo / Acción | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN16-PE-001 | Task ID | ID numérico correspondiente a una tarea pendiente | ID inexistente o texto |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN16-VL-001 | Task ID | 1 | 0 o negativo | 9999999 | Overflow |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN16-CP-001 | Click en checkbox (ID válido) | La tarea se tacha y se mueve a la sección Completadas |
| FN16-CP-002 | Inyectar ID = 0 | Error 404: Tarea no encontrada en la base de datos |
| FN16-CP-003 | Inyectar ID = "abc" | Error: El parámetro debe ser numérico |
### 4.2.17 Añadir Nota al Contacto

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0017 |
| Funcionalidad | Añadir nota al contacto |
| Descripción | Permite registrar información adicional o comentarios privados asociados a un contacto. |
| Requisito Asociado | RF-008.1 |
| Precondiciones | Existir un contacto registrado. |
| Datos de Entrada | Note Content |
| Pasos de Ejecución | 1. Ingresar al perfil del contacto. 2. Ir a Notes. 3. Escribir la nota. 4. Hacer click en Save Note. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN17-PE-001 | Note Content | ≤ 5000 caracteres, no vacío | > 5000 caracteres o vacío |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN17-VL-001 | Note Content | 1 carácter | 0 caracteres | 5000 caracteres | 5001 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN17-CP-001 | Nota válida | La nota se registra correctamente |
| FN17-CP-002 | Nota vacía | Error: La nota no puede estar vacía |
| FN17-CP-003 | Nota de 5001 caracteres | Error: Se excedió el límite permitido |
| FN17-CP-004 | Nota de 5000 caracteres | La nota se guarda correctamente |

---

### 4.2.18 Editar y Eliminar Nota

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0018 |
| Funcionalidad | Editar y eliminar nota |
| Descripción | Permite actualizar el contenido de una nota o eliminarla permanentemente. |
| Requisito Asociado | RF-008.2 |
| Precondiciones | Existir al menos una nota registrada. |
| Datos de Entrada | Note Content, Note ID |
| Pasos de Ejecución | 1. Ir a Notes. 2. Seleccionar Edit o Delete. 3. Guardar cambios o confirmar eliminación. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN18-PE-001 | Note Content | ≤ 5000 caracteres, no vacío | > 5000 caracteres o vacío |
| FN18-PE-002 | Note ID | ID existente | ID inexistente o inválido |

##### Valores Límite

| Código | Campo | Límite Inferior Válido | Límite Inferior No Válido | Límite Superior Válido | Límite Superior No Válido |
|----------|----------|----------|----------|----------|----------|
| FN18-VL-001 | Note Content | 1 carácter | 0 caracteres | 5000 caracteres | 5001 caracteres |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN18-CP-001 | Editar nota válida | Nota actualizada correctamente |
| FN18-CP-002 | Editar nota vacía | Error: Campo obligatorio |
| FN18-CP-003 | Editar nota de 5001 caracteres | Error: Límite excedido |
| FN18-CP-004 | Eliminar nota existente | Nota eliminada correctamente |
| FN18-CP-005 | Eliminar nota inexistente | Error: Nota no encontrada |

---

### 4.2.19 Crear Entrada de Diario (Journal)

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0019 |
| Funcionalidad | Crear entrada de diario |
| Descripción | Permite registrar eventos o reflexiones personales en el Journal. |
| Requisito Asociado | RF-009.1 |
| Precondiciones | Usuario autenticado. |
| Datos de Entrada | Title, Content |
| Pasos de Ejecución | 1. Ingresar a Journal. 2. Crear nueva entrada. 3. Completar información. 4. Guardar. |
| Técnicas de Prueba | Partición de Equivalencia, Valores Límite |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Campo | Clase Válida | Clases No Válidas |
|----------|----------|----------|----------|
| FN19-PE-001 | Title | ≤255 caracteres y no vacío | >255 caracteres o vacío |
| FN19-PE-002 | Content | ≤10000 caracteres y no vacío | >10000 caracteres o vacío |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN19-CP-001 | Título y contenido válidos | Entrada creada correctamente |
| FN19-CP-002 | Título vacío | Error: Campo obligatorio |
| FN19-CP-003 | Contenido vacío | Error: Campo obligatorio |

---

### 4.2.20 Editar Entrada de Diario

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0020 |
| Funcionalidad | Editar entrada de diario |
| Descripción | Permite modificar una entrada previamente registrada. |
| Requisito Asociado | RF-009.2 |
| Precondiciones | Existir una entrada de diario. |
| Datos de Entrada | Journal ID, Title, Content |
| Pasos de Ejecución | 1. Abrir entrada. 2. Editar contenido. 3. Guardar cambios. |
| Técnicas de Prueba | Partición de Equivalencia |
| Prioridad | Media |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN20-CP-001 | Datos válidos | Entrada actualizada correctamente |
| FN20-CP-002 | Título vacío | Error de validación |
| FN20-CP-003 | Contenido vacío | Error de validación |

---

### 4.2.21 Visualización del Dashboard

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0021 |
| Funcionalidad | Visualización del Dashboard |
| Descripción | Muestra próximos eventos, cumpleaños y recordatorios. |
| Requisito Asociado | RF-010.1 |
| Precondiciones | Usuario autenticado. |
| Datos de Entrada | Ninguno |
| Pasos de Ejecución | 1. Iniciar sesión. 2. Acceder al Dashboard. |
| Técnicas de Prueba | Partición de Equivalencia |
| Prioridad | Alta |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN21-CP-001 | Existen eventos futuros | Dashboard muestra eventos ordenados cronológicamente |
| FN21-CP-002 | No existen eventos futuros | Se muestra mensaje indicando que no existen eventos próximos |

---

### 4.2.22 Visualización de Notificaciones

| Atributo | Detalle |
|----------|----------|
| ID | CPF-0022 |
| Funcionalidad | Visualización de Notificaciones |
| Descripción | Permite visualizar alertas del sistema y marcarlas como leídas. |
| Requisito Asociado | RF-010.2 |
| Precondiciones | Tener al menos una notificación disponible. |
| Datos de Entrada | Notification ID |
| Pasos de Ejecución | 1. Hacer click en el icono de campana. 2. Leer la notificación. 3. Click en "Mark as read". |
| Técnicas de Prueba | Partición de Equivalencia |
| Prioridad | Media |

#### Técnicas de pruebas implementadas

##### Partición de Equivalencia

| Código | Acción | Clase Válida | Clase No Válida |
|----------|----------|----------|----------|
| FN22-PE-001 | Marcar leída | Notification ID existente y no leída | Notification ID inexistente o ya leída |

#### Catálogo de Pruebas

| Código | Datos de Entrada | Resultado Esperado |
|----------|----------|----------|
| FN22-CP-001 | Click en "Mark as read" | La alerta desaparece y el contador disminuye |
| FN22-CP-002 | Notification ID inexistente | Error: Notificación no encontrada |
# 5. Matriz de Trazabilidad

La siguiente matriz relaciona cada requisito funcional con los casos de prueba diseñados para verificar su correcto funcionamiento.

| Requisito Funcional | Descripción | Casos de Prueba Asociados |
|----------|----------|----------|
| RF-001.1 | Registro de cuenta | FN1-CP-001, FN1-CP-002, FN1-CP-003, FN1-CP-004, FN1-CP-005 |
| RF-001.2 | Inicio de sesión | FN2-CP-001, FN2-CP-002, FN2-CP-003, FN2-CP-004, FN2-CP-005 |
| RF-001.3 | Recuperación de contraseña | FN3-CP-001, FN3-CP-002, FN3-CP-003, FN3-CP-004 |
| RF-002.1 | Configuración de idioma y zona horaria | FN4-CP-001, FN4-CP-002, FN4-CP-003, FN4-CP-004, FN4-CP-005 |
| RF-002.2 | Gestión de categorías | FN5-CP-001, FN5-CP-002, FN5-CP-003, FN5-CP-004, FN5-CP-005 |
| RF-003.1 | Añadir contacto | FN6-CP-001, FN6-CP-002, FN6-CP-003, FN6-CP-004, FN6-CP-005, FN6-CP-006, FN6-CP-007 |
| RF-003.2 | Editar contacto | FN7-CP-001, FN7-CP-002, FN7-CP-003, FN7-CP-004, FN7-CP-005 |
| RF-003.3 | Eliminar contacto | FN8-CP-001, FN8-CP-002, FN8-CP-003, FN8-CP-004, FN8-CP-005 |
| RF-004.1 | Crear recordatorio | FN09-CP-001, FN09-CP-002, FN09-CP-003, FN09-CP-004, FN09-CP-005 |
| RF-004.2 | Editar y eliminar recordatorio | FN10-CP-001, FN10-CP-002, FN10-CP-003, FN10-CP-004, FN10-CP-005 |
| RF-005.1 | Registrar actividad | FN11-CP-001, FN11-CP-002, FN11-CP-003, FN11-CP-004 |
| RF-005.2 | Editar y eliminar actividad | FN12-CP-001, FN12-CP-002, FN12-CP-003, FN12-CP-004, FN12-CP-005 |
| RF-006.1 | Crear relación entre contactos | FN13-CP-001, FN13-CP-002, FN13-CP-003, FN13-CP-004 |
| RF-006.2 | Eliminar relación | FN14-CP-001, FN14-CP-002, FN14-CP-003 |
| RF-007.1 | Crear tarea pendiente | FN15-CP-001, FN15-CP-002, FN15-CP-003 |
| RF-007.2 | Completar tarea | FN16-CP-001, FN16-CP-002, FN16-CP-003 |
| RF-008.1 | Añadir nota | FN17-CP-001, FN17-CP-002, FN17-CP-003, FN17-CP-004 |
| RF-008.2 | Editar y eliminar nota | FN18-CP-001, FN18-CP-002, FN18-CP-003, FN18-CP-004, FN18-CP-005 |
| RF-009.1 | Crear entrada de diario | FN19-CP-001, FN19-CP-002, FN19-CP-003 |
| RF-009.2 | Editar entrada de diario | FN20-CP-001, FN20-CP-002, FN20-CP-003 |
| RF-010.1 | Visualización del Dashboard | FN21-CP-001, FN21-CP-002 |
| RF-010.2 | Visualización de Notificaciones | FN22-CP-001, FN22-CP-002 |
# 6. Conclusiones

Las técnicas de pruebas de caja negra aplicadas en Suri CRM permiten diseñar un conjunto de casos de prueba eficiente y orientado a validar las funcionalidades críticas del sistema sin necesidad de conocer su implementación interna.

La utilización de Partición de Equivalencia y Análisis de Valores Límite permitió reducir significativamente la cantidad de pruebas necesarias, manteniendo una cobertura adecuada sobre los distintos escenarios de entrada válidos e inválidos.

Asimismo, las funcionalidades relacionadas con la gestión de contactos, actividades, recordatorios, tareas, notas y diarios fueron evaluadas mediante escenarios representativos del uso real de la aplicación, garantizando que las operaciones de creación, modificación y eliminación se comporten de manera consistente.

La Matriz de Trazabilidad permite verificar que todos los requisitos funcionales definidos para Suri CRM poseen al menos un conjunto de casos de prueba asociados, asegurando cobertura funcional y facilitando futuras actividades de mantenimiento, validación y auditoría del sistema.

En conjunto, el documento proporciona una base sólida para la ejecución de pruebas funcionales, contribuyendo a mejorar la calidad, confiabilidad y estabilidad del sistema antes de su despliegue en ambientes productivos.