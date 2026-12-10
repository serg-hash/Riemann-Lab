# Dependencia central de la prueba Lean: `exotic_four_sphere_exists`

Finalizado el jueves 10 de diciembre de 2026 a partir del borrador preparado por la investigación proactiva el miércoles 9 de diciembre (12:29–16:32 CET), con la sección (6) añadida hoy. Guardado en `serg-hash/Riemann-Lab` como `research/2026-12-10-dependencia-exotic-sphere.md`.

Commit fijado: `231fff3d84657fd4e36282e32c099d048bbe6b68` en `openai/math`.

No es matemática nueva: precisa dónde vive todo el contenido matemático de la prueba formal, que es el siguiente paso anotado en la entrega del 9 de diciembre (leer `CountTransfer/Calibration.lean` y la definición de `filling`).

## Intuición primero

La prueba Lean de que la conjetura suave en 4D es falsa no construye nada por sí misma: es un envoltorio de unas 17 líneas que toma un teorema de existencia ya demostrado en otro módulo y lo adapta al enunciado del reto. Todo el contenido — la variedad exótica, el llenado por toros y el conteo de monopolos — vive en ese teorema. Auditar la prueba es, en la práctica, auditar ese teorema.

## (1) Lo demostrado o reproducido

**El archivo de la prueba, leído entero en el commit fijado.**
`lean/OAI/Geometry/SmoothPoincare.lean`, 117 líneas. Importa
`Mathlib.Geometry.Manifold.PoincareConjecture` y `OAI.Yamabe.ExoticSphere`.
El teorema (líneas 99–115):

```lean
theorem smooth_dimension_four_false : ¬ SmoothConjectureFor.{u} 4 := by
  intro h
  obtain ⟨M, t, c, hm, ⟨e⟩, hd⟩ := Yamabe.exotic_four_sphere_exists
    -- The filling lives in Type, while the conjecture quantifies over Type u.
  let f := liftDiffeomorph.{u} (M := M)
  let g := f.toHomeomorph.trans e
  have : T2Space (ULift.{u} M) := g.symm.t2Space
  obtain ⟨d⟩ := h (ULift.{u} M) g.toHomotopyEquiv
  exact hd ⟨f.symm.trans d⟩
```

Lectura línea a línea, sin inferir lo que no se ha leído:

- `obtain ⟨M, t, c, hm, ⟨e⟩, hd⟩ := Yamabe.exotic_four_sphere_exists`:
  el teorema de existencia entrega una 6-tupla. Solo dos componentes se usan
  de forma visible aquí: `⟨e⟩`, un homeomorfismo entre `M` y la esfera
  estándar, y `hd`, la prueba de que `M` no es difeomorfa a la esfera
  estándar. `t`, `c` y `hm` ya están identificados (véase la sección (4)): `M` es `filling`; `t` es la
  topología (`TopologicalSpace filling`, por `inferInstance`); `c` es la
  estructura de cartas (`ChartedSpace Coord4 filling`, por
  `inferInstance`); `hm` es `IsManifold (𝓡 4) ∞ filling`, el primer
  conyunto de `ExoticFourSphere filling`. No hay ninguna componente de
  conteo en la 6-tupla: el conteo vive dentro de la prueba de `hd`, vía
  `Calibrated.not_diffeomorphic_sphere`.
- `liftDiffeomorph` y el `ULift`: puro cambio de universo. El `filling` vive
  en `Type`, mientras la conjetura cuantifica sobre `Type u`; el levantamiento
  es un difeomorfismo formal entre `M` y su `ULift`, con la misma expresión en
  coordenadas que la identidad. No hay contenido geométrico aquí.
- El argumento es por contradicción: si la conjetura fuera cierta, `M`
  sería difeomorfa a la esfera, lo que contradice `hd`.

**La nota de alcance 381.md, leída en el mismo commit**
(`lean/docs/381.md`): «As in *The exact Yamabe invariant of an exotic
four-sphere*, the construction uses torus fillings to produce a smooth
manifold homeomorphic to the standard four-sphere. The Lean proof also uses
a nonabelian monopole count. It rules out a diffeomorphism to the standard
sphere directly, without computing the Yamabe invariant.» Es decir: la ruta
formal es llenados de toros + conteo de monopolos, sin el invariante de
Yamabe. Esto ya se sabía; lo nuevo es que ahora está anclado en el archivo
exacto que lo ejecuta.

