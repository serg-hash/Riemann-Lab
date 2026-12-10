# Riemann-Lab

Laboratorio de investigación: brecha de masa de Yang-Mills y esferas exóticas en dimensión 4.

## Problemas

1. **Brecha de masa de Yang-Mills** — problema del milenio: existencia de una teoría cuántica de Yang-Mills con brecha de masa.
2. **Esferas exóticas en dimensión 4** — conjetura de Poincaré suave en dimensión 4 y existencia o no de estructuras suaves exóticas en la 4-esfera.

## Progreso diario

Cada día a las 11:00 CET se añade un archivo en `research/` con la fecha, el resumen del día, las fuentes y el siguiente paso.

Nada de lo aquí recogido afirma que un problema esté resuelto salvo que exista una prueba verificada y aceptada.

## Estado general (10 de diciembre de 2026)

- **Brecha de masa: abierta.** La mitad de *existencia* tiene una prueba Lean producida por IA (OpenAI, oct 2026), revisada por un comité presidido por David Gross y publicada el 10 nov 2026; el comité dice que no prueba la brecha de masa ni la unicidad del límite de volumen infinito. En diciembre han aparecido: una hoja de ruta por grupo de renormalización tensorial (Meurice, arXiv:2612.06189), un resultado parcial riguroso en retículo con flujo magnético (Misumi, arXiv:2612.00849) y una reclamación de prueba completa en Lean publicada en Zenodo (Mills/Imscribing, 6 dic 2026) **sin ninguna verificación independiente conocida**. El Clay Institute sigue listando el problema como no resuelto. Detalle en `research/2026-12-09.md` y `research/2026-12-10.md`.
- **Esferas exóticas: reclamación seria sin revisión humana completa.** Los seis manuscritos de OpenAI (familia 381, 4 dic 2026) afirman construir esferas exóticas. La prueba Lean del enunciado principal pasó comprobaciones de máquina independientes (Go Check Yourself, 6 dic 2026, tres comprobadores de kernel). La auditoría del enunciado (9 dic 2026) confirma que la definición formal es la de la comunidad (Mathlib / Formal Conjectures) y que la prueba contiene el puente homotopía → homeomorfismo (caso de Freedman). La auditoría de la dependencia (10 dic 2026) localiza todo el contenido en el teorema `exotic_four_sphere_exists`: la variedad testigo es X(3,4,0), construida por cirugía sobre una variedad cociente `blockManifold` (elegida por elección clásica, con estructura suave por descenso de atlas), y la no-difeomorfía depende de un conteo de monopolos de grado absoluto 2, distinto del ±1 módulo 3 del manuscrito de Yamabe. Queda por auditar la prueba de conexión simple del llenado y la transferencia del conteo. La reclamación del invariante de Yamabe (IIS-C-3580) sigue sin comprobación independiente (consultada el 10 dic 2026). Detalle en `research/2026-12-08.md`, `research/2026-12-08-auditoria-esferas.md`, `research/2026-12-09.md` y `research/2026-12-10-dependencia-exotic-sphere.md`.

## Próximo paso

- Leer `Holonomy.simplyConnected_filling` y el contenido de `CountTransfer.Hypotheses` / `count_two` (la transferencia del conteo desde el modelo).
- Vigilar si alguien reproduce de forma independiente la compilación de Imscribing (Mills) o audita su enunciado sobre la brecha de masa.
- Seguir la comprobación Lean del artículo de Khovanov (Kim Morrison) y la evaluación del comité Gross sobre Yang-Mills.
