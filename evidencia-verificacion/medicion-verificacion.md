# Medicion del Proceso de Verificacion — Proyecto Gobierno TIC (CARLO)

**Repositorio:** `Daniee19/gobierno-tic-carlo` (GitHub)
**Rama analizada:** `main`
**Periodo cubierto:** 2026-11-01 al 2026-11-17 (17 dias naturales)
**Fecha de medicion:** 2026-12-01
**Metodo:** lectura del repositorio local (`git log`, `find`, `grep`, lectura de archivos) + API publica de GitHub (sin autenticacion)

---

## 1. Estructura del repositorio

Fuente: `find` sobre el directorio de trabajo.

| Directorio | Contenido | Archivos de codigo |
|---|---|---|
| `data/` | 5 CSVs (dataset ficticio compartido, 2,665 registros) | 0 |
| `solucion-1-integracion/` | Script de sincronizacion Verificarlo → HubSpot | 1 (.py) |
| `solucion-2-etl/` | **Vacio** | 0 |
| `solucion-3-seguridad/` | **Vacio** (el contenido esta en `solucion-3-seguridad-otp/`) | 0 |
| `solucion-3-seguridad-otp/` | App Next.js + TS con OTP, rate limiting, auditoria. Incluye catalogo de requisitos, pruebas, trazabilidad, Postman, SQL | 22 (.ts/.tsx) + 4 (.sql) + 1 (.test.ts) |
| `solucion-4-identidades/` | App Flask + Keycloak (SSO/MFA) | 2 (.py) + 2 (config) |
| `solucion-5-gobierno-datos/` | **Vacio** | 0 |
| `solucion-5-ISO12207/` | 9 documentos Word/Excel + 1 script SQL (txt). Documentacion de proceso ISO 12207 | 1 (.txt con SQL) |
| `scripts/` | **Vacio** | 0 |
| `.github/workflows/` | **No existe** | 0 |

**Total archivos de codigo fuente:** ~33 (22 TS/TSX + 4 SQL + 1 test + 2 Python + 2 config YAML/JSON + 1 SQL txt + 1 Postman JSON)
**Lineas de codigo TypeScript (solucion-3 src/):** 1,424 (fuente: `find src -name '*.ts' -o -name '*.tsx' | xargs wc -l`)
**Lineas de test:** 308 (fuente: `wc -l tests/security.test.ts`)

---

## 2. Catalogo de requisitos y trazabilidad

### 2.1 Ubicacion del catalogo

Solo la **solucion 3** tiene un catalogo formal de requisitos:

| Archivo | Ubicacion | Formato |
|---|---|---|
| `requisitos.json` | `solucion-3-seguridad-otp/proceso/requisitos.json` | JSON estructurado con campos: id, texto, riesgos, diseno, verificacion |
| `matriz-trazabilidad.md` | `solucion-3-seguridad-otp/proceso/matriz-trazabilidad.md` | Markdown generado por `npm run trazabilidad` |

Las soluciones 1, 2, 4 y 5 **no tienen catalogo de requisitos en el repositorio**. La solucion 5 tiene un archivo `02_Especificacion_Requerimientos.docx` pero es un binario Word no legible como texto plano.

### 2.2 Requisitos de la solucion 3 (unica con catalogo)

Fuente: `solucion-3-seguridad-otp/proceso/requisitos.json`

| Tipo | Cantidad | IDs |
|---|---|---|
| Funcional (RF) | 5 | RF-01 a RF-05 |
| No funcional — seguridad (RNF) | 11 | RNF-01 a RNF-11 |
| **Total** | **16** | |

| Subtipo de RNF | IDs | Cantidad |
|---|---|---|
| Generacion criptografica del OTP | RNF-01, RNF-02 | 2 |
| Control de intentos y expiracion | RNF-03, RNF-04, RNF-05 | 3 |
| Auditoria | RNF-06, RNF-07 | 2 |
| Anti-enumeracion | RNF-08 | 1 |
| Seguridad de sesion | RNF-09 | 1 |
| Control de acceso por rol | RNF-10 | 1 |
| KPI global (fuerza bruta) | RNF-11 | 1 |

### 2.3 Riesgos

Fuente: `solucion-3-seguridad-otp/proceso/requisitos.json`, campo `riesgos`.

