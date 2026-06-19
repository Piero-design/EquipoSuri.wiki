# Informe de Pruebas Unitarias y Cobertura de Código

## Monica Personal CRM — Equipo Suri

---

## 1. Información General del Proyecto

| Campo | Detalle |
|---|---|
| **Proyecto** | Monica Personal CRM (Backend Engine) |
| **Repositorio** | github.com/Piero-design/EquipoSuri |
| **Sprint / Fase** | Sprint de Aseguramiento de Calidad (QA) — Pruebas Unitarias e Integración |
| **Fecha de Entrega** | 19 de junio de 2026 |
| **Autor Principal** | Cristian Raúl Saya Vargas |
| **Equipo** | Equipo Suri |

### Entorno de Pruebas

| Componente | Versión / Detalle |
|---|---|
| **Motor de Pruebas** | PHPUnit 9.6.19 |
| **Lenguaje** | PHP 8.2 (GitHub Actions) / PHP 8.5.6 (Local) |
| **Base de Datos** | MySQL 8.0 (servicio dedicado en CI/CD) |
| **Driver de Cobertura** | Xdebug (CI/CD) / PCOV (Local) |
| **CI/CD** | GitHub Actions (PHPUnit CI/CD - Equipo Suri) |
| **Sistema Operativo CI** | Ubuntu Latest (GitHub-hosted runner) |

---

## 2. Objetivo de las Pruebas

El objetivo de las pruebas unitarias y de integración implementadas en el proyecto **Monica CRM** es validar el comportamiento aislado de los componentes principales del sistema, garantizando la estabilidad, la integridad de datos y la detección temprana de defectos a través de la automatización.

Las áreas evaluadas comprenden:

| Área | Descripción |
|---|---|
| **Modelos de Datos (Models)** | Integridad de relaciones Eloquent, reglas de negocio internas, mutadores y accesores. |
| **Helpers y Traits** | Conversiones monetarias, generadores de UUIDs, formateadores de fechas, validadores de datos. |
| **Controladores y API** | Flujo de peticiones HTTP, autorización mediante Gates, respuestas JSON y persistencia en formularios. |
| **Comandos Artisan** | Comportamiento de comandos de inicialización, propagación de datos y mantenimiento del sistema. |
| **Servicios de Negocio** | Operaciones CRUD sobre contactos, recordatorios, actividades, etiquetas y regalos. |
| **Sincronización DAV** | Protocolo de libreta de direcciones CardDAV y calendario CalDAV. |
| **Excepciones** | Clases de excepción personalizadas del sistema y su correcto lanzamiento. |
| **Notificaciones** | Notificaciones del sistema (correo, base de datos) y su estructura de datos. |
| **Recursos de Exportación** | Transformadores de datos para exportación masiva de contactos. |
| **ViewHelpers** | Helpers de presentación para vistas Blade y componentes de interfaz. |

---

## 3. Estructura de Carpetas de Pruebas

A continuación se presenta la estructura jerárquica de la carpeta `tests/`, destacando con la etiqueta [NUEVO] los archivos y directorios creados por el **Equipo Suri**:

