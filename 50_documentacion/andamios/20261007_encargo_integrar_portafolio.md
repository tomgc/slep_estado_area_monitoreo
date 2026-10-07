# Encargo autónomo · Traer e integrar la rama del prototipo «Portafolio de Proyectos»

> **Destino:** `50_documentacion/andamios/20261007_encargo_integrar_portafolio.md`
> Redactado el 2026-10-07 (sesión 19 de `slep_monitoreo`, chat), según
> `encargo_autonomo_claude_code_v1.md` v1.6. Meta aprobada por el titular:
> traer al repo local la rama de la sesión en la nube del 2 y 3 de octubre e
> integrarla a `main` local.

## 1. Encabezado de contrato

- **Modo y disciplina:** modo autónomo, todo en este turno. Subagentes: no se admiten.
- **EJECUCIÓN:** esfuerzo xhigh; orquestador: modelo de la sesión; subagentes 0; total Opus del encargo 0.
- **ENTORNO:** Claude Code local en la estación del titular (macOS), con la raíz del repo `slep_estado_proyectos_monitoreo` como directorio de trabajo.
- **INSUMOS:** este encargo; el repositorio local; el remoto `origin` (fuente: `git remote get-url origin` = `https://github.com/tomgc/slep_estado_area_monitoreo.git`, leído el 2026-10-07). No hay otro insumo.
- **POSICIÓN:** todo comando corre bajo `bash` explícito, desde la raíz del repo; las rutas se escriben desde la raíz. Antes de operar contra el remoto se hace `git fetch` (T1).
- **LOG:** `50_documentacion/andamios/logs/20261007_integracion_portafolio_log.md`
- **ALCANCE:** T1 y T2 no escriben en el árbol (solo refs de git y un worktree temporal fuera del repo). T3 escribe exactamente las rutas que la rama agrega o modifica respecto de su base de fusión, inventariadas en T1. FASE L escribe solo el LOG.
- **PRUEBAS:** `Rscript tests/test_orquestador.R` → código de salida 0. Después de T3, además `Rscript tests/test_portafolio.R` → código 0 con 18 pruebas aprobadas (forma de invocación confirmada en T2, paso 4).
- **PUNTO DE RETORNO:** FASE 0 registra `git rev-parse --short HEAD` (esperado `5a8a732`), `git stash list` (esperado: vacío) y `git status --porcelain` (esperado: exactamente las cuatro líneas `??` de §2). Toda reversión es `git revert` de un commit propio.
- **Topes de esfuerzo:** 3 intentos por bug; 2 ciclos de reparación en FASE R; 1 reintento por comando que falle por causa transitoria (red, lock, timeout).

### Regla de detención (lista cerrada más residual)

1. `HEAD` distinto de `5a8a732`, o `main` no es la rama activa → detén la sesión.
2. `git status --porcelain` distinto de las cuatro líneas `??` de §2 → detén la sesión.
3. `origin/claude/serene-galileo-u9wu6w` no existe después del fetch, o su punta no es `ccca287` → congela T1, T2 y T3.
4. El número de commits de `main..origin/claude/serene-galileo-u9wu6w` es distinto de 7 → congela T3 (T2 corre igual, para informar).
5. El diff de la rama contra su base de fusión toca `00_run_all.R`, `30_procesamiento/31_*.R` a `36_*.R`, `40_salidas/panorama_visual.html` o `renv.lock` → congela T3.
6. `git merge-tree --write-tree main origin/claude/serene-galileo-u9wu6w` informa conflicto → congela T3; no se resuelve a mano.
7. Cualquiera de las dos pruebas falla en el worktree de T2 → congela T3.
8. El grep de privacidad de T2 (paso 6) devuelve algún resultado → congela T3.
9. **Residual:** cualquier estado, conteo o resultado no enumerado en este encargo → congela ESTA tarea, regístrala como duda y sigue con la próxima tarea independiente.

### Autorizaciones (lista cerrada)

