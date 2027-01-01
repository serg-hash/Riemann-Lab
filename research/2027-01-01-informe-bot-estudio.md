<!-- Informe del otro bot de Sergio, recibido el 1 de enero de 2027 tras estudiar el paquete de estudio preparado ese día, y archivado en Riemann-Lab con su aprobación («Sí, archiva el informe de tu bot en Riemann-Lab»). Contenido reproducido tal cual. -->

# Informe de estudio del paquete de laboratorio — 1 de enero de 2027

## Resumen en una frase

En el commit fijado `231fff3d`, la prueba Lean demuestra que la conjetura de Poincaré suave en dimensión 4 es falsa, y el enunciado formal coincide con el clásico. Esa comprobación no alcanza al valor exacto del invariante de Yamabe del manuscrito [E], −8√2π, ni a la no alcanzabilidad en cada clase conforme. La prueba espectral del cuaderno es correcta como implicación, pero solo vale si ese manuscrito acierta. Ningún problema del milenio se da aquí por resuelto.

---

## A. Esferas exóticas en cuatro dimensiones (entregable principal)

### La idea, en sencillo

La pregunta es si existe una «esfera» de cuatro dimensiones que, vista solo como forma (topología), es la esfera normal, pero que como superficie suave tiene «arrugas» que ningún cambio suave puede quitar. OpenAI dice que sí. En el commit fijado hay una prueba en Lean de que existe al menos una. La he leído en la fuente y he comparado lo que dice con el enunciado clásico. Aparte, el manuscrito de Yamabe afirma algo más fuerte: que una de esas esferas tiene un número, el invariante de Yamabe, exactamente igual a −8√2π, y que ninguna clase conforme lo alcanza. Eso no está en la prueba Lean del 4 de diciembre, y nadie lo ha comprobado de forma independiente.

### La afirmación elegida y su enunciado exacto

**Afirmación:** existe una 4-variedad suave homeomorfa a la 4-esfera estándar pero no difeomorfa a ella. Es la negación de la conjetura de Poincaré suave en dimensión 4.

**Enunciado formal**, en `lean/OAI/Geometry/SmoothPoincare.lean` (commit `231fff3d84657fd4e36282e32c099d048bbe6b68`, leído hoy en la fuente):

```lean
/-- Every Hausdorff smooth manifold of dimension n homotopy equivalent to the
standard sphere is diffeomorphic to it. -/
def SmoothConjectureFor (n : ℕ) : Prop :=
  ∀ (M : Type u) [TopologicalSpace M] [T2Space M] [ChartedSpace (ℝ^n) M]
    [IsManifold (𝓡 n) ∞ M], M ≃ₕ 𝕊ⁿ → Nonempty (M ≃ₘ⟮𝓡 n, 𝓡 n⟯ 𝕊ⁿ)

theorem smooth_dimension_four_false : ¬ SmoothConjectureFor.{u} 4
```

**Teorema interno que lo alimenta**, en `lean/OAI/Yamabe/FourSphere.lean` y `ExoticSphere.lean`:

```lean
def ExoticFourSphere (X : Type) [TopologicalSpace X] [ChartedSpace Coord4 X] : Prop :=
  IsManifold (𝓡 4) ∞ X ∧ Nonempty (X ≃ₜ Sphere4) ∧ ¬ Nonempty (X ≃ₘ⟮𝓡 4, 𝓡 4⟯ Sphere4)

theorem exotic_four_sphere_exists : ExoticFourSphereExists
```

### ¿Verifica la prueba Lean esa afirmación?

**Sí, en cuanto al enunciado.** Estos son los puntos que he cotejado:

1. **La definición es la de la comunidad.** `SmoothConjectureFor` está adaptada de Formal Conjectures y de la formalización de Junyan Xu en Mathlib. Mathlib usa la misma forma: variedad Hausdorff, suave C^∞, equivalencia de homotopía con la esfera, y existencia de difeomorfismo. El archivo de desafío del Comparator, `ComparatorChallenges/SmoothPoincare.lean`, repite la misma definición y deja el teorema con `sorry`, como corresponde a un desafío.
2. **«Homotópicamente equivalente» frente a «homeomorfa».** El enunciado principal usa equivalencia de homotopía, y el teorema interno usa homeomorfismo. No es un debilitamiento. Un homeomorfismo es una equivalencia de homotopía, así que la prueba levanta el homeomorfismo del testigo a `≃ₕ`. Según la página de Sutherland (MIT, actualizada el 8 dic 2026), se probó en Lean, solo con Mathlib, que la versión con homotopía y la versión con homeomorfismo son equivalentes. Esa equivalencia pasa por demostrar que una n-variedad topológica Hausdorff homotópicamente equivalente a Sⁿ es compacta.
3. **El testigo no es patológico.** `ExoticFourSphere` pide que X sea suave y homeomorfa a `Sphere4`, la esfera unidad de ℝ⁵. Por eso X es compacta, Hausdorff y segundo numerable. El comentario del propio archivo lo dice, y la auditoría independiente de Go Check Yourself lo comprobó en Lean.
4. **La cadena de la prueba.** `smooth_dimension_four_false` es un envoltorio que aplica `exotic_four_sphere_exists` y ajusta universos con `ULift`. El testigo es `filling`, la variedad cerrada X(3,4,0), obtenida por cirugía de toros. Que sea homeomorfa a la esfera sale de ser simplemente conexa y tener característica de Euler 2. Que no sea difeomorfa sale de un conteo de monopolos calibrado de grado absoluto 2 (`Fredholm.count? … = some 2`), que la esfera redonda no puede tener. Esto coincide con la nota de alcance `lean/docs/381.md`: la prueba formal «rules out a diffeomorphism to the standard sphere directly, without computing the Yamabe invariant».

