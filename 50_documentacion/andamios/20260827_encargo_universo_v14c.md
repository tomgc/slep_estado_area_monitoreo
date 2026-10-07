# Encargo A-25 — El universo real de la cartera

> Encargo autónomo dirigido por meta (`encargo_autonomo_claude_code_v1.md` v1.3).
> **Meta:** que el panorama publique la cartera que existe hoy y no la que existía el 26
> de agosto: universo derivado del descubrimiento fresco, bajas filtradas, y las cuatro
> deudas que A-24 destapó al quitar los amortiguadores que las ocultaban.
>
> **Este es el último encargo de la sesión 14.** Al cerrarlo se abre el protocolo de
> cierre. Lo que no entre aquí va al backlog, no a un encargo siguiente.

---

## 1. Encabezado de contrato

**Modo y disciplina.** Modo autónomo, secuencial, todo en este turno.

**Subagentes: tope duro 3**, todos de solo lectura, usos tasados en §6. Ninguno escribe,
commitea ni modifica el árbol.

**ENTORNO.** Filesystem local del titular vía Claude Code, macOS. El shell interactivo
**es zsh**: todo script bajo `bash -c` explícito o con shebang `#!/usr/bin/env bash`.
Toda URL con `?` entre comillas dobles.

**POSICIÓN.** Toda ruta completa desde
`<RAIZ> = /Users/tomgc/Projects/slep_estado_proyectos_monitoreo`.

**CONCURRENCIA.** El titular corre otras sesiones sobre la cartera en paralelo (medido
en A-23 §9). Es condición permanente. Cualquier `ESTADO.md` o `git status` de un hermano
puede cambiar entre dos lecturas del mismo turno: **no lo trates como corrupción**, pero
**sella el universo una sola vez al inicio de T2** y usa ese sello para toda la fase, en
vez de re-listar a mitad de camino.

**INSUMOS.**

| Insumo | Ruta | Marcador |
|---|---|---|
| Paso 1 | `<RAIZ>/30_procesamiento/31_descubrir_proyectos.R` | (fuente: A-24 §5, D-24-C) |
| Paso 3 | `<RAIZ>/30_procesamiento/33_extraer_metadatos.R` | (fuente: A-24 §10, línea 20 en UTC) |
| Localizador | `<RAIZ>/30_procesamiento/32_localizar_documentos.R` | (fuente: A-24 §2, fuente única del veredicto) |
| Paso 6 | `<RAIZ>/30_procesamiento/36_generar_panorama_visual.R` | (fuente: A-24 §10) |
| Configuración | `<RAIZ>/10_utils/10_configuracion.R` | (fuente: A-24 §4) |
| Inventario | `<RAIZ>/40_salidas/inventario_cartera.json` | (fuente: A-24 §10, 26/8 09:49, 24 proyectos) |
| Registro | `<RAIZ>/40_salidas/registro_proyectos.csv` | (fuente: A-24 §5, 27 filas, md5 `34c5e8a4…`) |

### 1.1 Regla de detención (condiciones medibles)

1. `git -C "<RAIZ>" log --oneline HEAD..origin/main` devuelve commits → **detén la sesión
   entera**, no hagas `pull` ni `merge`.
2. `git -C "<RAIZ>" status --porcelain` devuelve algo distinto de los logs sin commitear
   de A-23 y A-24 y del archivo de este encargo → congela T0, reporta literal.
3. **T2, condición central.** El conteo de fichas tras regenerar difiere de la
   **predicción declarada en T2b** → congela T2, revierte con `git revert` (nunca
   `reset`), reporta ambos números y el diff por ficha.
4. Cualquier campo hoy poblado en cualquier ficha pasa a nulo → **congela y reporta antes
   de decidir**. **Excepción tallada:** si la pérdida estaba predicha y medida en una
   fase anterior de este mismo encargo, y su causa es la reparación de un falso
   positivo, no reviertas: decláralo en el reporte con la fase y la medición que lo
   predijeron. (Esta excepción existe porque A-24 la necesitó y no la tenía: D-24-A.)
5. Correr `run_all(from = 1, to = 6)` deja el registro con celdas conteniendo la cadena
   literal `"NA"` → T0a no funcionó: congela T2, no commitees, reporta el conteo.
