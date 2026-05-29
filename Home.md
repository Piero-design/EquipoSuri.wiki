# 📝 Diseño de Pruebas Unitarias (IEEE 29119-3) - Monica CRM

> **Propósito:** Traducir los requisitos de lógica de negocio de Monica CRM en condiciones de prueba estructuradas y seleccionar las técnicas de diseño automatizado más eficientes.

## 1. Alcance y Objetivos
*   **Alcance:** El diseño de pruebas se restringe al *Core Business Logic* (Backend) del CRM, abarcando exclusivamente los servicios transaccionales en `app/Services/`.
*   **Módulos Evaluados:** Gestión de Contactos (`ManageContact`), Motor de Recordatorios (`ManageReminders`) y Tracking de Actividades (`ManageActivities`).
*   **Objetivos:** Asegurar que las reglas de negocio (especialmente cálculos matemáticos de fechas y validaciones de datos) funcionen con 100% de precisión bajo condiciones extremas y valores límite.

## 2. Trazabilidad a Requisitos
La siguiente matriz rastrea los requerimientos críticos del CRM hacia sus Condiciones de Prueba de Diseño (CPD):

| ID Requisito | Descripción del Requerimiento Crítico | Riesgo | Condiciones de Prueba (CPD) |
| :--- | :--- | :--- | :--- |
| **REQ-CON-01** | El sistema debe rechazar la creación de contactos sin campos obligatorios. | Alto | CPD-001 |
| **REQ-CON-02** | El sistema debe asignar un Avatar con iniciales automáticamente si no hay foto. | Medio | CPD-002 |
| **REQ-REM-01** | El sistema debe calcular el próximo aniversario/cumpleaños de forma exacta. | Alto | CPD-003, CPD-004 |
| **REQ-ACT-01** | Una actividad no puede asociarse a un contacto borrado o inexistente. | Alto | CPD-005 |

## 3. Técnicas de Diseño Seleccionadas
Para garantizar la robustez del sistema, se utilizarán las siguientes técnicas de diseño de pruebas (caja blanca y funcional):
*   **Análisis de Valores Límite (Boundary Value Analysis):** Esencial para el módulo de Recordatorios. Se probarán fechas críticas (ej. 29 de febrero, 31 de diciembre) para asegurar que el motor `Carbon` calcule el paso del tiempo correctamente.
*   **Partición de Equivalencia:** Para validar campos de texto y reglas de validación en la creación de contactos (ej. separar cadenas válidas, cadenas nulas y cadenas excedidas en longitud).
*   **Validación de Excepciones (Negative Testing):** Forzar fallos intencionales (inyectando IDs inexistentes) para verificar que el sistema maneja el error sin "crashear" la base de datos.
*   **Justificación:** Estas técnicas atacan directamente los puntos de mayor riesgo de un CRM: la integridad referencial de los datos y la lógica temporal de los calendarios.

## 4. Condiciones de Prueba
Definición de las condiciones técnicas que deben cumplirse durante la ejecución:

| ID Condición (CPD) | Descripción del Escenario | Datos de prueba requeridos | Cobertura esperada |
| :--- | :--- | :--- | :--- |
| **CPD-001** | Validar fallo al omitir nombre del Contacto | Array de creación con llave `'name' => null` | Ramas de validación (`catch ValidationException`) |
| **CPD-002** | Validar asignador de Avatares | Instancia de Contacto sin campo fotográfico | Función `GenerateDefaultAvatar` |
| **CPD-003** | Cálculo de evento en Año Bisiesto | Fecha de nacimiento seteada en `2024-02-29` | Algoritmos del `ContactReminderHelper` |
| **CPD-004** | Intento de agendar evento en el pasado | Rango de fecha negativo (ej. año 1990) | Límite inferior del validador de fechas |
| **CPD-005** | Asociación de Actividad inválida | ID de Contacto falso (ej. `ID=99999`) | Manejo de excepción de llave foránea nula |

## 5. Criterios de Aceptación por Módulo
*   **Módulo Recordatorios:** Precisión matemática del 100% en el cálculo de recurrencias. Las pruebas deben pasar exitosamente incluso simulando zonas horarias distintas a UTC.
*   **Módulo Contactos:** Tiempo de ejecución de la prueba unitaria menor a `50 ms` aprovechando la velocidad de la base de datos en memoria. Cero contaminación de datos entre pruebas.
*   **Módulo Actividades:** Las excepciones por falta de integridad referencial deben ser interceptadas y convertidas en mensajes controlados, nunca en un error fatal 500.

## 6. Dependencias y Supuestos
*   **Supuesto de Entorno:** Todas las pruebas asumen que la variable de entorno `APP_ENV` está estrictamente configurada como `testing` y la base de datos delegada a `sqlite` en la memoria RAM (`:memory:`).
*   **Dependencia Criptográfica:** Se asume que el hashing (BCRYPT) ha sido reducido a `4 rounds` en el archivo de configuración de pruebas para evitar cuellos de botella por CPU.
*   **Dependencias Externas:** Quedan completamente anuladas. Se asume el uso estricto de la librería `Mockery` para simular APIs de almacenamiento externo (AWS S3) o envío de correos, garantizando aislamiento total.