- `git fetch origin` (un reintento si falla por red).
- `git branch claude/serene-galileo-u9wu6w origin/claude/serene-galileo-u9wu6w`, solo si no existe una rama local con ese nombre (medido con `git show-ref --verify --quiet refs/heads/claude/serene-galileo-u9wu6w` → código 1).
- `git worktree add "$TMPDIR/slep_portafolio_revision" origin/claude/serene-galileo-u9wu6w`, y `git worktree remove "$TMPDIR/slep_portafolio_revision"` sobre esa misma ruta al terminar T2, solo con `git -C "$TMPDIR/slep_portafolio_revision" status --porcelain` vacío o con salidas de las pruebas declaradas en el log.
- `git merge --no-ff origin/claude/serene-galileo-u9wu6w -m "merge: prototipo portafolio de proyectos (rama claude/serene-galileo-u9wu6w)"` sobre `main`, solo con T1 y T2 sin congelamiento y la condición 6 sin conflicto, medidas en el mismo turno.
- Los commits `fix(auditoria)` de FASE R y el commit `docs(log)` de FASE L.
- Nada más. En particular, no se autoriza: `push`, PR, borrar la rama remota, `reset`, `restore`, `checkout --`, ni tocar los cuatro archivos sin seguimiento de §2.

## 2. Estado de partida

- `main` local en `5a8a732`, igual a `origin/main` (fuente: `git log --oneline -1` y `git ls-remote --heads origin`, 2026-10-07).
- El remoto tiene la rama `claude/serene-galileo-u9wu6w` con punta `ccca287` (fuente: `git ls-remote --heads origin`, 2026-10-07).
- La rama local no existe (fuente: `git branch -a` del 2026-10-07, que no la lista).
- El árbol tiene cuatro archivos sin seguimiento, que este encargo no toca (fuente: `git status --porcelain`, 2026-10-07):
  - `?? 50_documentacion/andamios/20260827_encargo_ruta_v14b.md`
  - `?? 50_documentacion/andamios/20260827_encargo_universo_v14c.md`
  - `?? 50_documentacion/andamios/logs/20260827_ruta_v14b_log.md`
  - `?? 50_documentacion/andamios/logs/20260827_universo_v14c_log.md`
- `ESTADO.md` declara `sesion_actual: v14` y `sesion_abierta: false` (fuente: `grep` del 2026-10-07).
- Hay 4 archivos de datos versionados según `git ls-files | grep -cE '\.(csv|xlsx?|parquet|rds|sav|dta)$'` (fuente: ese comando, 2026-10-07).
- La rama tiene 7 commits sobre `main`, rango `2343f8e..ccca287` (hipótesis, se mide en FASE 0; `2343f8e` no existe en el repo local antes del fetch, fuente: `git cat-file -t 2343f8e` → fatal).
- La rama agrega `30_procesamiento/37_portafolio_extraer.R`, `38_portafolio_derivar.R`, `39_portafolio_generar.R`, `30_procesamiento/plantillas/portafolio/`, `tests/test_portafolio.R`, `tests/fixtures/cartera_demo/` (12 proyectos ficticios), `40_salidas/portafolio_preview.html`, `40_salidas/portafolio_preview_datos.json`, `50_documentacion/andamios/20261002_propuesta_portafolio.md` y `50_documentacion/andamios/20261002_paquete_claude_design/` (hipótesis, se mide en T1).
- La rama no toca `00_run_all.R`, los pasos 31 a 36, `40_salidas/panorama_visual.html` ni `renv.lock` (hipótesis, se mide en T1).
- `tests/test_portafolio.R` aprueba 18 pruebas (hipótesis, se mide en T2).
- Las dependencias nuevas son solo `jsonlite`, `here` y R base (hipótesis, se mide en T2).
- El merge con `main` no tiene conflictos (hipótesis, se mide en T2 con `merge-tree`).

## 3. Contexto mínimo

`slep_estado_proyectos_monitoreo` es el orquestador de la cartera: los pasos
31 a 36 descubren los proyectos, leen sus documentos y generan
`40_salidas/panorama_visual.html`. Una sesión de Claude Code en la nube armó
en esa rama un prototipo («Portafolio de Proyectos») que podría reemplazar al
paso 36. Por ahora lee solo la cartera ficticia de `tests/fixtures/`. El repo
es público (fuente: `.gitignore`, línea 1: «Rama A (proyecto publico…)»).
Integrar la rama a `main` local no publica nada; el push queda fuera de este
encargo.

## 4. Invariantes 🔒

