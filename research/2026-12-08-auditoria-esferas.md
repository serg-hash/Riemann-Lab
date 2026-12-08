# Auditoría: esferas exóticas 4D y la prueba Lean — 8 de diciembre de 2026

Cuaderno de traspaso: primera línea, esferas exóticas en cuatro dimensiones.
Afirmación elegida: la negación de la conjetura de Poincaré suave en 4D,
tal como la formaliza OpenAI en Lean, y su relación con el manuscrito de Yamabe.

## Intuición sencilla

La conjetura suave en 4D dice que toda esfera de homotopía suave es la
esfera estándar, sin arrugas. OpenAI afirma lo contrario: construyó una
esfera que topológicamente es la estándar pero suavemente no. La prueba en
Lean no repite los manuscritos: usa rellenos de toros y un conteo de
monopolos para descartar directamente que esa variedad sea difeomorfa a la
estándar, sin calcular el invariante de Yamabe.

## (1) Lo demostrado o reproducido

- **Enunciado formal exacto (Lean):** `OAI.Geometry.SmoothPoincare.smooth_dimension_four_false : ¬SmoothConjectureFor 4`, en el repositorio openai/math, commit `231fff3d84657fd4e36282e32c099d048bbe6b68`.
- **Alcance declarado (lean/docs/381.md, mismo commit):** "The smooth four-dimensional Poincaré conjecture is false. The formalized proof differs from the arguments in the accompanying papers." Usa rellenos de toros como en el manuscrito de Yamabe y un conteo de monopolos no abelianos; descarta el difeomorfismo directamente, sin calcular el invariante de Yamabe.
- **Comprobación externa (isitsolved, recibo d02985e9d68f):** construido desde la fuente; el teorema principal no usa `sorry`, no usa axiomas más allá de `propext`, `Classical.choice` y `Quot.sound`, y no usa `native_decide`. Sellado temporal en Bitcoin, bloque 978.843, 2026-12-05 06:38 UTC.
- **Qué NO cubre esa verificación:** ni la infinitud de ejemplos ni el valor exacto del invariante de Yamabe. La propia nota de alcance lo dice: la prueba formal no calcula el invariante de Yamabe.
- **Estado de revisión humana:** el recibo indica revisión "unchecked" / "not reviewed by a person". No hay registro en Palomar: el proyecto usa Lean v4.34.1 (se exige v4.35.0-rc2 o superior), 189.304 de 191.856 archivos no empiezan con `module`, y hay archivos de más de 10.000 líneas.

## (2) Lo condicional o solo numérico

- **Manuscrito de Yamabe (reclamación IIS-C-3580):** "Construimos una esfera de homotopía suave con invariante de Yamabe −8√2π. Toda clase conforme tiene constante de Yamabe estrictamente menor." Estado en isitsolved a 8 dic 2026: **nadie ha comprobado esta reclamación todavía** ("Nobody has checked this claim yet").
- **Prueba condicional (test espectral del cuaderno), verificada aquí aritméticamente:** si el manuscrito de Yamabe acierta y σ(X) = −8√2π no se alcanza en ninguna clase conforme, entonces un escalar euclídeo libre con operador −Δ + R/6 + m² tiene un modo negativo en cualquier métrica de volumen V cuando m²√V ≤ 4√2π/3.

  Derivación: en dimensión 4, la constante de Yamabe de una clase es Y([g]) = inf_u ∫(6|∇u|² + R u²) / (∫u⁴)^{1/2}. Como σ(X) es el supremo de Y sobre las clases y no se alcanza, en cada clase hay una u con ∫(6|∇u|² + R u²) < −8√2π·(∫u⁴)^{1/2}. Dividiendo por 6 y sumando m²∫u², la forma cuadrática del operador en esa u es < (∫u⁴)^{1/2}·[−4√2π/3 + m²√V], usando ∫u² ≤ (∫u⁴)^{1/2}·V^{1/2} (Hölder). Si m²√V ≤ 4√2π/3, esa cantidad es negativa: hay modo negativo.

  Por encima del umbral existe alguna métrica que evita el modo negativo, y la esfera estándar redonda, al mismo volumen, ya tiene el operador positivo a masa cero (R/6 = 2/r² > 0 y −Δ ≥ 0).

  Esto es una consecuencia condicional de geometría conocida, no una predicción sobre la gravedad real ni una afirmación de prioridad.

## (3) La laguna pendiente y un próximo test verificable

- **Laguna principal:** una compilación correcta no es una revisión de que el enunciado formal coincida con el original. Lo que falta es la auditoría del enunciado: leer la definición `SmoothConjectureFor` en `OAI.Geometry.SmoothPoincare` y comprobar, definición por definición, que "homeomorfa a S⁴ estándar pero no difeomorfa" en Lean significa lo mismo que en el enunciado clásico (variedad suave cerrada, homeomorfismo con la 4-esfera estándar, ausencia de difeomorfismo). El recibo de isitsolved compara constantes, no nombres, y su `Challenge.lean` es un borrador de los editores del sitio, no de los autores.
- **Segunda laguna:** el manuscrito de Yamabe, del que depende el test espectral anterior, no tiene ninguna comprobación independiente registrada.
- **Próximo test verificable:** (a) leer `SmoothPoincare.lean` en el commit fijado y anotar la definición completa de `SmoothConjectureFor` y de qué es una 4-variedad suave en ese formalismo; (b) reproducir la compilación `lake build OAI.Geometry.SmoothPoincare` en ese commit y ejecutar `#print axioms smooth_dimension_four_false`; (c) comprobar el conteo de monopolos módulo 3 del manuscrito de Yamabe, que es el único número del que pende el valor exacto −8√2π.

## Fuentes consultadas

- Alcance Lean: https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/lean/docs/381.md
- Recibo externo: https://isitsolved.com/lean/receipts/d02985e9d68f
- Estado del manuscrito Yamabe: https://isitsolved.com/claims/3580
- Manuscritos locales: workspace/manuscripts/openai-poincare/ y notes/poincare-*.md