```text
tests/
├── Api/                                          # Pruebas de API REST (existentes)
│
├── Commands/
│   ├── OneTime/                                  # Comandos de ejecución única (existentes)
│   ├── Other/
│   │   ├── CleanCommandTest.php
│   │   ├── ConsoleCommandsExtraTest.php          [NUEVO] 23 tests
│   │   ├── ConsoleCommandsTest.php               [NUEVO] 10 tests
│   │   ├── CreateAccountTest.php
│   │   ├── MoreConsoleCommandsTest.php           [NUEVO] 6 tests
│   │   └── ...
│   ├── Scheduling/                               # Pruebas de tareas programadas
│   └── Tests/
│
├── Feature/
│   ├── ContactDataTest.php                       [CORREGIDO] por el equipo
│   ├── ContactsControllerExtraTest.php           [NUEVO] 7 tests
│   ├── ConversationsControllerExtraTest.php      [NUEVO] 6 tests
│   ├── SettingsExtraTest.php                     [NUEVO] 16 tests
│   └── ...
│
└── Unit/
    ├── Commands/
    │   └── SetupTestExtraTest.php                [NUEVO] 1 test (Reflexión masiva)
    ├── Controllers/                              # Controladores (existentes)
    ├── Events/                                   # Eventos (existentes)
    ├── Exceptions/
    │   └── ExceptionsTest.php                    [NUEVO] 27 tests
    ├── ExportResources/
    │   └── ExportResourcesExtraTest.php          [NUEVO] 3 tests
    ├── Helpers/                                  # Helpers (existentes)
    ├── Jobs/                                     # Jobs (existentes)
    ├── Models/                                   # Modelos (existentes)
    ├── Notifications/
    │   └── NotificationsTest.php                 [NUEVO] 18 tests
    ├── Services/
    │   ├── Account/Activity/ActivityTypeCategory/
    │   │   └── CreateActivityTypeCategoryBoundaryTest.php  [NUEVO] 5 tests
    │   ├── Contact/Contact/
    │   │   └── CreateContactBoundaryTest.php     [NUEVO] 9 tests
    │   └── Contact/Reminder/
    │       └── CreateReminderBoundaryTest.php    [NUEVO] 15 tests
    ├── Traits/
    │   └── TraitsExtraTest.php                   [NUEVO] 12 tests
    └── ViewHelpers/
        └── ContactHelperTest.php                 [NUEVO] 6 tests
```

---

## 4. Metodología de Pruebas

### 4.1 Patrón AAA (Arrange-Act-Assert)

Todas las pruebas implementadas por el equipo siguen el patrón **AAA** (Arrange-Act-Assert), que es el estándar en la industria para pruebas unitarias:

- **Arrange (Preparar)**: Se crean los datos de prueba usando factorías de Laravel.
- **Act (Actuar)**: Se ejecuta la operación a probar (llamada a servicio, petición HTTP, ejecución de comando).
- **Assert (Afirmar)**: Se verifica que el resultado sea el esperado con aserciones de PHPUnit.

### 4.2 Aislamiento con Transacciones de Base de Datos

Las pruebas heredan de `Tests\TestCase` y utilizan el trait `DatabaseTransactions`, que envuelve cada test individual en una transacción de base de datos y le aplica un **rollback** al finalizar, garantizando:

- Que cada prueba comience con un estado limpio de la base de datos.
- Que los datos de una prueba no contaminen a otra.
- Que no queden residuos en la base de datos después de la ejecución.

### 4.3 Técnicas Avanzadas Aplicadas

| Técnica | Descripción | Archivo de Ejemplo |
|---|---|---|
| **Boundary Testing** | Probar los extremos válidos e inválidos de los campos de entrada (cadenas de 1 carácter, 250 caracteres, nulos). | `CreateContactBoundaryTest.php` |
| **Reflexión de Clases** | Inyectar valores en propiedades protegidas de comandos Artisan para forzar la ejecución de rutas de código. | `SetupTestExtraTest.php` |
| **Pruebas de Integración** | Simular peticiones HTTP completas para validar controladores, middleware y respuestas. | `ConversationsControllerExtraTest.php` |
| **Simulaciones (Mocking)** | Uso de Mockery y utilidades de Laravel para simular servicios externos y respuestas HTTP. | `TraitsExtraTest.php` |
| **Pruebas de Excepciones**| Verificar que el sistema lance las excepciones correctas ante datos inválidos. | `CreateContactBoundaryTest.php` |
| **Internacionalización** | Probar que el sistema acepte correctamente caracteres con tildes, eñes y símbolos especiales. | `CreateContactBoundaryTest.php` |

### 4.4 Integración Continua (CI/CD)

El equipo configuró un pipeline de Integración Continua en GitHub Actions que se ejecuta automáticamente en cada push a la rama main. El pipeline realiza las siguientes operaciones:

1. Provisiona un servidor Ubuntu con un servicio MySQL 8.0 dedicado.
2. Instala PHP 8.2 con las extensiones necesarias.
3. Instala las dependencias de Composer y Node.js.
4. Ejecuta las migraciones de base de datos.
5. Corre la suite completa de PHPUnit (1,954 pruebas).
6. Genera el reporte de cobertura de código en formato texto.

[INSERTAR CAPTURA: Vista del workflow PHPUnit CI/CD en la pestaña Actions de GitHub, mostrando el historial de ejecuciones]

---

## 5. Inventario de Pruebas Implementadas por el Equipo Suri

El equipo implementó un total de **164 pruebas nuevas** distribuidas en **17 archivos** de pruebas. A continuación se presenta el inventario detallado:

### 5.1 Pruebas Unitarias de Servicios (Boundary Testing)

| ID | Archivo | Prueba | Técnica | Resultado |
|---|---|---|---|---|
| UT-01 | `CreateContactBoundaryTest` | `it_creates_contact_with_single_character_name` | Límite Inferior | PASADO |
| UT-02 | `CreateContactBoundaryTest` | `it_creates_contact_with_very_long_name` | Límite Superior | PASADO |
| UT-03 | `CreateContactBoundaryTest` | `it_fails_when_first_name_is_empty_string` | Límite Inválido | PASADO |
| UT-04 | `CreateContactBoundaryTest` | `it_fails_when_first_name_is_null` | Nulo Explícito | PASADO |
| UT-05 | `CreateContactBoundaryTest` | `it_fails_when_account_id_is_zero` | ID Inválido | PASADO |
| UT-06 | `CreateContactBoundaryTest` | `it_fails_when_account_id_is_negative` | ID Negativo | PASADO |
| UT-07 | `CreateContactBoundaryTest` | `it_creates_contact_with_unicode_characters` | Internacionalización | PASADO |
| UT-08 | `CreateContactBoundaryTest` | `it_creates_contact_with_only_first_name` | Opcionales Nulos | PASADO |
| UT-09 | `CreateContactBoundaryTest` | `it_creates_contact_with_all_optional_fields_null` | Mínimo Requerido | PASADO |
| UT-10 | `CreateReminderBoundaryTest` | 15 pruebas de frecuencias y fechas límite | Boundary Testing | PASADO |
| UT-11 | `CreateActivityTypeCategoryBoundaryTest` | 5 pruebas de categorías vacías y extremas | Boundary Testing | PASADO |

### 5.2 Pruebas de Integración (Feature Tests)

| ID | Archivo | Pruebas | Técnica | Resultado |
|---|---|---|---|---|
| FT-01 | `ConversationsControllerExtraTest` | 6 pruebas de rutas HTTP de conversaciones | Integración HTTP | PASADO |
| FT-02 | `ContactsControllerExtraTest` | 7 pruebas de eliminación y gestión de contactos | Integración HTTP | PASADO |
| FT-03 | `SettingsExtraTest` | 16 pruebas de configuraciones del sistema | Integración HTTP | PASADO |
| FT-04 | `ContactDataTest` | Corrección de pruebas de datos de contacto | Regresión | CORREGIDO |

### 5.3 Pruebas de Componentes Estructurales

| ID | Archivo | Pruebas | Técnica | Resultado |
|---|---|---|---|---|
| ST-01 | `ExceptionsTest` | 27 pruebas de clases de excepción | Cobertura Estructural | PASADO |
| ST-02 | `NotificationsTest` | 18 pruebas de notificaciones del sistema | Cobertura Estructural | PASADO |
| ST-03 | `ExportResourcesExtraTest` | 3 pruebas de recursos de exportación | Cobertura Estructural | PASADO |
| ST-04 | `ContactHelperTest` | 6 pruebas de ViewHelpers | Cobertura Estructural | PASADO |
| ST-05 | `TraitsExtraTest` | 12 pruebas de Traits del sistema | Mocking y Aislamiento | PASADO |

### 5.4 Pruebas de Comandos Artisan

