# Riemann-Lab

Laboratorio de investigación: brecha de masa de Yang-Mills y esferas exóticas en dimensión 4.

## Problemas

1. **Brecha de masa de Yang-Mills** — problema del milenio: existencia de una teoría cuántica de Yang-Mills con brecha de masa.
2. **Esferas exóticas en dimensión 4** — conjetura de Poincaré suave en dimensión 4 y existencia o no de estructuras suaves exóticas en la 4-esfera.

## Progreso diario

Cada día a las 11:00 CET se añade un archivo en `research/` con la fecha, el resumen del día, las fuentes y el siguiente paso.

Nada de lo aquí recogido afirma que un problema esté resuelto salvo que exista una prueba verificada y aceptada.

## Estado general (9 de diciembre de 2026)

- **Brecha de masa: abierta.** La mitad de *existencia* tiene una prueba Lean producida por IA (OpenAI, oct 2026), revisada por un comité presidido por David Gross y publicada el 10 nov 2026; el comité dice que no prueba la brecha de masa ni la unicidad del límite de volumen infinito. El Clay Institute sigue listando el problema como no resuelto. Detalle en `research/2026-12-09.md`.
- **Esferas exóticas: reclamación seria sin revisión humana completa.** Los seis manuscritos de OpenAI (familia 381, 4 dic 2026) afirman construir esferas exóticas. La prueba Lean del enunciado principal pasó comprobaciones de máquina independientes (Go Check Yourself, 6 dic 2026, tres comprobadores de kernel). La auditoría del enunciado (9 dic 2026) confirma que la definición formal es la de la comunidad (Mathlib / Formal Conjectures) y que la prueba contiene el puente homotopía → homeomorfismo (caso de Freedman). Queda por auditar el conteo de monopolos (`Calibrated`, grado 2) y la construcción de `filling`. La reclamación del invariante de Yamabe (IIS-C-3580) sigue sin comprobación independiente. Detalle en `research/2026-12-08.md`, `research/2026-12-08-auditoria-esferas.md` y `research/2026-12-09.md`.

## Próximo paso

- Leer `lean/OAI/Yamabe/CountTransfer/Calibration.lean` y la definición de `filling` (qué significa exactamente `Calibrated`, grado 2).
- Seguir la comprobación Lean del artículo de Khovanov (Kim Morrison) y la evaluación del comité Gross sobre Yang-Mills.
