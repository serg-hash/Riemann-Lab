> Archivado en Riemann-Lab por decisión de Sergio el 11 de diciembre de 2026.

# Auditoría: Mills, "The Unconditional Yang-Mills Mass Gap in Lean 4" (Zenodo, 6 dic 2026)

Fecha de auditoría: 11 de diciembre de 2026. Auditor: subagente de Muse (Clippy).

## Identificación de la reclamación
- Título exacto: "The Unconditional Yang-Mills Mass Gap in Lean 4"
- Autor: Mills, C. Landon (Christopher Mills; en la sesión del 11-12 se citó como "Mills/Imscribing";
  "Imscribing" es el nombre del proyecto/código, no un coautor).
- Zenodo, publicado 2026-12-06, versión 1.0, licencia Unlicense.
- DOI de la versión: 10.5281/zenodo.24907764; DOI del concepto: 10.5281/zenodo.24907763.
- URL del registro: https://zenodo.org/records/24907764
- Archivos (descargados y verificados por SHA-256):
  - UnconditionalMassGap.pdf, 572.903 bytes, SHA-256 cee8a7d0184280c2603bed23509fd3e64c60d495d605b2d2cea18af5a656bae7
  - YMMassGapImscribing.zip, 751.678 bytes, SHA-256 53c2d4f69a98706daf826acf8a734071edffe3af6564a8fc2a35d08775eea54a
    (115 archivos .lean, 59.386 líneas en total; sin lakefile, sin lean-toolchain, sin README,
    sin docs/, sin MainProof.lean, sin transcripción de compilación).

## Qué afirma
El teorema principal citado es
`Imscribing.YangMills.BalabanRGMaster.clay_yang_mills_master_discharge`:
dada una estructura `BalabanWeakCouplingCore N hN` y un `OSAnalyticCore`,
existe un QFT de Wightman 4D SU(N) con `HasYangMillsUVScaling` y `HasStrictMassGap`.
La descripción de Zenodo lo vende como prueba completa e "incondicional" con cero `sorry`
y solo los axiomas estándar.

## Qué se verificó por lectura del código
1. Cero `sorry` / `admit` / `native_decide` como tácticas en los 115 archivos .lean
   (todas las menciones de "sorry" son comentarios del tipo "0 sorry"), y cero
   declaraciones `axiom`. Esto es un hecho textual, NO una verificación de compilación:
   no hay toolchain Lean en esta máquina y el archivo no incluye proyecto Lake ni
   transcripción de build, así que "verificado por el kernel" no es reproducible
   desde el material entregado.
2. El teorema principal es CONDICIONAL: toma como hipótesis `B : BalabanWeakCouplingCore`
   y `C_core : OSAnalyticCore`. La estructura `BalabanWeakCouplingCore`
   (BalabanRGToClayMaster.lean:38) contiene como CAMPOS el propio gap Δ > 0
   (`Δ`, `Δ_pos`), el clustering exponencial a ritmo Δ (`h_fv_cluster`), la
   temperedness (`linear_growth_E0`) y la convergencia del límite continuo (`h_lim`).
   Es decir: el gap es una entrada, no una salida.
3. La reducción "incondicional" (`BalabanCoreReduction.lean`) lo admite por escrito
   (líneas 276-280): "The residual open inputs are exactly the two arguments: the
   countable Schwartz dense family D with h_dense, and MagneticAnalyticInputs
   (mass gap, clustering, finite-volume Borchers convergence/symmetry, variance)".
   `MagneticAnalyticInputs` vuelve a contener Δ > 0 y el clustering como campos.
