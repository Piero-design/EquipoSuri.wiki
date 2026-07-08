# DOCUMENTACIÓN TÉCNICA DEL PROCESO COMPLETO DE PRUEBAS Y CI/CD  
# REPOSITORIO EQUIPOSURI / MONICA

## 1. Propósito de la documentación técnica

Esta documentación técnica tiene como finalidad dejar un legado claro del proceso de pruebas del proyecto **Equiposuri / Monica**, de manera que cualquier desarrollador nuevo pueda entender la arquitectura del sistema, conocer cómo está organizada la suite de pruebas, ejecutar las pruebas en su máquina local y comprender el funcionamiento del pipeline de integración continua y despliegue continuo mediante GitHub Actions.

La documentación cubre:

- Arquitectura general del sistema.
- Arquitectura de pruebas.
- Requisitos técnicos del entorno.
- Instalación local del proyecto.
- Ejecución de pruebas unitarias, funcionales, API y E2E.
- Generación de reportes.
- Funcionamiento del pipeline CI/CD.
- Enlaces a reportes publicados.
- Buenas prácticas de mantenimiento.
- Errores frecuentes y soluciones.

---

## 2. Descripción general del proyecto

El repositorio corresponde a una aplicación web desarrollada con **Laravel 9**, orientada a la gestión de relaciones personales. El sistema permite administrar contactos, registrar información personal, notas, tareas, llamadas, conversaciones, regalos, deudas, documentos, fotos, diario personal, recordatorios, configuración de cuenta, seguridad, API REST y sincronización externa mediante DAV, CardDAV y CalDAV.

La aplicación usa una arquitectura MVC propia de Laravel, complementada con servicios de negocio, modelos, controladores, vistas Blade, componentes Vue, rutas web, rutas API y pruebas automatizadas.

---

## 3. Tecnologías principales

| Categoría | Tecnología |
|---|---|
| Backend | PHP 8.1+, Laravel 9 |
| Base de datos | MySQL 8 |
| Frontend | Blade, Vue 2, Bootstrap, Sass |
| API | Laravel API Resources, Laravel Passport |
| Autenticación | Laravel Auth, OAuth, Passport, 2FA, WebAuthn |
| Pruebas backend | PHPUnit |
| Pruebas navegador | Laravel Dusk |
| Pruebas E2E | Cypress |
| Análisis estático | PHPStan, Psalm, ESLint |
| Contenedores | Docker / Docker Compose |
| Correo de prueba | Mailhog |
| CI/CD | GitHub Actions |
| Reportes E2E | Cypress JUnit |
| Cobertura | PHPUnit Coverage / Xdebug |

---

## 4. Estructura principal del repositorio

```txt
EquipoSuri/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Requests/
│   │   └── Resources/
│   ├── Models/
│   ├── Services/
│   ├── Jobs/
│   ├── Console/
│   ├── Notifications/
│   └── Policies/
│
├── routes/
│   ├── web.php
│   ├── api.php
│   ├── console.php
│   ├── oauth.php
│   └── special.php
│
├── resources/
│   ├── views/
│   ├── js/
│   └── sass/
│
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
│
├── tests/
│   ├── Api/
│   ├── Feature/
│   ├── Unit/
│   ├── Browser/
│   ├── Commands/
│   └── cypress/
│
├── .github/
│   └── workflows/
│       └── phpunit.yml
│
├── docker-compose.dev.yml
├── phpunit.xml
├── cypress.json
├── composer.json
├── package.json
└── README.md
```

---

## 5. Arquitectura general del sistema

```mermaid
flowchart TD
    U[Usuario final] --> B[Navegador web]

    B --> RWeb[Rutas Web<br>routes/web.php]
    B --> RApi[Rutas API<br>routes/api.php]

    RWeb --> C[Controladores Laravel<br>app/Http/Controllers]
    RApi --> C

    C --> Req[Form Requests<br>Validaciones]
    C --> S[Servicios de negocio<br>app/Services]
    S --> M[Modelos Eloquent<br>app/Models]
    M --> DB[(Base de datos MySQL)]

    C --> V[Vistas Blade<br>resources/views]
    V --> JS[Vue 2 / JavaScript<br>resources/js]

    S --> Jobs[Jobs y tareas programadas]
    Jobs --> DB

    S --> Mail[Correo / Mailhog]
    S --> FS[Almacenamiento de archivos<br>storage/app/public]

    API[Clientes externos API] --> RApi
    RApi --> Passport[Laravel Passport<br>OAuth / Tokens]
    Passport --> C
```

---

## 6. Arquitectura de pruebas

El proyecto cuenta con una arquitectura de pruebas separada por niveles. Cada nivel valida una parte distinta del sistema.