| ID | Descripcion | Probabilidad | Impacto | Requisitos que lo mitigan |
|---|---|---|---|---|
| R-01 | Fuerza bruta para adivinar el OTP | Alta | Alto | RF-02, RNF-03, RNF-04, RNF-05, RNF-11 |
| R-02 | OTP predecible o recuperable si se filtra la BD | Media | Alto | RNF-01, RNF-02 |
| R-03 | Control de intentos ineficaz en serverless | Alta | Alto | RNF-05 |
| R-04 | Acciones sin rastro | Media | Alto | RF-04, RNF-06 |
| R-05 | Alteracion o borrado de audit_log | Baja | Alto | RNF-07 |
| R-06 | Enumeracion de usuarios por mensajes de error | Media | Medio | RNF-08 |
| R-07 | Robo o manipulacion de la sesion | Baja | Alto | RF-05, RNF-09 |
| R-08 | Escalada de privilegios (asesor → auditoria) | Media | Medio | RNF-10 |

**8/8 riesgos tienen al menos un requisito que los mitiga.** Fuente: campo `riesgos` de cada requisito en `requisitos.json`.

### 2.4 Trazabilidad requisito → codigo → prueba

**Mecanismo de asociacion (verificado por grep):**
- **Requisito → codigo:** etiquetas `// @req RF-01` (o `-- @req` en SQL) en el archivo fuente. Fuente: `grep -rn '@req' src/ sql/` → 33 ocurrencias en 15 archivos.
- **Requisito → prueba:** ID entre corchetes en el nombre del test: `it("[RF-01] descripcion", ...)`. Fuente: `grep -oP '\[(?:RF|RNF)-\d{2}\]' tests/security.test.ts | sort -u` → 16 IDs unicos.
- **Validacion automatica:** script `scripts/trazabilidad.ts` ejecutable con `npm run trazabilidad`; termina con exit code 1 si hay huecos.

| Metrica | Valor | Fuente |
|---|---|---|
| Requisitos con codigo etiquetado (`@req`) | **16/16 (100%)** | `grep -oP '(?:RF\|RNF)-\d{2}' src/ sql/ \| sort -u` → 16 IDs distintos |
| Requisitos con prueba automatica | **15/16 (93.75%)** | `grep -oP '\[(?:RF\|RNF)-\d{2}\]' tests/*.test.ts \| sort -u` → 16 IDs, pero RNF-07 tiene verificacion `"manual"` |
| Requisitos con verificacion manual documentada | **1/16 (6.25%)** | RNF-07: "Prueba en psql: UPDATE, DELETE y TRUNCATE rechazados (sql/kpi.sql, punto 4)" |
| Requisitos sin ninguna verificacion | **0/16 (0%)** | Todos tienen prueba automatica o manual documentada |
| Riesgos mitigados | **8/8 (100%)** | Cada riesgo tiene al menos un requisito (campo `riesgos` en requisitos.json) |

**Requisitos sin prueba automatica (verificacion manual solamente):**

| ID | Texto | Verificacion | Evidencia declarada |
|---|---|---|---|
| RNF-07 | audit_log es de solo insercion (no admite UPDATE, DELETE ni TRUNCATE) | manual | Prueba en psql, sql/kpi.sql punto 4 |

**Nota:** RNF-07 SI aparece referenciado en el test `[RNF-07] el almacen de auditoria no expone operaciones de modificar ni borrar` (security.test.ts:244), que verifica la API del store pero no los triggers SQL. La verificacion completa (triggers en PostgreSQL) es manual.

---

## 3. Pruebas automaticas

Fuente: `solucion-3-seguridad-otp/tests/security.test.ts` (308 lineas).

### 3.1 Resumen

| Metrica | Valor | Fuente |
|---|---|---|
| Total test cases (`it()`) | **24** | `grep -c '^\s*it(' tests/security.test.ts` |
| Total suites (`describe()`) | **5** | `grep -c 'describe(' tests/security.test.ts` |
| Framework | `node:test` (stdlib Node.js) | Linea 2: `import { describe, it } from "node:test"` |
| Assertions | `node:assert/strict` (stdlib) | Linea 2 |
| Runner | `tsx --test tests/*.test.ts` | package.json `scripts.test` |
| Resultado esperado | 24 pass | GUIA.md: "# pass 24" |

### 3.2 Clasificacion por nivel