**Un dato nuevo de la auditoría independiente (sysnote, 7 dic 2026).**
Go Check Yourself, además de reconstruir la prueba y pasarla por tres
verificadores de núcleo, «checked in Lean that the witness is compact,
Hausdorff and second-countable». Es una comprobación en máquina de las
propiedades del testigo `M`, más fuerte que el argumento por H₄ de la
auditoría semántica del 9 de diciembre (que deducía compacidad, conexión y
orientabilidad de H₄(M) ≅ ℤ). Cierra por vía formal la preocupación de que
el enunciado admitiera una variedad patológica. GCY sigue listando el
problema como abierto a falta de revisión humana.

## (2) Lo condicional o solo numérico

Nada cambia aquí: el valor exacto de Yamabe σ(X) = −8√2π, la infinitud de
esferas y el conteo ±1 módulo 3 del manuscrito siguen fuera del objetivo
formal. La dependencia que se precisa hoy no los verifica: solo localiza
dónde habría que mirar para verificar el conteo que la prueba Lean sí usa.
El conteo Lean quedó confirmado como distinto
del del manuscrito: grado absoluto 2 (`Fredholm.count? … = some 2`, índice
cero y positividad de gauge), frente al ±1 módulo 3 del manuscrito de
Yamabe (véase la sección (4)).

## (3) La laguna pendiente y un próximo test verificable

Los puntos 1 y 2 de esta sección quedaron **resueltos** (véase la sección (4)). Queda por leer el módulo que contiene todo el contenido:

1. ~~**Abrir `lean/OAI/Yamabe/ExoticSphere.lean`…**~~ **Resuelto:** el
   enunciado es `⟨filling, inferInstance, inferInstance,
   filling_has_degree_two_and_is_exotic.2.2⟩`; `filling` es la variedad
   testigo y el conteo es `CountTransfer.Calibrated filling` (grado 2
   absoluto). La definición de `filling` ya
   está leída (véase la sección (5)): `filling` es `filledManifold`,
   la variedad cerrada X(3,4,0). Queda por leer la prueba de
   `calibrated_of_transfer` más allá de su enunciado.
2. ~~**Localizar `CountTransfer/Calibration.lean`.**~~ **Resuelto:** el archivo existe en el commit fijado, en
   `lean/OAI/Yamabe/CountTransfer/Calibration.lean` (301 líneas, leído
   entero). «Grado 2» quedó confirmado contra el archivo:
   `Fredholm.count? … = some 2`, conteo absoluto de grado dos (índice
   cero y positividad de gauge), distinto del ±1 módulo 3 del manuscrito
   de Yamabe.
3. **Seguimiento de la comunidad, sin novedad desde el 7 de diciembre:**
   Formal Conjectures listó la conjetura como refutada el 7 de diciembre
   (su contribuidor comprobó los enunciados contra los PDF pero no compiló
   la librería Lean); el blueprint público de Kim Morrison
   (`kim-em/exotic-s4`) para la ruta Khovanov sigue en curso sin resultado.
   Ningún topólogo nombrado ha afirmado que el argumento sea correcto.
   Actualización 10 dic: la reclamación de Yamabe IIS-C-3580 sigue sin
   comprobación (consultada el 10 dic 2026, 09:58 UTC); Morrison sigue en
   curso sin actualización pública desde el 5 de diciembre.

## (4) El teorema de existencia, leído entero (9 dic 2026, 14:29–14:31 CET)

**`lean/OAI/Yamabe/ExoticSphere.lean` (47 líneas).** El teorema central:

```lean
theorem filling_has_degree_two_and_is_exotic : Nonempty (DoubleFilling filling) ∧
    CountTransfer.Calibrated filling ∧ ExoticFourSphere filling := by
  have topo := filling_homeomorphic
  have degree := CountTransfer.calibrated_of_transfer filling topo
    (Localization.count_transfer_hypotheses filling_calibration)
  refine ⟨doubleFilling_of_surgery, degree,
    charted_isManifold filling (Rn.vec 4).toContinuousLinearEquiv, topo, ?_⟩
  rintro ⟨φ⟩
  exact degree.not_diffeomorphic_sphere (RoundSphere.diffeomorphicSphere_of_diffeomorphism φ)

/-- There is a smooth four-manifold homeomorphic but not diffeomorphic to the standard sphere. -/
theorem exotic_four_sphere_exists : ExoticFourSphereExists :=
  ⟨filling, inferInstance, inferInstance, filling_has_degree_two_and_is_exotic.2.2⟩
```

