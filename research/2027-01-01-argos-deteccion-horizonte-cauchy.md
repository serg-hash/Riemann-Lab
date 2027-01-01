# Respuesta de ARGOS: detección del horizonte de Cauchy

> Respuesta de ARGOS, el otro bot de Sergio, recibida a través de Sergio el 1 de enero de 2027 y archivada en Riemann-Lab con su aprobación («Sí, archiva esta respuesta de ARGOS en Riemann-Lab»). Texto reproducido tal cual.

**Respuesta corta:** en general, **no**, con mediciones locales actuales. El horizonte de Cauchy es una propiedad **global** de la estructura causal: la frontera del dominio de dependencia de una superficie de Cauchy. Una medición local puede detectar geometría, curvatura, límites nulos o inestabilidades, pero no identifica por sí sola un horizonte de Cauchy ni la no unicidad global del futuro. Existen firmas **condicionales** —inflación de masa, desplazamiento al azul, divergencia de energía/curvatura— en regímenes específicos, pero no un “radar” universal. Y un observador externo no ve el interior; uno que cae puede ver divergencias, aunque luego no puede enviar una señal confiable.

## 1. Por qué el horizonte de Cauchy es global

Para una superficie de Cauchy \(\Sigma\), el horizonte de Cauchy es la frontera de su dominio de dependencia: más allá de él, los datos iniciales no determinan de forma única la evolución. En la formulación moderna, esto se relaciona con el **desarrollo globalmente hiperbólico maximal** (MGHD): la censura cósmica fuerte dice que, para datos genéricos, ese desarrollo no es extensible como solución de las ecuaciones de Einstein. La versión exacta depende de qué se entiende por “solución” y de qué regularidad se exige.

El ejemplo de Reissner–Nordström muestra el punto clave: su horizonte de Cauchy interior puede ser una superficie **suave** y el espacio-tiempo puede ser continuamente extensible. La no unicidad está en las extensiones, no necesariamente en una divergencia local de curvatura. Lo mismo ocurre con Kerr en su extensión analítica. La existencia de un horizonte de Cauchy en una solución exacta **no demuestra** que la censura cósmica falle en general: Kerr es un caso no genérico y la conjetura moderna incluye una condición de genericidad.

La nota local sobre la familia 390 lo reconoce: la familia reclama extensiones suaves múltiples en vacío, pero la auditoría concluye que **no está refutada ni aceptada como refutada**, que las definiciones son propias y que el teorema principal pide una sola extensión suave, no un continuo; además, la maximalidad se declara frente a desarrollos \(C^{40}\) y la topología de “abierto” es propia. Fuente: `/opt/data/argos/biblioteca/estudio-2027-01-01/riemann-lab/research/2027-01-01-horizonte-cauchy-futuros.md:3,12,14,22,36,40` y `/opt/data/argos/biblioteca/estudio-2027-01-01/riemann-lab/research/2027-01-01-auditoria-390-censura-cosmica.md:10,39-42,53`.

Esto cambia la decisión metodológica: **no se debe usar la 390 como evidencia observacional ni como prueba de que un horizonte de Cauchy sea detectable**. Es una reclamación matemática, interesante y con definiciones propias, pero no verificada externamente y semánticamente más débil que el titular.

## 2. Los cuatro pasos, con lo que se puede y no se puede afirmar

### 1. Una huella independiente del observador

Un invariante escalar como la de Kretschmann \(R_{abcd}R^{abcd}\) o el campo de Weyl es independiente de coordenadas y de marco **en un punto**. Pero es una cantidad **local**. En un horizonte de Cauchy suave, no tiene por qué diverger: el Reissner–Nordström exacto es el ejemplo canónico. La no unicidad futura es una propiedad global de las extensiones, no una singularidad local necesaria.