```mermaid
flowchart TD
    A[Suite de pruebas del proyecto] --> B[Pruebas unitarias]
    A --> C[Pruebas funcionales]
    A --> D[Pruebas API]
    A --> E[Pruebas de comandos]
    A --> F[Pruebas de navegador]
    A --> G[Pruebas E2E Cypress]
    A --> H[Análisis estático]

    B --> B1[tests/Unit]
    C --> C1[tests/Feature]
    D --> D1[tests/Api]
    E --> E1[tests/Commands]
    F --> F1[tests/Browser]
    G --> G1[tests/cypress]
    H --> H1[PHPStan]
    H --> H2[Psalm]
    H --> H3[ESLint]

    B1 --> PHPUnit[PHPUnit]
    C1 --> PHPUnit
    D1 --> PHPUnit
    E1 --> PHPUnit
    F1 --> Dusk[Laravel Dusk]
    G1 --> Cypress[Cypress]
```

---

## 7. Tipos de pruebas implementadas

| Tipo de prueba | Carpeta | Herramienta | Propósito |
|---|---|---|---|
| Unitarias | `tests/Unit` | PHPUnit | Validar modelos, helpers, servicios, eventos, jobs y lógica aislada. |
| Funcionales | `tests/Feature` | PHPUnit | Validar flujos internos de Laravel y respuestas HTTP. |
| API | `tests/Api` | PHPUnit | Validar endpoints, autenticación, permisos y respuestas JSON. |
| Comandos | `tests/Commands` | PHPUnit | Validar comandos Artisan, tareas programadas y procesos internos. |
| Navegador | `tests/Browser` | Laravel Dusk | Validar comportamiento en navegador real. |
| E2E | `tests/cypress` | Cypress | Simular flujos reales del usuario. |
| Análisis estático | Configuración raíz | PHPStan / Psalm / ESLint | Detectar errores de código, tipos y estilo. |

---

## 8. Suites PHPUnit configuradas

El archivo `phpunit.xml` define las siguientes suites:

| Suite | Directorio |
|---|---|
| `Api` | `tests/Api` |
| `Feature` | `tests/Feature` |
| `Commands-Other` | `tests/Commands/OneTime` y `tests/Commands/Other` |
| `Commands-Scheduling` | `tests/Commands/Scheduling` y `tests/Commands/Tests` |
| `Unit-Models` | `tests/Unit/Controllers`, `tests/Unit/Events`, `tests/Unit/Helpers`, `tests/Unit/Models`, entre otros |
| `Unit-Services` | `tests/Unit/Services`, `tests/Unit/Traits`, `tests/Unit/Jobs` |

Cantidad aproximada identificada:

```txt
305 pruebas PHPUnit
13 pruebas Cypress
```

---

## 9. Arquitectura del flujo local de pruebas

```mermaid
flowchart LR
    Dev[Desarrollador] --> Clone[Clonar repositorio]
    Clone --> Env[Configurar .env]
    Env --> Composer[composer install]
    Env --> Yarn[yarn install]
    Composer --> Key[php artisan key:generate]
    Key --> Passport[php artisan passport:keys --force]
    Passport --> DB[Crear base de datos]
    DB --> Migrate[php artisan migrate --seed]
    Migrate --> Serve[php artisan serve]
    Serve --> PHPUnit[vendor/bin/phpunit]
    Serve --> Cypress[yarn run e2e]
    PHPUnit --> Reports[Reportes PHPUnit]
    Cypress --> Reports
```

---

## 10. Requisitos previos para desarrollo local

Antes de ejecutar el proyecto, el desarrollador debe tener instalado:

| Herramienta | Versión recomendada |
|---|---|
| PHP | 8.2 |
| Composer | 2.x |
| MySQL | 8.x |
| Node.js | 20 |
| Yarn | 1.x |
| Git | Última estable |
| Chrome | Última estable |
| Docker | Opcional |
| Docker Compose | Opcional |

Extensiones PHP necesarias:

```txt
mbstring
pdo
pdo_mysql
xml
bcmath
gd
zip
intl
gmp
redis
curl
openssl
tokenizer
fileinfo
```

---

## 11. Instalación local del proyecto

### 11.1 Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd EquipoSuri
```

Ejemplo:

```bash
git clone https://github.com/<ORGANIZACION>/<REPOSITORIO>.git
cd <REPOSITORIO>
```

---

### 11.2 Copiar archivo de entorno

```bash
cp .env.example .env
```

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

---

### 11.3 Instalar dependencias PHP

```bash
composer install
```

Si aparece error de memoria:

```bash
COMPOSER_MEMORY_LIMIT=-1 composer install
```

En Windows PowerShell:

```powershell
$env:COMPOSER_MEMORY_LIMIT=-1
composer install
```

---

### 11.4 Instalar dependencias JavaScript

```bash
yarn install
```

También puede usarse:

```bash
yarn install --frozen-lockfile
```

---

### 11.5 Generar clave de aplicación

```bash
php artisan key:generate
```

---

### 11.6 Generar claves de Laravel Passport

```bash
php artisan passport:keys --force
```

---

### 11.7 Configurar base de datos local

Crear una base de datos MySQL:

```sql
CREATE DATABASE monica CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE monica_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Configurar en `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica
DB_USERNAME=homestead
DB_PASSWORD=secret

DB_TEST_HOST=127.0.0.1
DB_TEST_PORT=3306
DB_TEST_DATABASE=monica_test
DB_TEST_USERNAME=homestead
DB_TEST_PASSWORD=secret
```