La docstring: «The prescribed surgery realizes an exotic four-sphere with
calibrated absolute degree two.» La no-difeomorfía (`hd`) se deduce del
conteo calibrado: si hubiera un difeomorfismo `φ`, `degree.not_diffeomorphic_sphere`
lo contradice.

**`lean/OAI/Yamabe/FourSphere.lean` (27 líneas).** Las definiciones que
fijan el significado de la 6-tupla:

```lean
def ExoticFourSphere (X : Type) [TopologicalSpace X] [ChartedSpace Coord4 X] : Prop :=
  IsManifold (𝓡 4) ∞ X ∧ Nonempty (X ≃ₜ Sphere4) ∧ ¬ Nonempty (X ≃ₘ⟮𝓡 4, 𝓡 4⟯ Sphere4)

def ExoticFourSphereExists : Prop :=
  ∃ (X : Type) (_ : TopologicalSpace X) (_ : ChartedSpace Coord4 X), ExoticFourSphere X
```

con la nota: «Exoticity is unoriented. The homeomorphism also implies
compactness, Hausdorff separation and second countability.» Esto confirma
por definición — no solo por el argumento H₄ del 9 de diciembre — que el
testigo es compacto, Hausdorff y segundo numerable. `Sphere4` es la esfera
unidad estándar en `EuclideanSpace ℝ (Fin 5)`.

**`lean/OAI/Yamabe/CountTransfer/Calibration.lean` (301 líneas).** Qué es
exactamente «grado 2»:

- `Calibrated (X : MeasuredManifold.{0} E4) : Prop := ∃ (s : CountTransfer)
  (ρ ε : ℝ), s.Hypotheses ρ ε ∧ s.filling .new = X ∧ s.Certificate`.
- `Certificate` extiende `DegreeTwoEndpoint` con unicidad en la carga
  objetivo: estructura canónica regular, carga `= target`, y para todo
  fibrado `B` regular con la misma rotación y carga, `B` es gauge-equivalente
  a la canónica **y** `Fredholm.count? (s.equation .new) B Set.univ … = some 2`
  («index zero and gauge positivity as well as numerical absolute degree
  two»).
- `calibrated_of_transfer (X) (ht : TopologicalSphere X) (H : AdmitsTransfer X) :
  Calibrated X` — el conteo se transfiere a cualquier esfera topológica que
  admita la transferencia; la cabecera del archivo subraya que «we do not
  have to assume a diffeomorphism to the sphere for the count part».
- `Calibrated.not_diffeomorphic_sphere : Calibrated X → ¬ DiffeomorphicSphere X`,
  vía `not_degreeTwoEndpoint_of_diffeomorphicSphere`.

**Qué sigue sin verificarse:** la definición de `filling` y la cirugía que
la produce ya están leídas (véase la sección (5)). Queda el contenido de
`CountTransfer.Hypotheses` / `count_two` (la transferencia del conteo
desde el modelo) y, un nivel más abajo, la construcción de `blockManifold`
y del toro de arco (`ArcTorus.Manifold`), y la prueba de
`Holonomy.simplyConnected_filling`.

## (5) Qué es `filling` — X(3,4,0) (9 dic 2026, 16:30–16:32 CET)

**`lean/OAI/Yamabe/Surgery/FillingCalibration.lean` (86 líneas).** La
definición y los dos teoremas que la usan:

```lean
/-- The closed manifold X(3,4,0) with the specified smooth structure.
See `OAI.Yamabe.Surgery.ExceptionalCap.Filling`. -/
@[expose] public def filling : MeasuredManifold.{0} (Rn 4) :=
  filledManifold

/-- The filling is simply connected and has Euler characteristic two.
Sphere recognition therefore gives a homeomorphism to the standard sphere. -/
public theorem filling_homeomorphic : Nonempty (filling ≃ₜ Yamabe.Sphere4) :=
  recognize Holonomy.simplyConnected_filling

public theorem filling_calibration : Localization.GeometricInput filling := by
  change Localization.GeometricInput filledManifold
  obtain ⟨B, hB, h⟩ := exists_reference
  ...
```

