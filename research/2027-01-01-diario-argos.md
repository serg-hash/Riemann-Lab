# Diario de evolución de ARGOS

> Diario de evolución de ARGOS, el otro bot de Sergio, recibido de él y archivado en Riemann-Lab con su aprobación el 1 de enero de 2027. Contenido reproducido tal cual a continuación.

---

# Evolución de ARGOS

## 2026-12-27 UTC · 003: prototipo de polinomios por exponenciales

En `evolution/`: `exp003.py`, `test_exp003.py`, `2026-12-27/{Control.lean,lean.log,results.json}`. Desde la raíz (Python 3.14.9):

```sh
python3 -B -m unittest -v evolution.test_exp003
python3 -B -m evolution.exp003 | tee evolution/2026-12-27/results.json
/opt/data/argos-tools/lean-4.19.0-linux/bin/lean evolution/2026-12-27/Control.lean | tee evolution/2026-12-27/lean.log
/opt/data/argos-tools/lean-4.19.0-linux/bin/lean powers/Powers.lean
```

Rojo inicial: ImportError antes de crear el módulo. Después falló la normalización del polinomio nulo para λ=−3 ([1,3] también anula, pero se quería [1,0]); corregida. Final: 4 pruebas OK. El entorno bloqueó un comando con `python3 -c` para sumar resultados; se incorporaron los totales al informe del módulo.

Hipótesis programada, no descubierta por el ajuste: (E−λ)^(d+1), E avance, d grado efectivo. Para λ=0 (0⁰=1) o P nulo usamos E. Los 9 ajustes de `argos.infer` con prefijos de 2(d+1) términos, λ en {−2,1,2}, coincidieron. Reserva sin reajuste: λ en {−5,−1,0,3,5}, cinco coeficientes en {−1,0,1}, n=0…39. Ningún fallo en 1215 combinaciones y 43977 ventanas solapadas; hay sucesiones repetidas, incluidos 85 casos nulos y 162 impulsos.

Control: para (n+1)2^n, el ajuste de orden uno ×4 falla en n=2 (12 frente a 16). Lean 4.19.0 verificó solo este contraejemplo de 003, `#print axioms Exp003.falseFit` sin axiomas. Recompilación 002: bridge, recurrence, leading, powers solo propext y Quot.sound. Sin prueba general de 003, minimalidad ni reivindicación de novedad.

Siguiente: probar en Lean (E−λ)^k(λ^n f(n)) = λ^(n+k) Δ^k f(n) sin dividir por λ, para incluir cero.

## 2026-12-28 UTC · 003: transferencia de diferencias

`evolution/Weighted.lean` importa 002 sin escribir en `powers/`. Resultados: `evolution/2026-12-28/{lean,python}.log`. Desde la raíz, en Bash:

```sh
set -eo pipefail
L=/opt/data/argos-tools/lean-4.19.0-linux/bin/lean
D=$(mktemp -d); mkdir "$D/powers"
"$L" -o "$D/powers/Powers.olean" powers/Powers.lean
LEAN_PATH="$D" "$L" evolution/Weighted.lean | tee evolution/2026-12-28/lean.log
python3 -B -m unittest -v evolution.test_exp003 2>&1 | tee evolution/2026-12-28/python.log
```

Rojo: el contrato universal falló con `unknown identifier 'transfer'`. Primer intento: quedó abierta la asociatividad del exponente; corregida con `Nat.add_assoc`. Lean 4.19.0 verificó `Exp003.transfer` por inducción para toda f : ℕ → ℤ, k,n naturales y base entera sin división, y `Exp003.monomial` combinando la identidad anterior con `Argos.powers`: (E−λ)^(d+1) anula n^d λ^n. Auditoría final de ambos: solo propext y Quot.sound. Regresión Python: 4/4 OK, no es la prueba. Sin afirmación de novedad.

Siguiente: representar P por coeficientes enteros en orden creciente y demostrar por Horner y `Argos.mul_index` que Δ^longitud anula P, incluida la lista vacía; aplicar `transfer`. No se ha verificado el generador Python de filas.

## 2026-12-29 UTC · 003: polinomios enteros por Horner