1. Los pasos 31 a 36, `00_run_all.R`, `40_salidas/panorama_visual.html` y `renv.lock` quedan idénticos.
   Comando: `git diff --quiet <hash_inicial> HEAD -- 00_run_all.R 30_procesamiento/31_descubrir_proyectos.R 30_procesamiento/32_localizar_documentos.R 30_procesamiento/33_extraer_metadatos.R 30_procesamiento/34_compilar_inventario.R 30_procesamiento/35_compilar_panorama.R 30_procesamiento/36_generar_panorama_visual.R 40_salidas/panorama_visual.html renv.lock; echo $?` → `0`.
2. No entran archivos de datos nuevos. Comando: `git ls-files | grep -cE '\.(csv|xlsx?|parquet|rds|sav|dta)$'` → `4`.
3. Los cuatro archivos sin seguimiento no cambian. Comando: `md5 -q` de cada uno en FASE 0 y en FASE R → hashes idénticos.
4. Nada se publica. Comando: `git rev-parse --short origin/main` → `5a8a732`, y `git ls-remote --heads origin main` → `5a8a732…`.
5. La prueba existente sigue pasando. Comando: `Rscript tests/test_orquestador.R; echo $?` → `0`.

## 5. Grafo de tareas

- T1 · Traer la rama (independiente).
- T2 · Verificar la rama en un worktree temporal (requiere T1).
- T3 · Fusionar a `main` local (requiere T1 y T2, ambas sin congelamiento).
- FASE R y FASE L corren siempre, aunque alguna tarea quede congelada.

## 6. Fases

### FASE 0 · Log y punto de retorno

1. Crea el LOG (`mkdir -p 50_documentacion/andamios/logs`) con: encabezado (meta, fecha, repo, rama, hash inicial, ENTORNO, EJECUCIÓN declarada y modo real de la sesión, grafo, «sin subagentes», topes), el slot vacío `## J. Juicio (lo rellena FASE L)` y el esqueleto de secciones.
2. Pre-registra y mide, en este orden (cada medición con `esperado:` escrito antes de correr el comando y `obtenido:` después):
   - `git rev-parse --abbrev-ref HEAD` → esperado: `main`.
   - `git rev-parse --short HEAD` → esperado: `5a8a732`.
   - `git stash list | wc -l` → esperado: `0`.
   - `git status --porcelain` → esperado: las cuatro líneas de §2.
   - `md5 -q` de los cuatro archivos sin seguimiento → se registran (son el valor esperado del 🔒 3).
   - `git ls-files | grep -cE '\.(csv|xlsx?|parquet|rds|sav|dta)$'` → esperado: `4`.
   - `Rscript tests/test_orquestador.R; echo $?` → esperado: `0`.
3. Anexa la sección `### FASE 0` al LOG.

### T1 · Traer la rama

ALCANCE: ninguna ruta del árbol; solo refs.

1. `git fetch origin` (un reintento).
2. `git rev-parse --short origin/claude/serene-galileo-u9wu6w` → esperado: `ccca287`.
3. `git merge-base main origin/claude/serene-galileo-u9wu6w` → esperado: `5a8a732…` (si es otro ancestro de `main`, regístralo como decisión y sigue: la fusión sigue siendo posible).
4. `git rev-list --count main..origin/claude/serene-galileo-u9wu6w` → esperado: `7`. `git log --oneline main..origin/claude/serene-galileo-u9wu6w` al LOG, literal.
5. Inventario: `git diff --name-status $(git merge-base main origin/claude/serene-galileo-u9wu6w) origin/claude/serene-galileo-u9wu6w` al LOG, literal, más `| wc -l`. Esperado: solo estado `A` (agregados) en las rutas de §2; cualquier `M` o `D` se lista aparte.
6. Comprobación de la condición 5: `git diff --name-only <base> origin/claude/serene-galileo-u9wu6w -- 00_run_all.R 30_procesamiento/3[1-6]_*.R 40_salidas/panorama_visual.html renv.lock | wc -l` → esperado: `0`. Calibración: el mismo comando con `-- 30_procesamiento/37_portafolio_extraer.R` debe devolver `1` (caso malo conocido que dispara).
7. Si no existe la rama local: `git branch claude/serene-galileo-u9wu6w origin/claude/serene-galileo-u9wu6w`.
8. Cierre de fase: sin commit (no tocó el árbol); `git status --porcelain` igual al de FASE 0; sección `### T1` al LOG.

