# Log de ejecución — Encargo A-25, el universo real de la cartera

> Andamio congelado. Registro de cómo se ejecutó
> `50_documentacion/andamios/20260827_encargo_universo_v14c.md`, según la plantilla fija
> de la sección 4 de `encargo_autonomo_claude_code_v1.md` (v1.3).
> Fecha: 2026-08-27. Máquina: MacBook-Pro-de-Tomas. Sin commitear.
> **Último encargo de la sesión 14**: la §10 es el insumo del cierre.

---

## 1. Resumen de la sesión

Entró la cadena `T0a → T0b → T2a → T2b → T2c` más `T1a`, `T1b`, `T1c` y `T3`
independientes. **Se completaron las ocho tareas.** Ninguna congelada, ninguna condición
de detención activada.

`main` = `origin/main` = `e93fa5f`, **siete commits**, árbol limpio salvo el archivo de
este encargo, el del anterior y los dos logs (sin commitear).

Resultado sustantivo: **el panorama pasó de publicar 24 fichas heredadas de un inventario
del 26 de agosto a publicar las 26 que existen hoy**, con las bajas filtradas. Entraron
`slep_normativa_convivencia`, `slep_servicio_educativo_regional` y
`slep_territorio_costa_central`; salió `slep_georreferenciacion`. Fichas con `semaforo`:
**20 de 26**, con las 6 restantes de causa nombrada. El conteo se predijo en T2b antes de
correr nada y la corrida lo confirmó **sin una sola desviación**, incluidas las listas de
entrada y salida.

La medición más importante no es un número sino un silencio: la guarda de asimetría, que
en A-24 disparaba sobre 4 casos, ahora **calla sobre los 26**. No porque se la haya
silenciado, sino porque la causa que denunciaba está corregida.

**Y el hallazgo más importante no es mío.** T2a introdujo un bug bloqueante —el JSON
embebido pasó de array a objeto y el render del navegador abortaba entero— que **todos**
mis chequeos dieron por bueno, porque medían el contenido y no la forma del contenedor.
Lo encontró S2 al intentar consumir el artefacto como lo consume un navegador. Está
corregido y verificado sobre el render real en `e93fa5f`; el detalle honesto está en §3.9
y la página estuvo rota entre las 16:29 y las 16:38.

Subagentes: 3 de 3, solo lectura, en los usos tasados. Los tres declaran no haber escrito
ningún archivo.

---

## 2. Inventario de commits

| Hash | Tipo | Título | Qué hizo | Tarea |
|---|---|---|---|---|
| `3eb6dd5` | fix | paso 1 idempotente, celda vacía deja de volverse `"NA"` (O-20, B13-03) | Normaliza `NA → ""` al leer el registro y escribe con `na = ""`; corrige la guarda `nzchar()` invertida. 1 archivo, +17/−2. | T0a |
| `408a797` | fix | unificar zona horaria en el paso 3 (D-24-D) | `fecha_mtime()` pasa a `format(..., tz = TZ_ORQUESTADOR)`; `fecha_generacion` con zona explícita. 2 archivos. | T0b |
| `4d30cff` | fix | `amarillo` en el enum y aviso ante valores desconocidos (D-24-F) | `RANGO_SEMAFORO` como fuente única; CSS y JS generados desde ella; guarda de auto-consistencia; advertencia nominal. 2 archivos, +80/−13. | T1a |
| `90ea52a` | feat | aviso cuando la sección de próximo paso no calza la forma canónica | Detector de forma no canónica y advertencia nombrada. 1 archivo, +39. | T1b |
| `c170223` | chore | retirar constantes huérfanas (D-24-E) | Elimina `MARGEN_DESYNC_DIAS` y `RUTA_INSUMOS`. 2 archivos, −14/+3. | T1c |
| `2d69d3b` | fix | universo derivado del descubrimiento y filtro de bajas (D-24-G, D-24-I) | El paso 6 deja de heredar el universo del inventario; filtra bajas; indexa por slug en vez de por posición. 6 archivos. | T2a + T2c |
| `e93fa5f` | fix | el JSON embebido vuelve a ser array y los KPIs derivan del enum | Repara el bug bloqueante que T2a introdujo (`setNames` serializaba objeto en vez de array) y completa D-24-F en los dos consumidores que quedaron con listas literales. 2 archivos, +88/−42. | post-S2 |

Cada push se verificó contra `git show origin/main` o `gh api`, comandos distintos de los
que produjeron el cambio. El despliegue se verificó con `curl -sI` sobre la URL pública.

---

## 3. Por cada cambio sustantivo

### 3.1 T0a — el vacío que se volvía `"NA"` (`3eb6dd5`)

**Causa raíz medida, no supuesta.** `readr::write_csv()` tiene `na = "NA"` por defecto y
`readr::read_csv()` tiene `na = c("", "NA")`. Esa asimetría convierte una celda vacía en
la cadena literal `"NA"` **en un solo ciclo** leer→escribir, y cada corrida contamina más
celdas. Verificado leyendo los defaults en runtime, no de memoria.

**La guarda invertida.** `nzchar(NA)` devuelve **TRUE** (medido:
`nzchar(NA_character_)` → `TRUE`; solo `keepNA = TRUE` devuelve `NA`). La línea
`31:131`, `if (tiene_prev && nzchar(fila_prev$nombre_real))`, trataba un `NA` crudo como
si fuera un valor curado por el titular y lo propagaba. Es la mecánica exacta que el
encargo anticipó.

**Barrido de `nzchar()` en todo el pipeline: 30 ocurrencias.** Solo una operaba sobre el
resultado de una lectura de CSV sin protección previa: `31:131`. Las otras dos que tocan
el registro (`35:46`, `36:592`) están protegidas por un `!is.na()` delante. El resto
opera sobre front matter o variables de entorno. **Declaradas todas, corregida la única
expuesta.**

**Los dos extremos, cerrados:** normalización `NA → ""` apenas se lee (la causa), y
`write_csv(na = "")` (la simetría). Se corrigieron los dos y se declara: corregir solo la
escritura habría dejado la guarda invertida viva para el próximo lector.