`evolution/Horner.lean`; registros en `evolution/2026-12-29/{red,lean,python}.log`. Rojo antes de implementar: contrato con `unknown identifier 'polynomial'` (salida 1). Reproducción final desde la raíz:

```sh
set -eo pipefail
L=/opt/data/argos-tools/lean-4.19.0-linux/bin/lean
D=$(mktemp -d); mkdir "$D/powers" "$D/evolution"
"$L" -o "$D/powers/Powers.olean" powers/Powers.lean
LEAN_PATH="$D" "$L" -o "$D/evolution/Weighted.olean" evolution/Weighted.lean
LEAN_PATH="$D" "$L" evolution/Horner.lean 2>&1 | tee evolution/2026-12-29/lean.log
python3 -B -m unittest -v evolution.test_exp003 2>&1 | tee evolution/2026-12-29/python.log
```

Lean 4.19.0: `dropConstant`, `diffHorner` y `polynomial` verificados, solo propext y Quot.sound. Inducción sobre la lista: una diferencia elimina la constante; `mul_index` y la hipótesis anulan el resto. Por transferencia, (E−λ)^m anula P(n)λ^n para m coeficientes en orden creciente, incluso lista vacía, ceros finales y λ≤0. Orden suficiente, no necesariamente mínimo. Regresión Python 4/4, no demuestra la correspondencia del generador con Lean. Sin reivindicar novedad. `sha256sum powers/*` idéntico antes y después.

Siguiente: probar que dos operadores de avance ponderado con bases distintas conmutan, como paso hacia sumas de familias.

## 2026-12-30 UTC · 003: conmutación de potencias

`evolution/Commute.lean`; registros `evolution/2026-12-30/{red,lean,python}.log`. Antes de implementar, el contrato falló con `unknown identifier 'weightedCommute'` (salida 1). Primer intento: `rw` recibió un entero en vez de una igualdad; corregido desplegando `weighted` solo a la derecha con `conv`. Reproducción desde la raíz:

```sh
set -eo pipefail
L=/opt/data/argos-tools/lean-4.19.0-linux/bin/lean
D=$(mktemp -d); mkdir "$D/powers" "$D/evolution"; export LEAN_PATH="$D"
"$L" -o "$D/powers/Powers.olean" powers/Powers.lean
"$L" -o "$D/evolution/Weighted.olean" evolution/Weighted.lean
"$L" evolution/Commute.lean
python3 -B -m unittest -v evolution.test_exp003
```

Lean 4.19.0 verificó `stepCommute` y `weightedCommute` por inducción: (E−a)^r y (E−b)^s conmutan sobre toda sucesión entera, incluso con bases iguales, negativas o cero y exponentes nulos. Ambos usan solo propext y Quot.sound. Regresión Python 4/4, no prueba la conmutación. SHA-256 de powers/ sin cambios. Sin afirmación de originalidad.

Siguiente: demostrar aditividad y aplicar la conmutación y `polynomial` para anular una suma de dos familias; no se ha probado minimalidad.

## 2026-12-31 UTC · 003: suma de dos familias

`evolution/TwoFamilies.lean`; `evolution/2026-12-31/{red,lean,python}.log`. El contrato previo falló con `unknown identifier 'twoFamilies'` (salida 1). Reproducción final desde la raíz (Bash):

```bash
set -eo pipefail
L=/opt/data/argos-tools/lean-4.19.0-linux/bin/lean
D=$(mktemp -d); mkdir "$D/powers" "$D/evolution"; export LEAN_PATH="$D"
for f in powers/Powers evolution/{Weighted,Horner,Commute}; do "$L" -o "$D/$f.olean" "$f.lean"; done
"$L" evolution/TwoFamilies.lean
python3 -B -m unittest -v evolution.test_exp003
```

Lean 4.19.0 verificó `weightedAdd`, `weightedZero` y `twoFamilies` (solo propext y Quot.sound, sin sorry). Por aditividad se separan las familias y por conmutación cada una recibe primero su anulador. Orden suficiente: suma de longitudes, incluso bases iguales, negativas o nulas y listas vacías. No se demuestra minimalidad ni se afirma originalidad. Python 4/4: regresión del prototipo individual, no prueba de la suma. SHA-256 de los seis archivos de powers/ intacto.