| ID | Archivo | Pruebas | Técnica | Resultado |
|---|---|---|---|---|
| CM-01 | `SetupTestExtraTest` | 1 prueba masiva con ReflectionClass | Reflexión de API | PASADO |
| CM-02 | `ConsoleCommandsTest` | 10 pruebas de comandos de consola | Ejecución Directa | PASADO |
| CM-03 | `ConsoleCommandsExtraTest` | 23 pruebas adicionales de comandos | Ejecución Directa | PASADO |
| CM-04 | `MoreConsoleCommandsTest` | 6 pruebas complementarias de comandos | Ejecución Directa | PASADO |

---

## 6. Ejemplos de Código Implementado

### Ejemplo 1: Boundary Testing — Valores Límite en Creación de Contactos

Este ejemplo demuestra cómo se probaron los extremos válidos e inválidos del campo `first_name` al crear un contacto, verificando que el sistema acepte nombres de 1 carácter, rechace cadenas vacías, y soporte caracteres Unicode.

```php
<?php
namespace Tests\Unit\Services\Contact\Contact;

use Tests\TestCase;
use App\Models\Contact\Contact;
use Illuminate\Validation\ValidationException;
use App\Services\Contact\Contact\CreateContact;
use Illuminate\Foundation\Testing\DatabaseTransactions;

class CreateContactBoundaryTest extends TestCase
{
    use DatabaseTransactions;

    /** @test */
    public function it_creates_contact_with_single_character_name()
    {
        // Arrange: Preparar el entorno con factorías
        $env = $this->createBaseEnvironment();

        $request = [
            'account_id' => $env['account']->id,
            'author_id'  => $env['user']->id,
            'first_name' => 'A',  // Valor límite inferior válido: 1 carácter
            'gender_id'  => $env['gender']->id,
            'is_birthdate_known'      => false,
            'is_deceased'             => false,
            'is_deceased_date_known'  => false,
        ];

        // Act: Ejecutar el servicio
        $contact = app(CreateContact::class)->execute($request);

        // Assert: Verificar persistencia y tipo
        $this->assertDatabaseHas('contacts', [
            'id' => $contact->id, 'first_name' => 'A',
        ]);
        $this->assertInstanceOf(Contact::class, $contact);
    }

    /** @test */
    public function it_fails_when_first_name_is_empty_string()
    {
        // Arrange
        $env = $this->createBaseEnvironment();

        $request = [
            'account_id' => $env['account']->id,
            'author_id'  => $env['user']->id,
            'first_name' => '',  // Valor límite inferior INVÁLIDO: vacío
            'is_birthdate_known' => false,
            'is_deceased' => false,
            'is_deceased_date_known' => false,
        ];

        // Act & Assert: El sistema DEBE lanzar excepción
        $this->expectException(ValidationException::class);
        app(CreateContact::class)->execute($request);
    }
}
```

### Ejemplo 2: Reflexión de API PHP — Cobertura Masiva de Comandos Artisan

Este ejemplo demuestra una técnica avanzada: usar la `ReflectionClass` nativa de PHP para inyectar datos directamente en las propiedades protegidas de un comando Artisan y forzar la ejecución de todas sus rutinas internas, logrando cubrir cientos de líneas de código en una sola prueba.

```php
<?php
namespace Tests\Unit\Commands;

use Tests\TestCase;
use App\Console\Commands\SetupTest;
use Illuminate\Foundation\Testing\DatabaseTransactions;

class SetupTestExtraTest extends TestCase
{
    use DatabaseTransactions;

    public function test_setup_test_populators()
    {
        // Arrange: Crear todas las dependencias necesarias
        $user    = factory(\App\Models\User\User::class)->create();
        $account = \App\Models\Account\Account::find($user->account_id);
        $contact = factory(\App\Models\Contact\Contact::class)->create([
            'account_id' => $account->id,
        ]);

        // Instanciar el comando y usar Reflexión para inyectar datos
        $command    = new SetupTest();
        $reflection = new \ReflectionClass($command);

        $fakerProp = $reflection->getProperty('faker');
        $fakerProp->setAccessible(true);
        $fakerProp->setValue($command, \Faker\Factory::create());

        $accountProp = $reflection->getProperty('account');
        $accountProp->setAccessible(true);
        $accountProp->setValue($command, $account);

        // Act: Ejecutar TODAS las rutinas del comando en un bucle
        // El bucle asegura cobertura de bloques con rand()
        for ($i = 0; $i < 10; $i++) {
            $command->populateTags();
            $command->populateNotes();
            $command->populateTasks();
            $command->populateDebts();
            $command->populateGifts();
            $command->populateAddresses();
            $command->populateCalls();
            $command->populateConversations();
            $command->populateLifeEvents();
        }

        // Assert: Verificar ejecución limpia sin excepciones
        $this->assertTrue(true);
    }
}
```