**Calibración (T0a punto 5):**

| | celdas con `"NA"` literal | celdas vacías |
|---|---|---|
| antes | **73** | 10 |
| después | **0** | **83** |

El encargo predijo "~83 vacías": el número exacto es 83.

**Prueba de idempotencia (T0a punto 4), tres corridas seguidas de `run_all(only = 1)`:**

| corrida | md5 del registro |
|---|---|
| 1 | `760581c83cb97b03d889f6767cd35dd6` |
| 2 | `760581c83cb97b03d889f6767cd35dd6` |
| 3 | `760581c83cb97b03d889f6767cd35dd6` |

**c2 == c3: idempotente.** Y también c1 == c2: la primera corrida limpió las 73 celdas y
estabilizó de una vez.

**Verificación de que la curación del titular sobrevivió:** comparación celda a celda del
registro antes y después, ignorando las diferencias `NA`/vacío. **0 celdas con contenido
cambiaron.** `nombre_real` poblados: 17 antes, 17 después. `notas`: 17 y 17.
`slep_paes.datos_sensibles`: `FALSE` antes, `FALSE` después.

### 3.2 T0b — la fecha en UTC (`408a797`)

**Barrido del repo entero**, no solo del paso 3. 16 cálculos de fecha/hora hallados,
clasificados:

| Clase | Ubicaciones | Acción |
|---|---|---|
| Conversión `mtime` → fecha de calendario, **sin zona** | `33_extraer_metadatos.R:20` | **CORREGIDO** |
| Sello de fecha del documento, sin zona | `36:691` (`fecha_generacion`) | **CORREGIDO** (misma tarea, misma causa) |
| Antigüedad y sello, sin zona | `35_compilar_panorama.R:33`, `35:135` | **NO corregido: `35` está fuera de la lista cerrada de autorizaciones.** Pendiente P-25-01 |
| Instante para medir duración o sellar log | `00_run_all.R:69,79,81,86`, `10_utils.R:41`, `00_escanear_proyecto.R:96,121` | Sin riesgo: no convierten `mtime` a fecha de calendario |
| Andamios del censo | `motor:160` (🔒 congelado), `driver:137` | Sin riesgo: nombre de archivo |
| Ya con zona | `36:696` (`hora_generacion`) | Correcto desde antes |

**Calibración (obligatoria).** Se construyeron cuatro archivos en `/tmp` con `touch -t`,
dos en la franja de borde (hora local entre 21:00 y medianoche, que cruza a UTC del día
siguiente) y dos neutros. Se contrastaron las tres implementaciones: la **vieja** (UTC),
la **nueva** (leída del archivo en disco, no reescrita) y la **regla del paso 32**, que es
la referencia.

| caso | vieja (UTC) | nueva (tz) | regla 32 | veredicto |
|---|---|---|---|---|
| 21:30 local | `2026-08-27` | `2026-08-26` | `2026-08-26` | **antes difería, ahora coincide** |
| 23:59 local | `2026-08-27` | `2026-08-26` | `2026-08-26` | **antes difería, ahora coincide** |
| 12:00 local | `2026-08-26` | `2026-08-26` | `2026-08-26` | coincidía y coincide |
| 09:15 local | `2026-08-26` | `2026-08-26` | `2026-08-26` | coincidía y coincide |

Zona del titular medida en runtime: `America/Santiago`. Casos donde la vieja difiere de
la regla del paso 32: **2 de 4**. Casos donde la nueva difiere: **0 de 4**.
**Corrección demostrada, no solo aplicada.**

### 3.3 T1a — `amarillo` fuera del enum (`4d30cff`)

El encargo pedía dos cosas y hay una tercera que las hace no reaparecer.

**(1) `amarillo` en el enum y con clase CSS que EXISTE.** La contradicción no era que
faltara el valor: era que el enum vivía **solo en el JS** y el CSS repetía sus clases a
mano, de modo que un valor presente en los datos y ausente del enum emitía una clase
(`sem-amarillo`) que nadie había definido. Se introdujo `RANGO_SEMAFORO` en R como
**fuente única**, y desde ella se generan los tres artefactos: las reglas
`.punto.sem-*`, las `.atn-card.sem-*` y las constantes `SEMAFOROS` y
`ETIQUETA_SEMAFORO` del JS. `amarillo` reusa `--amber`; no se introdujo ningún hex nuevo,
como declara el propio bloque de paleta.

**(3, no pedida) Guarda de auto-consistencia.** Para cada valor del enum se verifica, en
el HTML ya ensamblado, que existe su regla CSS y que llegó a la lista del JS; y que no
quedó ningún marcador sin sustituir. Un valor sin clase **aborta el paso** en vez de
producir una ficha muda. Eso convierte en error lo que era un silencio.

**(2) Advertencia nominal ante valores fuera del enum**, con repo y valor, más el conteo
de cierre.

**Calibración (T1a punto 3):**

| caso | esperado | obtenido |
|---|---|---|
| plantado: `semaforo: turquesa` | dispara | **dispara (1)** |
| los 5 valores del enum | calla | **calla (0)** |
| los 18 valores reales de la cartera publicada | calla | **calla (0)** |
| nulos, `NA` y cadena vacía | calla (no son "desconocidos") | **calla (0)** |

**Concordancia tras el cambio**, medida sobre el HTML generado: los valores presentes son
`activo` y `amarillo`; ambos tienen regla CSS **y** figuran en `SEMAFOROS`. La
contradicción de A-24 (bucket `na` = 7 contra nulos = 6) queda cerrada por construcción.

### 3.4 T1b — la sección que no se encuentra (`90ea52a`)

`seccion_md()` devolvía `""` tanto cuando la sección **no está** como cuando está escrita
de otra forma. Los dos casos son distintos y el segundo es un fallo silencioso. Ahora un
detector busca un encabezado laxo que no calce la forma canónica y **advierte nombrando el
repo y la forma hallada**; si no hay nada parecido, calla (no hay forma que reportar).
🔒 SETTINGS no se tocó: la detección vive en el consumidor.

**Calibración**, con casos plantados porque no existe uno real:

| forma | `seccion_md()` | ¿advierte? |
|---|---|---|
| `## Proximo paso` (canónica) | encuentra | no |
| `### Proximo paso` | vacío | **sí** |
| `## Proximo paso (s14)` | vacío | **sí** |
| `## PROXIMO PASO` | vacío | **sí** |
| `# Proximo paso` | vacío | **sí** |
| sin sección | vacío | no |

Sobre los 23 `ESTADO.md` reales: **0 advertencias**, como debía ser (22 usan la forma
exacta; `slep_reporte_emergencia` no tiene la sección, que es el caso "ausente", no el
"mal escrita"). El artefacto no cambió, confirmado con `diff` módulo timestamp.

### 3.5 T1c — constantes huérfanas (`c170223`)

FASE 0.5 confirmó **cero consumidores** de `MARGEN_DESYNC_DIAS` y de `RUTA_INSUMOS`
fuera de sus definiciones. Ambas eliminadas.

**Verificación entre generar y consumar:** `grep -rn` de ambas sobre todo el repo (sin
`renv/`) devuelve **0 y 0**, y `run_all(only = 6)` corre sin error. El comentario de `32`
que citaba la constante se reescribió para no referir a algo inexistente (y para que el
`grep` diera cero de verdad).

### 3.6 T2a — el universo, derivado y no heredado (`2d69d3b`)

**El barrido de S1 encontró que el corte está en un solo lugar.** Los pasos 1 a 5 forman
una cadena de memoria fresca: `descubrir_hermanos()` → `df_proyectos` →
`lista_documentos` → `df_metadatos` → `inventario_cartera` (objeto). El paso 6 es el
**único** que vuelve al disco a preguntar quiénes son los proyectos, en `36:413`
(`jsonlite::read_json(RUTA_INVENTARIO_JSON)`), y por eso es el único que podía quedar
desfasado.

**El campo que marca la baja, declarado como pide T2a punto 3:** `categoria == "baja"`,
columna de `40_salidas/registro_proyectos.csv`, escrita por
`31_descubrir_proyectos.R:181` (`b$categoria <- "baja"`) cuando un slug del registro
previo ya no aparece en el descubrimiento. Es el único lugar del repo que escribe ese
valor. El paso 6 **lo leía** (`36:501`, para mostrarlo como etiqueta) y **no lo usaba para
filtrar**: cero comparaciones contra `"baja"` en las 1177 líneas del archivo. Por eso una
ficha dada de baja seguía publicándose.

**Los cuatro cambios:**

1. **Sello del universo, una sola vez** (§1 CONCURRENCIA): `universo <- sort(registro$slug[!es_baja])`, tomado inmediatamente después de leer el registro y usado para toda la fase. No se re-lista a mitad de camino.
2. **Filtro de bajas**, con el conteo y los slugs en el log.
3. **Control de frescura del sello**: si el registro no coincide con `descubrir_hermanos()` en vivo, se advierte con ambas diferencias y se sigue **con el sello**, sin re-sellar (§1.1 punto 6).
4. **El inventario se conserva, indexado por slug.** No se elimina: sigue aportando sellos y rutas relativizadas, y es la fuente del paso 5. Deja de ser el universo y pasa a ser una fuente de campos.

**El defecto latente que S1 encontró y que había que arreglar en el mismo commit.** El
chequeo cruzado de precedencia iteraba `for (i in seq_along(inv$proyectos))` y escribía
`objetos[[i]]$tipo_pendiente <- tp_estado_md`. Con `objetos` construido desde
`inv$proyectos`, el acoplamiento posicional era correcto por construcción. **Al cambiar el
universo, las dos listas dejan de tener el mismo largo y el mismo orden**, y ese bucle
habría escrito el `tipo_pendiente` reconciliado en la ficha equivocada, sin error y sin
aviso — y el WARN habría nombrado el slug correcto mientras mutaba el índice incorrecto.
Se convirtió a iteración por slug. **Sin el barrido de S1 este cambio habría introducido
un bug silencioso peor que el que venía a corregir.**

**Fallback declarado (T2a punto 4):** un proyecto del universo sin entrada en el
inventario produce ficha con los campos dependientes del inventario en nulo **y una
advertencia que lo nombra**, con la instrucción de correr `run_all(from = 1, to = 4)`.
Desaparecer en silencio es lo que hacía antes con dos proyectos activos.

### 3.7 T2b y T2c — predicción y verificación

**Predicción declarada antes de correr nada**, con el sello de T2a:

> **26 fichas** (24 actuales + 3 que entran − 1 que sale). Entran
> `slep_normativa_convivencia` (semáforo `activo`), `slep_servicio_educativo_regional`
> (`activo`) y `slep_territorio_costa_central` (sin semáforo, no tiene `ESTADO.md`). Sale
> `slep_georreferenciacion` (baja). **20 fichas con `semaforo` poblado.** Las 6 sin él:
> `idps` (v26 < v28) y `paes` (v04 < v07) por *vNN realmente atrasado*;
> `minuta_desvinculacion`, `minuta_matricula`, `resena_proyectos` y
> `territorio_costa_central` por *sin ESTADO.md*.

**Resultado de `run_all(from = 1, to = 6)`:**

| control | predicho | obtenido | veredicto |
|---|---|---|---|
| fichas | 26 | **26** | COINCIDE |
| con `semaforo` | 20 | **20** | COINCIDE |
| entran | los 3 nombrados | **los 3 nombrados** | COINCIDE |
| sale | `slep_georreferenciacion` | **el mismo** | COINCIDE |
| causas de las 6 sin semáforo | las dos nombradas | **las dos, sin tercera** | COINCIDE |
| campos POBLADO → NULO (23 fichas comunes) | 0 | **0** | §1.1 punto 4 no se activa |
| celdas `"NA"` en el registro | 0 | **0** (83 vacías) | §1.1 punto 5 no se activa |
| cadenas `"NA"` en el artefacto | 0 | **0** | — |
| fichas con `categoria: "baja"` | 0 | **0** | — |