---

### 11.8 Ejecutar migraciones y seeders

```bash
php artisan migrate --seed
```

Para ambiente de pruebas:

```bash
php artisan migrate:fresh --seed --env=testing
```

También puede ejecutarse usando la conexión de testing:

```bash
DB_CONNECTION=testing php artisan migrate:fresh
DB_CONNECTION=testing php artisan db:seed
```

---

### 11.9 Compilar assets frontend

```bash
yarn run dev
```

Para producción:

```bash
yarn run prod
```

---

### 11.10 Levantar servidor local

```bash
php artisan serve
```

La aplicación quedará disponible en:

```txt
http://localhost:8000
```

---

## 12. Instalación usando Docker

El repositorio incluye el archivo:

```txt
docker-compose.dev.yml
```

Este entorno levanta los siguientes servicios:

| Servicio | Puerto | Función |
|---|---|---|
| `app` | `8080` | Aplicación Laravel |
| `mysql` | `3307` | Base de datos MySQL |
| `phpmyadmin` | `3000` | Administrador web de MySQL |
| `mail` | `8025` y `1025` | Mailhog para pruebas de correo |

Comando para iniciar Docker:

```bash
docker compose -f docker-compose.dev.yml up --build
```

La aplicación queda disponible en:

```txt
http://localhost:8080
```

phpMyAdmin queda disponible en:

```txt
http://localhost:3000
```

Mailhog queda disponible en:

```txt
http://localhost:8025
```

Datos de base de datos Docker:

```env
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=monica
DB_USERNAME=homestead
DB_PASSWORD=secret
```

Desde la máquina host, MySQL queda expuesto en:

```txt
127.0.0.1:3307
```

---

## 13. Ejecución de pruebas PHPUnit

### 13.1 Ejecutar toda la suite

```bash
vendor/bin/phpunit
```

Con salida detallada:

```bash
vendor/bin/phpunit --testdox --colors=always
```

---

### 13.2 Ejecutar pruebas API

```bash
vendor/bin/phpunit --testsuite Api
```

---

### 13.3 Ejecutar pruebas funcionales

```bash
vendor/bin/phpunit --testsuite Feature
```

---

### 13.4 Ejecutar pruebas unitarias de modelos

```bash
vendor/bin/phpunit --testsuite Unit-Models
```

---

### 13.5 Ejecutar pruebas unitarias de servicios

```bash
vendor/bin/phpunit --testsuite Unit-Services
```

---

### 13.6 Ejecutar pruebas de comandos

```bash
vendor/bin/phpunit --testsuite Commands-Other
vendor/bin/phpunit --testsuite Commands-Scheduling
```

---

### 13.7 Ejecutar una prueba específica

```bash
vendor/bin/phpunit tests/Api/Contact/ContactTest.php
```

Ejecutar un método específico:

```bash
vendor/bin/phpunit --filter nombre_del_metodo
```

---

## 14. Ejecución de pruebas Cypress

El proyecto tiene Cypress configurado en:

```txt
cypress.json
```

La URL base configurada es:

```txt
http://localhost:8000
```

Antes de ejecutar Cypress, el servidor local debe estar activo:

```bash
php artisan serve
```

Luego, en otra terminal:

```bash
yarn run e2e
```

---

### 14.1 Ejecutar Cypress en Chrome

```bash
yarn run e2e:chrome
```

---

### 14.2 Abrir Cypress en modo gráfico

```bash
yarn run e2e-gui
```

---

### 14.3 Verificar instalación de Cypress

```bash
yarn run cy:verify
```

---

### 14.4 Ver versión de Cypress

```bash
yarn run cy:version
```

---

## 15. Pruebas Cypress identificadas

Las pruebas Cypress se encuentran en:

```txt
tests/cypress/integration/
```

Estructura identificada:

```txt
tests/cypress/integration/auth/login_spec.js
tests/cypress/integration/auth/signup_spec.js

tests/cypress/integration/contacts/activities_spec.js
tests/cypress/integration/contacts/calls_spec.js
tests/cypress/integration/contacts/contacts_spec.js
tests/cypress/integration/contacts/conversations_spec.js
tests/cypress/integration/contacts/debts_spec.js
tests/cypress/integration/contacts/gifts_spec.js
tests/cypress/integration/contacts/introductions_spec.js
tests/cypress/integration/contacts/notes_spec.js
tests/cypress/integration/contacts/tasks_spec.js

tests/cypress/integration/journal/entries_spec.js

tests/cypress/integration/settings/activity_types_spec.js
```

---

## 16. Ejecución de análisis estático

### 16.1 Ejecutar PHPStan

```bash
vendor/bin/phpstan analyse
```

---

### 16.2 Ejecutar Psalm

```bash
vendor/bin/psalm
```

---

### 16.3 Ejecutar ESLint

