# Auditoría de enunciado — Hipótesis de Riemann extendida de OpenAI (familia 384)

Archivado en Riemann-Lab por decisión de Sergio el 13 de diciembre de 2026.

13 de diciembre de 2026. Auditoría pedida por Sergio («Audítalo ahora») tras el
aviso de matemática nueva de esta mañana. Auditoría de enunciado ante todo,
como la que cerró la brecha semántica de `SmoothConjectureFor` el 9 de
diciembre: no basta que el código compile; hay que comprobar que los
enunciados Lean dicen lo que la hipótesis dice.

## Veredicto honesto en pocas líneas

La intuición: hay dos candados. El primero —que la prueba Lean sea
lógicamente válida— lo han re-ejecutado anoche dos equipos externos
independientes y todo pasó. El segundo —que los enunciados formales digan
exactamente lo que la hipótesis de Riemann y su extensión dicen— es el que
audito aquí, y para el enunciado clásico queda cerrado: es literalmente el
`RiemannHypothesis` de Mathlib, anterior al anuncio. El enunciado extendido
está bien construido (cuantifica sobre cualquier continuación holomorfa de
la serie de Dedekind, que es única si existe), y los de Hecke y Artin usan
definiciones propias razonables, con la cautela declarada de que los polos
de Artin sobre la recta crítica no quedan excluidos. Lo que falta no es
lógica formal: es lectura humana del manuscrito de 145 páginas y aceptación
de la comunidad. **No afirmo que Riemann esté resuelta**; afirmo que, si el
kernel de Lean es sólido y las definiciones de Mathlib significan lo que
deben, los cinco enunciados están probados, y el clásico es el problema del
milenio tal como Mathlib lo formula.

## Qué se publicó