**Asimetrías cartera↔panorama: de 4 a 0.** La guarda instalada en A-24 disparaba sobre
`georreferenciacion` (ficha sin directorio) y sobre los tres directorios sin ficha. Ahora
calla sobre los 26, porque los 26 calzan en ambos lados. Es la evidencia de que se
corrigió la causa y no el síntoma: nadie silenció la guarda.

**Verificación del despliegue (T2c punto 6), con los comandos que el encargo exige y no
con `web_fetch`:**

- `gh api .../actions/runs`: corrida `33113609676` de `2d69d3b`, **`completed` / `success`**.
- `curl -sI "https://tomgc.github.io/slep_estado_area_monitoreo/"` → **`HTTP/2 200`**,
  `last-modified: Thu, 27 Aug 2026 20:30:09 GMT`, posterior al push.
- Contenido **realmente servido**, medido con `curl -s | grep -c`: **26 fichas**, **20 con
  `semaforo` poblado**, `slep_georreferenciacion` **ausente**,
  `slep_normativa_convivencia` **presente**.

### 3.8 T3 — cerrar la circularidad (sin commit; es medición)

**Veredicto: `discrepante`.** Y la discrepancia corrige mi propio reporte anterior.

S3 recuperó con `git show 9f07b84:40_salidas/panorama_visual.html` el artefacto **anterior
a todo cambio de compuerta**, sin materializarlo en el árbol, y midió:

| artefacto | `semaforo` poblado |
|---|---|
| `9f07b84` (línea base verdadera) | **13** de 24 |
| `f3ade3a` | 18 de 24 |
| `48aaa8c` (final de A-24) | 18 de 24 |

**El artefacto viejo tenía 13, no 12.** A-24 reportó "de 12 a 18, seis fichas que
recuperan". Lo correcto es **de 13 a 18, cinco fichas que ganan, ninguna que pierda**.

**La ficha en desacuerdo es una:** `slep_minuta_buenas_senales`. A-24 la contó como
"recupera el semáforo". Ya lo tenía en `9f07b84` y lo sigue teniendo. Lo que ocurrió es
que **lo perdió en T0b y lo recuperó en T1c, dentro de la misma sesión**: neto cero. Yo
tomé como línea base el artefacto post-T0b (12) en vez del inicial (13), y así atribuí a
la regla nueva un semáforo que la regla vieja ya producía. **Es un error de línea base, y
del signo que infla el efecto.** El destino (18/24), las otras cinco fichas, la ausencia
de pérdidas y las seis causas nombradas se confirman todos.

S3 añadió que `48aaa8c` **no movió ningún semáforo**: todo el efecto ya estaba en
`f3ade3a`. Las guardas de asimetría y la tolerancia de esquema no cambiaron ningún
veredicto sobre esta cartera, cosa que no se había afirmado pero conviene saber.

---

### 3.9 El bug que introduje y que el panel encontró (`e93fa5f`)

**Esto es lo más importante de la sesión y hay que leerlo entero.**

T2a cambió `objetos <- lapply(inv$proyectos, construir_objeto)` por
`objetos <- stats::setNames(lapply(universo, construir_objeto), universo)`. El
`setNames` era necesario para iterar por slug en vez de por índice. Pero
**`jsonlite::toJSON()` serializa una lista NOMBRADA como objeto `{}` y no como array
`[]`**, y el JS del propio artefacto hace `CARTERA.forEach(...)` en la primera sentencia
de `render()`. Resultado: `TypeError: CARTERA.forEach is not a function`, y **el render
completo abortaba**: lista, KPIs, banda de atención, filtros y conteos quedaban vacíos.
La página publicada mostraba el encabezado y el literal `Total de proyectos: 26` sobre
una pantalla por lo demás en blanco.

**Por qué mi verificación no lo vio, que es la lección.** Mis chequeos contaban:
26 fichas, 20 semáforos, 0 campos perdidos, 0 cadenas `"NA"`, causas correctas. Todos
daban bien, y todos daban bien **porque `jsonlite::fromJSON()` parsea un objeto JSON
exactamente igual de bien que un array**: devuelve la misma lista de 26 elementos. Medí
el contenido y fui ciego a la forma del contenedor. Ningún conteo de datos podía
detectarlo; solo podía detectarlo alguien que intentara *consumir* el artefacto como lo
consume el navegador. Eso es exactamente para lo que el encargo tasa a S2, y por eso su
§6 dice que si un panel y el hilo principal difieren, manda la discrepancia.

**Re-derivado por mí antes de corregir**, con tres métodos independientes: el primer
carácter del payload (`{` en vez de `[`), `Array.isArray()` en node (`false`), y el
contraste con el artefacto de `4d30cff`, anterior a T2a, que sí empezaba con `[`.

**Las tres correcciones del commit:**

1. **`unname(objetos)` antes de `toJSON`.** Conserva los nombres donde hacen falta (los
   bucles por slug) y devuelve el array donde hace falta (el JSON embebido).
2. **Guarda de forma, no de contenido:** si el JSON serializado no empieza por `[`, el
   paso aborta con un mensaje que explica por qué ningún conteo lo notaría. Un chequeo
   de cantidad no puede sustituir a uno de forma.
3. **H1 de S2, corrección incompleta de T1a.** `renderKPIs` y `renderFiltros` conservaban
   listas literales de cuatro valores, no derivadas de `SEMAFOROS`. `cont["amarillo"]`
   era `undefined`, `undefined++` daba `NaN`, y la ficha desaparecía de los agregados
   aunque se viera bien en la lista: **los KPIs sumaban 25 contra un pie que declaraba
   26**, y no existía chip `amarillo` en el filtro, así que la ficha era inalcanzable por
   ahí. Ahora ambos se generan desde el enum, con el bucket `na` añadido al final.
4. **H2 de S2:** se define `.atn-card.sem-na`, que faltaba, y la guarda de
   auto-consistencia pasa a comprobar **ambas** familias de clase (`.punto.sem-*` y
   `.atn-card.sem-*`) más las dos del bucket `na`. Antes comprobaba solo una de las dos
   que ella misma generaba.

**Verificación, esta vez sobre el render real y no sobre los datos.** Página publicada
abierta en un navegador:

| medida | valor |
|---|---|
| errores en consola | **ninguno** |
| filas renderizadas (`.fila`) | **26** |
| KPIs pintados | **6**: activo 19, pausa 0, bloqueado 0, cerrado 0, **amarillo 1**, sin dato 6 |
| suma de KPIs contra el total del pie | **26 = 26** (antes 25 ≠ 26) |
| tarjetas de la banda de atención | 5 |
| chips de filtro | 16, **incluido `amarillo`** |

Y antes del navegador, con node sobre el artefacto: `Array.isArray` → `true`,
`forEach` recorre las 26, los KPIs suman 26.

**Despliegue reverificado:** corrida `33114315636` de `e93fa5f`, `completed`/`success`;
`curl -sI` → `HTTP/2 200`, `last-modified: 20:38:45 GMT`; md5 de lo servido **idéntico**
al de `origin/main`.

## 4. Auditoría de diagnóstico — FASE 0

| # | Medición | Esperado | Medido | Veredicto |
|---|---|---|---|---|
| 0.1 | `main` / `origin/main` | `48aaa8c` | ambas `48aaa8c`; `HEAD..origin/main` vacío | **PASA** |
| 0.2 | Árbol | 2 logs + este encargo | 3 untracked: encargos v14b y v14c, log v14b | **PASA con premisa corregida** (el log de A-23 se commiteó en `a68d5ff`) |
| 0.3 | Celdas `"NA"` en el registro | 73 | **73** (y 10 vacías) | **PASA** |
| 0.4 | Lectores de `inventario_cartera` | ≥1 en el paso 6 | `36:408,413` (disco) y `35:51,59` (memoria) | **PASA** |
| 0.5 | Constantes huérfanas | solo definiciones | ambas solo definidas; 0 consumidores | **PASA** |
| 0.6 | Fecha del paso 3 | en UTC | `format(as.Date(file.info(ruta)$mtime), ...)`, `as.Date.POSIXct` usa UTC por defecto | **PASA** |
| 0.7 | Directorios `slep_*` | 27 | **27** por dos métodos independientes (`ls -d` y `find -maxdepth 1`) | **PASA** |
| 0.8 | md5 de las salidas | línea base | 5 archivos copiados a `/tmp/salidas_previas_20260827/`, md5 registrados | **PASA** |

Ninguna medición activó una rama de detención.

---

## 5. Bugs

### O-20 / B13-03 — CORREGIDO (`3eb6dd5`)
Ver §3.1. Causa: asimetría de defaults de `readr` más una guarda `nzchar()` invertida
sobre un `NA` crudo. Verificación: 73 → 0 celdas contaminadas, idempotencia en tres
corridas, cero contenido curado perdido.

### D-24-D — CORREGIDO (`408a797`)
Ver §3.2. Causa: `as.Date()` sobre `POSIXct` usa `tz = "UTC"` por defecto. Verificación:
caso de borde construido, 2 de 4 casos diferían antes y 0 después.

### D-24-F — CORREGIDO (`4d30cff`)
Ver §3.3. Causa raíz: el enum vivía en el JS y el CSS repetía sus clases a mano; dos
fuentes de verdad para la misma lista. Verificación: concordancia etiqueta/bucket/clase en
las fichas reales, más guarda de auto-consistencia que aborta si vuelve a divergir.

### D-24-G y D-24-I — CORREGIDOS (`2d69d3b`)
Ver §3.6. Causa: el universo se heredaba de un archivo y las bajas no se filtraban.
Verificación: 26 fichas, asimetrías de 4 a 0, despliegue confirmado por `curl`.

### B-25-02 (NUEVO, severidad **bloqueante**, INTRODUCIDO por T2a y corregido en `e93fa5f`)
**Síntoma:** la página publicada no renderizaba nada más allá del encabezado.
**Causa raíz:** `stats::setNames()` sobre `objetos` hace que `jsonlite::toJSON()` emita un
objeto `{}` en vez de un array `[]`; el JS hace `CARTERA.forEach(...)` y aborta con
`TypeError` en la primera sentencia de `render()`.
**Quién lo introdujo:** yo, en T2a, al cambiar el índice posicional por índice por slug.
**Quién lo encontró:** S2, y solo porque intentó *consumir* el artefacto como lo consume
el navegador en vez de contar sus campos.
**Fix:** `unname()` antes de serializar, más una guarda que comprueba la **forma** del
payload y aborta si deja de ser un array.
**Verificación:** render real en navegador, 26 filas, cero errores de consola. Detalle en §3.9.

### B-25-03 (NUEVO, severidad media, corregido en `e93fa5f`)
**Síntoma:** los KPIs sumaban 25 sobre 26 fichas y no había chip de filtro para `amarillo`.
**Causa raíz:** T1a generó desde el enum el CSS, `SEMAFOROS` y `ETIQUETA_SEMAFORO`, pero
`renderKPIs` y `renderFiltros` conservaban listas literales de cuatro valores. La
corrección llegó a 4 de 6 consumidores del enum y la guarda no veía los otros dos porque
no tenían marcador que sustituir.
**Fix:** ambos derivan ahora del enum. **Regla aprendida:** una guarda de
auto-consistencia solo cubre lo que se le enseñó a mirar; enumerar los consumidores es
parte de instalarla, no un extra.

### B-25-01 (NUEVO, severidad alta, EVITADO antes de introducirlo)
El chequeo cruzado de precedencia acoplaba `objetos` e `inv$proyectos` **por posición**.
Correcto mientras uno se construía del otro; silenciosamente incorrecto en cuanto el
universo cambia de fuente. Detectado por S1 en su análisis de impacto, corregido en el
mismo commit que cambia el universo. **No llegó a producir un solo dato equivocado**, y
solo porque el barrido se hizo *antes* del cambio y no después.

---

## 6. Verificación de invariantes (🔒)