```bash
yarn run lint
```

---

### 16.4 Ejecutar ESLint para Cypress

```bash
yarn run lint:cypress
```

---

### 16.5 Ejecutar todo el lint

```bash
yarn run lint:all
```

---

### 16.6 Corregir errores automáticos de lint

```bash
yarn run lint:fix
```

---

## 17. Generación de reportes locales

### 17.1 Reporte de PHPUnit en consola

```bash
vendor/bin/phpunit --testdox --colors=always
```

---

### 17.2 Reporte de cobertura en texto

```bash
vendor/bin/phpunit --coverage-text --colors=always
```

---

### 17.3 Reporte de cobertura HTML

```bash
mkdir -p reports/phpunit-coverage
vendor/bin/phpunit --coverage-html reports/phpunit-coverage
```

Abrir el reporte:

```txt
reports/phpunit-coverage/index.html
```

---

### 17.4 Reporte JUnit de PHPUnit

```bash
mkdir -p reports/phpunit
vendor/bin/phpunit --log-junit reports/phpunit/phpunit-junit.xml
```

---

### 17.5 Reporte Clover de cobertura

```bash
mkdir -p reports/phpunit
vendor/bin/phpunit --coverage-clover reports/phpunit/clover.xml
```

---

### 17.6 Reporte JUnit de Cypress

Cypress ya está configurado para generar reportes JUnit en:

```txt
results/junit/cypress/results-[hash].xml
```

Comando:

```bash
yarn run e2e
```

---

## 18. Comando recomendado para ejecutar todo localmente

Este comando sirve como validación completa antes de subir cambios:

```bash
php artisan migrate:fresh --seed
vendor/bin/phpunit --testsuite Api
vendor/bin/phpunit --testsuite Feature
vendor/bin/phpunit --testsuite Unit-Models
vendor/bin/phpunit --testsuite Unit-Services
yarn run lint
yarn run lint:cypress
yarn run e2e
```

---

## 19. Comando recomendado para validación rápida

Este comando se recomienda cuando el cambio es pequeño:

```bash
vendor/bin/phpunit --testsuite Api
vendor/bin/phpunit --testsuite Feature
```

---

## 20. Flujo recomendado para un desarrollador nuevo

```mermaid
sequenceDiagram
    participant Dev as Desarrollador nuevo
    participant Repo as Repositorio GitHub
    participant Local as Máquina local
    participant DB as MySQL
    participant Tests as Suite de pruebas

    Dev->>Repo: Clona el repositorio
    Repo->>Local: Descarga código fuente
    Dev->>Local: Copia .env.example a .env
    Dev->>Local: Ejecuta composer install
    Dev->>Local: Ejecuta yarn install
    Dev->>Local: Genera APP_KEY
    Dev->>Local: Genera claves Passport
    Dev->>DB: Crea monica y monica_test
    Dev->>Local: Ejecuta migraciones y seeders
    Dev->>Local: Levanta servidor local
    Dev->>Tests: Ejecuta PHPUnit
    Dev->>Tests: Ejecuta Cypress
    Tests->>Dev: Devuelve resultados y reportes
```

---

## 21. Pipeline CI/CD

El repositorio contiene el workflow:

```txt
.github/workflows/phpunit.yml
```

Este pipeline se ejecuta automáticamente cuando ocurre:

```yaml
push:
  branches: [ main ]

pull_request:
  branches: [ main ]
```

---

## 22. Arquitectura del pipeline CI/CD

```mermaid
flowchart TD
    A[Push o Pull Request a main] --> B[GitHub Actions]
    B --> C[Checkout del código]
    C --> D[Configurar PHP 8.2]
    D --> E[Instalar extensiones PHP]
    E --> F[Levantar servicio MySQL 8]
    F --> G[composer install]
    G --> H[Configurar Node.js 20]
    H --> I[yarn install]
    I --> J[yarn run dev]
    J --> K[Copiar .env.example a .env]
    K --> L[php artisan key:generate]
    L --> M[php artisan passport:keys --force]
    M --> N[php artisan migrate --force]
    N --> O[vendor/bin/phpunit --testdox]
    O --> P[Generar cobertura]
    P --> Q[Resultado del pipeline]
```

---

## 23. Pasos actuales del workflow CI/CD

El pipeline actual realiza los siguientes pasos:

| Orden | Paso | Descripción |
|---|---|---|
| 1 | Checkout código fuente | Descarga el repositorio en el runner de GitHub. |
| 2 | Configurar PHP 8.2 | Instala PHP 8.2 con extensiones necesarias. |
| 3 | Instalar dependencias Composer | Ejecuta `composer install`. |
| 4 | Configurar Node.js 20 | Prepara entorno de frontend. |
| 5 | Instalar dependencias y compilar assets | Ejecuta `yarn install` y `yarn run dev`. |
| 6 | Copiar archivo de entorno | Copia `.env.example` a `.env`. |
| 7 | Generar clave de aplicación | Ejecuta `php artisan key:generate`. |
| 8 | Generar claves Passport | Ejecuta `php artisan passport:keys --force`. |
| 9 | Configurar base de datos testing | Ejecuta migraciones sobre MySQL. |
| 10 | Ejecutar PHPUnit | Ejecuta `vendor/bin/phpunit --testdox --colors=always`. |
| 11 | Generar cobertura | Ejecuta `vendor/bin/phpunit --coverage-text --colors=always`. |