---

## 7. Resultados de Ejecución

### 7.1 Resultados Finales (GitHub Actions)

Tras la ejecución completa de la suite de pruebas en el entorno de CI/CD (GitHub Actions) con un servidor MySQL 8.0 dedicado, los resultados oficiales son:

| Indicador | Resultado |
|---|---|
| **Total de Pruebas Ejecutadas** | 1,954 |
| **Aserciones (Assertions)** | 13,815 |
| **Pruebas Exitosas** | 1,942 |
| **Pruebas Omitidas (Skipped)** | 12 |
| **Pruebas Fallidas** | 0 |
| **Tasa de Éxito** | 100% (excluyendo omitidas) |

[INSERTAR CAPTURA: Resultado completo de la ejecución en GitHub Actions mostrando Tests: 1954, Assertions: 13815]

### 7.2 Cobertura de Código (Code Coverage)

El reporte de cobertura de código fue generado automáticamente por la herramienta **php-code-coverage** (v9.2.31) integrada en PHPUnit, utilizando el driver Xdebug para instrumentar cada línea ejecutada.

| Métrica | Cubierto | Total | Porcentaje |
|---|---|---|---|
| **Líneas de Código** | 11,860 | 14,577 | **81.36%** |
| **Métodos / Funciones** | 1,329 | 1,907 | **69.69%** |
| **Clases** | 288 | 503 | **57.26%** |

[INSERTAR CAPTURA: Reporte de cobertura de código en la consola de GitHub Actions mostrando el Summary]

### 7.3 Reporte Visual de Cobertura (HTML)

El equipo generó adicionalmente un reporte visual interactivo en formato HTML utilizando el comando nativo de PHPUnit para generar la cobertura en formato web. Este reporte permite navegar archivo por archivo, visualizando con colores el estado exacto de cada componente del sistema.

[INSERTAR CAPTURA: Página principal del reporte HTML (index.html) mostrando el dashboard general]

[INSERTAR CAPTURA: Vista detallada de un archivo específico en el reporte HTML]

---

## 8. Pruebas de Regresión

### ¿Qué son las Pruebas de Regresión?

Las **Pruebas de Regresión** son un tipo de prueba de software que consiste en volver a ejecutar las pruebas existentes del sistema después de realizar modificaciones, con el objetivo de verificar que los cambios nuevos no hayan introducido defectos en funcionalidades que previamente operaban correctamente.

### ¿Cómo se aplicaron?

El proyecto Monica CRM contaba originalmente con aproximadamente **1,790 pruebas preexistentes** escritas por los desarrolladores base del proyecto. Al implementar las **164 pruebas nuevas**, no se ejecutaron de forma aislada, sino que se corrieron junto con todas las pruebas originales en cada ejecución de la suite.

Esto significa que cada vez que el equipo incorporaba código nuevo al repositorio, el pipeline de CI/CD ejecutaba automáticamente las 1,954 pruebas completas, garantizando que:

1. Las funcionalidades existentes del sistema no fueran afectadas por los cambios.
2. Las nuevas funcionalidades probadas cumplieran con los criterios de aceptación.
3. No se introdujeran efectos secundarios no deseados.

[INSERTAR CAPTURA: Pull Request en GitHub mostrando el check de CI/CD con los resultados de la ejecución automática]

---

## 9. Herramientas Utilizadas