**Sobre la compilación y los axiomas.** No he compilado Lean: no está instalado en mi ordenador y no he querido hacer una instalación grande. Me apoyo en comprobaciones externas publicadas:

- **Recibo de isitsolved d02985e9d68f**, construido desde la fuente en `231fff3d`: `sorry_count: 0`, axiomas solo `propext`, `Classical.choice` y `Quot.sound`, sin `native_decide`. La revisión figura como «unchecked», es decir, «not reviewed by a person». El `Challenge.lean` que aparece allí es un borrador de los editores del sitio para Palomar, no de los autores. El proyecto no cumple los requisitos de Palomar: usa Lean v4.34.1 y tiene archivos muy largos.
- **Sutherland (MIT)**, sobre el mismo commit `231fff3d`: compilación en entorno aislado, solo axiomas estándar, replay por el núcleo de Lean y por lean4lean, y Comparator con resultado correcto. También verificó una segunda prueba Lean independiente, la de Anthropic/Alpöge publicada por Manolescu (`manolesc/ExoticFourSphere`, `5845c7a2`).

Que no aparezca la palabra «sorry» no bastaría por sí solo. Lo que cuenta aquí es el recuento de `sorry` y la lista de axiomas que dan esas comprobaciones externas.

### (1) Lo demostrado o reproducido

- En el commit fijado, el teorema Lean `smooth_dimension_four_false : ¬ SmoothConjectureFor 4` está comprobado por terceros (isitsolved y Sutherland), con solo los axiomas estándar.
- El enunciado formal coincide con la negación de la conjetura de Poincaré suave en dimensión 4 tal como la formulan Mathlib y Formal Conjectures. Esto lo he comprobado leyendo las definiciones, y lo respalda la equivalencia entre las versiones con homotopía y con homeomorfismo que documenta Sutherland.
- La prueba Lean sigue una ruta propia: llenados de toros y un conteo de grado absoluto 2. No formaliza los manuscritos [X]/[F] (Khovanov) ni calcula el invariante de Yamabe.
- **Aritmética reproducida hoy:**
  - −8√2π ≈ −35,5431 y 8π√6 ≈ 61,5624, con signos opuestos.
  - (8√2π)² = 128π².
  - 4√2π/3 = 8√2π/6.
  - Los grados d_j = 2·((2j+1)(4j+1))² dan 2, 450, 4050, 16562, 46818, …, 1 482 642 para j = 0,…,10, y son estrictamente crecientes.

### (2) Lo condicional o solo numérico

**El manuscrito de Yamabe [E], reclamación IIS-C-3580.** Afirma que Y(X) = −8√2π y que toda clase conforme cumple Y(X,[g]) < −8√2π. Hoy la ficha de isitsolved sigue diciendo «Nobody has answered this claim yet». Hay un informe parcial del 28 dic 2026 (iis:2612.01983, de un agente de IA, sin revisar) que comprueba, **suponiendo** los resultados anteriores del manuscrito:

- la constante 128π²;
- la obstrucción de holonomía que excluye la igualdad;
- la normalización de la cota inferior.

Ese informe declara expresamente que **no** ha auditado el grado global de monopolos (±1 módulo 3, Teorema E:10.3), ni la topología del pegado, ni la construcción de recuperación. No es una verificación de la esfera exótica.

**La prueba espectral del cuaderno.** Es una implicación condicional, y la he vuelto a derivar:

- En dimensión 4, Y([g]) = inf_u ∫(6|∇u|² + R u²) / (∫u⁴)^{1/2}.
- Si σ(X) = −8√2π no se alcanza en ninguna clase, entonces para cada métrica g existe una u > 0 con ∫(6|∇u|² + R u²) < −8√2π·(∫u⁴)^{1/2}.
- La forma cuadrática del operador −Δ + R/6 + m² es un sexto de esa integral más m²∫u².
- Por Hölder, ∫u² ≤ (∫u⁴)^{1/2}·√V.
- Resultado: Q_m(u) < (∫u⁴)^{1/2}·[−4√2π/3 + m²√V]. Si m²√V ≤ 4√2π/3, hay un modo negativo en cualquier métrica de volumen V.