---

## 24. Variables de base de datos usadas en CI/CD

El servicio MySQL del pipeline usa:

```yaml
MYSQL_ROOT_PASSWORD: root
MYSQL_DATABASE: monica_test
```

La ejecución de migraciones y pruebas usa:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica_test
DB_USERNAME=root
DB_PASSWORD=root
```

---

## 25. Observación importante sobre configuración de testing

El archivo `phpunit.xml` define por defecto:

```env
DB_CONNECTION=testing
DB_TEST_DRIVER=mysql
DB_TEST_HOST=127.0.0.1
DB_TEST_PORT=3307
DB_TEST_DATABASE=monica
DB_TEST_USERNAME=homestead
DB_TEST_PASSWORD=secret
```

Mientras que el pipeline usa:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica_test
DB_USERNAME=root
DB_PASSWORD=root
```

Por ello, se recomienda unificar la configuración para evitar diferencias entre local, Docker y CI/CD.

Configuración recomendada para pruebas locales con Docker:

```env
DB_CONNECTION=testing
DB_TEST_DRIVER=mysql
DB_TEST_HOST=127.0.0.1
DB_TEST_PORT=3307
DB_TEST_DATABASE=monica
DB_TEST_USERNAME=homestead
DB_TEST_PASSWORD=secret
```

Configuración recomendada para CI/CD:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica_test
DB_USERNAME=root
DB_PASSWORD=root
```

---

## 26. Workflow CI/CD actual

```yaml
name: PHPUnit CI/CD - Equipo Suri

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: monica_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3

    steps:
      - name: Checkout código fuente
        uses: actions/checkout@v4

      - name: Configurar PHP 8.2
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
          extensions: mbstring, pdo, pdo_mysql, xml, bcmath, gd, zip
          coverage: xdebug

      - name: Instalar dependencias Composer
        run: composer install --prefer-dist --no-progress --no-suggest

      - name: Configurar Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Instalar dependencias NPM y compilar assets
        run: |
          yarn install
          yarn run dev

      - name: Copiar archivo de entorno
        run: cp .env.example .env

      - name: Generar clave de aplicación
        run: php artisan key:generate

      - name: Generar claves de Passport para pruebas API
        run: php artisan passport:keys --force

      - name: Configurar base de datos de testing
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: monica_test
          DB_USERNAME: root
          DB_PASSWORD: root
        run: php artisan migrate --force

      - name: Ejecutar suite de pruebas PHPUnit
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: monica_test
          DB_USERNAME: root
          DB_PASSWORD: root
        run: vendor/bin/phpunit --testdox --colors=always

      - name: Generar reporte de cobertura
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: monica_test
          DB_USERNAME: root
          DB_PASSWORD: root
        run: vendor/bin/phpunit --coverage-text --colors=always || true
```

---

## 27. Mejora recomendada para publicar reportes como artefactos

Actualmente el pipeline genera la cobertura en consola, pero no publica automáticamente artefactos descargables. Se recomienda agregar pasos para guardar reportes PHPUnit, cobertura HTML y reportes JUnit.

Agregar al workflow:

```yaml
      - name: Crear carpeta de reportes
        run: mkdir -p reports/phpunit reports/coverage

      - name: Ejecutar PHPUnit con reporte JUnit y cobertura HTML
        env:
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: monica_test
          DB_USERNAME: root
          DB_PASSWORD: root
        run: |
          vendor/bin/phpunit \
            --log-junit reports/phpunit/phpunit-junit.xml \
            --coverage-html reports/coverage \
            --coverage-clover reports/phpunit/clover.xml \
            --testdox \
            --colors=always

      - name: Publicar reportes como artefacto
        uses: actions/upload-artifact@v4
        with:
          name: reportes-pruebas
          path: |
            reports/phpunit
            reports/coverage
            results/junit
```

---

## 28. Mejora recomendada para ejecutar Cypress en CI/CD

Para incluir Cypress dentro del pipeline:

```yaml
      - name: Levantar servidor Laravel
        env:
          APP_URL: http://127.0.0.1:8000
          DB_CONNECTION: mysql
          DB_HOST: 127.0.0.1
          DB_PORT: 3306
          DB_DATABASE: monica_test
          DB_USERNAME: root
          DB_PASSWORD: root
        run: php artisan serve --host=127.0.0.1 --port=8000 &

      - name: Esperar servidor local
        run: npx wait-on http://127.0.0.1:8000

      - name: Ejecutar Cypress
        run: yarn run e2e

      - name: Publicar reportes Cypress
        uses: actions/upload-artifact@v4
        with:
          name: reportes-cypress
          path: |
            results/junit/cypress
            tests/cypress/screenshots
            tests/cypress/videos