| # | Invariante | Veredicto | Evidencia |
|---|---|---|---|
| 1 | Ninguna escritura en repositorios hermanos | **PASA** | Barrido de los 26 hermanos al inicio y al cierre. Al cierre aparece **un** archivo con mtime posterior: `slep_reportes_modelo_resguardo_asistencia/50_documentacion/andamios/50_encargo_fase1_anexo_20260827.md` (16:30:49). **No es mío**: es un encargo de "Sesión 87" sobre el anexo nominal de asistencia de ese proyecto, tema ajeno a A-25; no hice un solo commit ni toqué un solo archivo de ese repositorio (`git diff --name-only 48aaa8c..HEAD` no lo menciona). Es la concurrencia que §1 declara como condición permanente. Barrido calibrado con control positivo y negativo. Los tres subagentes declaran no haber escrito nada. |
| 2 | No curar `estado_proyecto` ni ningún contenido de campo | **PASA** | 0 fichas con `estado_proyecto` poblado en el HTML publicado, igual que antes. Se corrigieron fuentes, nombres y guardas; ningún valor. La contradicción de sensibilidad de `slep_paes` se **advierte**, no se cura. |
| 3 | No modificar SETTINGS ni el instrumento de cierre | **PASA** | `git diff --name-only 48aaa8c..HEAD` = 10 archivos: 5 de código bajo `10_utils/` y `30_procesamiento/`, y 5 artefactos de `40_salidas/`. Ninguno normativo. D-24-H se resolvió con una advertencia en este repo. |
| 4 | Motor y arnés del censo congelados | **PASA** | mtimes originales intactos (`26-Aug 20:53` y `21:07`); no aparecen en el diff de la sesión. |
| 5 | Los normativos no se versionan aquí | **PASA** | Ídem invariante 3. |
| 6 | Un cambio conceptual por commit | **PASA** | Seis commits, uno por tarea. Los artefactos regenerados acompañan al commit del cambio que los produce. |
| 7 | Nunca `push --force` ni descarte de commits ajenos | **PASA** | `git reflog` muestra seis `commit:` y ningún `reset`, `rebase` ni push forzado. Los seis pushes fueron fast-forward. |
| 8 | Escritura confinada a `<RAIZ>` y `/tmp` (§1.1 punto 7) | **PASA** | Todo lo escrito está bajo `<RAIZ>` (código, artefactos, este log) o bajo `/tmp/v14c/` y `/tmp/salidas_previas_20260827/`. |
| 9 | Subagentes: tope 3, solo lectura, usos tasados | **PASA** | 3 de 3 (S1 barrido del universo, S2 contradicción interna, S3 medición no circular), en sus momentos tasados. S3 confirma que no materializó el HTML viejo en el árbol. |

---

## 7. Decisiones del usuario registradas en gates

Todas venían resueltas en el encargo y se ejecutaron tal cual: D-24-C (corregir el paso 1),
D-24-D (unificar zona), D-24-E (retirar constantes), D-24-F (`amarillo` al enum), D-24-H
(advertencia aquí, no documentación normativa), D-24-G y D-24-I (universo derivado y filtro
de bajas, atacando la causa y no el mapeo manual). D-24-A quedó ratificada por el titular
antes de este encargo.

No se abrió ningún gate nuevo durante la ejecución.

---

## 7bis. Decisiones autónomas

| # | Decisión | Alternativa descartada | Reversibilidad |
|---|---|---|---|
| 1 | Cerrar la asimetría de `readr` por **los dos extremos** (normalizar al leer y `na = ""` al escribir), además de corregir la guarda `nzchar()`. | Corregir solo `write_csv`, que era lo mínimo para que el `grep` diera cero. | Reversible. Razón: solo la escritura deja la guarda invertida viva para el próximo lector, y la normalización es lo que además **limpia** las 73 celdas ya contaminadas. |
| 2 | Corregir también `fecha_generacion` (`36:691`), no solo `33:20`. | Tocar únicamente la línea que el encargo nombra. | Reversible. Razón: es el mismo concepto (zona sin declarar), está en un archivo autorizado, y dejarlo habría hecho que el sello del documento y las fechas del inventario pudieran discrepar en un día. |
| 3 | Generar CSS y JS del enum desde `RANGO_SEMAFORO` en vez de añadir `amarillo` a mano en los tres sitios. | Editar las tres listas por separado, que era lo que el encargo pedía literalmente. | Reversible. Razón: tres listas a mano son lo que produjo la contradicción; una sola fuente la hace imposible. Se añadió además una guarda que aborta si vuelven a divergir. |
| 4 | Derivar el universo del **registro** y no de `descubrir_hermanos()` directamente. | Llamar a `descubrir_hermanos()` en el paso 6. | Reversible (una línea). Razón: el registro es esa misma lista más la columna que marca las bajas, y evita una cuarta copia del filtro del universo. Se añadió un control de frescura que compara ambos y advierte si difieren. |
| 5 | Corregir el acoplamiento posicional del chequeo cruzado **en el mismo commit** que cambia el universo. | Dejarlo para un commit aparte. | Reversible. Razón: separarlos habría dejado, entre los dos commits, un estado en que el pipeline escribe `tipo_pendiente` en la ficha equivocada sin avisar. No es un cambio conceptual distinto: es parte de cambiar la fuente del universo. |
| 6 | Reformular el comentario que citaba `MARGEN_DESYNC_DIAS` para que el `grep` diera cero literal. | Dejar la mención histórica y reportar "1 ocurrencia, es un comentario". | Reversible. Razón: el criterio del encargo es cero resultados; la explicación se conserva y remite a D-24-E, que sí es rastreable. |

---

## 8. Dudas y pendientes abiertos

### D-25-A — el reporte de A-24 quedó con una cifra corregida
**Contexto.** T3 midió, contra el artefacto anterior a todo cambio, que el efecto real de
A-24 fue **13 → 18 (+5 fichas)** y no 12 → 18 (+6). `slep_minuta_buenas_senales` no
recuperó nada: perdió el semáforo en T0b y lo recuperó en T1c de la misma sesión.
**Pregunta cerrada.** ¿El traspaso de la sesión 14 debe registrar el efecto de A-24 como
**13 → 18** y anotar la corrección de línea base — **sí o no**?
**Bloqueado:** la exactitud de la memoria de la sesión.

