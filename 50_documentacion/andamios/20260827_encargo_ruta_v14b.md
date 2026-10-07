# Encargo A-24 — O-38 por su causa real, tras la congelación de A-23

> Encargo autónomo dirigido por meta (`encargo_autonomo_claude_code_v1.md` v1.3).
> **Meta:** reparar el resolver de traspasos que hace inmedible la sincronía, unificar
> las dos semánticas de desync que hoy conviven, migrar la detección a `vNN`, instalar
> el contrato con la cartera, y cerrar tres deudas baratas ya decididas.
>
> **Este encargo sustituye a T1 y T2 de A-23**, que quedaron congeladas con razón. Lo
> que cambia: el predicado central se reformula, el criterio de éxito deja de ser un
> número declarado de antemano, y **B-14-01 pasa a ser la primera tarea**, porque
> mientras `resolver_traspaso()` devuelva `NA` la sincronía no se mide sino que se
> supone.

---

## 1. Encabezado de contrato

**Modo y disciplina.** Modo autónomo, secuencial, todo en este turno.

**Subagentes: tope duro 3**, todos de solo lectura, usos tasados en §6. Ningún
subagente escribe, commitea ni modifica el árbol.

**ENTORNO.** Filesystem local del titular vía Claude Code, macOS. El shell interactivo
**es zsh**: todo script corre bajo `bash -c` explícito o con shebang
`#!/usr/bin/env bash`. Toda URL con `?` entre comillas dobles.

**POSICIÓN.** Toda ruta completa desde
`<RAIZ> = /Users/tomgc/Projects/slep_estado_proyectos_monitoreo`. Ningún comando asume
`cd` previo. FASE 0 sincroniza con `git fetch` antes de operar contra el remoto.

**INSUMOS.** Todos en el filesystem local, ninguno se pasa aparte.

| Insumo | Ruta | Marcador |
|---|---|---|
| Localizador | `<RAIZ>/30_procesamiento/32_localizar_documentos.R` | (fuente: A-23, regla evaluada líneas 1-204) |
| Paso 6 | `<RAIZ>/30_procesamiento/36_generar_panorama_visual.R` | (fuente: A-23, líneas 329/332/348-353/359/362/461/479/489 confirmadas exactas) |
| Configuración | `<RAIZ>/10_utils/10_configuracion.R` | (fuente: A-23 §7) |
| Log de A-23 | `<RAIZ>/50_documentacion/andamios/logs/20260827_ruta_v14_log.md` | (fuente: A-23 §9, 549 líneas, sin commitear) |
| Ignore | `<RAIZ>/.gitignore` | (fuente: `traspaso_cierre_v13.md` §7, línea 17) |

### 1.1 Regla de detención (condiciones medibles)

1. `git -C "<RAIZ>" log --oneline HEAD..origin/main` devuelve commits → otra estación
   escribió: **detén la sesión entera**, no hagas `pull` ni `merge`.
2. `git -C "<RAIZ>" status --porcelain` devuelve algo distinto del log de A-23 sin
   commitear y del archivo de este encargo → congela T0, reporta literal.
3. **T1a, condición central.** Tras reparar el resolver, si el conjunto de fichas que
   pierden `semaforo` **no** es idéntico al conjunto de fichas *con `semaforo` en
   origen* que la regla marca desincronizadas → congela T1, reporta ambos conjuntos y
   su diferencia simétrica, **no toques la regla de sincronía**. No reformules el
   predicado por segunda vez: dos reformulaciones seguidas son ajuste a los datos.
4. **T1c.** El conteo de fichas con `semaforo` poblado tras regenerar difiere del
   **conteo predicho en T1b** → congela T1, revierte con `git revert` (nunca `reset`),
   reporta ambos números y el diff por ficha.
5. Cualquier campo hoy poblado en cualquier ficha pasa a nulo tras un cambio → revierte
   con `git revert` y congela esa tarea.
6. El regex reparado de T0a matchea algún archivo que **no** sea un traspaso (medido
   sobre los 27 hermanos) → congela T0a, no commitees, reporta los falsos positivos.