```

---

## 29. Reportes publicados

> Nota: en el repositorio actual, el workflow genera resultados en consola, pero no se observa una publicación automática de reportes HTML o artefactos. Por eso, los siguientes enlaces deben configurarse con la organización y repositorio reales del equipo.

### 29.1 GitHub Actions

```txt
https://github.com/<ORGANIZACION>/<REPOSITORIO>/actions/workflows/phpunit.yml
```

Ejemplo de enlace esperado:

```txt
https://github.com/EquipoSuri/monica/actions/workflows/phpunit.yml
```

---

### 29.2 Últimas ejecuciones del pipeline en rama main

```txt
https://github.com/<ORGANIZACION>/<REPOSITORIO>/actions/workflows/phpunit.yml?query=branch%3Amain
```

Ejemplo:

```txt
https://github.com/EquipoSuri/monica/actions/workflows/phpunit.yml?query=branch%3Amain
```

---

### 29.3 Artefactos de pruebas publicados en GitHub Actions

Los artefactos se visualizan dentro de cada ejecución del workflow, en la sección:

```txt
Artifacts
```

Enlace general:

```txt
https://github.com/<ORGANIZACION>/<REPOSITORIO>/actions
```

Ejemplo:

```txt
https://github.com/EquipoSuri/monica/actions
```

---

### 29.4 Reporte de cobertura publicado con GitHub Pages

Si se configura GitHub Pages para publicar `reports/coverage`, el enlace esperado sería:

```txt
https://<ORGANIZACION>.github.io/<REPOSITORIO>/coverage/
```

Ejemplo:

```txt
https://equiposuri.github.io/monica/coverage/
```

---

### 29.5 Reportes Cypress Cloud

El archivo `cypress.json` contiene el siguiente `projectId`:

```txt
q8h6k9
```

Si Cypress Cloud está habilitado, los reportes pueden revisarse en:

```txt
https://cloud.cypress.io/projects/q8h6k9/runs
```

Si no existe una llave `CYPRESS_RECORD_KEY` configurada en GitHub Secrets, este enlace puede no mostrar ejecuciones del equipo.

---

### 29.6 Reportes JUnit generados localmente

PHPUnit:

```txt
reports/phpunit/phpunit-junit.xml
```

Cypress:

```txt
results/junit/cypress/results-[hash].xml
```

Cobertura HTML:

```txt
reports/coverage/index.html
```

---

## 30. Publicación recomendada de cobertura con GitHub Pages

Para publicar la cobertura HTML, se recomienda agregar un job adicional:

```yaml
  deploy-coverage:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Descargar artefacto de cobertura
        uses: actions/download-artifact@v4
        with:
          name: reportes-pruebas
          path: reportes

      - name: Publicar cobertura en GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: reportes/reports/coverage
          destination_dir: coverage
```

Luego, el reporte quedaría disponible en:

```txt
https://<ORGANIZACION>.github.io/<REPOSITORIO>/coverage/
```

---

## 31. Estrategia de ramas recomendada

```mermaid
gitGraph
    commit id: "main estable"
    branch develop
    checkout develop
    commit id: "nueva funcionalidad"
    branch feature/pruebas-contactos
    checkout feature/pruebas-contactos
    commit id: "agrega pruebas"
    commit id: "corrige errores"
    checkout develop
    merge feature/pruebas-contactos
    checkout main
    merge develop