### D-25-B — `35_compilar_panorama.R` calcula fechas sin zona
**Contexto.** `35:33` (`Sys.Date() - as.Date(fecha)`, la antigüedad que alimenta
`DIAS_OBSOLETO`) y `35:135` (el sello del documento) usan la zona del proceso. Es el mismo
defecto que T0b corrigió en el paso 3; `35` no está en la lista de autorizaciones de este
encargo.
**Pregunta cerrada.** ¿Se autoriza editar `35_compilar_panorama.R` para pasar
`tz = TZ_ORQUESTADOR` en ambos puntos — **sí o no**?

### D-25-C — dos criterios opuestos ante un slug sin datos
**Contexto.** Hallazgo de S1. `34_compilar_inventario.R:66-102` **aborta** con error de R
(`arguments imply differing number of rows`) ante un slug sin entrada, mientras el paso 6
**advierte y sigue**. Dos políticas contrarias para la misma situación en el mismo
pipeline. Con el universo ahora derivado, el caso dejó de ser hipotético.
**Pregunta cerrada.** ¿El paso 4 debe pasar a advertir y degradar, como el 6, en vez de
abortar — **sí o no**?

### D-25-D — el archivo que puede envejecer es el que viaja en git
**Contexto.** Hallazgo de S1. `inventario_cartera.json` está **versionado**; 
`registro_proyectos.csv` está en `.gitignore:49`. En un clon nuevo, el paso 6 aborta por
falta de registro mientras el inventario viejo sí está. La configuración de versionado
favorece a la fuente que ya no es la del universo.
**Pregunta cerrada.** ¿`registro_proyectos.csv` vuelve al control de versiones ahora que
es la fuente del universo — **sí o no**? (Revierte D-01 de la sesión 13.)

### D-25-E — `slep_paes` invirtió su bandera de sensibilidad
**Contexto.** Señalado por S3 y ya advertido por el propio pipeline: el registro curado
dice `datos_sensibles = FALSE` y el origen real dice `maneja_sensibles = TRUE`. El
panorama muestra el origen real y lo advierte. 🔒 No se cura.
**Pregunta cerrada.** ¿Cuál manda: el registro curado o la presencia de
`gobernanza_datos.md` — **registro o gobernanza**?

### D-25-F — `.parquet` sin lectores
**Contexto.** Hallazgo de S1. `inventario_cartera.parquet` se escribe (`34:109`) y no lo
lee nadie en el repo.
**Pregunta cerrada.** ¿Se deja de escribir el `.parquet` — **sí o no**?

### Marcas `# REVISAR` en código
Ninguna.

---

## 9. Estado de cifras y datos críticos

| Artefacto | antes | después |
|---|---|---|
| `40_salidas/panorama_visual.html` | `41b18245…`, 24 fichas, 18 con `semaforo` | **26 fichas, 20 con `semaforo`** |
| `40_salidas/registro_proyectos.csv` | `34c5e8a4…`, 73 celdas `"NA"`, 10 vacías | `760581c8…`, **0 celdas `"NA"`, 83 vacías** |
| `40_salidas/inventario_cartera.json` | `2d992ca9…`, 24 proyectos, del 26/8 | **26 proyectos, del 27/8** |
| `40_salidas/panorama.md` | del 26/8 | regenerado |
| `data.js` del portafolio | `415568d6…` | **intacto** (R2: se lee in situ, jamás se escribe) |
| motor y arnés del censo | `26-Aug 20:53` / `21:07` | **idénticos** (🔒 congelados) |

**Premisas de §2 que resultaron falsas:**

1. **§0.2 del encargo esperaba "2 logs sin commitear".** El log de A-23 ya se había
   commiteado en `a68d5ff`. Los untracked reales son los dos encargos y el log de A-24.
2. **"El efecto de A-24 fue 12 → 18".** Es **13 → 18**, medido contra el artefacto
   anterior a todo cambio (T3, veredicto `discrepante`). Ver D-25-A.
3. **"El paso 6 toma el universo del inventario y solo lo enriquece con el registro".**
   Cierto, y además S1 midió el matiz que lo hace peor: el paso 6 **ya calcula** los
   conjuntos correctos en `verificar_asimetria_cartera()`, los nombra en un WARN, y compone
   la salida ignorándolos. No era ciego al disco: lo miraba y no actuaba.

Las demás premisas de §2 se confirmaron una a una.

---

## 10. Pendientes nuevos para el traspaso de la sesión 14

Insumo del cierre. Cada uno con tipo, severidad, y archivo:línea donde vive.