6. El universo derivado del descubrimiento fresco difiere del sello de §1 tomado al
   inicio de T2 → otra sesión escribió a mitad de fase: **no re-selles**, reporta ambos y
   sigue con el sello original.
7. Tres intentos de corrección fallidos en la misma tarea, cada uno destapando un
   problema nuevo en otro lugar → **no intentes un cuarto**: detente y reporta "la
   arquitectura puede estar mal" con la evidencia de los tres.
8. **Cláusula residual.** Cualquier estado, conteo o resultado no enumerado aquí →
   congela ESA tarea, regístrala como duda con pregunta cerrada, y sigue con la próxima
   tarea independiente.

### 1.2 Autorizaciones explícitas (lista cerrada)

- `git fetch`, `gh pr view`, `gh pr list`, `gh api "..."`.
- Edición de `<RAIZ>/30_procesamiento/31_descubrir_proyectos.R`,
  `32_localizar_documentos.R`, `33_extraer_metadatos.R`,
  `36_generar_panorama_visual.R`, y de `<RAIZ>/10_utils/10_configuracion.R`.
- **Ejecución del pipeline completo:** `run_all(from = 1, to = 6)` y corridas parciales
  `run_all(only = N)` para cualquier `N` entre 1 y 6. Declarado: **los pasos 1 a 5
  escriben** en `40_salidas/`. Antes de la primera corrida, copia
  `inventario_cartera.json`, `registro_proyectos.csv`, `data.js` y
  `panorama_visual.html` a `/tmp/salidas_previas_20260827/` y contrasta md5 después.
- Un commit atómico por tarea y push tras cada uno.
- Escritura de logs y andamios bajo `<RAIZ>/50_documentacion/andamios/`.
- Copias de trabajo bajo `/tmp/`.
- `git revert`.

**Nada más.** Sin `rm` fuera de `/tmp`, sin `reset`, sin `push --force`, sin
`checkout --` sobre archivos de trabajo, sin crear ramas, **sin escritura alguna en
repositorios hermanos**, sin tocar normativos ni el instrumento de cierre, sin editar el
motor ni el arnés del censo.

---

## 2. Estado de partida (premisas marcadas)

Todas provienen del reporte y el log de A-24, corrido en el turno anterior.

- `main` = `origin/main` = `48aaa8c`, 7 commits publicados (fuente: A-24 §preámbulo).
- Fichas con `semaforo`: 18 de 24; las 6 restantes con causa nombrada (4 sin `ESTADO.md`,
  `idps` `v26`<`v28`, `paes` `v04`<`v07`) (fuente: A-24 §5).
- **El hallazgo que ordena este encargo:** el paso 6 toma el universo de
  `40_salidas/inventario_cartera.json` (26/8 09:49, 24 proyectos) y solo lo **enriquece**
  con el registro fresco (27 filas). Publica `slep_georreferenciacion`, que ya no existe
  en disco y está marcado baja (**el paso 6 no filtra bajas**), y omite tres directorios,
  dos de ellos con `semaforo: activo` vigente. **El denominador real de la cartera es
  26**, no 24 (fuente: A-24 §10, medido por S3).
- El artefacto se contradice consigo mismo en una ficha: `slep_reporte_emergencia` sale
  con etiqueta `amarillo` en la lista y contado como "sin dato" en los KPIs, en el mismo
  archivo, con la clase CSS `sem-amarillo` **inexistente**. Un chequeo que solo cuente
  `semaforo != null` nunca lo ve (fuente: A-24 §10).
- `33_extraer_metadatos.R:20` calcula la fecha en **UTC** mientras 32 y 36 usan
  `TZ_ORQUESTADOR`; el margen de 1 día lo enmascaraba y ya no está (fuente: A-24 §10).
- `run_all(only = 1)` contamina celdas vacías con la cadena literal `"NA"`: 73 celdas
  contra 10 vacías. Causa: `write_csv(na = "NA")` combinado con
  `read_csv(na = c("", "NA"))` convierte vacío en `"NA"` en un ciclo (fuente: A-24 §5 y
  D-24-C). Es O-20/B13-03.
- `MARGEN_DESYNC_DIAS` quedó huérfana tras T1b (fuente: A-24 §4). `RUTA_INSUMOS` también
  lo estaría (hipótesis, se mide en FASE 0).