```

Flujo recomendado:

1. `main`: rama estable y entregable.
2. `develop`: rama de integración.
3. `feature/*`: ramas para nuevas funcionalidades.
4. `fix/*`: ramas para correcciones.
5. `test/*`: ramas para mejoras de pruebas.

Antes de fusionar a `main`, debe pasar el pipeline CI/CD.

---

## 32. Criterios de calidad para aprobar un Pull Request

Un Pull Request puede aprobarse si cumple:

| Criterio | Condición |
|---|---|
| Instalación | El proyecto instala dependencias sin errores. |
| Migraciones | Las migraciones corren correctamente. |
| PHPUnit | Las suites principales pasan. |
| API | Los endpoints modificados tienen pruebas. |
| Cypress | Los flujos críticos funcionan. |
| Lint | No hay errores de ESLint. |
| Análisis estático | PHPStan y Psalm no reportan errores críticos. |
| Seguridad | No se suben archivos `.env`, claves ni secretos. |
| Documentación | Se actualiza README o documentación técnica si cambia el proceso. |

---

## 33. Suite mínima obligatoria antes de hacer push

Antes de subir cambios al repositorio, ejecutar:

```bash
vendor/bin/phpunit --testsuite Api
vendor/bin/phpunit --testsuite Feature
vendor/bin/phpunit --testsuite Unit-Models
vendor/bin/phpunit --testsuite Unit-Services
yarn run lint
yarn run lint:cypress
```

Si el cambio afecta la interfaz o flujos de usuario:

```bash
yarn run e2e
```

---

## 34. Suite completa obligatoria antes de release

Antes de liberar una versión o entregar el proyecto:

```bash
php artisan migrate:fresh --seed
vendor/bin/phpunit --testdox --colors=always
vendor/bin/phpunit --coverage-text --colors=always
yarn run lint
yarn run lint:cypress
yarn run e2e
```

---

## 35. Proceso de aceptación técnica

```mermaid
flowchart TD
    A[Cambio desarrollado] --> B[Pruebas locales]
    B --> C{¿Pruebas locales pasan?}
    C -- No --> D[Corregir errores]
    D --> B
    C -- Sí --> E[Push a rama]
    E --> F[GitHub Actions]
    F --> G{¿Pipeline pasa?}
    G -- No --> H[Revisar logs y corregir]
    H --> B
    G -- Sí --> I[Revisión de código]
    I --> J{¿Aprobado?}
    J -- No --> K[Ajustes solicitados]
    K --> B
    J -- Sí --> L[Merge a main]
    L --> M[Entrega aceptada]
```

---

## 36. Convenciones para crear nuevas pruebas

### 36.1 Pruebas unitarias

Ubicación:

```txt
tests/Unit/
```

Nombre recomendado:

```txt
NombreServicioTest.php
NombreModeloTest.php
NombreHelperTest.php
```

Ejemplo:

```php
public function test_it_creates_a_contact_successfully()
{
    // Arrange
    // Preparar datos

    // Act
    // Ejecutar acción

    // Assert
    // Validar resultado
}
```

---

### 36.2 Pruebas API

Ubicación:

```txt
tests/Api/
```

Validar siempre:

1. Autenticación.
2. Código HTTP.
3. Estructura JSON.
4. Persistencia en base de datos.
5. Permisos de cuenta.
6. Validaciones con datos incorrectos.

Ejemplo de validación esperada:

```php
$response->assertStatus(200);
$response->assertJsonStructure([
    'data' => [
        'id',
        'name',
    ],
]);
```

---

### 36.3 Pruebas Cypress

Ubicación:

```txt
tests/cypress/integration/
```

Estructura recomendada:

```txt
tests/cypress/integration/modulo/nombre_spec.js
```

Ejemplo:

```js
describe('Contactos', () => {
  it('permite crear un contacto', () => {
    cy.visit('/login')
    cy.login()
    cy.visit('/people')
    cy.contains('Add someone').click()
  })
})
```

---

## 37. Datos de prueba

El proyecto usa:

| Recurso | Uso |
|---|---|
| Factories | Crear datos falsos para pruebas unitarias y funcionales. |
| Seeders | Cargar datos iniciales. |
| Fixtures | Datos fijos para pruebas. |
| Cypress fixtures | Datos usados por pruebas E2E. |

Ubicaciones:

```txt
database/factories/
database/seeders/
tests/Fixtures/
tests/cypress/fixtures/
```

---

## 38. Seguridad en el repositorio

No deben subirse al repositorio:

```txt
.env
.env.local
.env.testing con claves reales
vendor/
node_modules/
storage/logs/
storage/framework/cache/
storage/framework/sessions/
storage/framework/views/
reports/
coverage/
```

El archivo `.gitignore` ya excluye varios de estos elementos, pero se debe verificar antes de entregar un ZIP o hacer push.

Comando para verificar archivos pendientes:

```bash
git status
```

Comando para ver archivos rastreados sensibles:

```bash
git ls-files | grep ".env"
```

Si `.env` fue agregado por error:

```bash
git rm --cached .env
git commit -m "Remove .env from repository"
```

---

## 39. Errores frecuentes y soluciones

### 39.1 Error: falta una extensión PHP

Ejemplo:

```txt
The requested PHP extension ext-gd is missing
```

Solución en Ubuntu:

```bash
sudo apt install php8.2-gd php8.2-mbstring php8.2-xml php8.2-bcmath php8.2-mysql php8.2-zip php8.2-intl php8.2-gmp php8.2-redis
```

---

### 39.2 Error: no existe APP_KEY

Solución:

```bash
php artisan key:generate
```

---

### 39.3 Error: Passport keys are missing

Solución:

```bash
php artisan passport:keys --force
```

---

### 39.4 Error: no conecta a MySQL

Verificar `.env`:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=monica
DB_USERNAME=homestead
DB_PASSWORD=secret
```

Si se usa Docker:

```env
DB_HOST=mysql
DB_PORT=3306
```

Si se accede desde la máquina host al MySQL de Docker:

```env
DB_HOST=127.0.0.1
DB_PORT=3307
```

---

### 39.5 Error: Cypress no abre la aplicación

Verificar que Laravel esté corriendo:

```bash
php artisan serve
```

Verificar URL:

```txt
http://localhost:8000
```

Verificar `cypress.json`:

```json
{
  "baseUrl": "http://localhost:8000"
}
```

---

### 39.6 Error: permisos en storage

Solución en Linux:

```bash
chmod -R 775 storage bootstrap/cache
```

---

### 39.7 Error: migraciones fallan

Reiniciar base de datos de desarrollo:

```bash
php artisan migrate:fresh --seed
```

Reiniciar base de datos de testing:

```bash
DB_CONNECTION=testing php artisan migrate:fresh --seed
```

---

## 40. Checklist para incorporación de un nuevo desarrollador

| Paso | Completado |
|---|---|
| Clonar repositorio | `[ ]` |
| Instalar PHP 8.2 | `[ ]` |
| Instalar Composer | `[ ]` |
| Instalar Node.js 20 | `[ ]` |
| Instalar Yarn | `[ ]` |
| Crear `.env` | `[ ]` |
| Configurar base de datos | `[ ]` |
| Ejecutar `composer install` | `[ ]` |
| Ejecutar `yarn install` | `[ ]` |
| Ejecutar `php artisan key:generate` | `[ ]` |
| Ejecutar `php artisan passport:keys --force` | `[ ]` |
| Ejecutar migraciones | `[ ]` |
| Levantar servidor local | `[ ]` |
| Ejecutar PHPUnit | `[ ]` |
| Ejecutar Cypress | `[ ]` |
| Revisar GitHub Actions | `[ ]` |

---

## 41. Checklist antes de entregar el proyecto

| Validación | Comando / Acción | Estado |
|---|---|---|
| Dependencias PHP instaladas | `composer install` | `[ ]` |
| Dependencias JS instaladas | `yarn install` | `[ ]` |
| APP_KEY generada | `php artisan key:generate` | `[ ]` |
| Passport configurado | `php artisan passport:keys --force` | `[ ]` |
| Migraciones correctas | `php artisan migrate:fresh --seed` | `[ ]` |
| PHPUnit completo | `vendor/bin/phpunit` | `[ ]` |
| API suite | `vendor/bin/phpunit --testsuite Api` | `[ ]` |
| Feature suite | `vendor/bin/phpunit --testsuite Feature` | `[ ]` |
| Cypress | `yarn run e2e` | `[ ]` |
| Lint JS | `yarn run lint` | `[ ]` |
| Reportes generados | `reports/` y `results/` | `[ ]` |
| Pipeline CI/CD en verde | GitHub Actions | `[ ]` |
| Sin archivos sensibles | `git status` | `[ ]` |

---

## 42. Responsabilidades del equipo

| Rol | Responsabilidad |
|---|---|
| Desarrollador backend | Mantener servicios, controladores, modelos, migraciones y pruebas PHPUnit. |
| Desarrollador frontend | Mantener vistas, Vue, estilos y pruebas Cypress. |
| QA / Tester | Ejecutar pruebas manuales, validar casos de aceptación y revisar reportes. |
| DevOps / Integrador | Mantener GitHub Actions, Docker, reportes y configuración CI/CD. |
| Líder técnico | Revisar arquitectura, aprobar Pull Requests y validar entregas. |

---

## 43. Mantenimiento de la suite de pruebas

Cada vez que se agregue una nueva funcionalidad, se debe:

1. Crear o actualizar pruebas unitarias.
2. Crear o actualizar pruebas funcionales.
3. Crear o actualizar pruebas API si la funcionalidad expone endpoints.
4. Crear prueba Cypress si afecta un flujo de usuario.
5. Ejecutar la suite local.
6. Verificar el pipeline CI/CD.
7. Documentar cambios relevantes.

---

## 44. Recomendaciones finales

Se recomienda mantener el proyecto con las siguientes prácticas:

1. No subir archivos `.env` con claves reales.
2. No subir `vendor` ni `node_modules`.
3. Mantener actualizadas las pruebas PHPUnit.
4. Agregar pruebas Cypress para los flujos críticos.
5. Publicar reportes de cobertura como artefactos o GitHub Pages.
6. Unificar la configuración de base de datos entre local, Docker y CI/CD.
7. Ejecutar pruebas antes de cada Pull Request.
8. Revisar GitHub Actions después de cada push.
9. Documentar cualquier cambio en comandos o configuración.
10. Mantener esta documentación como referencia oficial del proceso de pruebas.

---

## 45. Conclusión técnica

El proyecto Equiposuri / Monica cuenta con una base sólida de pruebas automatizadas y una estructura técnica bien organizada. La aplicación está construida sobre Laravel, separando responsabilidades entre rutas, controladores, servicios, modelos, vistas y componentes frontend. Además, incorpora pruebas PHPUnit, Cypress, Laravel Dusk, análisis estático y un pipeline CI/CD en GitHub Actions.

Para que el proceso sea completamente mantenible, se recomienda fortalecer la publicación de reportes, agregar artefactos descargables al pipeline, ejecutar Cypress dentro de CI/CD y unificar la configuración de base de datos entre los ambientes local, Docker y GitHub Actions.

Con esta documentación, cualquier desarrollador nuevo puede instalar el proyecto, ejecutar las pruebas, revisar reportes, comprender el pipeline y continuar el mantenimiento del sistema sin depender exclusivamente del conocimiento del equipo original.