| Nivel | Criterio | Tests | % |
|---|---|---|---|
| Unitario | Prueban funciones puras (generateOtp, hashOtp, verifyOtpHash) | 2 | 8.3% |
| Integracion (handler) | Prueban handlers completos con store en memoria y rate limiter simulado, sin servidor HTTP real | 22 | 91.7% |
| Sistema / E2E | Prueban la app desplegada con HTTP real, BD real, Redis real | 0 | 0% |

**Nota:** los 22 tests de "integracion" construyen un `Request` y lo pasan al handler directamente (no levantan el servidor Next.js). Usan `MemoryStore` y `MemoryRateLimiter` como sustitutos en memoria. Es integracion de logica, no de infraestructura.

### 3.3 Tests por suite

| Suite (describe) | Tests | Requisitos cubiertos |
|---|---|---|
| OTP: generacion y almacenamiento | 2 | RNF-01, RNF-02 |
| OTP: inicio de sesion | 8 | RF-01, RF-02, RNF-03, RNF-04, RNF-06, RNF-08, RNF-09 |
| Rate limiting | 5 | RNF-05, RNF-11 |
| Auditoria y acceso | 6 | RF-03, RF-04, RF-05, RNF-06, RNF-07, RNF-10 |
| Sesion | 3 | RNF-09 |

### 3.4 Pruebas adicionales (manuales)

| Tipo | Descripcion | Evidencia |
|---|---|---|
| Postman (simulacion de fuerza bruta) | 100 iteraciones contra verify-otp; mide % de bloqueos | `postman/carlo-seguridad.postman_collection.json` |
| SQL (audit_log inmutable) | UPDATE, DELETE, TRUNCATE rechazados por triggers | `sql/kpi.sql`, punto 4 |

**No fue posible ejecutar las pruebas** porque `node_modules/` no esta presente y la regla de solo lectura impide ejecutar `npm install`. El conteo se basa en el analisis estatico del archivo de test.

### 3.5 Pruebas en otras soluciones

| Solucion | Pruebas automaticas | Fuente |
|---|---|---|
| 1 (integracion HubSpot) | **0** | No hay archivos test_* ni pytest |
| 2 (ETL) | **0** | Directorio vacio |
| 3 (seguridad OTP) | **24** | tests/security.test.ts |
| 4 (identidades Keycloak) | **0** | No hay archivos test_* ni pytest |
| 5 (gobierno de datos) | **0** | Solo documentos Word |

---

## 4. GitHub Actions (CI/CD)

| Metrica | Valor | Fuente |
|---|---|---|
| Archivos de workflow | **0** | `.github/workflows/` no existe (verificado local: `ls .github/workflows/` y remoto: API GitHub → 404) |
| Ejecuciones totales | **0** | API GitHub `/repos/Daniee19/gobierno-tic-carlo/actions/runs` → `total_count: 0` |
| % de exito | **No disponible** | 0 ejecuciones |
| Duracion promedio | **No disponible** | 0 ejecuciones |
| Ejecuciones fallidas | **0** | 0 ejecuciones |

**Nota:** el `PROCEDIMIENTO.md` de la solucion 3 referencia un archivo `.github/workflows/solucion-3-ci.yml` y un `.github/pull_request_template.md`, pero **ninguno de los dos existe en el repositorio**. La `GUIA.md` explica como configurarlos (Ruta 5) pero no fueron ejecutados.

---

## 5. Ejecuciones fallidas y correccion

No disponible. No hay ejecuciones de CI/CD registradas.

---

## 6. Pull requests y revision de pares

| Metrica | Valor | Fuente |
|---|---|---|
| PRs abiertos (total historico) | **0** | API GitHub `/pulls?state=all` → `[]` |
| PRs fusionados | **0** | — |
| PRs con revision de pares | **0** | — |
| Modelo de trabajo | Push directo a `main` | Inferido: 0 PRs + mensajes de commit via GitHub web UI ("Add files via upload") |

---

## 7. Commits

### 7.1 Resumen

| Metrica | Valor | Fuente |
|---|---|---|
| Total de commits | **17** | `git log --oneline --all` |
| Autores distintos | **4** | Daniee19, andxrzxn14-web, dfgmasd, JaniraLlicahua |
| Periodo | 2026-11-01 a 2026-11-17 | `git log --format='%aI' \| sort` |
| Commits con indicio de correccion de defecto | **1** (inferencia) | Commit `e52854a`: "corrige fecha UTC" |
| Commits de reorganizacion (Delete + re-upload) | **7** | `4da40c3`..`0b64b18` (solucion-4) y `24614a8`,`73729a7` (solucion-3 temp) |
| Commits de funcionalidad nueva | **9** | El resto |