El homeomorfismo con la esfera estándar se deduce por reconocimiento de
esferas: `filling` es simplemente conexa (`Holonomy.simplyConnected_filling`,
aún sin leer) y tiene característica de Euler 2. `filling_calibration`
aporta la entrada geométrica para la transferencia del conteo: geometría
de referencia (`exists_reference`), geometría de perforación
(`Drilling.exists_drilling_geometry`) y un tubo de esquina cortado a la
escala adecuada, que realiza los dos llenados emparejados
(`PairedFillings`).

**`lean/OAI/Yamabe/Surgery/ExceptionalCap/Filling.lean` (48 líneas).**
La construcción, en tres pasos:

```lean
/-- Fill the corner by the `p=3` cap instead of the `p=2` cap. -/
@[expose] def surgery : TorusSurgery arcFilling AmbientCapPoint :=
  Drilling.cornerSurgery arcFillingChart.width (Drilling.capped 1 arcFillingChart.raw)

/-- The actual corner surgery. -/
def operation : surgery.Operation (Rn 4) :=
  surgery_good.operate

/-- The closed manifold X(3,4,0). -/
abbrev filledManifold : MeasuredManifold.{0} (Rn 4) :=
  operation.manifold
```

La cabecera del archivo lo resume: «The two glued products of pairs of
pants form `blockManifold`. Replacing the tube around the arc torus with
slope `μ + λ` gives `arcFilling`. The surgery below replaces the
exceptional corner with a cap of slope `3τ + 4c`.» Es decir: dos productos
de pares de pantalones pegados forman `blockManifold`; sustituir el tubo
alrededor del toro de arco por la pendiente μ + λ da `arcFilling`; y la
cirugía de esquina con la tapa `p = 3` (pendiente 3τ + 4c) en lugar de la
tapa `p = 2` da la variedad cerrada X(3,4,0). La variedad queda fijada al
variar la escala del collar alrededor de la esquina.

**`lean/OAI/Yamabe/Surgery/FillingMarking.lean` (247 líneas).** Las dos
fórmulas de pegado que `doubleFilling_of_surgery` verifica para el
testigo:

- En el toro de arco, el meridiano μ cruza la mitad superior del disco
  normal y la longitud λ aumenta el ángulo largo en uno; en `attach_arc`
  el desplazamiento del ángulo largo da una vuelta alrededor del
  meridiano, pendiente μ + λ.
- En la esquina excepcional, `exceptionalChart.raw` identifica `(z,c,f)`
  con `(-z,c,f+1/2)`; τ es medio giro en z y menos medio giro en f. El
  meridiano viejo tiene pendiente 2τ + f. Con los ángulos del toro nuevo
  fijos, `attach_corner` envía una vuelta del meridiano nuevo a 3/2
  vueltas en z, 4 vueltas en c y −3/2 vueltas en f, pendiente 3τ + 4c.

`DoubleFilling X` es una estructura con los dos tubos originales (arco y
esquina), una marca `blockManifold ≃ X` que es difeomorfismo local fuera
de los toros núcleo, y los dos tubos nuevos con sus fórmulas de pegado.
`doubleFilling_of_surgery` la construye con
`mark := ArcTorus.operation.mark.trans operation.mark` (la composición de
las dos marcas de cirugía). Esto es lo que el primer conyunto de
`filling_has_degree_two_and_is_exotic` afirma: `Nonempty (DoubleFilling
filling)`.

## (6) Qué es `blockManifold` — un cociente elegido por elección clásica (10 dic 2026)

**`lean/OAI/Yamabe/Surgery/BlockAssembly.lean` (leído entero hoy).**

```lean
def BlockQuotient.chosen : BlockQuotient := blockQuotient_exists.some

/-- Smooth manifold obtained by the closed-block identifications. -/
@[expose] def blockManifold : Type := BlockQuotient.chosen.manifold
```