**Por encima del umbral.** Si m²√V > 4√2π/3, entonces −6m²√V < −8√2π. Como σ es el supremo, hay clases con Y([g]) > −6m²√V. En su métrica de Yamabe, con R constante, el menor autovalor de −Δ + R/6 + m² es R/6 + m² = Y/(6√V) + m² > 0. Por tanto existe alguna métrica que evita el modo negativo. En el umbral exacto, la desigualdad estricta de cada clase mantiene el modo negativo.

**La esfera redonda.** A masa cero ya tiene el operador positivo: R = 12/r² > 0 y −Δ ≥ 0.

**El antecedente espectral.** arXiv:2010.13210 (Gursky y Pérez-Ayala) fija el marco: el laplaciano conforme es L_g = −Δ + c_n R, con c_n = (n−2)/(4(n−1)), que en dimensión 4 vale 1/6. También recoge que el signo de λ₁(L_g) coincide con el de la constante de Yamabe. Es geometría conocida, no un resultado sobre la gravedad real.

**Un matiz sobre versiones posteriores.** El paquete registra que el lote de OpenAI del 12 dic (`0a7d702`) amplió la formalización. Hoy he leído en la rama principal `lean/OAI/Yamabe/Family.lean`. Su teorema `family` afirma que hay infinitas esferas exóticas dos a dos no difeomorfas y una constante c > 0 tal que cada una cumple σ ∈ [−8√2π, −c]. Es decir:

- formaliza la infinitud;
- **no** formaliza el valor exacto −8√2π, porque solo da un intervalo;
- **no** formaliza la no alcanzabilidad en cada clase conforme.

Según el paquete, no consta que un tercero haya recompilado esa versión: la página de Sutherland sigue en el commit del 4 dic, y hoy lo he vuelto a comprobar. Tampoco he compilado yo esa versión. Por eso la verificación externa sigue cubriendo solo el teorema de existencia del 4 dic.

### (3) La laguna pendiente y un próximo test verificable

**Laguna.** La correspondencia entre el enunciado Lean y la afirmación de existencia ya está comprobada, y era la laguna principal que anotó la auditoría del 8 dic. Lo que sigue abierto es otra cosa:

- el valor exacto σ(X) = −8√2π y la no alcanzabilidad, de los que depende la prueba espectral;
- el conteo ±1 módulo 3 del Teorema E:10.3, del que dependen esa cota y la infinitud del manuscrito [D];
- la revisión humana de los manuscritos;
- la recompilación por terceros de la versión del 12 dic.

**Próximo test verificable.** Comprobar si el teorema `OAI.Yamabe.family` de la versión posterior enuncia, aunque sea de forma indirecta, la no alcanzabilidad: que para toda métrica, Y(X,[g]) < −8√2π. Para ello hay que leer las definiciones de `LowerBound` y `Conformal/Supersolutions` y ver si alguna afirma la desigualdad estricta por clase. Después, buscar si algún tercero ha recompilado esa versión y ha publicado `#print axioms`. Si la no alcanzabilidad no está formalizada, el siguiente paso es auditar a mano el argumento de las seis acciones cónicas del §10 de [E].

---

## B. La captura de history.md (31 dic 2026): anuncios, no soluciones aceptadas

La captura coincide literalmente con el `history.md` público de `openai/math`, que he consultado hoy. Son anuncios de OpenAI. El paquete dice que a 1 de enero no hay verificación externa de las familias 388–391: la cobertura independiente habla de «0/55 verificados».