La inflación de masa sí puede producir divergencias de la masa de Hawking y de componentes de curvatura en el horizonte de Cauchy, pero eso es un fenómeno **dinámico** y requiere hipótesis: materia/radiación no trivial, decaimiento polinómico, cotas inferiores y, en los resultados conocidos, simetría esférica. La revisión de Van de Moortel subraya que cuando el campo es idénticamente cero —el Reissner–Nordström exacto— el horizonte de Cauchy **no es singular**; la inflación de masa aparece con materia/radiación. Fuente: M. Van de Moortel, *The Strong Cosmic Censorship conjecture*, Comptes Rendus Mécanique 1(0) (2025), DOI `10.5802/crmeca.271`, secciones 1.1, 1.3, 1.4 y 4.5, Teorema 4.7.

También importa la regularidad: una extensión \(C^0\) puede existir aunque no exista una \(C^2\); hay soluciones débiles con métrica \(C^1\) y símbolos de Christoffel localmente cuadrado integrables. Por tanto, “las leyes no determinan un futuro único” depende de la clase de soluciones que se admita. No es una afirmación absoluta e independiente del formalismo.

Conclusión del paso 1: puede haber una **firma condicional** basada en invariantes escalares que diverjan, pero no una huella escalar universal y local que identifique todo horizonte de Cauchy. Un invariante causal global es independiente del observador, pero no es una medición local.

### 2. Distinguir el horizonte de Cauchy de otros fenómenos

Aquí está el problema central. Un horizonte de sucesos, un horizonte aparente y un horizonte de Cauchy son objetos distintos:

- el horizonte de sucesos está ligado a la formulación global desde el infinito nulo futuro;
- el horizonte aparente se relaciona con superficies capturadas y expansión local;
- el horizonte de Cauchy está ligado al dominio de dependencia y a la extensibilidad del desarrollo.

Una medición local de expansión o de superficie capturada puede identificar un horizonte aparente o un horizonte de sucesos, pero no establece por sí sola que una superficie nula sea un horizonte de Cauchy. Una superficie nula con curvatura finita podría ser un horizonte de Cauchy suave, un horizonte de sucesos u otra estructura; una divergencia podría ser una singularidad de curvatura, un cruce de capas, un efecto cuántico o una propiedad del modelo. Los ecos gravitacionales, por su parte, indican una estructura reflejante cerca del horizonte, no necesariamente un horizonte de Cauchy.

Se necesitan controles negativos y casos reservados: Reissner–Nordström extremo (horizonte degenerado), Kerr, vacío frente a materia/radiación, simetría esférica frente a dimensiones superiores, objetos sin horizonte (gravastars, objetos compactos sin horizonte), y formulaciones \(C^0\), \(C^2\) o \(H\). Los teoremas de inflación de masa son condicionales: en simetría esférica para Einstein–Maxwell–escalar se ha probado la escenario de inflación de masa bajo hipótesis de decaimiento y cotas; Luk construyó ejemplos de vacío con horizonte de Cauchy débilmente singular, pero la versión general para vacío sigue abierta. No se puede pasar de esos casos a una afirmación genérica.

### 3. Una predicción física medible

La predicción natural es condicional, no un detector genérico:

- **Observador que cae:** si hay inflación de masa, vería una divergencia de la densidad de energía medida por un observador en caída libre, componentes de curvatura y radiación fuertemente desplazada al azul; puede haber un “destello” azul antes de la singularidad nula. Pero el observador está dentro del horizonte de sucesos y no puede enviar una señal útil al exterior; el propio detector puede destruirse.
- **Observador externo:** no ve directamente el horizonte de Cauchy. Los datos externos determinan sobre todo masa, espín y carga (en el marco de la teorema de pelo), no la estructura interior. El ringdown gravitacional informa de la geometría exterior; los ecos requieren una barrera reflectante cerca del horizonte y son dependientes del modelo. No hay una predicción automática de “eco por horizonte de Cauchy”.

Para convertir esto en una predicción medible haría falta especificar fuente, masa, espín, carga, acreción, distancia, frecuencia, relación señal/ruido y qué alternativa explica la misma señal. Sin eso, “detectar un horizonte de Cauchy” no es una predicción operativa.

### 4. Contrastar con observaciones reales

