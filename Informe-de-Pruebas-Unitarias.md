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
Validar el correcto flujo de las peticiones HTTP, validación de formularios y la persistencia de datos (ej. Módulo de Conversaciones).

### Comandos Artisan (`Commands`)
Probar el comportamiento de comandos clave de inicialización (`SetupTest`), generación de datos y actualización del sistema.

### Servicios de Sincronización e Integración (`Domains/DAV`)
Verificar el correcto funcionamiento del protocolo de libreta de direcciones CardDAV y CalDAV.

---

## Estructura de Carpetas

A continuación se presenta la estructura jerárquica de la carpeta `tests/`, destacando las áreas donde se inyectaron las nuevas pruebas del equipo.

```text
tests/
├── Feature/
│   └── ConversationsControllerExtraTest.php  <-- (Nuevo)
├── Unit/
│   ├── Commands/
│   │   └── SetupTestExtraTest.php            <-- (Nuevo)
│   ├── Exceptions/
│   ├── Services/
│   │   └── Contact/
│   │       ├── Contact/CreateContactBoundaryTest.php
│   │       └── Reminder/CreateReminderBoundaryTest.php
│   └── Traits/
│       └── TraitsExtraTest.php               <-- (Modificado/Reparado)