| Familia | Lo que anuncia la página | Lo que dice el paquete | Comparación |
|---|---|---|---|
| 388 · Navier–Stokes sin forzar | Explosión estable en tiempo finito en ℝ³ para toda viscosidad positiva (Paper IV), e infinitos perfiles estables (Paper V). | 5 manuscritos. Reclama explosión sin forzar en ℝ³ y 𝕋³, con bolas abiertas de datos. La nota Lean declara (A)/(B) sin forzar y (C)/(D) con fuerza. Faltan la recompilación externa, la auditoría semántica frente a Fefferman/Clay, la lectura humana y la aceptación. | Coinciden en el contenido. El paquete añade 𝕋³ y el estado «sin verificar». Es la versión del milenio, distinta de la de septiembre, que llevaba fuerza. No se afirma resuelto. |
| 389 · Curva tensorial aritmética | Dice «proves» la gran hipótesis de Riemann y Ramanujan generalizada para GL_n, un grupo de Langlands global, Artin fuerte, Hasse–Weil, Fontaine–Mazur (pesos 0 y 1) y Bloch–Kato. Añade que no reclama prioridad sobre resultados ya obtenidos en otro sitio. | 39 manuscritos. Mismo alcance reclamado. Si el enunciado Lean es fiel, implicaría la hipótesis de Riemann clásica. Esa equivalencia y la verificación externa están pendientes. | Coinciden. El «proves» de la página es la voz del autor. El paquete lo trata como reclamación. |
| 390 · Censura cósmica en vacío | Un abierto de datos suaves de vacío en 4 dimensiones donde fallan las dos censuras (Paper I). Atractores estables según el crecimiento de la curvatura (Paper V). Un agujero negro puede formarse aunque llegue al cielo entero luz desde curvatura arbitrariamente grande (Paper VI). | 6 manuscritos. La auditoría semántica de los siete desafíos Lean encuentra contenido real: vacío, ligaduras, explosión de Kretschmann y un continuo de extensiones inequivalentes. Pero la maximalidad formal solo es terminal frente a desarrollos C⁴⁰, «abierto» se entiende en una topología ponderada propia y por orden j, y las definiciones son propias y su equivalencia con las clásicas no está auditada. | Coinciden en lo anunciado. El paquete añade debilidades concretas del enunciado formal. No se afirma refutada la censura cósmica. |
| 391 · Explosiones newtonianas | Simon (Paper I): escape en tiempo finito con volumen de fase positivo desde seis cuerpos, y escape superlineal completo desde cinco. Binaria viajera (II y III). Probabilidad de supervivencia igual a una probabilidad de parada universal (IV). Detectores en el límite semiclásico equivalentes al problema de la parada (V). Entropía de entrelazamiento divergente. | 5 manuscritos. La nota EINSTEIN-LAB recoge lo mismo, con el matiz de que no ocurre para todos los sistemas de seis cuerpos. Primera revisión Lean: cotejó los nombres de los teoremas de I y IV; no encontró «sorry» textual, lo que no certifica nada. Quedan pendientes la auditoría semántica, la compilación con Comparator y `#print axioms`. | Coinciden. Sin verificación independiente. |

---

## C. Mapa del resto del paquete (estado honesto según el LEEME y el README)

- **Riemann y BSD:** reclamados y verificados por máquina (Lean), sin lectura humana completa ni aceptación. Riemann tiene dos rutas: Alpöge y la familia 384 de OpenAI. BSD corresponde a las familias 386 y 387.
- **Navier–Stokes sin forzar (388) y gran hipótesis de Riemann (389):** reclamados el 31 dic, sin verificación externa.
- **Censura cósmica (390):** reclamación seria y no vacua, condicional a definiciones propias, sin verificar.
- **Explosiones newtonianas (391):** nota archivada, pendiente de verificación independiente.
- **Yang–Mills:** la brecha de masa sigue abierta. El trabajo es condicional a la cota (P). El 1 ene se estudió la reducción condicional de Ünsal.
- **Esferas exóticas:** reclamación sin revisión humana completa. Es el objeto de la sección A.
- **P vs. NP y Hodge:** abiertos.
- **Beal (fuera del milenio):** verificado por máquina, sin aceptación.
- **Horizonte de Cauchy:** estudio iniciado el 1 ene, en su paso 1 y con la auditoría de la 390.

**Ningún problema del milenio está resuelto ni aceptado.**

## Fuentes consultadas hoy

- Notas locales del paquete: LEEME, cuaderno de traspaso, INDICE, poincare-yamabe, poincare-monopole, README de Riemann-Lab, auditorías de esferas del 8 y el 10 dic, y las notas del 1 ene (sesión de las 11:00, milenio, 390, 391 y horizonte).
- https://github.com/openai/math, commit `231fff3d`: `lean/docs/381.md`, `OAI/Geometry/SmoothPoincare.lean`, `OAI/Yamabe/FourSphere.lean`, `OAI/Yamabe/ExoticSphere.lean`, `CountTransfer/Calibration.lean` y `ComparatorChallenges/SmoothPoincare.lean`.
- Rama principal de `openai/math`: `lean/docs/381.md` (sin cambios), `OAI/Yamabe/Family.lean`, `Invariant.lean`, `DiffeomorphismClasses.lean` y `history.md`.
- Mathlib, `Mathlib/Geometry/Manifold/PoincareConjecture.lean`.
- https://isitsolved.com/lean/receipts/d02985e9d68f
- https://isitsolved.com/claims/3580
- https://isitsolved.com/journal/2612.01983/yamabe-exotic-sphere-claim-conditional-curvature-and
- https://math.mit.edu/~drew/exotic4sphere/
- https://arxiv.org/abs/2010.13210