7. Cualquier escritura fuera de `<RAIZ>` y de `/tmp/` → **prohibida**. Si el diseño la
   exige, congela esa tarea y reporta.
8. Tres intentos de corrección fallidos en la misma tarea, cada uno destapando un
   problema nuevo en otro lugar → **no intentes un cuarto**: detente y reporta "la
   arquitectura puede estar mal" con la evidencia de los tres.
9. **Cláusula residual.** Cualquier estado, conteo o resultado no enumerado aquí →
   congela ESA tarea, regístrala como duda (§4.8 del contrato) y sigue con la próxima
   tarea independiente.

### 1.2 Autorizaciones explícitas (lista cerrada)

- `git -C "<RAIZ>" fetch --all --prune`; `gh pr view`, `gh pr list`, `gh api "..."`.
- Edición de `<RAIZ>/30_procesamiento/32_localizar_documentos.R`,
  `<RAIZ>/30_procesamiento/36_generar_panorama_visual.R` y
  `<RAIZ>/10_utils/10_configuracion.R`.
- Edición de `<RAIZ>/.gitignore` **limitada a la línea 17** (`_archivo/`).
- `git add` de los archivos hoy bajo `<RAIZ>/_archivo/` y del log de A-23.
- Creación de `<RAIZ>/50_documentacion/andamios/20260827_censo_backlogs_driver.R`.
- **Ejecución del pipeline:** `run_all(only = 1)` y `run_all(only = 6)`. Declarado:
  `only = 1` **no es de solo lectura**, escribe `40_salidas/registro_proyectos.csv`.
  Antes de correrlo, copia el vigente a `/tmp/registro_previo_20260827.csv` y contrasta
  md5 después.
- Un commit atómico por tarea, y push tras cada uno.
- Escritura de logs y andamios bajo `<RAIZ>/50_documentacion/andamios/`.
- Copias de trabajo bajo `/tmp/`.
- `git revert` (si se activan las condiciones 4 o 5).

**Nada más.** Sin `rm` fuera de `/tmp`, sin `reset`, sin `push --force`, sin
`checkout --` sobre archivos de trabajo, sin crear ramas, **sin escritura alguna en
repositorios hermanos**, sin tocar normativos, sin tocar el instrumento de cierre, sin
editar el motor ni el arnés del censo.

---

## 2. Estado de partida (premisas marcadas)

Todas provienen del reporte y el log de A-23, corrido en el turno anterior sobre este
mismo entorno.

- `main` = `origin/main` = `9f07b84`, candado abierto: `sesion_abierta: true`,
  `cierre_incompleto: no`, `sesion_actual: v13` y `commit_cierre: 88394ad` intactos
  (fuente: A-23 §1).
- PR #4 mergeado (`6e26006`); gatillo 4bis apagado, `50_ordenacion_repositorio.md`
  presente en `main` con 87 líneas (fuente: A-23 §1, re-derivado con `git show`).
- El panorama tiene 24 fichas: 13 con `semaforo`, 11 nulos. **Solo 20 tienen `semaforo`
  en origen** (fuente: A-23 §2 y §3, `awk` sobre el HTML).
- A (pierden `semaforo`) = 7; B (desincronizados) = 11; **A ⊂ B estrictamente**, y
  B \ A son los 4 sin `ESTADO.md` (`georreferenciacion`, `minuta_desvinculacion`,
  `minuta_matricula`, `resena_proyectos`) (fuente: A-23 §2, confirmado por el panel S2
  sin discrepancia).
- `slep_idps` (`v26` < `v28`) y `slep_paes` (`v04` < `v07`) están **realmente**
  atrasados en `vNN`: la regla nueva debe seguir marcándolos (fuente: A-23 §3).