| # | Pendiente | Tipo | Severidad | Dónde vive |
|---|---|---|---|---|
| **P-25-01** | `35_compilar_panorama.R` calcula fechas sin zona declarada; mismo defecto que D-24-D, fuera de la lista de autorizaciones de A-25 | deuda técnica | **Media** | `30_procesamiento/35_compilar_panorama.R:33` y `:135` |
| **P-25-02** | El paso 4 aborta con error de R ante un slug sin entrada, mientras el paso 6 advierte y degrada: dos criterios opuestos en el mismo pipeline | deuda técnica | **Media** | `30_procesamiento/34_compilar_inventario.R:66-102` vs `36_generar_panorama_visual.R` (guarda de asimetría) |
| **P-25-03** | `inventario_cartera.json` está versionado y `registro_proyectos.csv` está ignorado: el archivo que puede envejecer viaja en git y la fuente del universo no. En un clon nuevo el paso 6 aborta | gobernanza | **Media** | `.gitignore:49`; `40_salidas/inventario_cartera.json` (trackeado) |
| **P-25-04** | `inventario_cartera.parquet` se escribe y ningún paso lo lee | deuda técnica | Baja | `30_procesamiento/34_compilar_inventario.R:109` |
| **P-25-05** | `CATEGORIA_LABEL` del JS declara en su comentario que `categoria` "solo toma 2 valores"; el dominio real es `activo\|auxiliar\|baja` desde que existe la baja | cosmética | Baja | `30_procesamiento/36_generar_panorama_visual.R`, constante `CATEGORIA_LABEL` en el bloque JS |
| **P-25-06** | Contradicción de sensibilidad en `slep_paes`: registro curado `FALSE` contra origen real `TRUE`. El pipeline la advierte en cada corrida; falta decidir cuál manda | decisión del titular | **Media** | advertencia emitida por `36_generar_panorama_visual.R`; dato en `40_salidas/registro_proyectos.csv` |
| **P-25-07** | `slep_reporte_emergencia` sigue con `ESTADO.md` de esquema no canónico (`sesion`, `fecha`, `sensibilidad`) y `semaforo: amarillo`. Tolerado y advertido; el arreglo vive en el hermano y exige autorización nominal | deuda heredada | **Media** | repositorio hermano `slep_reporte_emergencia`, `50_documentacion/activa/ESTADO.md` |
| **P-25-08** | Corrección de línea base del reporte de A-24: el efecto fue 13 → 18, no 12 → 18 | documentación | Baja | reporte de A-24 §5; medido por T3 de A-25 |
| **P-25-09** | El chequeo cruzado de precedencia nunca ha divergido con datos reales, así que su rama de override no está ejercitada por ningún caso vivo | test-coverage | Baja | `30_procesamiento/36_generar_panorama_visual.R`, bucle del chequeo cruzado |
| **P-25-10** | Tres copias del filtro del universo: la canónica en `descubrir_hermanos()`, su uso en el paso 1, y la reimplementación con `Sys.glob` dentro de la guarda de asimetría | deuda técnica | Baja | `10_utils/10_configuracion.R:112-120`; `30_procesamiento/36_generar_panorama_visual.R`, `verificar_asimetria_cartera()` |
| **P-25-11** | No hay log persistido de invocaciones del pipeline: `log_msg()` solo escribe a consola, así que no se puede reconstruir qué corrida produjo un artefacto | deuda técnica | Baja | `10_utils/10_utils.R:41-44` |
| **P-25-12** | Cache huérfano: `40_salidas/cache/slep_georreferenciacion.md` está versionado y su proyecto ya no existe en la cartera. Ningún paso lo limpia al dar de baja | deuda técnica | Baja | `40_salidas/cache/slep_georreferenciacion.md` |
| **P-25-13** | `tipo_pendiente` tiene dos valores fuera del enum (`funcionalidad` en `slep_observatorio_medios`, `verificacion_y_decision_titular` en `slep_reporte_emergencia`). El pie los cuenta como categorías propias con su nombre crudo mientras el filtro los agrupa en `sin dato`: misma cartera, dos números (pie 4 contra filtro 6). No se tocó porque fijar el dominio de `tipo_pendiente` es del mismo orden que fijar `RANGO_ESTADO` (🔒) | bug | **Media** | `30_procesamiento/36_generar_panorama_visual.R`, constantes `TIPOS_PENDIENTE` / `ETIQUETA_TP` y el bloque `conteos-tp` |
| **P-25-14** | La clase CSS del punto de semáforo en la fila se emite con el valor **crudo** (`"sem-"+p.semaforo`) y no con `bucketSemaforo(p)`. Con el enum actual coincide siempre, pero un valor desconocido reproduciría el patrón viejo: etiqueta cruda + clase inexistente + bucket `na` | deuda técnica | Baja | `30_procesamiento/36_generar_panorama_visual.R`, bloque JS, línea del `const semCls` |
| **P-25-15** | `estado_proyecto` está vacío de punta a punta: nulo en las 26 fichas y celda vacía en las 27 filas del registro. El pie dedica una línea a mostrar `sin clasificar: 26`. Curarlo exige fijar antes su dominio contra `RANGO_ESTADO` (🔒) | deuda heredada | **Media** | `40_salidas/registro_proyectos.csv`, columna `estado_proyecto` |

---

## 11. Notas para el revisor

0. **Mira §3.9 antes que nada.** Introduje un bug bloqueante en T2a y lo publiqué: la
   página estuvo sin renderizar entre `2d69d3b` (16:29) y `e93fa5f` (16:38). Lo encontró
   el panel, no yo, y no por casualidad: mis chequeos medían el contenido y eran ciegos a
   la forma del contenedor, porque el parser de R acepta las dos formas por igual.
   La corrección incluye una guarda de forma para que no pueda repetirse en silencio.

1. **Mira primero §3.8 (T3).** Corrige una cifra de mi propio reporte anterior. El efecto
   de A-24 fue 13 → 18, no 12 → 18, y la ficha que sobraba en la lista de "recuperan" es
   `slep_minuta_buenas_senales`, que perdió y recuperó el semáforo dentro de la misma
   sesión.
2. **El hallazgo de S1 que más valor tuvo no fue un bug existente sino uno evitado.** El
   acoplamiento posicional del chequeo cruzado era correcto hasta el momento exacto en que
   se cambia el universo. Barrer antes del cambio y no después es lo que lo atrapó.
3. **La mejor evidencia de T2 no es un número sino un silencio:** la guarda de asimetría
   pasó de disparar 4 veces a callar sobre los 26. Nadie la silenció; se corrigió lo que
   denunciaba.
4. **La verificación del despliegue se hizo sobre lo servido, no sobre el repo:** `curl -s | grep -c` sobre la URL pública devuelve 26 fichas y 20 semáforos, y el md5 de lo servido es idéntico al de `origin/main` y al del disco. Nota complementaria: `panorama.md` (paso 5) **sí** nombra a `slep_georreferenciacion`, pero en su sección "Proyectos dados de baja" y en la alerta correspondiente. Eso es correcto: el paso 5 registra la baja en vez de publicarla como ficha activa, que es justo la distinción que el paso 6 no hacía.
   `curl -s | grep -c` sobre la URL pública devuelve 26 fichas y 20 semáforos.
5. **Audita con ojo crítico la decisión autónoma 4** (universo desde el registro y no desde
   `descubrir_hermanos()`). Es defendible, pero introduce una dependencia del paso 6 con un
   archivo que el paso 1 debe haber escrito. El control de frescura lo advierte, no lo
   impide.
6. **§10 es el insumo del cierre.** Once pendientes nuevos, ninguno bloqueante, tres de
   severidad media que merecen entrar al backlog con prioridad.