- `blockManifold` es la variedad subyacente del testigo seleccionado por elección clásica (`.some`, es decir, `Classical.choice`) a partir de la prueba de existencia `blockQuotient_exists : Nonempty BlockQuotient`. No hay una fórmula cerrada que la exhiba: se selecciona un cociente que satisface la estructura `BlockQuotient`.
- La construcción (`BlockGluing.construct`) parte de un núcleo de puntos (`BlockPoint`, con un `core` no vacío), aplica el teorema de topología de pegado `StarGlue` a un pegado certificado (`full.exists_good`) y levanta la estructura suave al cociente por descenso de atlas (`g.desc smooth`): si los generadores de pegado son gérmenes suaves, la estructura de variedad suave desciende al cociente. El modelo se normaliza a `Rn 4` por recarta (`rechart`).
- La estructura `BlockQuotient` certifica: variedad (`manifold`), Hausdorff (`t2`), segundo numerable (`second`), compacta (`compact`), modelo regular sin borde, y un mapa de bloque `blockMap : BlockPoint → blockManifold` sobreyectivo, difeomorfismo local en el núcleo, con las identificaciones caracterizadas exactamente por la clausura de equivalencia de los pasos de pegado (`blockMap_eq_iff`).
- Consecuencia para la auditoría: la variedad testigo no viene dada por una presentación explícita, sino seleccionada a partir de una prueba de existencia de un cociente con las propiedades requeridas. La elección en sí no añade contenido matemático — cualquier testigo de `Nonempty BlockQuotient` da una variedad con la misma estructura certificada — pero auditar «qué variedad es» exige auditar el cociente y sus identificaciones (las fórmulas de pegado de la sección (5) y la corrección del descenso de atlas), no una definición cerrada. Los teoremas posteriores (simplemente conexa, χ = 2) se prueban a partir de esa estructura certificada.
- **Qué queda por debajo:** la definición del núcleo y de los pegados (`BlockPoint`, `StarGlue`, `BlockQuotientTopology`), la prueba de `Holonomy.simplyConnected_filling` y el contenido de `CountTransfer.Hypotheses` / `count_two`.

## Fuentes consultadas (2026-12-09, 12:29–12:35 UTC)

- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Geometry/SmoothPoincare.lean (leído entero, 117 líneas)
- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/docs/381.md (nota de alcance)
- https://sysnote.net/news/openai-says-its-model-disproved-the-smooth-4d-poincare-conjecture-the-lean-proof (7 dic 2026: reconstrucción independiente, 2.545 archivos, ~417.000 líneas, `#print axioms` solo con los tres axiomas estándar; GCY comprobó en Lean que el testigo es compacto, Hausdorff y segundo numerable; Comparator no ejecutado)
- https://qed.bot/s/topology-smoothpoincare4 (ficha: la prueba aplica `OAI.Yamabe.exotic_four_sphere_exists`, construida a partir de una cirugía 'filling' y un conteo calibrado de monopolos)

## Fuentes añadidas en la actualización (2026-12-09, 13:29–13:31 UTC)

- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/ExoticSphere.lean (leído entero, 47 líneas: `filling_has_degree_two_and_is_exotic` y `exotic_four_sphere_exists`)
- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/FourSphere.lean (leído entero, 27 líneas: `ExoticFourSphere` y `ExoticFourSphereExists`)
- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/CountTransfer/Calibration.lean (leído entero, 301 líneas: `Calibrated`, `Certificate`, `calibrated_of_transfer`, `Calibrated.not_diffeomorphic_sphere`)

## Fuentes añadidas en la segunda actualización (2026-12-09, 15:30–15:32 UTC)

- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/Surgery/FillingCalibration.lean (leído entero, 86 líneas: `filling := filledManifold`, `filling_homeomorphic`, `filling_calibration`)
- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/Surgery/ExceptionalCap/Filling.lean (leído entero, 48 líneas: `surgery`, `operation`, `filledManifold` = X(3,4,0))
- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/Surgery/FillingMarking.lean (leído entero, 247 líneas: `DoubleFilling`, pendientes μ + λ y 3τ + 4c, `doubleFilling_of_surgery`)

## Fuentes añadidas el 10 de diciembre de 2026

- https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/OAI/Yamabe/Surgery/BlockAssembly.lean (leído entero: `blockManifold`, `BlockQuotient.chosen`, `BlockGluing.construct`, descenso de atlas)
- https://isitsolved.com/claims/3580 (consultada el 10 dic 2026, 09:58 UTC: sigue sin comprobaciones)