- El veredicto de sincronía vive en **un solo lugar** del repo, verificado por `grep -rn`
  (fuente: A-24 §2).
- Guardas instaladas y calibradas: asimetría dispara sobre 4 y calla sobre 23; esquema no
  canónico dispara sobre 1 (`slep_reporte_emergencia`) y calla sobre 22 (fuente: A-24 §6).
- `slep_paes` tiene `datos_sensibles=FALSE` curado y `maneja_sensibles=TRUE` real; se
  muestra el origen real y se advierte, no se cura (fuente: A-24 §6).
- Los dos archivos bajo `_archivo/` ya estaban trackeados desde `5c90656`; el valor de
  T3a fue preventivo (fuente: A-24 §7 y §8).
- `seccion_md()` (estricto) contra `bloque_seccion()` (laxo) para "Proximo paso":
  divergencia **latente**, 22 de 23 `ESTADO.md` usan la forma exacta (fuente: A-24 §2).

**Cláusula fija de premisas.** Si alguna resulta falsa al medirla, **corrígela y
nómbrala en el reporte; no la obedezcas.**

---

## 3. Invariantes (🔒)

- 🔒 **Ninguna escritura en repositorios hermanos**, ni siquiera para incorporar los dos
  activos sin ficha: se incorporan desde el orquestador.
- 🔒 **No curar `estado_proyecto`** ni ningún contenido de campo. Aquí se corrigen
  fuentes, nombres y guardas, nunca valores. `RANGO_ESTADO` sigue sin fijarse y el enum
  equivocado ya tumbó el paso 6 en la sesión 6.
- 🔒 **No modificar SETTINGS ni el instrumento de cierre** (D-24-H se resuelve con una
  advertencia en este repo, no con documentación normativa).
- 🔒 El motor y el arnés del censo siguen congelados.
- 🔒 Los normativos no se versionan en este repositorio.
- 🔒 Un cambio conceptual por commit.
- 🔒 Nunca `push --force` ni descarte de commits ajenos.

---

## 4. Grafo de dependencias

```
FASE 0 ─> T0a (D-24-C, "NA" literal) ─> T0b (D-24-D, UTC) ─> T2a (universo) ─> T2b (prediccion) ─> T2c (regenerar)
FASE 0 ─┬─> T1a (D-24-F, enum + advertencia)   [INDEPENDIENTE]
        ├─> T1b (D-24-H, advertencia de seccion) [INDEPENDIENTE]
        ├─> T1c (D-24-E, constantes huerfanas)   [INDEPENDIENTE]
        └─> T3  (D-24-B, medicion no circular)   [INDEPENDIENTE]
```

T0a antes que todo lo que corra el pipeline: correr `from = 1` con el paso 1 corrupto
propaga `"NA"` a todo lo demás. T2 requiere T0a y T0b. **T1a, T1b, T1c y T3 son
independientes de la cadena y entre sí.**

---

## 5. Por qué el universo es la causa y el mapeo el síntoma

Incorporar `normativa_convivencia` y `servicio_educativo_regional` a mano al mapeo
(D-24-G) los haría aparecer hoy y volvería a fallar con el próximo proyecto nuevo. El
defecto es que **el paso 6 toma el universo de un archivo congelado y no del
descubrimiento**, y que **no filtra bajas**. Corregidos esos dos, los dos proyectos
entran solos y `georreferenciacion` sale sola. Eso es lo que se mide.

---

## 6. Uso autorizado de subagentes (máximo 3, solo lectura)

| # | Uso | Momento | Prohibido |
|---|---|---|---|
| S1 | **Barrido de consumidores del universo**: enumerar con código propio todo lugar que lea `inventario_cartera.json` o componga la lista de proyectos, en los seis pasos y en `10_utils/` | antes de T2a | escribir |
| S2 | **Auditoría de contradicción interna del artefacto**: no contar `semaforo != null`, sino cruzar etiqueta de lista, bucket de KPI y clase CSS existente, ficha por ficha | tras T2c | escribir |
| S3 | **Medición no circular (T3)**: re-derivar el efecto de la compuerta comparando el HTML **anterior** al cambio (vía `git show`, sin materializarlo) contra el actual | en cualquier momento | escribir; materializar el HTML viejo en el árbol |