**Advertencia:** la clasificacion "correccion de defecto" es una **inferencia** basada en la presencia de la palabra "corrige" en el mensaje del commit. No hay una convencion formal (ej. `fix:` vs `feat:`) aplicada consistentemente.

### 7.2 Detalle de commits

| Hash | Fecha (UTC-5) | Autor | Mensaje | Tipo (inferido) |
|---|---|---|---|---|
| `1a0b826` | 2026-11-01 18:34 | Daniee19 | Agregar dataset ficticio comun | Funcionalidad |
| `5d6a615` | 2026-11-01 18:46 | Daniee19 | feat: Se agrego contenido al readme | Documentacion |
| `e52854a` | 2026-11-02 02:22 | Daniee19 | feat: sync_hubspot.py carga .env automaticamente, corrige fecha UTC, stages dinamicos y agrega resultado Observado | Funcionalidad + correccion |
| `2d4a1af` | 2026-11-16 21:41 | andxrzxn14-web | solucion-4-identidades | Funcionalidad |
| `2d5aa41` | 2026-11-16 21:44 | andxrzxn14-web | Delete seed_usuarios.py | Reorganizacion |
| `8432a00` | 2026-11-16 21:44 | andxrzxn14-web | Delete requirements.txt | Reorganizacion |
| `097575a` | 2026-11-16 21:45 | andxrzxn14-web | Delete realm-carlo.json | Reorganizacion |
| `858c29c` | 2026-11-16 21:45 | andxrzxn14-web | Delete docker-compose.yml | Reorganizacion |
| `f2bb5b8` | 2026-11-16 21:45 | andxrzxn14-web | Delete app_demo.py | Reorganizacion |
| `4da40c3` | 2026-11-16 21:48 | andxrzxn14-web | Delete .gitignore | Reorganizacion |
| `0b64b18` | 2026-11-16 22:12 | andxrzxn14-web | Add files via upload | Funcionalidad |
| `50dcfcf` | 2026-11-17 10:48 | JaniraLlicahua | Create solucion-5-ISO-12207 | Funcionalidad |
| `4000860` | 2026-11-17 12:42 | JaniraLlicahua | solucion 5 | Funcionalidad |
| `24614a8` | 2026-11-17 16:17 | dfgmasd | Create temp | Reorganizacion |
| `8c6cfe8` | 2026-11-17 16:19 | dfgmasd | Add files via upload | Funcionalidad |
| `d873d2a` | 2026-11-17 16:22 | dfgmasd | Add files via upload | Funcionalidad |
| `73729a7` | 2026-11-17 16:22 | dfgmasd | Delete solucion-3-seguridad-otp/temp | Reorganizacion |

---

## 8. Issues

| Metrica | Valor | Fuente |
|---|---|---|
| Issues totales | **0** | API GitHub `/issues?state=all` → `[]` |
| Issues de tipo defecto | 0 | — |
| Tiempo de resolucion | No disponible | — |

---

## 9. Evolucion por periodo

### 9.1 Por semana

| Periodo | Commits | Autores | Contenido agregado | Tests | Requisitos catalogados |
|---|---|---|---|---|---|
| Sem 1: Nov 1–7 | 3 | 1 (Daniee19) | Dataset comun (5 CSVs), README, sync_hubspot.py | 0 | 0 |
| Sem 2: Nov 8–14 | 0 | 0 | — | 0 | 0 |
| Sem 3: Nov 15–17 | 14 | 3 (andxrzxn14-web, dfgmasd, JaniraLlicahua) | solucion-4 reorg + re-upload, solucion-3-seguridad-otp completa (app + 24 tests + 16 requisitos + trazabilidad), solucion-5-ISO12207 (10 documentos) | +24 | +16 |
| **Total** | **17** | **4** | | **24** | **16** |

### 9.2 Acumulado

