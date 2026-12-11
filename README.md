# Riemann-Lab

Laboratorio de investigación: brecha de masa de Yang-Mills y esferas exóticas en dimensión 4, y trabajo diario sobre los seis problemas del milenio que quedan por resolver.

## Problemas

1. **Brecha de masa de Yang-Mills** — problema del milenio: existencia de una teoría cuántica de Yang-Mills con brecha de masa.
2. **Esferas exóticas en dimensión 4** — conjetura de Poincaré suave en dimensión 4 y existencia o no de estructuras suaves exóticas en la 4-esfera.
3. **Los seis problemas del milenio restantes** — P vs. NP, hipótesis de Riemann, brecha de masa de Yang-Mills, Navier-Stokes, Birch y Swinnerton-Dyer y conjetura de Hodge. Sesiones diarias en `research/milenio-YYYY-MM-DD.md`.

## Progreso diario

Cada día a las 11:00 CET se añade un archivo en `research/` con la fecha, el resumen del día, las fuentes y el siguiente paso. Cada mañana a las 09:45 CET se añade además una sesión sobre los seis problemas del milenio (`research/milenio-YYYY-MM-DD.md`).

Nada de lo aquí recogido afirma que un problema esté resuelto salvo que exista una prueba verificada y aceptada.

## Estado general (11 de diciembre de 2026)

- **Brecha de masa: abierta.** La mitad de *existencia* tiene una prueba Lean producida por IA (OpenAI, oct 2026), revisada por un comité presidido por David Gross y publicada el 10 nov 2026; el comité dice que no prueba la brecha de masa ni la unicidad del límite de volumen infinito. En diciembre han aparecido: una hoja de ruta por grupo de renormalización tensorial (Meurice, arXiv:2612.06189), un resultado parcial riguroso en retículo con flujo magnético (Misumi, arXiv:2612.00849) y una reclamación de prueba completa en Lean publicada en Zenodo (Mills/Imscribing, 6 dic 2026) **sin ninguna verificación independiente conocida**. El 8 dic apareció además una reclamación condicional (Bhattacharjee et al., Preprints 202611.1282 v4): brecha Δ = t₀⁻¹ log(63/32) suponiendo una cota (P) sobre la presión de una caja, también sin revisar. El Clay Institute sigue listando el problema como no resuelto. Detalle en `research/2026-12-09.md`, `research/2026-12-10.md` y `research/milenio-2026-12-11.md`.
- **Esferas exóticas: reclamación seria sin revisión humana completa.** Los seis manuscritos de OpenAI (familia 381, 4 dic 2026) afirman construir esferas exóticas. La prueba Lean del enunciado principal pasó comprobaciones de máquina independientes (Go Check Yourself, 6 dic 2026, tres comprobadores de kernel). La auditoría del enunciado (9 dic 2026) confirma que la definición formal es la de la comunidad (Mathlib / Formal Conjectures) y que la prueba contiene el puente homotopía → homeomorfismo (caso de Freedman). La auditoría de la dependencia (10 dic 2026) localiza todo el contenido en el teorema `exotic_four_sphere_exists`: la variedad testigo es X(3,4,0), construida por cirugía sobre una variedad cociente `blockManifold` (elegida por elección clásica, con estructura suave por descenso de atlas), y la no-difeomorfía depende de un conteo de monopolos de grado absoluto 2, distinto del ±1 módulo 3 del manuscrito de Yamabe. Queda por auditar la prueba de conexión simple del llenado y la transferencia del conteo. La reclamación del invariante de Yamabe (IIS-C-3580) sigue sin comprobación independiente (consultada el 10 dic 2026). Detalle en `research/2026-12-08.md`, `research/2026-12-08-auditoria-esferas.md`, `research/2026-12-09.md` y `research/2026-12-10-dependencia-exotic-sphere.md`.
- **Hipótesis de Riemann: prueba formal en Lean verificada por máquina, sin lectura humana completa.** Alpöge con Claude (20 nov 2026); certificada por la Lean FRO y la Mathlib Initiative (21 nov); versión corta de Sernau (25 nov) también verificada. Guía de Rubinstein revisada el 9 dic 2026; proyecto público G.R.H. Polymath en marcha. Clay la evalúa; sigue como "activa". Detalle en `research/milenio-2026-12-11.md`.
- **Navier-Stokes: reclamado (explosión), no revisado.** OpenAI (8 sep 2026, con fuerza externa suave, Lean verificado); Alpöge y Buckmaster (20 nov 2026, sin fuerza) siguen condicionados a un certificado numérico (apéndice B) aún no publicado a 11 dic 2026. Clay lo lista como "activo". Detalle en `research/milenio-2026-12-11.md`.
- **P vs. NP: abierto.** Sin prueba aceptada. En 2026 se refutaron ETH, 3SUM y APSP y se probó VP ≠ VNP (23 nov), todo formalizado en Lean, pero nada de ello resuelve P vs. NP. Voda reconoció un hueco en su borrador de P ≠ NP (4 dic). Detalle en `research/milenio-2026-12-11.md`.
- **Birch y Swinnerton-Dyer: abierto.** Wan–Xiang–Xu (22 nov 2026, arXiv:2611.29641) prueban la fórmula completa para curvas CM de rango analítico uno (preprint sin revisar). Rango ≥ 2 sin probar en ningún caso. Detalle en `research/milenio-2026-12-11.md`.
- **Conjetura de Hodge: abierta.** OpenAI reclama en Lean el caso de variedades abelianas CM (oct 2026), sin revisión experta; Markman probó el caso de cuádruplas abelianas (2025). Detalle en `research/milenio-2026-12-11.md`.

## Próximo paso

- Leer `Holonomy.simplyConnected_filling` y el contenido de `CountTransfer.Hypotheses` / `count_two` (la transferencia del conteo desde el modelo).
- Vigilar si alguien reproduce de forma independiente la compilación de Imscribing (Mills) o audita su enunciado sobre la brecha de masa.
- Seguir la comprobación Lean del artículo de Khovanov (Kim Morrison) y la evaluación del comité Gross sobre Yang-Mills.
- Sesión del milenio (12 dic): revisar si se publica el certificado del apéndice B de Alpöge–Buckmaster; buscar reproducción de Mills/Imscribing y de la cota (P) de Bhattacharjee et al.; seguir el G.R.H. Polymath y leer Wan–Xiang–Xu (arXiv:2611.29641).