- **B-14-01 (alta):** `PATRON_TRASPASO` está anclado con `$` tras el correlativo, así
  que 0 de los 11 traspasos de `slep_minuta_buenas_senales` matchean (llevan sufijo de
  slug); `resolver_traspaso()` devuelve `NA`, `resolver_estado()` no evalúa la
  comparación y `sincronizado` queda `TRUE` **por defecto, sin comparar nada**. Afecta
  por igual a `mtime` y a `vNN` (fuente: A-23 §9).
- **B-14-02 (media):** el `ESTADO.md` de `slep_reporte_emergencia` usa `sesion:`,
  `fecha:` y `sensibilidad:` en vez de las claves canónicas; único de los 23 así
  (fuente: A-23 §9).
- **B-14-03 (heredado):** `36_generar_panorama_visual.R:348-353` tiene una **segunda
  copia** de la lógica de desync; cambiar el 32 sin tocarla deja dos semánticas
  conviviendo (fuente: A-23 §9).
- `datos_sensibles` en 0 de 23 `ESTADO.md`; `maneja_sensibles` en 22 (fuente: A-23 §5).
- Asimetrías con la cartera, exactamente 4: `georreferenciacion` ficha sin directorio;
  `normativa_convivencia` y `servicio_educativo_regional` directorio con `ESTADO.md` y
  sin ficha, ambos `semaforo: activo`; `territorio_costa_central` directorio sin ficha y
  sin `ESTADO.md` (fuente: A-23 §5).
- La regla vigente usa `mtime` con `MARGEN_DESYNC_DIAS = 1L` (fuente: A-23 §7).
- El censo quedó resuelto a favor del supuesto: `detecta`, arnés 6/6 (fuente: A-23 §6).
- **Hay otra sesión del titular corriendo en paralelo sobre la cartera** (panel A3 sobre
  `slep_territorio_costa_central`, escribiendo en `slep_servicio_educativo_regional`)
  (fuente: A-23 §9). La concurrencia es condición permanente, no anomalía: **cualquier
  `git status` de un hermano puede cambiar entre dos lecturas del mismo turno**. No la
  trates como corrupción.

**Cláusula fija de premisas.** Si alguna resulta falsa al medirla, **corrígela y
nómbrala en el reporte; no la obedezcas.**

---

## 3. Invariantes (🔒)

- 🔒 **Ninguna escritura en repositorios hermanos.** Ni siquiera para corregir B-14-02:
  esa decisión (D-14-E) se resolvió como *no*. El lector tolera y advierte; el hermano
  no se toca.
- 🔒 El motor y el arnés del censo (`20260826_censo_backlogs_motor.R`,
  `20260826_censo_backlogs_autotest.R`) siguen **congelados**. T3b crea un driver nuevo;
  no los edita. Si el driver exige tocarlos, congela T3b y reporta.
- 🔒 **No curar `estado_proyecto`** en este encargo: su dominio debe fijarse antes contra
  `RANGO_ESTADO`, y el enum equivocado ya tumbó el paso 6 en la sesión 6. Aquí solo se
  corrigen **nombres de campo** y se instalan **guardas**, nunca contenido.
- 🔒 No modificar el instrumento de cierre ni SETTINGS: son transversales a los 25
  hermanos.
- 🔒 Los normativos no se versionan en este repositorio.
- 🔒 Un cambio conceptual por commit. T0a, T0b, T1, T2, T3a y T3b no comparten commit
  aunque toquen el mismo archivo.
- 🔒 Nunca `push --force` ni descarte de commits ajenos.

---

## 4. Por qué el predicado se reformula (y por qué esto no es ajuste a los datos)

A-23 midió A ⊂ B con B \ A explicado **íntegramente** por una causa estructural: las 4
fichas sin `ESTADO.md` no pueden perder un campo que no declaran. La restricción del
predicado al dominio donde el fenómeno es observable no es fitting; sería fitting
introducir una condición nueva para excluir casos que **sí** contradicen. Aquí no queda
ningún contraejemplo dentro del dominio.

**Predicado reformulado (D-14-A):** entre las fichas con `semaforo` en origen, el
conjunto que pierde el campo es idéntico al conjunto que la regla marca
desincronizado.

