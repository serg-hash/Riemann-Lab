# Auditoría semántica de la familia 390: fallo de la censura cósmica débil y fuerte en el vacío

> Paso 3 del estudio de los diferentes futuros al pasar el horizonte de Cauchy. Sergio aprobó el 1 de enero de 2027 auditar los enunciados Lean de la familia 390 y archivar la auditoría en Riemann-Lab («Listo»).
> Fuente auditada: `openai/math`, commit `a2bbc6f` (fusionado el 31 de diciembre de 2026, PR #12), documento de alcance `lean/docs/390.md` y los siete archivos de desafío en `lean/ComparatorChallenges/`.

## La idea, en sencillo

La pregunta de la auditoría no es si la prueba Lean es correcta —eso lo dirá una recompilación externa que aún no existe—, sino si los enunciados Lean dicen lo que el titular dice: que la censura cósmica débil y la fuerte fallan en el vacío, con singularidades visibles y un continuo de futuros distintos para el mismo pasado.

Respuesta corta: los enunciados están escritos con definiciones propias, construidas desde cero dentro de cada archivo de desafío (entre 126 y 269 definiciones por archivo), sin apoyarse en una biblioteca estándar de relatividad general, porque Mathlib no la tiene. Varias definiciones capturan bien la intuición clásica, pero su equivalencia con las nociones clásicas no está auditada, y hay tres puntos donde el enunciado formal es visiblemente más débil o distinto de lo que el titular sugiere. **La censura cósmica no está refutada ni aceptada como refutada**: es una reclamación sin verificación externa, sin auditoría semántica completa y sin lectura humana, a 1 de enero de 2027.

## Qué se leyó

| Archivo de desafío | Líneas | Definiciones propias | Teoremas |
|---|---:|---:|---:|
| `CosmicCensorship.lean` | 737 | 126 | 1 (`cosmicCensorship`) |
| `CauchyHorizonBranching.lean` | 1765 | 269 | 2 (`fullyVisibleBranching`, `branchingThroughCreases`) |
| `AntiDeSitterCosmicCensorship.lean` | 814 | 134 | 1 (`nonResidual`) |
| `VacuumWaveFocusing.lean` | 738 | 127 | 1 (`vacuumWaveFocusing`) |
| `StableNakedSingularities.lean` | 1488 | 254 | 1 (`stableNakedSingularities`) |
| `MultipleVacuumSingularities.lean` | 1180 | 201 | 1 (`multipleVacuumSingularities`) |
| `BlackHoleFormation.lean` | 1246 | 192 | 1 (`twoThresholds`) |

Lectura en profundidad de `CosmicCensorship.lean` y `CauchyHorizonBranching.lean`; lectura de los enunciados de los otros cinco. Cada archivo termina su teorema con `sorry`, como corresponde a un desafío Comparator: el enunciado es lo que se audita aquí, la prueba vive en módulos aparte que no se han compilado en esta auditoría. No se encontró ninguna declaración `axiom` en los archivos de desafío; eso no dice nada de los axiomas de las pruebas, que solo una recompilación con `#print axioms` puede revelar.

## (1) Lo que el enunciado dice de verdad

El teorema principal, `cosmicCensorship`, dice en exacto: para todo `j` suficientemente grande existe un conjunto `u` no vacío de datos, abierto en su topología ponderada (`WideOpen j u`), tal que todo dato `d ∈ u` tiene un desarrollo maximal (`HasDev`) en el que se cumplen a la vez: completitud hacia el pasado (`PastComplete`), todo suceso puede señalar a un rayo nulo completo hacia el futuro (`Seen`), llegada finita en el sentido intrínseco definido (`FiniteArrival`), singularidades nula y temporal con curvatura de Kretschmann explotando como `t²·|K| → ∞` (`Singular`), y una extensión suave a través de un horizonte de Cauchy futuro no vacío (`SmoothExtension`).

Puntos semánticos favorables, comprobados en el texto:

- **Vacío** significa lo clásico en forma: `Vacuum` exige tensor de Ricci nulo en todo punto (`M.ricci g.mat x = 0`), con la métrica suave; y los datos cumplen las ligaduras hamiltoniana y de momento (`VacAt`: `ham = 0`, `mom = 0`), con métrica espacial definida positiva y segunda forma fundamental simétrica. No es una condición vacua ni trivialmente satisfactoria.
- **Singularidad visible** no es solo un nombre: `Singular` exige una geodésica causal que termina en parámetro finito con `t²·|kretsch|` no acotado, y `Seen` exige que desde todo suceso salga un rayo nulo futuro-completo. La explosión de curvatura es genuina, no un artefacto de coordenadas declarado.
- **Continuo de futuros**: en `CauchyHorizonBranching.lean`, `Branching` y `ObservableBranches` indexan las extensiones por `ℕ → Bool` (un continuo) y exigen `Pairwise (fun i j => ¬ Mutual (X i) (X j))`, donde `Mutual` es inmersión conforme suave en ambos sentidos. Es decir, las extensiones no difieren trivialmente: ninguna se sumerge conformemente en otra. Además `BranchObservation` exige que observadores en un conjunto abierto de medida plena distingan las ramas por lecturas de marea distintas tras el horizonte. Esto es más fuerte que «existen dos extensiones».
- **Datos asintóticamente planos** en la familia entrante: `Asymptotics` impone masa ADM positiva, momento ADM nulo y decaimiento cuantitativo `r^(1.6+j)` para la métrica y `r^(2.6+j)` para `k`, a todo orden de derivación. Es una noción seria de planitud asintótica, no decorativa.

## (2) Lo declarado o condicional: dónde el enunciado es más débil que el titular

- **Todo el andamiaje geométrico es casero.** `Mfd` es una variedad definida en el propio archivo con atlas solo `C¹`-compatible (`compat` exige `ContDiffOn ℝ 1`), y la suavidad se recupera con condiciones adicionales (`Regular`, `CdOn ∞`). `Lor`, `Causal`, `Chron`, `Cauchy`, `depend`, `horizon`, `kretsch` son definiciones propias. Nada de esto es Mathlib ni una biblioteca revisada: la equivalencia con las nociones clásicas (desarrollo de Cauchy maximal, horizonte de Cauchy, causalidad fuerte) está sin auditar, igual que pasaba con las definiciones propias de Sha y periodo en la familia 387.
- **La maximalidad es relativa y de regularidad finita.** `MG` (desarrollo maximal) solo exige terminalidad frente a desarrollos `DevAt 40`, es decir, de clase `C⁴⁰`, no frente a todos los desarrollos suaves. Clásicamente, la censura fuerte se formula para el desarrollo maximal globalmente hiperbólico único (Choquet-Bruhat–Geroch) y extensiones de regularidad especificada; aquí el «maximal» formal podría ser más pequeño que el clásico, lo que haría la extensión más fácil de obtener. Es el hueco semántico más importante encontrado.
- **«Abierto» es en una topología propia.** `WideOpen` usa una norma ponderada diádica (`wideSq`, con pesos por zonas anulares y derivadas hasta orden `j`) y exige apertura solo dentro de los datos que ya cumplen `Wide j`. No es la topología de Sobolev o de Fréchet habitual en la literatura de estabilidad; que el conjunto sea abierto en el sentido clásico de genericidad está sin comprobar. Además el teorema es `∀ᶠ j in atTop`: para cada orden `j` grande hay un abierto, no un único abierto que sirva para todos los órdenes a la vez.
- **La extensión del teorema principal es una sola y en la misma variedad.** `SmoothExtension` pide un superconjunto `S ⊃ M` en la misma variedad ambiente con la misma métrica, `depend S (range σ) = M` y horizonte igual a la frontera. El continuo de extensiones inequivalentes está en el segundo archivo, no en el teorema conjunto; el titular «fallan ambas en el mismo abierto» combina dos archivos con familias distintas (la de pliegues incluso tiene una región negra abierta donde no todo se ve).
- **`FiniteArrival` y la «última rebanada» son nociones intrínsecas nuevas**, definidas para sustituir al infinito nulo futuro conforme. Que midan lo mismo que el tiempo de Bondi clásico es parte de lo reclamado, no algo establecido fuera.

## (3) Hueco pendiente y siguiente prueba verificable

Tres cerraduras, como en nuestras auditorías anteriores, y ninguna está cerrada para la 390:

1. **Lógica**: sin recompilación externa de los desafíos (Sutherland no tiene entradas para 388–391 a 1 de enero de 2027; búsqueda fresca de hoy sin verificación externa localizada). Falta Comparator, replay por módulos y `#print axioms` por un tercero.
2. **Semántica**: equivalencia de las definiciones propias con las clásicas sin auditar, con el punto débil concreto de la maximalidad `C⁴⁰` y la topología ponderada propia. Siguiente prueba verificable: comprobar si `MG` con terminalidad `C⁴⁰` implica la maximalidad clásica para datos suaves, o exhibir la diferencia; y si `WideOpen` implica apertura en una topología de Sobolev estándar.
3. **Aceptación**: sin lectura humana completa ni revisión por pares; los manuscritos son, en palabras del propio repositorio, datos de investigación en bruto.

Veredicto: **reclamación seria y bien formulada en su propio lenguaje, condicional a definiciones propias cuya equivalencia clásica está sin auditar; no una refutación aceptada de la censura cósmica.** El enunciado no es vacuo ni trivial —las ligaduras, la explosión de Kretschmann y la inequivalencia conforme por pares son contenido real—, pero el titular clásico necesita las tres cerraduras.

## Fuentes

- `openai/math` commit `a2bbc6f`: `lean/docs/390.md` y `lean/ComparatorChallenges/{CosmicCensorship,CauchyHorizonBranching,AntiDeSitterCosmicCensorship,VacuumWaveFocusing,StableNakedSingularities,MultipleVacuumSingularities,BlackHoleFormation}.lean`.
- Estado de verificación externa a 1 de enero de 2027: sin verificación independiente localizada para las familias 388–391 (búsqueda fresca de hoy; Sutherland sin entradas nuevas).