S2 existe porque el chequeo del hilo principal en A-24 no vio la ficha contradictoria y
el panel sí: contar nulos no detecta un valor presente que la UI no sabe pintar. **Si un
panel y el hilo principal difieren, manda la discrepancia**: congela y reporta ambos.

**Sella los mtimes** de los artefactos que audites antes de leerlos: S3 detectó en A-24
que estaba auditando un objeto en movimiento y tuvo que rehacer el conteo.

---

## FASE 0 — Medición de premisas

| # | Medición | Esperado | Si difiere |
|---|---|---|---|
| 0.1 | `git fetch`; `git log --oneline -1 main origin/main` | `48aaa8c` | §1.1 punto 1 |
| 0.2 | `git status --porcelain` | 2 logs + este encargo | §1.1 punto 2 |
| 0.3 | Celdas con `"NA"` literal en el registro (conteo programático) | 73 | reporta el real |
| 0.4 | `grep -n 'inventario_cartera' -r "<RAIZ>/30_procesamiento" "<RAIZ>/10_utils"` | ≥1 en el paso 6 | insumo de T2a |
| 0.5 | `grep -rn 'MARGEN_DESYNC_DIAS\|RUTA_INSUMOS' "<RAIZ>"` | solo definiciones | si hay consumidores, **no elimines** |
| 0.6 | `sed -n '15,25p' "<RAIZ>/30_procesamiento/33_extraer_metadatos.R"` | fecha en UTC | corrige la línea real |
| 0.7 | Directorios `slep_*` en disco, dos comandos independientes | 27 (26 hermanos + orquestador) | congela T2, reporta ambos |
| 0.8 | md5 de las cuatro salidas, copiadas a `/tmp/salidas_previas_20260827/` | línea base | — |

**No modifiques ningún archivo antes de completar FASE 0.**

---

## T0a — D-24-C: el vacío que se vuelve `"NA"` (O-20 / B13-03)

`write_csv(na = "NA")` seguido de `read_csv(na = c("", "NA"))` convierte una celda vacía
en la cadena `"NA"` en cada ciclo. El paso 1 no es idempotente y todo lo aguas abajo lo
hereda.

1. Lee el archivo entero antes de editarlo.
2. Corrige la escritura a `na = ""`. **Verifica también la lectura**: si el ciclo requiere
   simetría en ambos extremos, corrige los dos y decláralo.
3. **Recuerda la regla aprendida:** `readr` parsea `""` como `NA` y `nzchar(NA)` devuelve
   `TRUE`. Cualquier guarda de "campo vacío" escrita con `nzchar()` sobre el resultado de
   la lectura está invertida. Búscalas con `grep -rn nzchar` y decláralas aunque no las
   cambies.
4. **Prueba de idempotencia, obligatoria:** corre `run_all(only = 1)` **tres veces
   seguidas** y compara md5 del registro entre la segunda y la tercera. Deben ser
   idénticos. Si difieren, el paso sigue sin ser idempotente: congela y reporta el diff.
5. **Calibración:** partiendo del registro contaminado, tras la corrección las celdas con
   `"NA"` literal deben ser 0 y las vacías deben subir a ~83. Reporta ambos conteos antes
   y después.

Commit `fix: paso 1 idempotente, celda vacia deja de volverse "NA" (O-20, B13-03)`.

## T0b — D-24-D: la fecha en UTC

`33_extraer_metadatos.R:20` usa UTC mientras 32 y 36 usan `TZ_ORQUESTADOR`. El margen de
1 día lo enmascaraba y T1b de A-24 lo retiró.

- Unifica a `TZ_ORQUESTADOR` y **barre el repo entero** buscando cualquier otro cálculo
  de fecha sin zona declarada (`Sys.Date`, `Sys.time`, `as.Date` sin `tz`). Declara todos
  los que encuentres, corrige los que estén en la lista de §1.2, y registra como pendiente
  los que no.
- **Calibración:** construye en `/tmp/` un caso donde UTC y `TZ_ORQUESTADOR` caigan en
  días distintos (hora local entre 21:00 y 00:00) y demuestra que antes del cambio el
  veredicto difería y después coincide. Sin ese caso, la corrección no está demostrada,
  solo aplicada.

Commit `fix: unificar zona horaria en el paso 3 (D-24-D)`.

## T1a — D-24-F: `amarillo` fuera del enum

Las dos cosas, no una:

1. `amarillo` entra al enum y recibe su clase CSS. Verifica que la clase **existe** en la
   hoja de estilos, no solo que se emite en el HTML: la contradicción actual es
   precisamente una clase emitida y no definida.
2. **Advertencia nombrada ante cualquier valor de `semaforo` fuera del enum**, con repo y
   valor. Que un valor desconocido caiga mudo en el bucket "sin dato" es el mismo fallo
   silencioso que T0a de A-24 reparó en otro sitio.
3. **Calibración:** planta en `/tmp/` un `ESTADO.md` con `semaforo: turquesa` y demuestra
   que la advertencia dispara; demuestra que calla sobre los 23 valores válidos.
4. **Criterio de éxito, no negociable:** tras el cambio, para cada ficha la etiqueta de la
   lista, el bucket del KPI y la clase CSS deben concordar. La verificación la hace S2
   cruzando los tres, no contando nulos.

Commit `fix: amarillo en el enum y aviso ante valores desconocidos (D-24-F)`.

## T1b — D-24-H: la sección que no se encuentra

`seccion_md()` es estricto y 22 de 23 `ESTADO.md` usan la forma exacta. El 23º fallaría en
silencio. 🔒 SETTINGS no se toca: la solución vive aquí.

- Cuando la sección "Proximo paso" no aparezca en forma exacta, **emite advertencia
  nombrada** con el repo y la forma encontrada, en vez de devolver vacío mudo.
- Calibra con el caso real que difiere, si existe, y si no con uno plantado en `/tmp/`.

Commit `feat: aviso cuando la seccion de proximo paso no calza la forma canonica`.

## T1c — D-24-E: constantes huérfanas

Solo si FASE 0.5 confirma cero consumidores. Elimina `MARGEN_DESYNC_DIAS` y
`RUTA_INSUMOS`. Verificación entre generar y consumar: `grep -rn` con cero resultados
**y** `run_all(only = 6)` sin error.

Commit `chore: retirar constantes huerfanas (D-24-E)`.

## T2a — El universo, derivado y no heredado

Con el barrido de S1 en mano:

1. **Sella el universo una sola vez** (§1, CONCURRENCIA): lista los directorios `slep_*`
   con su `ESTADO.md` y congela esa lista para toda la fase.
2. El paso 6 deja de tomar el universo de `inventario_cartera.json` y lo toma del
   descubrimiento. Si el inventario tiene otro rol legítimo además del universo,
   **decláralo y consérvalo para ese rol**; no lo elimines por estar implicado en el bug.
3. **El paso 6 filtra bajas.** `slep_georreferenciacion` está marcado baja y se publica:
   una baja no aparece en el panorama. Declara qué campo marca la baja y de dónde sale.
4. Fallback: un proyecto en el universo sin datos suficientes produce ficha con campos
   nulos **y causa nombrada**, no desaparición silenciosa. Desaparecer es lo que hace hoy
   con dos proyectos activos.

## T2b — Predicción antes de regenerar

Con el sello de T2a, declara **antes** de correr nada: cuántas fichas tendrá el panorama,
cuáles entran que hoy no están, cuáles salen, y para cada ficha sin `semaforo` su causa.
Ese número y esa lista son el contrato de T2c (§1.1 punto 3).

## T2c — Correr el pipeline completo y verificar

1. `run_all(from = 1, to = 6)`.
2. Conteo de fichas contra la predicción de T2b. Difiere → §1.1 punto 3.
3. Diff de campos completo, ficha por ficha, contra las salidas de
   `/tmp/salidas_previas_20260827/`. Ningún campo poblado pasa a nulo, salvo la excepción
   tallada en §1.1 punto 4.
4. Cero celdas con `"NA"` literal en el registro (§1.1 punto 5).
5. S2 audita la contradicción interna cruzando etiqueta, KPI y clase CSS.
6. Verifica que la publicación no se rompió: el workflow `pages.yml` despliega
   `40_salidas/panorama_visual.html` como `index.html` en cada push. Tras el push,
   confirma el despliegue con `gh api "..."` sobre las corridas del workflow, y la URL
   publicada con `curl -sI` desde terminal, **no con `web_fetch`** (tiene caché propia y
   sus 404 no son confiables).

Commit `fix: universo derivado del descubrimiento y filtro de bajas (D-24-G, D-24-I)`.