**Criterio de éxito reformulado (D-14-B):** deja de ser un número declarado de antemano.
Pasa a ser: **toda ficha sin `semaforo` tras el cambio tiene causa nombrada, y el
conjunto de causas es exactamente {sin `ESTADO.md`, `vNN` realmente atrasado}.** El
conteo se predice en T1b **antes** de regenerar y una diferencia detiene la tarea.

---

## 5. Grafo de dependencias

```
FASE 0 ─> T0a (B-14-01, resolver) ─> T0b (B-14-03, unificar) ─> T1a (medición) ─> T1b (migrar vNN) ─> T1c (regenerar)
                                                                                                          │
                                                                                                          v
                                                                                                        T2 (contrato de cartera)
FASE 0 ─┬─> T3a (_archivo/ fuera del ignore)     [INDEPENDIENTE]
        └─> T3b (driver del censo)               [INDEPENDIENTE]
```

T0b requiere T0a. T1a requiere T0b. T1b requiere T1a. T1c requiere T1b. T2 requiere T1c.
**T3a y T3b son independientes de toda la cadena** y entre sí: una congelación en T0 o
T1 no las toca.

---

## 6. Uso autorizado de subagentes (máximo 3, solo lectura)

| # | Uso | Momento | Prohibido |
|---|---|---|---|
| S1 | **Barrido de consumidores**: enumerar con código propio todo consumidor del veredicto de sincronía y de `resolver_traspaso()` en `30_procesamiento/` y `10_utils/`, y todo lugar donde la lógica de desync esté duplicada | antes de T0b | escribir |
| S2 | **Panel adversarial de T1a**: re-derivar con código propio los dos conjuntos del predicado reformulado | tras T1a, antes de T1b | escribir |
| S3 | **Panel adversarial de T1c**: re-derivar desde el HTML el conteo y la causa por ficha, leyendo el artefacto y no el objeto en memoria | tras regenerar, antes del commit | escribir |

S1 existe porque B-14-03 demostró que la duplicación de lógica no era visible desde la
traza del turno anterior: una segunda copia apareció donde nadie la buscaba, y una
tercera no está descartada. Discrepancia entre un panel y el hilo principal → **manda la
discrepancia**: congela la tarea y reporta ambos resultados.

---

## FASE 0 — Medición de premisas

| # | Medición | Esperado | Si difiere |
|---|---|---|---|
| 0.1 | `git -C "<RAIZ>" fetch --all --prune`; `git log --oneline -1 main origin/main` | ambas `9f07b84` | §1.1 punto 1 |
| 0.2 | `git -C "<RAIZ>" status --porcelain` | log de A-23 + este encargo | §1.1 punto 2 |
| 0.3 | `grep -n 'PATRON_TRASPASO' -r "<RAIZ>/10_utils" "<RAIZ>/30_procesamiento"` | definición única | si hay más de una, unifícalas y decláralo |
| 0.4 | `sed -n '340,370p' "<RAIZ>/30_procesamiento/36_generar_panorama_visual.R"` | segunda copia de la lógica de desync en 348-353 | corrige las líneas reales |
| 0.5 | `ls -la "<RAIZ>/_archivo/"` y `sed -n '17p' "<RAIZ>/.gitignore"` | 2 archivos; `_archivo/` | reporta el real |
| 0.6 | `md5 "<RAIZ>/40_salidas/panorama_visual.html"` y del registro | `881ac3ec…` y `e7c5a042…` | corrige la premisa |
| 0.7 | Traspasos por hermano: `for` sobre `slep_*`, listado de `50_documentacion/traspasos/*.md` | ≥1 en la mayoría | insumo de T0a |

**No modifiques ningún archivo antes de completar FASE 0.**

---

## T0a — B-14-01: reparar `PATRON_TRASPASO`

El ancla `$` tras el correlativo deja fuera todo nombre con sufijo. El efecto no es un
error: es un **falso negativo silencioso**, porque `resolver_estado()` no evalúa la
comparación y `sincronizado` queda `TRUE` por defecto.