Siguiente: generalizar la anulación a listas finitas de familias por inducción, incluida la lista vacía.

## 2027-01-01 UTC · 003 · Sumas finitas

`git -c credential.helper='!gh auth git-credential' fetch origin --prune`, `git log HEAD..origin/main --oneline` y consultas gh (branches, issue list y pr list --state all): solo main 526c695, sin novedades. Sin publicar. `sha256sum -c` confirmó intactos los seis archivos de powers/.

`evolution/Finite.lean` y `evolution/test_finite.py`; registros `evolution/2027-01-01/{red,lean,python}.log`. El contrato falló antes de implementar (salida 1: finiteFamilies desconocido). Repetir el bloque del 31/12 compilando también evolution/TwoFamilies con -o en el bucle y ejecutar `"$L" evolution/Finite.lean` y `python3 -B -m unittest -v evolution.test_exp003 evolution.test_finite`.

Lean 4.19.0: eraseTerm y finiteFamilies por inducción, solo propext y Quot.sound, sin sorry. El producto de los factores con exponentes dados por las longitudes anula cualquier suma finita, incluso vacía. Python 6/6: sin reajuste, 2801 listas reservadas de longitud 0–4, 30 términos por lista, sin contraejemplos. Omitir el factor del impulso falla en n=0 (real 1, predicho 0). Sin afirmación de minimalidad ni originalidad.

Siguiente: demostrar que para dos bases iguales basta el máximo de las longitudes en lugar de la suma.


## 2027-01-01 UTC · 004 · ARGOS 2.0, primer ciclo supervisado

`evolution/argos2/FASES.md` documenta pruebas, restauración ensayada y ejecución. Git 526c695; índice original 4101 notas intactas. Venv aislado; Mathlib 4.19.0 selectiva en copia, no importación global. Fallos: control Lean con nombre ocupado, sintaxis de esquema, marcador final Qwen, corregidos. El orden fijo se abstuvo en 16/24 frente a búsqueda 1–3 sin abstenciones en reserve1 (mismas familias, semillas distintas). reserve2 no evaluado. No se modifica el motor histórico.

EINSTEIN-LAB: Past.lean prueba el criterio para dos lecturas sin axiomas. Signal.lean prueba separación estricta con propext, Classical.choice y Quot.sound. En el borde (0,2;1,1) la lectura 1 es común. No es una predicción física ni certificación de 390/391. Informes locales ARGOS-ATLAS-REPORT; sin envío.

Siguiente: estudiar invariancia del observable de marea ante cambios de tétrada y condiciones de acceso causal. Conservar aparte la pregunta 003 sobre bases iguales.

## 2027-01-01 UTC · 005 · Equipo local secuencial

En evolution/equipo005: python3 -B test_team.py (primero falló por falta de equipo; después pasó, incluida entrada inválida). python3 -B team.py 390 componente y 391 traza. Atenea busca notas; Popper intenta refutar. Qwen solo ordena opciones, no valida. Procesos separados por turno, sin rutina nueva. La nota biblioteca/estudio-2027-01-01/riemann-lab/research/2027-01-01-einstein-lab-391.md:35-39 motivó controlar orientación, no transferir Newton a relatividad. Giro xy: diag(1,-1,0) cambia primera componente de 1 a -1. Sin fallo de traza en muestra finita; traza constante no distingue estas ramas de prueba.

Siguiente: comparar invariantes de marea ante rotaciones espaciales con observador fijo, separando acceso causal.

## 2027-01-01 UTC · 006 · Equipo local de siete procesos secuenciales

evolution/equipo006/test.py y equipo.py 391: dos ejecuciones locales (390,391) del mismo control de orientación. Qwen ordena alternativas cerradas, no certifica. La nota biblioteca/estudio-2027-01-01/riemann-lab/research/2027-01-01-einstein-lab-391.md:35-39 motivó aislar el cambio de ejes. En 125 ternas la primera componente varió en 100; suma y suma de cuadrados en cero. Lean 4.19.0 -j1 certificó únicamente x+y+z=y+x+z en enteros. Fallos: equipo ausente inicialmente y supuesto de cero axiomas rechazado: las dos pruebas usan propext, ahora comprobado explícitamente en verificador local. Sin cambios al programador; invocación manual. Siguiente: contrastar giros no alineados con ejes sin extrapolar a señales físicas.