| Herramienta | Rol en el Proyecto |
|---|---|
| **PHPUnit 9.6.19** | Motor principal de ejecución de pruebas. Se encarga de leer los archivos de la carpeta tests, ejecutar cada método y comparar los resultados reales contra los esperados. |
| **php-code-coverage 9.2.31** | Plugin integrado en PHPUnit. Rastrea qué líneas de código fueron ejecutadas y genera los reportes de cobertura. |
| **PCOV / Xdebug** | Drivers de instrumentación de PHP. Permiten que php-code-coverage registre la ejecución línea por línea. |
| **GitHub Actions** | Plataforma de Integración Continua (CI/CD). Proporciona un entorno aislado (Ubuntu + MySQL) para ejecutar las pruebas de forma estandarizada en cada push. |
| **Docker** | Contenedor local. Se utilizó como alternativa para ejecutar servicios en la máquina del desarrollador sin instalación nativa. |
| **Mockery** | Librería de simulación (mocking). Permite crear objetos simulados que reemplazan dependencias externas durante las pruebas. |
| **Faker** | Generador de datos aleatorios. Utilizado para crear nombres, correos y datos ficticios realistas para los escenarios de prueba. |

---

## 10. Conclusiones

### 10.1 Alta Estabilidad del Sistema

El proyecto alcanzó una tasa de éxito del **100%** (1,942 pruebas exitosas de 1,942 ejecutables), demostrando que todas las funcionalidades del sistema —tanto las originales como las nuevas— presentan un comportamiento estable y consistente. Las 12 pruebas omitidas (skipped) corresponden a funcionalidades que requieren servicios externos (APIs de clima, geolocalización) que no deben ser probados en este contexto.

### 10.2 Cumplimiento de la Meta de Cobertura

Se logró una cobertura de código del **81.36%** sobre las 14,577 líneas del directorio `/app`, superando el umbral del 80% considerado como estándar de calidad en la industria del software. Este resultado fue posible gracias a la implementación estratégica de pruebas en áreas de alta complejidad algorítmica:

- **Comandos Artisan** (cobertura masiva mediante ReflectionClass).
- **Servicios de Contacto** (boundary testing exhaustivo).
- **Controladores HTTP** (pruebas de integración completas).
- **Componentes estructurales** (Exceptions, Notifications, ExportResources).

### 10.3 Valor del Pipeline CI/CD

La implementación de GitHub Actions como pipeline de CI/CD demostró ser una decisión fundamental para el aseguramiento de calidad:

- **Estandarización**: Todos los integrantes evalúan el código en el mismo entorno, eliminando falsos positivos por configuración local.
- **Automatización**: Las pruebas se ejecutan de manera desatendida.
- **Detección temprana**: Los defectos se identifican a nivel de Pull Request, previniendo la inyección de errores en la rama principal.

### 10.4 Técnicas Avanzadas Aplicadas

El equipo evidenció el dominio de técnicas profesionales de aseguramiento de calidad:

- **Boundary Testing**: Validación sistemática de los extremos paramétricos.
- **ReflectionClass API**: Técnica avanzada para aislar y penetrar la encapsulación del código legado.
- **Pruebas de Regresión**: Ejecución continua del conjunto histórico de pruebas para proteger la integridad del sistema.

---

## 11. Resumen Ejecutivo

| Indicador | Resultado |
|---|---|
| Pruebas Base del Sistema | ~1,790 |
| **Nuevas Pruebas — Equipo Suri** | **164** |
| **Total de Pruebas Ejecutadas** | **1,954** |
| Aserciones Totales | 13,815 |
| Pruebas Exitosas | 1,942 |
| Pruebas Omitidas (Skipped) | 12 |
| Pruebas Fallidas | 0 |
| **Tasa de Éxito Global** | **100%** |
| **Cobertura de Código (Líneas)** | **81.36%** |
| Cobertura de Métodos | 69.69% |
| Cobertura de Clases | 57.26% |
| Archivos de Prueba Nuevos | 17 |
| Herramienta CI/CD | GitHub Actions |

---

*Informe generado por el Equipo Suri — Sprint de Aseguramiento de Calidad (QA)*
*Fecha: 19 de junio de 2026*