1. **Lee el archivo entero antes de editarlo.** No edites por número de línea.
2. Relaja el patrón para admitir sufijo tras el correlativo, conservando las dos formas
   de nombre ya cubiertas (`traspaso_cierre_vNN` y `traspaso-cierre-vNN`).
3. **Segunda corrección, no opcional:** cuando `resolver_traspaso()` devuelva `NA`, el
   veredicto **no** puede ser `sincronizado`. Debe ser `indeterminado`, con la causa
   nombrada. Un dato ausente no es un dato positivo, y esa conversión silenciosa es la
   causa raíz de B-14-01, no el regex. **Corregir solo el regex deja el defecto
   vivo para el próximo nombre inesperado.**
4. **Barrido de falsos positivos (§1.1 punto 6):** corre el patrón nuevo sobre los
   directorios de traspasos de los 27 hermanos e imprime **todo** lo que matchea. Si
   matchea algo que no es un traspaso, congela y reporta.
5. **Calibración obligatoria:** el patrón nuevo debe matchear los 11 traspasos de
   `slep_minuta_buenas_senales` (caso malo conocido, hoy 0 de 11) **y** seguir
   matcheando los que ya matcheaban (caso bueno). Reporta ambos conteos, antes y
   después.
6. **Diff de veredictos:** tabla de los 27 hermanos con `veredicto_antes` /
   `veredicto_despues`, todavía bajo `mtime`. Este diff es el que hace visible el
   verdadero alcance del bug.

Commit `fix: resolver_traspaso admite sufijos y NA deja de leerse como sincronizado (B-14-01)`.

## T0b — B-14-03: unificar las dos semánticas de desync

Con el barrido de S1 en mano: la lógica de desync debe vivir en **un solo lugar**
(`32_localizar_documentos.R`) y el paso 6 debe **llamarla**, no reimplementarla.

- Si las dos copias hoy difieren en comportamiento, **decláralo con el caso que las
  separa** antes de unificar; unificar dos semánticas distintas sin nombrar cuál se
  pierde es un cambio no medido.
- Verificación entre generar y consumar: `grep -rn` que confirme cero copias
  residuales, y `run_all(only = 6)` con el panorama **byte-idéntico** al de FASE 0.6.
  Unificar no debe cambiar todavía ninguna salida: si el md5 cambia, la unificación
  alteró comportamiento y hay que reportarlo antes de seguir.

Commit `refactor: una sola fuente para el veredicto de sincronia (B-14-03)`.

## T1a — Medición del predicado reformulado

Repite la tabla de 24 filas de A-23 §2 **con el resolver ya reparado**, mismas columnas.
`veredicto_sincronia` ejecutando la regla vigente, `semaforo_en_ficha` leído del
artefacto. Validez de lectura: fichas parseadas == ocurrencias de `"slug":`, con
`stopifnot`.

**Predicado (§4):** entre las fichas **con `semaforo` en origen**, el conjunto que pierde
el campo es idéntico al que la regla marca desincronizado.

Coinciden → sigue. No coinciden → §1.1 punto 3: congela, reporta la diferencia
simétrica, **no reformules otra vez**. Panel S2 re-deriva antes de que el hilo principal
decida.

## T1b — Migrar de `mtime` a `vNN`

1. Criterio: `sesion_actual` del front matter contra el `vNN` del traspaso más reciente,
   vía `resolver_traspaso()` ya reparada. `mtime` produce falsos positivos cuando un
   traspaso se guarda pasada la medianoche de su fecha de cierre declarada.
2. Fallback declarado: sin traspaso legible o sin `sesion_actual` → `indeterminado`,
   **nunca** `desincronizado` ni `sincronizado`.
3. `MARGEN_DESYNC_DIAS` queda huérfana si nadie más la usa: **no la elimines**,
   decláralo como pendiente (misma política que `RUTA_INSUMOS`).
4. **Predicción antes de regenerar (§1.1 punto 4):** con la tabla de T1a, declara el
   conteo esperado de fichas con `semaforo` poblado y la causa de cada ficha sin él. Ese
   número es el contrato de T1c.
