# Los diferentes futuros al pasar el horizonte de Cauchy — paso 1: el ejemplo clásico

> Nota de estudio archivada a petición de Sergio el 1 de enero de 2027 («Quiero que estudiemos eso. Los diferentes futuros al pasar Cauchy» / «Añádelo a nuestro laboratorio»). Recoge lo explicado ese día. Nada de lo aquí recogido afirma que un problema esté resuelto: la familia 390 es una reclamación sin verificación externa ni lectura humana todavía.

## La idea, en sencillo

Imagina que hoy conoces el universo entero en un instante: eso es una superficie de Cauchy. Las ecuaciones de Einstein determinan el futuro hasta cierto límite, el horizonte de Cauchy. La pregunta es: al cruzarlo, ¿el futuro sigue siendo único o se abre en varios futuros distintos, todos compatibles con los mismos datos de hoy?

La censura cósmica era la conjetura de que la naturaleza lo impedía:

- **Censura cósmica débil:** las singularidades quedan ocultas tras horizontes de sucesos, invisibles desde fuera.
- **Censura cósmica fuerte:** el futuro es único, sin extensiones alternativas más allá del horizonte de Cauchy.

La familia 390 de OpenAI reclama que ambas fallan en el vacío, en el mismo conjunto abierto de datos: el mismo desarrollo de Cauchy admite un continuo de extensiones suaves no equivalentes entre sí. Es decir, no dos futuros, sino infinitos, y la métrica cruza suavemente el horizonte, incluso por sus pliegues.

**Estado honesto:** reclamación del lote de `openai/math` fusionado el 31 de diciembre de 2026 (commit `a2bbc6f`, PR #12), con formalización en Lean declarada, sin verificación externa ni lectura humana todavía. Nada se afirma resuelto.

## El ejemplo clásico: Reissner–Nordström

El ejemplo clásico es el agujero negro de Reissner–Nordström: un agujero negro con carga eléctrica.

Un agujero negro normal, el de Schwarzschild, tiene un solo horizonte y dentro todo cae hacia la singularidad; no hay elección. Pero con carga aparecen dos horizontes: el exterior, el de sucesos, y uno interior, que es el horizonte de Cauchy. Al cruzar el interior, la singularidad deja de ser un momento inevitable y pasa a ser un lugar que se puede esquivar. Y ahí está el problema: más allá de ese horizonte, las ecuaciones ya no dictan un único futuro. Puedes extender el espacio-tiempo de varias maneras, y todas cumplen las ecuaciones de Einstein y coinciden con todo lo que sabías antes de cruzarlo.

La fórmula: los horizontes están donde se anula

$$f(r) = 1 - \frac{2M}{r} + \frac{Q^2}{r^2},$$

es decir, en

$$r_{\pm} = M \pm \sqrt{M^2 - Q^2}.$$

El mayor, $r_+$, es el horizonte de sucesos; el menor, $r_-$, es el horizonte de Cauchy. Si $Q = 0$, entonces $r_- = 0$ y volvemos a Schwarzschild, sin horizonte interior. Si la carga crece, $r_-$ crece y el futuro múltiple se abre.

## La objeción clásica: inflación de masa

La objeción clásica era que ese horizonte interior es inestable: cualquier perturbación que caiga dentro se comprime y su energía diverge al acercarse, destruyendo el horizonte antes de cruzarlo. Eso es la inflación de masa, y era la esperanza de la censura cósmica fuerte: la naturaleza misma cerraría la puerta a los futuros múltiples.

## Lo que reclama la familia 390

Lo que reclama la familia 390 es que esa puerta no siempre se cierra: en el vacío, sin carga ni materia, hay datos donde la métrica cruza suavemente el horizonte de Cauchy y el mismo pasado admite un continuo de futuros distintos. Sin verificar todavía, como todo el lote.

## Plan de estudio

1. **El ejemplo clásico** (Reissner–Nordström, horizontes, inflación de masa). Hecho el 1 de enero de 2027: esta nota.
2. **Qué reclama exactamente la 390:** los seis manuscritos de colapso gravitatorio en el vacío y el alcance declarado de la formalización.
3. **Auditoría del enunciado Lean**, como se hizo con Riemann (familia 384) y BSD (familias 386/387): equivalencia semántica de las definiciones propias, axiomas, dependencias y qué verificación externa existe.

## Fuentes

- Alcance declarado de la formalización: `lean/docs/390.md` en `openai/math`, commit `a2bbc6fd79ca59f967fa6599169d1e688ca75185`: https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/lean/docs/390.md
- Nota hermana sobre la familia 391 (Newton frente a Einstein): `research/2027-01-01-einstein-lab-391.md` en este repositorio.