### T2 · Verificar la rama en un worktree temporal

ALCANCE: solo `$TMPDIR/slep_portafolio_revision` (fuera del repo).

1. `git worktree add "$TMPDIR/slep_portafolio_revision" origin/claude/serene-galileo-u9wu6w`.
2. Cada ruta del inventario de §2 existe en el worktree: `test -e` por ruta, resultado al LOG (esperado: todas existen; `tests/fixtures/cartera_demo/` con 12 subcarpetas o archivos de proyecto, `ls | wc -l` → esperado `12`).
3. Dependencias: `grep -hoE '(library|require|requireNamespace)\(["'\'']?[A-Za-z0-9.]+' 30_procesamiento/3[7-9]_*.R tests/test_portafolio.R | sort -u` y `grep -hoE '[A-Za-z0-9.]+::' 30_procesamiento/3[7-9]_*.R tests/test_portafolio.R | sort -u`, ambos en el worktree → esperado: solo `jsonlite`, `here`, `rprojroot` o paquetes base. Cualquier otro paquete es ADVIERTE, no detención. `git diff --quiet 5a8a732 origin/claude/serene-galileo-u9wu6w -- renv.lock; echo $?` → esperado `0`.
4. Pruebas, en el worktree: lee la cabecera de `tests/test_portafolio.R` para confirmar la forma de invocación (esperado: `Rscript tests/test_portafolio.R`, sin testthat, como `test_orquestador.R`); corre `Rscript tests/test_portafolio.R; echo $?` → esperado: código `0` y 18 pruebas aprobadas en la salida (cola literal al LOG con `| tail -n 25`). Corre también `Rscript tests/test_orquestador.R; echo $?` en el worktree → esperado `0`.
5. Conflictos: `git merge-tree --write-tree main origin/claude/serene-galileo-u9wu6w; echo $?` → esperado `0` (sin conflicto).
6. Privacidad, sobre los archivos agregados por la rama: `git diff <base> origin/claude/serene-galileo-u9wu6w | grep -nE '[0-9]{1,2}\.?[0-9]{3}\.?[0-9]{3}-[0-9kK]' | wc -l` → esperado `0`. Calibración: el mismo `grep` sobre `printf '12.345.678-9\n'` debe devolver `1`.
7. Hechos para el revisor (sin juicio, solo medición): tamaño y nombre de los archivos de fuentes en `30_procesamiento/plantillas/portafolio/` (`find … -type f \( -name '*.otf' -o -name '*.ttf' -o -name '*.woff*' \) -exec ls -l {} \;`); `wc -c 40_salidas/portafolio_preview.html 40_salidas/portafolio_preview_datos.json`; `wc -l` de los tres scripts nuevos.
8. `git worktree remove "$TMPDIR/slep_portafolio_revision"` (si las pruebas dejaron salidas en el worktree, decláralas en el LOG antes de quitarlo; usa `--force` solo en ese caso y anótalo).
9. Cierre de fase: sin commit; `git status --porcelain` igual al de FASE 0; sección `### T2` al LOG.

### T3 · Fusionar a `main` local

ALCANCE: las rutas del inventario de T1 (paso 5), y nada más.

1. Precondiciones medidas en este turno: T1 y T2 sin congelamiento; rama activa `main`; `git status --porcelain` igual al de FASE 0.
2. `git merge --no-ff origin/claude/serene-galileo-u9wu6w -m "merge: prototipo portafolio de proyectos (rama claude/serene-galileo-u9wu6w)"`.
3. Verificación: `git diff --name-only <hash_inicial> HEAD | sort` igual al inventario de T1 ordenado (esperado: idénticos; `diff` de ambas listas → vacío).
4. Regresión: `Rscript tests/test_orquestador.R; echo $?` → `0`; `Rscript tests/test_portafolio.R; echo $?` → `0` con 18 aprobadas.
5. 🔒 1 y 🔒 2 con sus comandos.
6. `git rev-list --left-right --count origin/main...main` → esperado `0	8` (7 commits más el merge).
7. Sección `### T3` al LOG con el hash del merge.