5. **Controles, ambos obligatorios:** en copias bajo `/tmp/`, un repo con `sesion_actual`
   realmente atrasado **debe** marcarse (caso malo); uno con `sesion_actual` igual al
   `vNN` **no** debe marcarse (caso bueno). Si alguno falla, la regla no discrimina:
   congela y no commitees.

## T1c — Regenerar y verificar

1. Copia el registro a `/tmp/registro_previo_20260827.csv`.
2. `run_all(only = 1)` y `run_all(only = 6)`.
3. Conteo programático sobre el HTML: debe **igualar la predicción de T1b**. Difiere →
   §1.1 punto 4, revierte con `git revert`.
4. Diff de campos completo por ficha, antes contra después. Ningún campo poblado puede
   pasar a nulo (§1.1 punto 5).
5. Panel S3 re-deriva conteo y causa por ficha desde el artefacto.

Commit `fix: detectar sincronia por vNN en vez de mtime (O-38, P6)`.

## T2 — Contrato con la cartera

Requiere T1c. Commit separado.

1. **Nombre del campo de sensibilidad.** El paso 6 busca `datos_sensibles`; el campo
   real es `maneja_sensibles`. Corrige la lectura y verifica con `grep -rn` que no queda
   referencia al nombre viejo. **Corregir el nombre, no curar el contenido** (🔒).
2. **Tolerancia con advertencia nombrada (D-14-E, B-14-02).** El lector acepta los alias
   de `slep_reporte_emergencia` (`sesion:`, `fecha:`, `sensibilidad:`) **y emite una
   advertencia que nombra el repo y las claves no canónicas.** Tolerar en silencio
   convertiría la deriva de esquema en invisible, que es el defecto que se está
   corrigiendo, no una variante de él.
3. **Guarda de asimetría.** Error nombrado por cada asimetría entre `data.js` y la
   cartera: ficha sin directorio, y directorio con `ESTADO.md` sin ficha. El mensaje
   nombra el slug y el lado que falta. Reutiliza el patrón de la guarda del mapeo ya
   instalada en la sesión 13, que distingue **"no lo encontré"** de **"declaré que no
   existe"**: `simce` existe en el sitio y no en la cartera, y abortar por él dejaría el
   paso inejecutable por un dato verdadero. Por lo tanto **advierte con nombre y no
   aborta**, salvo que la asimetría sea de un slug declarado en la tabla de mapeo.
4. **Calibración obligatoria:** demuestra en el mismo turno que la guarda dispara sobre
   los 4 casos conocidos y **calla** sobre los otros 22. Falla cualquiera de los dos
   lados → congela, no commitees.
5. `run_all(only = 6)` y verificación de que las 24 fichas siguen íntegras.

Commit `feat: guarda de asimetria y tolerancia con aviso a esquemas no canonicos`.

## T3a — `_archivo/` fuera del `.gitignore` (O-37, D-14-D)