- El 12 de diciembre de 2026 OpenAI añadió doce manuscritos a `openai/math`
  (familias 382 trascendencia, 383 diofántico —abc, Vojta, Zilber–Pink— y
  384 Riemann extendida), fusión a las 17:28 UTC, commit
  `0a7d702ba75db81ba09de7600adeefcd637588c1`
  (https://github.com/openai/math/blob/main/history.md).
- Familia 384: *The extended Riemann hypothesis for Dedekind zeta
  functions*, 145 páginas, fechado el 11 de diciembre, autor «OpenAI»,
  modelo interno sin publicar; el repositorio lo presenta como «raw
  research data» y difiere a la comunidad en crédito y precedencia.
  Descargado a `~/workspace/manuscripts/openai-riemann-extendida/extended-riemann-hypothesis.pdf`
  (1,3 MB, SHA-256 `95af7eae4661b66b4a4b2e21ca84f96dcb7558a5cde6b7ef7611898bea903ac1`)
  e indexado en `~/workspace/manuscripts/README.md` §5.
- Teorema 1.1 del manuscrito: para todo cuerpo numérico K, todo cero de
  ζ_K(s) en la banda 0 < Re s < 1 está en Re s = 1/2; K = ℚ da RH.
  Corolario 1.2: ceros de funciones L de Hecke de orden finito y ceros y
  polos de funciones L de Artin en la banda, sobre la recta; «Our argument
  does not exclude poles on the critical line».
- Método declarado: Stepanov/Bombieri (como en la RH para curvas) llevado
  a los enteros con tensores en lugar de un solo determinante, conectado
  con la geometría euclídea de tensores de la familia 379/382. Refuerza su
  región libre de ceros anterior Re s > 7/8 [QRH] para Dirichlet y Hecke
  sobre ℚ(√−3).
- Alcance Lean en `lean/docs/384.md`: cinco teoremas en dos archivos
  challenge, `lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean`
  (116 líneas) y `lean/ComparatorChallenges/HeckeArtin.lean` (111 líneas).
  Leí ambos directamente en el commit `0a7d702`; los `sorry` están solo en
  los challenge, donde representan las pruebas a suministrar. Coinciden con
  la transcripción de la página de Sutherland.

## Auditoría de enunciado, teorema a teorema

### 1. Clásico: `theorem riemannHypothesis : RiemannHypothesis`

Brecha semántica cerrada. `RiemannHypothesis` es el tipo de Mathlib,
verificado en la fuente
(`Mathlib/NumberTheory/LSeries/RiemannZeta.lean:188`):

```lean
def RiemannHypothesis : Prop :=
  ∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2
```

`riemannZeta` es la continuación analítica genuina (vía Hurwitz), diferenciable
fuera de s = 1; los ceros triviales −2, −4, … y el polo s = 1 quedan
excluidos explícitamente. Es la formulación comunitaria anterior al anuncio,
la misma que usa el archivo de Alpöge. Si el kernel es sólido, esto es la
hipótesis de Riemann del milenio, no una variante debilitada.

### 2. GRH: `generalized_riemann_hypothesis`

```lean
theorem generalized_riemann_hypothesis (q : ℕ) [NeZero q] (χ : DirichletCharacter ℂ q)
    (hχ : χ.IsPrimitive) (s : ℂ) (hs : χ.LFunction s = 0)
    (hs_nontrivial : s ∉ Int.cast '' trivialZeros χ) :
    s.re = 1 / 2
```

`DirichletCharacter`, `IsPrimitive` y `χ.LFunction` son de Mathlib;
`LFunction` es la continuación genuina (vía Hurwitz,
`Mathlib/NumberTheory/LSeries/DirichletContinuation.lean:65`), y para
q = 1 coincide con `riemannZeta` (`LFunction_modOne_eq`). La única
definición propia es `trivialZeros`, elemental y correcta por paridad
(q = 1: pares negativos; χ impar: impares negativos; χ par no trivial:
pares no positivos). Matiz de auditoría: no hay cláusula s ≠ 1; para
χ primitivo no trivial la L es entera y no hace falta, y el caso borde
q = 1 se reduce a `riemannZeta`, cuyo valor regularizado en s = 1 no anula
la función (si lo hiciera, el enunciado sería falso y no habría prueba que
verificar; conviene confirmar el valor exacto en `riemannZeta_one` al leer
el código, pero no es un agujero aprovechable).

### 3. Extendido: `extended_riemann_hypothesis`

```lean
def IsDedekindZeta (K : Type*) [Field K] [NumberField K] (Z : ℂ → ℂ) : Prop :=
  DifferentiableOn ℂ Z {1}ᶜ ∧ ∀ s : ℂ, 1 < s.re → Z s = NumberField.dedekindZeta K s

def ExtendedRiemannHypothesis (K : Type*) [Field K] [NumberField K] : Prop :=
  ∀ Z : ℂ → ℂ, IsDedekindZeta K Z → ∀ s : ℂ, 0 < s.re → s.re < 1 → Z s = 0 → s.re = 1 / 2
```

La intuición: Mathlib solo tiene la serie de Dedekind
(`Mathlib/NumberTheory/NumberField/DedekindZeta.lean:57`, conteo de ideales
por norma, valor basura 0 para Re s ≤ 1, con un TODO explícito de sustituirla
por la continuación meromorfa). Como no hay continuación construida en
Mathlib para ningún K general, el enunciado cuantifica sobre **toda**
función Z holomorfa en ℂ ∖ {1} que coincida con la serie donde esta
converge. Por el teorema de identidad, tal Z es única si existe; es decir,
el enunciado habla de la continuación verdadera sin necesidad de construirla
en el enunciado. La banda es abierta, 0 < Re s < 1: el polo en s = 1 y los
ceros triviales quedan fuera por construcción, y los ceros con Re s ≥ 1 son
imposibles por el producto de Euler (clásico). Es la formulación estándar
equivalente.

Matiz de auditoría, el punto exacto a vigilar: el enunciado **no afirma la
existencia** de la continuación (a diferencia de Hecke/Artin, que sí afirman
∃L). En lógica pura, si ninguna Z cumpliera `IsDedekindZeta`, el enunciado
sería vacío. No es un agujero aprovechable: la existencia es el teorema
clásico de Hecke, y la prueba Lean debe funcionar para toda Z que cumpla las
hipótesis, que es exactamente el contenido real de la hipótesis; no se puede
demostrar el ∀Z sin tratar la Z verdadera. El enunciado tampoco afirma que
s = 1 sea polo simple ni el valor del residuo: solo localiza ceros, que es
lo que la hipótesis dice.

### 4. Hecke: `exists_heckeLFunction`

Definiciones propias, razonables y estándar: `HeckeCharacter K` es un
carácter continuo de orden finito del grupo de idèles, trivial en idèles
principales; el factor de Euler en un primo finito v es
1 − χ(ϖ_v)·N(v)^(−s) si χ es no ramificado en v (trivial en unidades
locales) y 1 si es ramificado, para todo uniformizante ϖ_v — el factor
local clásico de la L de Hecke. El teorema afirma ∃D con esos factores y
que, omitiendo cualquier conjunto finito S de factores, existe L meromorfa
en todo ℂ (`MeromorphicNFOn L Set.univ`), igual al producto de Euler
restante para Re s > 1 y no nula allí, holomorfa en toda la banda abierta
y `RegularOffCriticalLine L` (sin ceros ni polos en la banda fuera de la
recta). La existencia de la continuación sí se afirma aquí. Omitir factores
finitos no debilita la localización: los ceros de un factor omitido
1 − αN^(−s) con |α| = 1 están en Re s = 0, fuera de la banda abierta.

### 5. Artin: `exists_artinLFunction`

Para toda extensión de Galois finita F/K y toda representación compleja
finito-dimensional ρ de Gal(F/K), existen denominadores de Euler
det(1 − N(v)^(−s)·ρ(Frob_w)|_{V^{I_w}}) (invariantes de inercia, Frobenius
aritmético, para todo primo w sobre v) y, omitiendo cualquier conjunto
finito de factores, una continuación meromorfa L con
`RegularOffCriticalLine L`: ceros **y polos** en la banda solo sobre la
recta crítica. Lo que queda fuera, declarado por el propio manuscrito: los
polos sobre la recta no se excluyen; esto no es la conjetura de holomorfía
de Artin ni una GRH completa para Artin. Es exactamente el corolario que se
deduce de ζ_F (Proposición 3.4 del manuscrito), ni más ni menos.

## Qué comprobaron Rubinstein y Sutherland, y qué no

Ambos corrieron las comprobaciones con Claude Code (agentes) sobre máquinas
distintas, partiendo del repositorio público en el commit `0a7d702`, Lean
v4.34.1, Mathlib `d13f23b7`. La independencia es de ejecución, máquina y
scripts, no de método: ninguno leyó las ~200.000 líneas de prueba.

- **Michael Rubinstein** (Waterloo, actualizado 12 dic 22:19 UTC,
  https://mrubinst.github.io/openai-erh-lean-check): 1.083/1.083 módulos
  compilan sin errores; `#print axioms` de los cinco teoremas (y del interno
  `dedekindZeta_criticalLine`) solo `propext`, `Classical.choice`,
  `Quot.sound`, sin `sorryAx`; replay por el kernel de los 1.083 módulos
  aceptado; Comparator acepta ambos challenge («Your solution is okay!»);
  cinco comprobadores independientes aceptan la prueba exportada (nanoda,
  con-ron, con-leche, kernel de Lean y su build paranoico); lean4lean para
  4.34 replays 820.536 declaraciones, Mathlib incluido, sin error. Escaneo
  estático: sin `axiom`, `admit`, `native_decide`, `unsafe`, etc.; un
  `opaque` con cuerpo (lo comprueba el kernel como definición) y cinco
  archivos de tácticas (solo producen términos que el kernel verifica).
  Su checklist marca «The theorem statements say what they should — Read by
  hand», y a la vez escribe que leer los enunciados es tarea humana y que
  la máquina solo establece que las pruebas demuestran *estos* enunciados
  desde los tres axiomas.
- **Andrew Sutherland** (MIT, 12 dic 21:00 UTC, https://math.mit.edu/~drew/erh):
  «all pass»; 1.081 módulos y 199.784 líneas sobre Mathlib y nada más;
  build en sandbox sin red, 0 errores; challenge compilado contra un
  Mathlib prístino separado y Mathlib de la prueba byte-idéntico al
  prístino; `#print axioms` 5/5 solo axiomas estándar; replay kernel y
  lean4lean 2.008/2.008 módulos (incluye 927 del abc construidos en la
  misma máquina); nanoda pasa pese a que la configuración de OpenAI lo
  desactiva; Comparator «Your solution is okay!». El lean4lean de la
  exportación v4.34 no corre por versión, pero el replay por módulos es la
  comprobación lean4lean. Su frase de límite, literal: «The statements
  checked are those in OpenAI's challenge files; whether they say what the
  papers claim is a separate question, not settled by these checks.»

Conclusión de esta sección: el candado lógico está tan bien comprobado como
puede estarlo sin leer la prueba; el candado semántico lo cubre esta
auditoría para el clásico y, en primera lectura, para el resto. Ninguna de
las dos verificaciones dice nada del resto del lote del 12 de diciembre
(abc, Schanuel, Vojta, Zilber–Pink quedan fuera).

## Comparación con Alpöge

- **Texto legible**: Alpöge, nota de 4 páginas sin artículo completo;
  OpenAI, 145 páginas con introducción, esquema y referencias. Por primera
  vez hay algo que la comunidad puede leer y refutar línea a línea.
- **Tamaño Lean**: Alpöge ~17,4 millones de líneas en 175.187 archivos sin
  comentarios; OpenAI ~200.000 líneas en ~1.083 módulos sobre Mathlib. Dos
  órdenes de magnitud menos, y con Comparator y challenge files públicos.
- **Argumento**: ambos descienden de Stepanov (Alpöge: cadenas de theta
  lifts como multiplicidad; OpenAI: Stepanov/Bombieri con tensores). El
  manuscrito §1.1 dice que el argumento es muy distinto del de Alpöge
  incluso en ℚ, que no reclama prioridad y que el trabajo fue independiente
  del anuncio de Alpöge del 7 de diciembre, en el que este anunció
  resultados ERH con Claude compartiendo sus enunciados formales
  (history.md, nota N.B.); esas pruebas de Alpöge «have yet to appear».
  La independencia es afirmación del propio manuscrito, no verificada.
- **Lectura humana**: ninguno de los dos tiene revisión completa. Alpöge
  sigue sin lectura humana de su prueba; OpenAI acaba de publicar el texto
  y nadie ha revisado aún las 145 páginas. El Clay Institute sigue listando
  Riemann como activa en lo que consta en nuestras notas.

## Coordinación con la sesión del milenio de hoy

Comprobado hoy en `serg-hash/Riemann-Lab`: `research/milenio-2026-12-13.md`
aún no existe en main (la sesión de las 09:45 no ha guardado todavía o está
en curso), así que esta auditoría no duplica nada; la sesión podrá construir
sobre ella. Este informe **no** se ha subido a Riemann-Lab: queda en local
hasta que Sergio decida el archivo, como se acordó.

## (1) Probado / reproducido

- Los cinco enunciados Lean exactos, leídos en los challenge files del
  commit `0a7d702`; el clásico es literalmente el `RiemannHypothesis` de
  Mathlib (definición verificada en la fuente de Mathlib).
- Mathlib `dedekindZeta` es solo la serie con valor basura 0 fuera de
  Re s > 1; el enunciado extendido cuantifica sobre cualquier continuación
  holomorfa, única si existe. Formulación correcta y estándar.
- Dos verificaciones externas independientes re-ejecutaron la comprobación
  completa la noche del 12 de diciembre: compilación, `#print axioms` solo
  axiomas estándar, Comparator, kernel y comprobadores independientes,
  todo pasa. Manuscrito descargado, hasheado e indexado.

## (2) Condicional o solo reclamado

- Todo descansa en: kernel de Lean sólido + definiciones de Mathlib
  (ζ, L de Dirichlet, serie de Dedekind, cuerpos numéricos) significando lo
  que deben. Es la asunción explícita de Rubinstein.
- Las definiciones propias de Hecke/Artin son estándar en primera lectura,
  pero su auditoría fina (p. ej. caracteres imprimitivos, factores
  ramificados) es nuestra, de una mañana, no de la comunidad.
- La independencia frente a Alpöge y la novedad del argumento tensorial son
  afirmaciones del manuscrito, sin revisar.
- El resto del lote del 12 de diciembre (abc con cota explícita, Schanuel,
  Vojta, Zilber–Pink) no está cubierto por estas verificaciones ni por esta
  auditoría.

## (3) Hueco pendiente y siguiente prueba verificable

- Hueco: lectura humana del manuscrito de 145 páginas y aceptación de la
  comunidad; auditoría comunitaria del enunciado extendido y de las
  definiciones Hecke/Artin; pronunciamiento del Clay Institute. Hasta
  entonces, Riemann no se declara resuelta en nuestro trabajo.
- Siguiente prueba verificable, en orden: (a) leer la sección 2 del
  manuscrito (esquema completo para ℚ) buscando el paso tensorial clave y
  contrastarlo con el módulo Lean correspondiente
  (`dedekindZeta_criticalLine` y su cadena); (b) confirmar el valor
  `riemannZeta_one` de Mathlib para cerrar el caso borde GRH q = 1;
  (c) vigilar respuestas de la comunidad (Rubinstein/Sutherland ya leyeron
  enunciados; falta quien lea el texto) y cualquier corrección o retirada
  en `openai/math`; (d) si Sergio lo decide, archivar esta auditoría en
  Riemann-Lab.

## Fuentes

- https://github.com/openai/math/blob/main/history.md (familia 384, 12 dic 2026)
- https://raw.githubusercontent.com/openai/math/main/lean/docs/384.md
- `lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean` y
  `HeckeArtin.lean` en el commit `0a7d702ba75db81ba09de7600adeefcd637588c1`
- Manuscrito: `~/workspace/manuscripts/openai-riemann-extendida/extended-riemann-hypothesis.pdf`
- https://math.mit.edu/~drew/erh (Sutherland, 12 dic 21:00 UTC)
- https://mrubinst.github.io/openai-erh-lean-check y
  https://www.math.uwaterloo.ca/~mrubinst/openai_erh/ (Rubinstein, 12 dic 22:19 UTC)
- Mathlib: `Mathlib/NumberTheory/LSeries/RiemannZeta.lean`,
  `Mathlib/NumberTheory/LSeries/DirichletContinuation.lean`,
  `Mathlib/NumberTheory/NumberField/DedekindZeta.lean`
- https://onthewire.ai/article/openai-says-it-has-proved-the-extended-riemann-hypothesis-and-two-independent-ru