4. La vía "incondicional" real es el modelo IID (`iidBalabanHypothesis`,
   BalabanFromStage.lean:295, con `Δ_phys := 1` puesto a mano):
   - `iidSchwinger` (IIDSchwinger.lean:32) es el funcional de momentos de una
     variable Z que vale 1 o 2 con probabilidad 1/2: `iidMom k = (1^k+2^k)/2`.
     Es un campo ultralocal IID, no Yang-Mills.
   - El observable de red `stageObservable` (SchwingerConv.lean:1039) es
     `fourierOrientation K (plaquetteCDF (... plaquetteDefect ...))`: la CDF del
     defecto de plaqueta bajo la medida de Wilson, pasada por una función de
     Rademacher. Por la transformada integral de probabilidad, su ley es uniforme
     para CUALQUIER β y sus momentos son (1^k+2^k)/2 por construcción.
     La "convergencia" a los momentos IID es un hecho de análisis de Fourier,
     no de la dinámica de Yang-Mills.
   - El gap (E1) se "descarga" en SUClosure.lean definiendo `a_seq m := Δ_latt`,
     de modo que Δ_latt/a_seq = 1 por tautología (`hgap_one`).
   - La convergencia de Schwinger (E2) se descarga porque las funciones de
     Schwinger de red de esos observables son CONSTANTEMENTE iguales a las IID
     (`cubic4Schwinger_of_const_prod`).
5. El propio artículo admite el colapso (apéndice A.2, p. 10 del PDF):
   "Its OS completion nevertheless collapses to rank one and vanishes on disjoint
   supports. It is therefore an exact non-Gaussian check and the strict OS closure
   clay_yang_mills_strict_on_os_completion_unconditional, not the smeared main
   theorem." Y su tabla A.7 describe `iidOSPoincareContinuation` como
   "(trivial Poincaré rep, identity fields, cyclic vacuum)".
   Una teoría con representación de Poincaré trivial, campos identidad y compleción
   de rango uno NO es la teoría cuántica de Yang-Mills no trivial que pide Clay.
6. El enunciado formal es además más débil que el de Clay: en `ClayStatement.lean`,
   `HasYangMillsUVScaling` solo exige que EXISTAN sucesiones a→0 y β→∞, sin
   ninguna conexión con Q. Cualquier QFT no trivial con gap lo satisfaría.
   Y `MassGapInstances.clay_yang_mills_strict` (∃ P : GappedSpectrum (Fin 2),
   0 < P.Δ) es, según la propia tabla del artículo, el gap de "the separate
   two-level finite system": un juguete de dos niveles, no Yang-Mills.
7. La descripción de Zenodo NO corresponde al material entregado: promete
   "collective instanton + heat-kernel spectral identification λ₁ = I₁/I₀ +
   sharp mass m = 1/4", el teorema único "clay_millennium_final" y un catálogo
   "SEXTANT" enlazado públicamente. Ninguno de esos términos aparece ni en el
   código ni en el PDF (grep exhaustivo). El PDF remite la reproducibilidad a
   `docs/formal_declaration_audit.md` y a `Imscribing/YangMills/MainProof.lean`,
   ninguno de los cuales está en el zip.

## Comparación con lo conocido
- La existencia con construcción Lean revisada por el comité de Gross NO prueba
  la brecha; esta reclamación tampoco: su gap es un dato de entrada (vía Balaban)
  o un 1 puesto a mano (vía IID). No añade la brecha; reempaqueta la existencia
  condicional con un modelo de juguete.
- El Clay Institute sigue listando el problema como abierto (verificado en la
  sesión del 11-12-2026).

## Veredicto
RECLAMACIÓN SIN REVISAR y, tras esta auditoría, REFUTADA como prueba del problema
del milenio: el teorema principal es condicional sobre hipótesis que contienen el
propio gap, y su descarga "incondicional" sustituye la teoría de Yang-Mills por
un modelo IID trivial cuya compleción colapsa a rango uno, como admite el propio
artículo. No es una prueba verificada; el problema sigue abierto.

## Qué queda pendiente
- Compilar el proyecto (requeriría reconstruir un proyecto Lake con Mathlib y
  el toolchain Lean 4; el archivo no lo incluye) para confirmar que el código
  al menos compila y que los `#print axioms` dan solo los axiomas estándar.
- No hace falta para el veredicto: el hueco es matemático (el enunciado y la
  descarga IID), no de compilación.