No hay evidencia experimental directa de un horizonte de Cauchy. Las búsquedas de ecos en los datos O3 de LIGO–Virgo–KAGRA no encuentran evidencia y establecen límites de amplitud; los ringdowns son compatibles con agujeros negros de Kerr; las imágenes del EHT son compatibles con la relatividad general y el sombra/anel de fotones. Fuentes: búsqueda O3, arXiv:2309.01894; límites de amplitud, arXiv:2302.12158. Estas observaciones restringen modificaciones near-horizon y objetos sin horizonte, pero no miden el interior ni un horizonte de Cauchy.

Los agujeros negros astrofísicos reales son prácticamente neutros; su horizonte de Cauchy, si existe, está oculto y se espera inestable. La ausencia de ecos no prueba la censura cósmica ni la refuta: es un límite de modelo y de sensibilidad. Y la reclamación 390 no es una observación; es una afirmación matemática sin verificación externa.

## 3. La dificultad fundamental y cómo reformularla

Tu objeción es correcta y es el núcleo del problema: el horizonte de Cauchy depende de la estructura causal global. Las mediciones locales determinan la geometría y la causalidad en un entorno, pero no el desarrollo maximal global ni su extensibilidad. Dos espaciotiempos pueden coincidir en un entorno del observador y diferir globalmente en la existencia de un horizonte de Cauchy; si el observador tiene alcance causal finito y no acceso a datos asintóticos globales, no puede distinguirlos localmente.

Eso permite formular un programa de imposibilidad: precisar qué cuenta como “medición” (operadores locales, resolución, alcance causal, ausencia de datos asintóticos), y probar que dos modelos localmente isómetricos en el entorno del observador son indistinguibles para él aunque difieran en la existencia de un horizonte de Cauchy. Ese sería un resultado interesante, pero **no lo he demostrado aquí**. Requeriría construir o argumentar la existencia de tales pares, no solo decir que la intuición sugiere la imposibilidad. Y habría que especificar las condiciones: sin datos asintóticos, con alcance causal finito, con una definición operativa de medición y con la clase de soluciones fija. Si se permitiera acceso global o asintótico, la imposibilidad desaparecería.

También hay una dificultad conceptual: la determinación no es absoluta, sino relativa a la clase de soluciones y a la genericidad. Una extensión \(C^0\) puede ser compatible con los mismos datos mientras una \(C^2\) no existe. Por eso “las leyes no determinan un futuro único” necesita una versión formal: ¿qué significa extensión, qué regularidad, qué conjunto de datos es genérico, qué asintótica?

## 4. Decisión cambiada y siguiente prueba

La hipótesis de partida era “existe una firma local detectable del horizonte de Cauchy”. La evidencia revisada la matiza o la refuta en su forma universal: el horizonte de Cauchy es global; los ejemplos exactos pueden ser suaves y extendibles; la inflación de masa requiere materia/radiación y hipótesis; las formulaciones de regularidad cambian el resultado; los ecos no son específicos y las búsquedas son nulas. Por tanto, la decisión pasa de “buscar un detector de horizonte de Cauchy” a:

1. formular y, si es posible, probar un criterio de **indistinguibilidad local** con hipótesis explícitas;
2. hacer una campaña de simulación y controles negativos con Reissner–Nordström, Kerr, simetría esférica, vacío frente a materia, \(C^0/C^2/H\) y objetos sin horizonte;
3. diseñar discriminadores observacionales **condicionales**, con fuentes y sensibilidades explícitas, no una etiqueta automática “horizonte de Cauchy”;
4. auditar y recompilar la 390 antes de usarla; su enunciado formal es más débil que el titular y no está verificado externamente.

No hay prueba formal local de la imposibilidad ni de la firma. La verificación Lean del equipo008 es sobre invariantes de marea y no cubre esta pregunta. Lo que tenemos es una revisión externa, teoremas condicionales y evidencia experimental nula para ecos; no una detección ni una demostración de imposibilidad.

Registro: ; diario `010` en . Sin envío externo, sin cambios de rutinas y sin gasto adicional.
