# Pruebas de Sistema — Atributo 1: SEGURIDAD

**Tipo (high-order testing, Myers):** Security testing
**Herramientas:** PHPUnit (suite ejecutable en CI) + revisión de configuración
**Evidencia ejecutable:** [`tests/Integration/SecurityIntegrationTest.php`](https://github.com/Piero-design/EquipoSuri/blob/main/tests/Integration/SecurityIntegrationTest.php) — corre automáticamente en el job `integration-tests` del pipeline.
**Verificación en línea (despliegue real):** [`https://monica-production-5334.up.railway.app`](https://monica-production-5334.up.railway.app) — los controles observables se comprueban además contra la instancia desplegada en producción (Railway).

## 1. Justificación de la elección

Monica es un CRM **personal**: almacena datos íntimos de contactos (relaciones, salud, regalos, conversaciones). Una falla de seguridad expone información sensible de terceros, por lo que la **confidencialidad y el control de acceso** son el atributo de calidad más crítico del sistema, por encima incluso del rendimiento.

## 2. Objetivos y alcance

Verificar los controles de seguridad de la aplicación en cuatro frentes: autenticación obligatoria, protección de operaciones de escritura, configuración segura de sesión y almacenamiento seguro de credenciales. Complementariamente, el aislamiento entre cuentas ya se verifica en la suite de integración (PI-REM-007 y caso de aislamiento de `ContactIntegrationTest`).

## 3. Casos de prueba y resultados

| ID | Control verificado | Método | Resultado esperado | Estado |
|---|---|---|---|---|
| PS-SEC-001 | Autenticación obligatoria en rutas protegidas (`/people`, `/journal`, `/settings`) | Petición GET sin sesión | Redirección 302 al login; nunca 200 | ✅ PASS |
| PS-SEC-002 | Protección de escritura: visitante no puede crear actividades | POST `/activities` sin sesión | Redirección; **cero** registros persistidos | ✅ PASS |
| PS-SEC-003 | Cookie de sesión segura | Aserción de configuración | `http_only=true` (mitiga XSS) y `same_site=lax` (mitiga CSRF) | ✅ PASS |
| PS-SEC-004 | Credenciales con hash | Inspección del hash de un usuario creado | Formato bcrypt (`$2y$...`), nunca texto plano | ✅ PASS |
| PS-SEC-005 | Aislamiento entre cuentas (cobertura cruzada) | Suite de integración existente | Un usuario no accede a datos de otra cuenta | ✅ PASS |

**Métricas:** 5/5 controles verificados · 100 % de éxito · ejecución reproducible en cada push (CI).

## 4. Controles adicionales observados en el código

- Middleware global `VerifyCsrfToken` activo en producción (token CSRF en formularios).
- Rutas sensibles bajo grupo `['auth', '2fa']` — soporte de **autenticación de dos factores** (`MFA_ENABLED`).
- Identificadores de contacto **hasheados** en URLs (`IdHasher`): dificulta la enumeración de recursos (IDOR).
- Hallazgo documentado (informe E2E): el acceso a un contacto de otra cuenta responde 500 en lugar de 404 limpio — **no expone datos**, pero degrada la experiencia de error; recomendación registrada (agregar `return` al redirect en `RouteServiceProvider`).

## 5. Verificación en línea contra el despliegue en producción (Railway)

Además de la ejecución automatizada en CI, los controles **observables desde el exterior** se comprueban en vivo contra la instancia desplegada en `https://monica-production-5334.up.railway.app`. Esto demuestra que el control no solo pasa en el entorno de pruebas, sino que está **efectivamente activo en producción**.

| ID | Verificación online | Cómo comprobarlo en el navegador | Resultado observado |
|---|---|---|---|
| PS-SEC-001 | Autenticación obligatoria en rutas protegidas | Abrir `.../people`, `.../settings` o `.../journal` **sin iniciar sesión** | La URL se redirige a la raíz y se muestra la pantalla **«Inicia sesión en tu cuenta»**; nunca se expone el contenido privado ✅ |
| PS-SEC-003 | Cookie de sesión segura | DevTools (F12) → **Application → Cookies** → seleccionar el dominio y revisar la cookie de sesión | La cookie presenta los atributos **HttpOnly** y **SameSite=Lax** ✅ |

**Controles no observables en línea** (PS-SEC-002, PS-SEC-004, PS-SEC-005): requieren enviar peticiones de intrusión o inspeccionar la base de datos, por lo que **no se ejecutan contra producción** (podrían alterar o requerir acceso interno a los datos). Su evidencia formal es la suite automatizada en CI.

**Alcance de la verificación online:** confirma el comportamiento de cara al usuario (redirección, cookies seguras). La evidencia probatoria y reproducible sigue siendo la suite PHPUnit; la comprobación en Railway es una **demostración complementaria** del mismo control en el entorno real.

## 6. Reproducción

**Suite automatizada (evidencia formal, local/CI):**

```bash
vendor/bin/phpunit --filter SecurityIntegrationTest --testdox
# o la suite completa:
vendor/bin/phpunit --testsuite Integration --testdox
```

Los resultados quedan visibles en cada ejecución del workflow **CI/CD - Equipo Suri** → job `integration-tests`.

**Verificación en línea (demostración en vivo):**

*PS-SEC-001 — Autenticación obligatoria (rutas protegidas):*

1. Asegurarse de **no tener sesión iniciada** en Monica (si la hay, cerrar sesión).
2. En la barra de direcciones del navegador, escribir `https://monica-production-5334.up.railway.app/people` y pulsar Enter.
3. **Resultado esperado:** la URL se redirige sola a la raíz y aparece la pantalla **«Inicia sesión en tu cuenta»**; nunca se muestra la lista de contactos.
4. Repetir con `/settings` y `/journal` para reforzar (las tres rutas redirigen igual). Es una operación de solo lectura (GET), sin riesgo para producción.

*PS-SEC-003 — Cookie de sesión segura:*

1. Estando en el sitio de Railway, pulsar **F12** para abrir las herramientas de desarrollador del navegador.
2. Ir a la pestaña **Application** (o «Aplicación»).
3. En el panel izquierdo, abrir **Cookies** y hacer clic en el dominio `monica-production-5334.up.railway.app`.
4. Localizar la cookie de sesión y revisar sus atributos: debe figurar **HttpOnly ✓** (mitiga XSS) y **SameSite = Lax** (mitiga CSRF).

*Nota:* PS-SEC-002, PS-SEC-004 y PS-SEC-005 **no se demuestran en el navegador** — implicarían enviar peticiones de intrusión a producción o inspeccionar la base de datos, a la que no se accede desde el exterior. Su evidencia formal es la suite automatizada en CI.
