# Informe de Pruebas Unitarias: Monica CRM

## Información General

| Campo | Valor |
|--------|--------|
| Proyecto | Monica Personal CRM (Backend Engine) |
| Sprint/Fase | Sprint de Aseguramiento de Calidad (QA) y Pruebas Unitarias |
| Fecha | 12 de junio de 2026 |
| Autor | CRISTIAN RAUL SAYA VARGAS |
| Entorno de Pruebas | PHPUnit 9.6.19, PHP 8.4, MariaDB (testing), PCOV (Driver Cobertura) |

---

## Objetivo de las Pruebas Unitarias

El objetivo de las pruebas unitarias en el proyecto **Monica CRM** es validar el comportamiento aislado de los componentes principales del sistema, incluyendo:

### Modelos de Datos (`Models`)
Garantizar la integridad de las relaciones, reglas de negocio internas y mutadores.

### Helpers de Utilidad (`Helpers` y `Traits`)
Asegurar que las conversiones monetarias, generadores de UUIDs, formateadores de fechas y validadores operen de forma correcta.

### Controladores y API (`Controllers`)
Validar el correcto flujo de las peticiones HTTP, seguridad de puertas de enlace (Gates), respuestas de ayuda y persistencia de datos en formularios.

### Comandos Artisan (`Commands`)
Probar el comportamiento de comandos clave de inicialización y actualización del sistema (como la propagación de datos controlada).

### Servicios de Sincronización e Integración (`Domains/DAV`)
Verificar el correcto funcionamiento del protocolo de libreta de direcciones CardDAV y CalDAV.

---

## Estructura de Carpetas

A continuación se presenta la estructura jerárquica de la carpeta `tests/`, donde se alojan todas las pruebas unitarias e integración del proyecto, destacando las áreas intervenidas.

```text
tests/
├── Feature/
│   └── ConversationsControllerExtraTest.php
├── Unit/
│   ├── Commands/
│   │   └── SetupTestExtraTest.php
│   ├── Controllers/
│   │   ├── Account/
│   │   ├── Auth/
│   │   ├── Contact/
│   │   └── Settings/
│   ├── Events/
│   ├── Helpers/
│   ├── Jobs/
│   ├── Models/
│   ├── Services/
│   │   ├── BaseServiceTest.php
│   │   ├── Account/
│   │   │   └── Activity/
│   │   │       └── ActivityTypeCategory/
│   │   │           └── CreateActivityTypeCategoryBoundaryTest.php
│   │   └── Contact/
│   │       ├── Contact/
│   │       │   └── CreateContactBoundaryTest.php
│   │       └── Reminder/
│   │           └── CreateReminderBoundaryTest.php
│   └── Traits/
│       └── TraitsExtraTest.php