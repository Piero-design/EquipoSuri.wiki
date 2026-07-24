# Plan e Informe — Pruebas E2E automatizadas (Cypress)

**Tipo (high-order testing, Myers):** End-to-end testing / automatización de pruebas de aceptación
**Herramienta:** Cypress 7.2.0 (JavaScript) sobre navegador Chrome real
**Evidencia ejecutable:** [`tests/cypress/integration/`](https://github.com/Piero-design/EquipoSuri/blob/main/tests/cypress/integration/) — 4 specs propios del equipo
**Ejecución automatizada:** job `cypress-e2e` del workflow *CI/CD - Equipo Suri* (GitHub Actions)
**Verificación en línea:** la suite se adaptó para ejecutarse también contra el despliegue real en [Railway](https://monica-production-5334.up.railway.app) (ver §7.1)
**Clasificación:** plus opcional del Hito 3 (automatización E2E) — **completado**

---

## 1. Justificación y alcance

Las pruebas unitarias verifican servicios aislados y las de integración verifican la colaboración entre componentes vía HTTP, pero **ninguna de las dos ejercita la interfaz real**: el renderizado de Vue.js, los formularios, la navegación entre vistas ni el comportamiento del navegador.

Las pruebas E2E cierran esa brecha ejecutando la aplicación **completa** (frontend Vue + backend Laravel + MySQL) en un navegador real, reproduciendo exactamente lo que hace un usuario final: hacer clic, escribir en campos y verificar lo que aparece en pantalla.

Su valor quedó demostrado empíricamente: **el defecto de mayor severidad del proyecto fue detectado en esta capa** y era invisible para las capas inferiores (ver §5).

**Alcance:** se automatizan los flujos completos de cuatro requisitos funcionales (RF-003, RF-004, RF-005, RF-010) sobre los módulos de Contactos, Recordatorios, Actividades y Dashboard.

## 2. Tecnología y organización del código

| Componente | Valor |
|---|---|
| Framework | **Cypress 7.2.0** (JavaScript) |
| Navegador | Chrome (modo headless en CI, interactivo en local) |
| Configuración | [`cypress.json`](https://github.com/Piero-design/EquipoSuri/blob/main/cypress.json) — `baseUrl: http://localhost:8000` |
| Specs | `tests/cypress/integration/` |
| Comandos reutilizables | `tests/cypress/support/` (`cy.login()`, `cy.createContact()`, `cy.createActivity()`) |
| Datos de prueba | `tests/cypress/fixtures/` |
| Reportero | JUnit XML → `results/junit/cypress/` |
| Capturas de fallos | `tests/cypress/screenshots/` |

**Estructura del directorio:**

```
tests/cypress/
├── integration/                        ← specs (casos de prueba)
│   ├── contacts/
│   │   ├── contacts_e2e_spec.js        ← RF-003 (equipo)
│   │   ├── reminders_e2e_spec.js       ← RF-004 (equipo)
│   │   └── activity_e2e_spec.js        ← RF-005 (equipo)
│   └── dashboard_e2e_spec.js           ← RF-010 (equipo)
├── support/                            ← comandos personalizados
├── fixtures/                           ← datos de prueba
└── plugins/
```

Los specs propios del equipo son los sufijados `_e2e_spec.js`. El resto de specs del directorio pertenecen al proyecto original de Monica y **se excluyen deliberadamente** de la ejecución en CI porque dependen de datos sembrados no disponibles en el pipeline.

**Reutilización:** cada spec arranca con `beforeEach(() => cy.login())` y emplea comandos personalizados (`cy.createContact(...)`) que encapsulan el llenado de formularios, evitando duplicar pasos entre casos.

## 3. Casos de prueba y resultados

| ID | Spec | Requisito | Escenario verificado | Estado |
|---|---|---|---|---|
| E2E-CON-01 | `contacts_e2e_spec.js` | RF-003.1 | Crear contacto: se redirige a la ficha y el `<h1>` muestra «Taylor Otwell» | ✅ PASS |
| E2E-CON-02 | `contacts_e2e_spec.js` | RF-003.2 | Editar contacto: los campos se precargan, se modifican y la ficha refleja «Jane Smith» | ✅ PASS |
| E2E-CON-03 | `contacts_e2e_spec.js` | RF-003.3 | Eliminar contacto con confirmación: desaparece del listado `/people` | ✅ PASS |
| E2E-REM-01 | `reminders_e2e_spec.js` | RF-004.1 | Crear recordatorio asociado a un contacto: aparece en la ficha del contacto | ✅ PASS |
| E2E-ACT-01 | `activity_e2e_spec.js` | RF-005.1 | Registrar actividad para un contacto: se muestra en su línea de tiempo | ✅ PASS |
| E2E-DASH-01 | `dashboard_e2e_spec.js` | RF-010.1 | El recordatorio creado aparece en el dashboard junto al contacto asociado | ✅ PASS |

**Métricas:** 4 specs · 6 escenarios · **100 % de éxito** · ejecución automática en cada push y pull request.

## 4. Defectos de infraestructura de prueba detectados y corregidos

Durante la puesta a punto de la suite se corrigieron dos problemas propios de las pruebas (no del producto):

1. **Login de prueba:** el flujo de autenticación devolvía 204 en lugar de una redirección; se resolvió autenticando mediante `cy.request` en el comando `cy.login()`.
2. **Aserciones sobre el DOM de Vue:** al eliminar un elemento, Vue lo **remueve del DOM** en vez de ocultarlo; las aserciones `should("not.be.visible")` fallaban y se sustituyeron por `should("not.exist")`.

Ambos casos ilustran una lección propia del nivel E2E: las pruebas de interfaz deben modelar el comportamiento real del framework de frontend.

## 5. Defecto de producto detectado — severidad ALTA

> **Hallazgo principal del proyecto.** Detectado exclusivamente por la capa E2E; ni las pruebas unitarias ni las de integración lo revelaron.

- **Componente:** `DateHelper::addTimeAccordingToFrequencyType()`
- **Síntoma:** un recordatorio de tipo **«una sola vez» (`one_time`)** creado con fecha de hoy se agenda **silenciosamente para dentro de un año**.
- **Causa raíz:** el método no contempla el caso `one_time`; la ejecución cae al bloque `default`, que suma un año a la fecha inicial.
- **Impacto:** el usuario cree haber programado un recordatorio inmediato y este nunca se dispara en la fecha esperada. **No produce error ni excepción** — es un fallo silencioso de lógica de negocio, lo que agrava su severidad.
- **Evidencia en el código:** el spec `dashboard_e2e_spec.js` documenta el defecto y **evita deliberadamente la fecha de hoy** (usa `getTomorrowDateString()`) para poder validar el flujo del dashboard mientras el defecto siga sin corregir.
- **Corrección propuesta:** añadir el caso explícito `one_time` en el `switch` de `addTimeAccordingToFrequencyType()`, devolviendo la fecha inicial sin desplazamiento.

**Valor para el proyecto:** este hallazgo justifica empíricamente la estrategia por capas. Las pruebas unitarias validaban el servicio de creación de recordatorios de forma aislada y pasaban; el defecto solo emerge al recorrer el flujo completo hasta la visualización en el dashboard.

## 6. Reportes y evidencias generadas

A diferencia de PHPUnit —que produce el reporte HTML de cobertura—, Cypress genera:

| Artefacto | Ubicación | Descripción |
|---|---|---|
| Reporte **JUnit XML** | `results/junit/cypress/results-[hash].xml` | Resultado pass/fail por escenario; consumido por el CI |
| **Capturas de pantalla** | `tests/cypress/screenshots/` | Se generan automáticamente ante cualquier fallo |
| **Videos** | `tests/cypress/videos/` | Desactivados por defecto (`"video": false`) |
| **Artifact de CI** | Job `cypress-e2e` → `cypress-e2e-results` | Agrupa capturas, videos y XML · retención 14 días |

En GitHub Actions, el estado de la suite es visible como el resultado del job **`cypress-e2e`**; el pipeline solo despliega (`deploy-pages`) si este job pasa, junto con `phpunit` e `integration-tests`.

## 7. Entorno de ejecución

| Componente | Local | CI (GitHub Actions) |
|---|---|---|
| Aplicación | `php artisan serve --port=8000` | Idéntico, dentro del runner `ubuntu-latest` |
| Base de datos | MySQL vía `docker-compose.dev.yml` | Service container `mysql:8.0` (`monica_test`) |
| Assets | `yarn run dev` | `yarn run production` |
| Modo Cypress | Interactivo o headless | Headless |

## 7.1. Ejecución en línea contra el despliegue en producción (Railway)

Además de la ejecución local y en CI, la suite se adaptó para poder ejecutarse **contra la instancia real desplegada** en `https://monica-production-5334.up.railway.app`, demostrando que los flujos funcionan sobre el entorno productivo y no solo en un entorno de pruebas controlado.

**Adaptaciones necesarias y su justificación:**

| Obstáculo | Causa | Solución aplicada |
|---|---|---|
| El comando `cy.login()` original no funciona en producción | Ejecuta `php artisan setup:frontendtestuser` (comando local) y utiliza la ruta de atajo `/_dusk/login/{id}`, **deshabilitada en producción por seguridad** | `cy.login()` detecta credenciales en `cypress.env.json` y, si existen, autentica mediante el **formulario real de login** |
| El selector de género fallaba en línea | La instancia desplegada está configurada en **español** («Hombre») mientras el entorno local usa inglés («Man»); `cy.select()` buscaba por texto | Se selecciona la opción **por valor** en lugar de por texto, haciendo la prueba independiente del idioma |

> **Observación de seguridad:** que la ruta `/_dusk/login/` esté deshabilitada en el despliegue es el **comportamiento correcto** — de estar activa permitiría autenticarse como cualquier usuario sin contraseña. La necesidad de reescribir el login para el modo en línea confirma que ese control está bien aplicado en producción.

**Configuración de credenciales.** Se emplea el archivo `cypress.env.json` (incluido en `.gitignore`, por lo que **nunca se versiona**):

```json
{
  "MONICA_EMAIL": "<usuario de la instancia>",
  "MONICA_PASSWORD": "<contraseña>"
}
```

**Ejecución:**

```bash
# Modo visual (permite observar la ejecución paso a paso)
npx cypress open --config baseUrl=https://monica-production-5334.up.railway.app

# Modo headless, solo el spec de contactos
npx cypress run --config baseUrl=https://monica-production-5334.up.railway.app \
  --spec "tests/cypress/integration/contacts/contacts_e2e_spec.js"
```

**Resultado:** el flujo de autenticación, creación, edición y eliminación de contactos (RF-003) se ejecuta correctamente contra la instancia productiva.

**Limitaciones del modo en línea:**

- Las pruebas **crean y eliminan registros reales** en la instancia desplegada. Solo debe usarse sobre entornos de demostración, nunca sobre datos de valor.
- El spec de actividades (`activity_e2e_spec.js`) depende de seleccionar el **primer contacto del listado**, por lo que su resultado varía según los datos preexistentes en la instancia. Para la verificación en línea se recomienda `contacts_e2e_spec.js`, que es autocontenido.
- La evidencia formal y reproducible sigue siendo la **ejecución en CI**, donde el entorno se reconstruye desde cero en cada corrida; el modo en línea es una **demostración complementaria** sobre el entorno real.

## 8. Reproducción

**Prerrequisitos:** MySQL levantado, dependencias instaladas y la aplicación sirviendo en `http://localhost:8000`.

```bash
# 1. Levantar la base de datos
docker-compose -f docker-compose.dev.yml up -d mysql
php artisan migrate --force

# 2. Compilar assets y levantar la aplicación
yarn run dev
php artisan serve --port=8000
```

**Ejecutar las pruebas** (en otra terminal):

```bash
# Modo headless (igual que en CI)
yarn e2e

# Modo interactivo: abre la interfaz de Cypress y permite
# observar la ejecución paso a paso en el navegador
yarn e2e-gui

# Solo los specs del equipo (selección usada en CI)
yarn run e2e -- --spec "tests/cypress/integration/contacts/contacts_e2e_spec.js,tests/cypress/integration/contacts/reminders_e2e_spec.js,tests/cypress/integration/contacts/activity_e2e_spec.js,tests/cypress/integration/dashboard_e2e_spec.js"
```

El modo `yarn e2e-gui` es el recomendado para demostraciones: muestra el navegador ejecutando cada clic y la línea de tiempo de comandos en tiempo real.

**Resultados en CI:** workflow *CI/CD - Equipo Suri* → job `cypress-e2e` → artifact `cypress-e2e-results`.

## 9. Conclusiones

- La automatización E2E quedó **integrada al pipeline**: 6 escenarios sobre 4 requisitos funcionales se ejecutan sin intervención manual en cada cambio, y bloquean el despliegue si fallan.
- La suite es además **ejecutable en línea contra el despliegue productivo**, tras adaptar la autenticación al formulario real y hacer los selectores independientes del idioma (§7.1).
- La capa E2E aportó el **hallazgo de mayor severidad del proyecto** (recordatorios `one_time`), confirmando que las capas superiores de la pirámide detectan defectos de naturaleza distinta a las inferiores.
- La suite documenta además dos aprendizajes sobre el diseño de pruebas de interfaz (autenticación programática y aserciones sobre DOM gestionado por Vue).