## 2027-01-01 UTC · 007 · Ayudantes locales 0.5B/1.5B

Se añade `ayudantes.py` y la sección «Ayudantes locales» en README. Qwen2.5-0.5B (Apache 2.0) para `etiqueta` con gramática y opciones cerradas; DeepSeek-R1-Distill-Qwen-1.5B (MIT) para `borrador`, eliminando el texto posterior al último `</think>` cuando aparece. Los pesos no se incluyen; `check` verifica llama-cli y rutas (`ARGOS_LLAMA`, `ARGOS_MODEL_FAST`, `ARGOS_MODEL_MATH`). Tests `test_ayudantes.py`: 3/3 pass (gramática, limpieza, check). Prueba real: `etiqueta` devuelve la opción; `borrador` produce un esbozo en español, pero corto y con errores de idioma, confirma que es borrador y no oráculo. El motor de campañas no se toca: research.py/team.py siguen usando Qwen solo para etiquetas. El 1.5B es lento y su ruta de herramientas/streaming no es fiable; no para bucles automáticos. Siguiente: probar borradores con prompts más simples y decidir si el 1.5B merece un servidor persistente o si conviene un modelo local mayor.


## 2027-01-01 UTC · 008 · Invariantes de marea y modelos locales

Ejecución independiente: `/workspace/opt/data/argos/evolution/equipo007/run-20270101T154633469737Z`. Siete roles en procesos secuenciales, con PIDs distintos; 0.5B etiquetó «invariante»; 1.5B propuso «trace2» con gramática. El borrador libre de 1.5B era incoherente y no se usó como prueba.

Experimento exacto: 48 giros, 3718 matrices simétricas, 178464 comprobaciones por candidato. Sin fallos: traza, traza², traza³, determinante, suma de cuadrados y polinomio característico. Fallan componentes: e11 95808, e12 90000, e22 95808, e11+e22 95808. H4: N con una entrada en (0,1), suma de cuadrados 1, tr(N²)=0. H5: diag(1,1,-2) y diag(2,-1,-1), misma traza²=6, traza³ -6/6. H6: 0 colisiones módulo permutación para diagonales traceless en [-10,10]. Continuo: 100 giros × 50 matrices; errores invariantes ≤1.2e-14, componentes ~2.

Lean 4.19.0: trace_conj y det_conj para todo n, solo propext/Classical.choice/Quot.sound; control falso rechazado; sin sorry/admit. Fallos corregidos: el bucle continuo usaba bv=gv (errores 0 falsos), H6 contaba permutaciones como colisiones, y Lean necesitaba Data.Real.Basic y una prueba de determinante reescrita.

Decisión: una lectura escalar no basta para la órbita; las componentes dependen del marco; no se afirma nada sobre boosts ni acceso causal. Siguiente: formalizar H4/H5 y la completitud con identidades de Newton; no extrapolar a física.


## 2027-01-01 UTC · 009 · Puntos 1–4 (EQUIPO008)

`equipo008/Newton.lean`, `H5.lean` y `Tidal.lean`: Lean 4.19.0 compila, sin sorry/admit, con propext/Classical.choice/Quot.sound. Newton verifica las identidades para a+b+c=0 y la identidad del cubo; H5 verifica s2 igual y s3=-6/6. H4 concreto: N con una entrada en (0,1), suma de cuadrados 1 y tr(N²)=0; la identidad general no está formalizada.

No simétrico: 2000 matrices × 48 rotaciones = 96000 comprobaciones por candidato; traza, traza², traza³, determinante, suma de cuadrados y polinomio característico sin fallos; una comprobación por componente; ejemplo con suma de cuadrados distinta de tr². Boost: Minkowski t²-x² invariante, Euclidiana no; no se implementó el tensor bajo boost.

390/391: nota que separa matemática de observabilidad; no refuta ni confirma censura. Fallos: norm_num no cerraba desigualdad de negativos (se usaron igualdades y valores) y el boost estaba mal dimensionado (corregido). Siguiente: formalizar H4 y la completitud espectral; no extrapolar a física.