## T3 — D-24-B: cerrar la circularidad

Independiente. S2 objetó con razón que el predicado de A-24 comparaba la regla nueva
contra su propia salida.

- Recupera con `git show` el `panorama_visual.html` **anterior** al cambio de compuerta,
  sin materializarlo en el árbol, y re-deriva el efecto: qué fichas ganaron `semaforo` y
  cuáles lo perdieron, contra un artefacto que la regla nueva no produjo.
- **Veredicto, uno de dos:** `confirmado` (el efecto medido contra el artefacto viejo
  coincide con el declarado en A-24 §5) o `discrepante`, con la lista de fichas en
  desacuerdo. No hay tercera opción.

---

## 7. Auto-auditoría y log

Re-deriva cada afirmación con comandos distintos de los que la produjeron. Log completo y
honesto, plantilla fija de §4 del contrato, en:

`<RAIZ>/50_documentacion/andamios/logs/20260827_universo_v14c_log.md`

Sin commitear. Obligatorios: §6 invariantes con PASA/FALLA y evidencia; §7bis decisiones
autónomas con alternativa descartada y reversibilidad; §8 dudas con pregunta **cerrada**.

**Añade una sección §10, insumo del cierre de la sesión 14:** lista de todo pendiente
nuevo detectado y no abordado, cada uno con su tipo, severidad y el archivo y línea donde
vive. Es lo que alimentará el traspaso, y reconstruirlo después sale más caro que
anotarlo ahora.

---

## 8. Reporte final al chat

1. T0a: conteos de `"NA"` y de vacías antes y después; resultado de la prueba de
   idempotencia de tres corridas; guardas con `nzchar()` encontradas.
2. T0b: cálculos de fecha sin zona hallados en todo el repo; el caso de borde construido y
   su veredicto antes y después.
3. T1a: concordancia etiqueta / KPI / clase CSS ficha por ficha según S2; calibración de la
   advertencia.
4. T1b y T1c en una línea cada uno.
5. T2a: consumidores del universo hallados por S1; qué campo marca la baja y de dónde sale.
6. T2b: **la predicción, literal**. T2c: el conteo obtenido, el diff de campos, y el
   resultado del despliegue verificado por `curl -sI`.
7. T3: veredicto `confirmado` o `discrepante`, con la lista si discrepa.
8. Premisas de §2 que resultaron falsas, una por una.
9. Dudas y tareas congeladas, cada una con pregunta cerrada.
10. **La sección §10 del log, íntegra**: pendientes nuevos para el traspaso.
11. Qué falló o sorprendió. Si nada, dilo explícitamente.

---

## 9. Checklist de envío (verificada sobre este borrador)

1. ENTORNO / INSUMOS / POSICIÓN presentes, intérprete declarado, concurrencia tratada → sí.
2. Toda oración declarativa del Estado de partida lleva marcador → sí.
3. Cada hipótesis tiene medición en FASE 0 con esperado y detención → sí.
4. La regla de detención cierra con la cláusula residual → sí, §1.1 punto 8.
5. Autorizaciones en lista cerrada terminada en "Nada más." → sí, con los pasos 1-5
   declarados como escritura.
6. Cada criterio declara su calibración → sí: T0a punto 5, T0b, T1a punto 3, T1b, T1c,
   T2c punto 2.
7. Toda iteración destructiva imprime su plan antes → sí, T2b es la predicción previa.
8. ¿Algún identificador compuesto desde un nombre y no de su fuente? → no: el universo se
   deriva del descubrimiento y se sella; la baja se lee del campo que T2a declare.
9. La cadena agota los pendientes encadenables → sí. **Excluidos con su razón:** D-24-G por
   mapeo manual, porque se resuelve como efecto de T2a y hacerlo a mano trataría el
   síntoma; D-24-H en SETTINGS y B-14-02 en `slep_reporte_emergencia`, porque tocan
   instrumentos o repos ajenos y exigen sesión propia; D-24-A ya ratificada por el titular;
   la curación de `estado_proyecto` porque exige fijar antes `RANGO_ESTADO` (🔒); A-06/O-11
   porque el gatillo 4ter no se enciende.
10. Tope duro de subagentes declarado → sí: 3, solo lectura, usos tasados en §6.
11. Dependencias como grafo explícito → sí, §4.