Independiente. Decisión del titular ya tomada: **sale del ignore**. POLITICA §1.5 ("nada
se borra") hoy solo se cumple para lo que llega por `git mv`, y un archivo nuevo
depositado ahí queda fuera de git sin aviso, que es la forma exacta en que se perdieron
las entradas 55-61 del backlog.

1. Elimina la línea 17 de `.gitignore`.
2. `git status` para ver qué aparece; **imprime la lista antes de agregar nada**.
3. Agrega **solo** los archivos ya presentes bajo `_archivo/`. Si aparece algo
   inesperado (binarios, directorios pesados, artefactos de `renv`), congela y reporta:
   la lista impresa es lo autorizado.

Commit `chore: versionar _archivo/ (O-37)`.

## T3b — Driver versionado del censo (D-14-F)

Independiente. El motor y el arnés viven en `andamios/` pero el driver que los orquesta
no se versionó, así que la línea base del censo es una foto y no algo re-derivable.

Crea `<RAIZ>/50_documentacion/andamios/20260827_censo_backlogs_driver.R`: autocontenido,
ejecutable desde cualquier directorio (mismo criterio con que se reescribió el arnés en
la sesión 13), que recorra la cartera y produzca el mismo veredicto por repo.

**Criterio de éxito calibrado:** el driver reproduce el veredicto de la sesión 13 para
al menos tres repos conocidos, incluido `slep_simce_adecuado` (`calza`, 138 entradas
densas) y el repo cuyo hueco es propio. Si difiere en alguno, **no ajustes el driver al
resultado**: reporta la diferencia.

🔒 El motor y el arnés no se editan.

Commit `feat: driver versionado del censo de backlogs`.

---

## 7. Auto-auditoría y log

Re-deriva cada afirmación con comandos distintos de los que la produjeron. Log completo
y honesto, plantilla fija de §4 del contrato, en:

`<RAIZ>/50_documentacion/andamios/logs/20260827_ruta_v14b_log.md`

Sin commitear. Obligatorios: §6 invariantes con PASA/FALLA y evidencia; §7bis decisiones
autónomas con alternativa descartada y reversibilidad; §8 dudas con pregunta **cerrada**.

---

## 8. Reporte final al chat

1. T0a: conteos antes/después del patrón, barrido de falsos positivos, y la **tabla de
   diff de veredictos de los 27 hermanos**. Es el hallazgo que mide el alcance real de
   B-14-01.
2. T0b: copias de lógica encontradas por S1, cuál se conservó, y el md5 del panorama
   confirmando que unificar no cambió salidas.
3. T1a: tabla de 24 filas, veredicto del predicado reformulado, y lo que dijo S2.
4. T1b: predicción de conteo y causa por ficha; resultado de los dos controles.
5. T1c: conteo obtenido contra predicho, diff de campos, y lo que dijo S3.
6. T2: los 4 que disparan y los 22 que callan; texto de la advertencia de B-14-02.
7. T3a: lista impresa antes de agregar. T3b: veredictos reproducidos contra los de la
   sesión 13.
8. Premisas de §2 que resultaron falsas, una por una.
9. Dudas y tareas congeladas, cada una con su pregunta cerrada.
10. Qué falló o sorprendió. Si nada, dilo explícitamente.

---

## 9. Checklist de envío (verificada sobre este borrador)

1. ENTORNO / INSUMOS / POSICIÓN presentes, intérprete declarado (`bash -c`, el shell es
   zsh) → sí.
2. Toda oración declarativa del Estado de partida lleva marcador → sí.
3. Cada hipótesis tiene medición en FASE 0 con esperado y detención → sí.
4. La regla de detención cierra con la cláusula residual → sí, §1.1 punto 9.
5. Autorizaciones en lista cerrada terminada en "Nada más." → sí.
6. Cada criterio declara su calibración → sí: T0a punto 5, T0b (md5 idéntico), T1b punto
   5, T1c punto 3, T2 punto 4, T3b.
7. Toda iteración destructiva imprime su plan antes → sí, T3a punto 2.
8. ¿Algún identificador compuesto desde un nombre y no de su fuente? → no: el `vNN` sale
   de `resolver_traspaso()` y el veredicto de ejecutar la regla vigente.
9. La cadena agota los pendientes encadenables → sí. **Excluidos con su razón:** D-14-G
   (clase compuesta del censo) porque el motor está 🔒 congelado y la duda 1 ya quedó
   resuelta; D-14-E (escritura en `slep_reporte_emergencia`) porque la escritura en un
   hermano exige sesión y autorización nominal propias; O-20/B13-03 (idempotencia del
   paso 1) y A-21 (curación) porque curar sobre un archivo que el paso 1 corrompe es
   trabajo perdido; O-16 y O-18 porque tocan instrumentos transversales a los 25
   hermanos; A-06/O-11 porque el gatillo 4ter no se enciende y es lo menos urgente.
10. Tope duro de subagentes declarado → sí: 3, solo lectura, usos tasados en §6.
11. Dependencias como grafo explícito → sí, §5.