| Fecha | Commits acum. | Tests acum. | Requisitos acum. | Cobertura req→prueba |
|---|---|---|---|---|
| 2026-11-02 | 3 | 0 | 0 | — |
| 2026-11-16 | 11 | 0 | 0 | — |
| 2026-11-17 | 17 | 24 | 16 | 100% (16/16) |

---

## 10. Brechas observables

| # | Brecha | Severidad | Solucion(es) afectada(s) | Detalle |
|---|---|---|---|---|
| B01 | **No hay CI/CD** | Critica | Todas | `.github/workflows/` no existe. El procedimiento de solucion-3 lo referencia (`solucion-3-ci.yml`) pero nunca se activo. 0 ejecuciones de Actions. |
| B02 | **No hay revision de pares** | Critica | Todas | 0 PRs. Los 17 commits son push directo a `main`. El procedimiento dice "Abrir un pull request [...] otro integrante lo revisa" pero no se implemento. |
| B03 | **No hay gestion de issues** | Alta | Todas | 0 issues. No hay registro del ciclo de vida de defectos. |
| B04 | **Soluciones 1, 2, 4, 5 sin pruebas automaticas** | Alta | 1, 2, 4, 5 | Solo la solucion 3 tiene pruebas. Las demas tienen 0 archivos de test. |
| B05 | **Soluciones 1, 2, 4, 5 sin catalogo de requisitos** | Alta | 1, 2, 4, 5 | Solo la solucion 3 tiene `requisitos.json`. Solucion 5 tiene un .docx pero no es legible como texto plano ni tiene IDs trazables al codigo. |
| B06 | **3 de 6 directorios de solucion estan vacios** | Alta | 2, 3-original, 5-original | `solucion-2-etl/`, `solucion-3-seguridad/` y `solucion-5-gobierno-datos/` no contienen archivos. |
| B07 | **Pruebas no ejecutadas en CI** | Media | 3 | Las 24 pruebas existen pero nunca se ejecutaron en un entorno automatizado (no hay Actions). Solo hay evidencia de ejecucion local declarada en GUIA.md ("# pass 24"), no verificable. |
| B08 | **Sin pruebas E2E / sistema** | Media | 3 | Los 24 tests son unitarios/handler-level con stores en memoria. No hay pruebas con servidor HTTP real, BD PostgreSQL ni Redis. |
| B09 | **Commits de reorganizacion sin justificacion** | Baja | 4, 3 | 7 de 17 commits son "Delete ..." seguidos de "Add files via upload", sugiriendo reorganizacion manual sin PR. |
| B10 | **Procedimiento documentado pero no implementado** | Critica (proceso) | 3 | `PROCEDIMIENTO.md` describe 8 pasos incluyendo CI y PR review (pasos 6 y 7). Los pasos 1-5 estan evidenciados; los pasos 6-8 no se aplicaron. |

---

## Limitaciones

1. **`gh` CLI no instalado:** se uso la API REST publica de GitHub (HTTP 200 con datos vacios, confirmando que no hay PRs/issues/workflows; no hubo errores 403/404 de autenticacion).
2. **Pruebas no ejecutadas:** `node_modules/` no esta presente en el repositorio y la restriccion de solo lectura impide `npm install` / `npm test`. El conteo de 24 tests y su clasificacion se basan en analisis estatico (`grep` sobre `security.test.ts`).
3. **Documentos Word no legibles:** `solucion-5-ISO12207/` contiene 9 archivos `.docx` y 1 `.xlsx`. No fue posible extraer su contenido como texto plano para verificar si contienen requisitos trazables. Solo se analizo el archivo `.txt`.
4. **Clasificacion de commits:** la etiqueta "correccion de defecto" para el commit `e52854a` es una inferencia basada en la palabra "corrige" en el mensaje. No hay convencion formal.
5. **Resultado de pruebas:** el numero de tests que pasan es declarado ("# pass 24" en GUIA.md) pero no verificado por ejecucion ni por CI. No se puede confirmar que las 24 pruebas pasan actualmente.
6. **Postman:** la coleccion de fuerza bruta existe (`postman/carlo-seguridad.postman_collection.json`) pero no fue ejecutada; los resultados del KPI dependen de una corrida manual no registrada.
7. **Solo solucion 3 tiene evidencia de verificacion.** Las metricas de requisitos, trazabilidad y pruebas aplican exclusivamente a `solucion-3-seguridad-otp`. Las demas soluciones no aportan datos medibles al proceso de verificacion.
