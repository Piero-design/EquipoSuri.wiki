# Pruebas No Funcionales — Desempeño sobre el despliegue en producción (K6)

**Proyecto:** Aseguramiento de calidad de Monica CRM · **Equipo Suri**
**Tipo (high-order testing, Myers):** Performance testing — atributo no funcional
**Herramienta:** [K6](https://k6.io) v2.1.0
**Entorno bajo prueba:** despliegue real en Railway → `https://monica-production-5334.up.railway.app`
**Script:** [`tests/k6/smoke.js`](https://github.com/Piero-design/EquipoSuri/blob/main/tests/k6/smoke.js)

---

## 1. Propósito

Las pruebas funcionales verifican **qué** hace el sistema; las **no funcionales** verifican **cómo** lo hace: con qué rapidez, con qué estabilidad y hasta qué punto soporta carga. Esta página documenta la medición de **desempeño ejecutada contra la instancia realmente desplegada en producción**, complementando la línea base obtenida en el entorno controlado de integración continua.

La distinción es relevante: medir en `localhost` elimina la red y refleja únicamente el costo de procesamiento del servidor. Medir contra el despliegue real incorpora **latencia de red, TLS y recursos compartidos del proveedor**, que es lo que efectivamente percibe el usuario final.

## 2. Diseño de la prueba ejecutada

**PS-PERF-001-ONLINE — Smoke test sobre producción**

| Parámetro | Valor |
|---|---|
| Usuarios virtuales (VUs) | 1 |
| Duración | 30 s |
| Endpoints ejercitados | `GET /` y `GET /login` |
| Umbral de errores | `http_req_failed` < 1 % |
| Umbral de latencia | `http_req_duration` p(95) < 800 ms |
| Comando | `k6 run -e BASE_URL=https://monica-production-5334.up.railway.app tests/k6/smoke.js` |

Los umbrales están declarados en el propio script, por lo que **K6 falla automáticamente la ejecución** si no se cumplen: constituyen un criterio de aceptación automatizado, no una interpretación posterior.

## 3. Resultados obtenidos

> **Ejecución: APROBADA — ambos umbrales cumplidos.**

```
█ THRESHOLDS
  http_req_duration
  ✓ 'p(95)<800'  p(95)=415.29ms
  http_req_failed
  ✓ 'rate<0.01'  rate=0.00%

█ TOTAL RESULTS
  checks_succeeded...: 100.00%  60 out of 60
  ✓ login responde 200
  ✓ login carga en < 800 ms
  ✓ pagina de login responde 200
```

| Métrica | Valor obtenido | Umbral | Estado |
|---|---|---|---|
| Checks superados | **100 %** (60/60) | — | ✅ |
| Tasa de error (`http_req_failed`) | **0.00 %** (0 de 40) | < 1 % | ✅ |
| Latencia p95 (`http_req_duration`) | **415.29 ms** | < 800 ms | ✅ |
| Latencia media (avg) | 268.64 ms | — | — |
| Latencia mediana (med) | 241.51 ms | — | — |
| Latencia mínima | 218.78 ms | — | — |
| Latencia máxima | 574.81 ms | — | — |
| Percentil 90 | 333.41 ms | — | — |
| Peticiones totales | 40 (1.28 req/s) | — | — |
| Iteraciones completadas | 20 | — | — |
| Datos recibidos / enviados | 150 kB / 16 kB | — | — |

## 4. Comparativa: entorno controlado vs. despliegue real

| Métrica | CI / local (1 VU) | **Producción Railway (1 VU)** | Diferencia |
|---|---|---|---|
| Latencia media | 69.15 ms | **268.64 ms** | ×3.9 |
| Latencia p95 | 71.26 ms | **415.29 ms** | ×5.8 |
| Latencia máxima | 82.41 ms | **574.81 ms** | ×7.0 |
| Tasa de error | 0.00 % | **0.00 %** | — |
| Umbral p95 (<800 ms) | ✅ | ✅ | — |

**Interpretación.** El incremento de latencia es **esperado y explicable**, no una degradación del software:

1. **Latencia de red.** En local no existe tránsito por Internet; contra Railway cada petición atraviesa la red pública, con el establecimiento de conexión TLS correspondiente.
2. **Recursos compartidos.** La instancia desplegada opera sobre infraestructura compartida del proveedor, frente a los recursos dedicados de la máquina local o del runner de CI.
3. **Estabilidad conservada.** Pese al aumento absoluto, la **dispersión se mantiene contenida** (mínima 218 ms, mediana 241 ms, máxima 574 ms) y la tasa de error permanece en **0 %**, lo que indica un comportamiento predecible y sin fallos intermitentes.

El resultado sigue situándose **un 48 % por debajo del umbral** de 800 ms establecido, con margen suficiente para absorber variabilidad de red.

## 5. Conclusiones

- El despliegue en producción **cumple los criterios de aceptación de desempeño**: 0 % de errores y p95 de 415 ms frente a un umbral de 800 ms.
- La medición sobre el entorno real aporta un valor del que carece la medición local: **refleja la experiencia efectiva del usuario final**, incluyendo los costos de red que el entorno controlado oculta.
- La comparación entre ambos entornos permite **atribuir la diferencia de latencia a la infraestructura y no al código**, dado que la tasa de error y la estabilidad se conservan idénticas.
- Se dispone así de dos referencias complementarias: la **línea base de procesamiento** (CI, 71 ms p95) y el **desempeño percibido en producción** (415 ms p95).

## 6. Reproducción

```bash
# Smoke test contra el despliegue en producción
k6 run -e BASE_URL=https://monica-production-5334.up.railway.app tests/k6/smoke.js

# Línea base en entorno local (requiere la aplicación en localhost:8000)
k6 run tests/k6/smoke.js
```

El script admite la variable de entorno `BASE_URL`, por lo que **no requiere modificación del código** para cambiar el objetivo de la medición.

## 7. Trabajo futuro

- Ejecutar el **load test** (`tests/k6/load.js`, rampa hasta 20 VUs) contra el despliegue para determinar el punto de saturación de la infraestructura de producción. Se ejecutó únicamente el smoke test para no comprometer la disponibilidad de la instancia durante la fase de demostración.
- Incorporar endpoints autenticados a la medición, actualmente limitada a las páginas públicas (`/` y `/login`).

---

**Documentos relacionados:** [Pruebas de Sistema: Desempeño (K6)](https://github.com/Piero-design/EquipoSuri/blob/main/Documentos_Hito3/Plan_Informe_Pruebas_Desempeno.md) · [Pruebas de Seguridad](https://github.com/Piero-design/EquipoSuri/blob/main/Documentos_Hito3/Plan_Informe_Pruebas_Seguridad.md) · [Pruebas E2E (Cypress)](https://github.com/Piero-design/EquipoSuri/blob/main/Documentos_Hito3/Plan_Informe_Pruebas_E2E.md)