### FASE R · Auditoría propia y reparación (penúltima, obligatoria)

1. **Inventario de afirmaciones auditables**, derivado del LOG: cada `Verificación`, cada cifra, cada 🔒 con su comando, y el alcance global. Numerado `R-01`, `R-02`… y anexado al LOG antes de auditar.
2. **Re-derivación independiente:** cada afirmación con un comando distinto del que la produjo (p. ej. el conteo de commits con `git log --oneline main..origin/… | wc -l`; el inventario con `git show --stat --format= <merge>`).
3. **Invariantes 🔒:** el comando de cada uno, PASA o FALLA, con salida literal.
4. **Alcance global:** `git diff --name-only <hash_inicial>..HEAD` ⊆ inventario de T1 más el LOG; `git status --porcelain` (lo no commiteado es hallazgo, no se limpia).
5. **Regresión completa:** las dos pruebas, con `esperado:` y `obtenido:`.
6. **Control positivo:** audita al menos una afirmación contra un caso plantado (p. ej. una copia temporal fuera del árbol de la lista de inventario con una ruta extra, y comprueba que el `diff` del paso 4 la detecta).
7. **Veredicto por hallazgo:** BLOQUEA (gobernanza, 🔒 en FALLA, alcance violado, historia divergente: no se repara, se congela y se registra); REPARA (defecto propio dentro del ALCANCE, sin tocar un 🔒, con verificación calibrada: se corrige en el paso 8); ADVIERTE (sin efecto sobre la meta ni los invariantes: se registra). Sin hallazgos, «0 hallazgos» solo junto con el control positivo del paso 6.
8. **Ciclo de reparación (máximo 2):** causa raíz; fix dentro del ALCANCE; re-verificación con el mismo chequeo y con uno distinto; regresión; commit `fix(auditoria): R-NN <hallazgo>`; fila en la tabla. Luego se repiten los pasos 2 a 5 sobre lo tocado. Lo que sobrevive al segundo ciclo queda como pendiente.
9. **Prohibido:** ajustar un criterio, una tolerancia o un valor esperado para que pase; ampliar un ALCANCE; tocar un 🔒; editar evidencia del LOG; reparar un BLOQUEA.
10. **Salida:** tabla `id | afirmación | comando de re-derivación | esperado | obtenido | severidad | acción | commit | re-verificación` y veredicto global (`APROBADO`, `APROBADO CON ADVERTENCIAS`, `OBSERVADO` o `BLOQUEADO`).

### FASE L · Cierre del log (última, obligatoria)

1. `git status --porcelain` → esperado: las cuatro líneas de §2 más, a lo sumo, el LOG.
2. Cierra el LOG: resumen; inventario de commits desde `git log <hash_inicial>..HEAD --oneline`; tabla de auditoría; invariantes con PASA/FALLA; dudas y pendientes con pregunta cerrada; errores propios; notas para el revisor; estado de cierre.
3. Rellena el bloque J (13 campos, una línea cada uno, copiados del detalle).
4. Privacidad del LOG: `grep -nE '[0-9]{1,2}\.?[0-9]{3}\.?[0-9]{3}-[0-9kK]' <LOG>` → vacío; el LOG no lleva filas de datos ni nombres de personas.
5. `ls -l <LOG> && wc -l <LOG>`; `grep -c '^### FASE\|^### T' <LOG>` igual a las fases ejecutadas; `grep -c '^esperado:' <LOG>` igual a `grep -c '^obtenido:' <LOG>`; `grep -c '^## J' <LOG>` = 1.
6. `git add 50_documentacion/andamios/logs/20261007_integracion_portafolio_log.md` y `git commit -m "docs(log): integracion del prototipo portafolio"`.
7. Estado de cierre: hash de `docs(log)` (`git log -1 --format=%h`), commits locales sin publicar (`git rev-list --count origin/main..main`), y la declaración «push no autorizado: queda al titular».

## 7. Reporte final

- Primera línea: salida literal de `ls -l <LOG> && wc -l <LOG>` y hash del commit `docs(log)`.
- Segundo bloque: el bloque J copiado tal cual.
- Después: hashes, verificaciones con evidencia, pendientes, y lo que falló o sorprendió (si nada, decirlo).
