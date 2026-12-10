# Auditoría del manuscrito espectral de Riemann — borrador para Riemann-Lab

Fecha del análisis: miércoles 2026-12-09, 16:04 CET.
Documento: «Demostración Espectral de la Hipótesis de Riemann — Manuscrito Formal»
(Google Doc, último abierto por Sergio el 27 de octubre de 2026), unas 3.500
caracteres.
Fuente: https://docs.google.com/document/d/12QeX1GbGX01OuFwQKR2a8W6XWRUlRvhHfSat9TxvDJ8/edit
Estado: archivado en `serg-hash/Riemann-Lab` por decisión de Sergio
(«Archivarla en Riemann-Lab», 2026-12-10 08:18 CET), tras el análisis
entregado en el chat el 2026-12-09 a las 16:04 CET. No es matemática nueva:
es la auditoría del manuscrito de Drive, no una demostración.

## Veredicto

No es una demostración de la hipótesis de Riemann. Es un cálculo correcto de
teoría de operadores — la autoadjunción esencial del operador de dilatación y
su diagonalización por Mellin — con una conclusión que no se sigue de él.

## Lo que propone

Un enfoque espectral a la hipótesis de Riemann con el operador de dilatación
en el espacio de Hilbert H = L²(ℝ⁺, dx/x):

$$\hat{H}_0 = -i\left(x\frac{d}{dx} + \frac{1}{2}\right)$$

La idea es la clásica de Hilbert–Pólya / Berry–Keating: si los ceros de ζ
fueran los autovalores de un operador autoadjunto, su espectro real los
pondría automáticamente sobre la recta crítica.

## Los pasos que sí funcionan

1. **Hermiticidad.** Con funciones de prueba de soporte compacto, los
   términos de frontera se anulan por integración por partes. Correcto.
2. **Índices de deficiencia nulos.** Las soluciones formales de la ecuación
   de deficiencia son ψ₊(x) = x^(−3/2) y ψ₋(x) = x^(1/2), y ninguna está en
   L²(dx/x). Por tanto n₊ = n₋ = 0 y el operador es esencialmente
   autoadjunto. Este cálculo es correcto.
3. **Diagonalización por Mellin.** La transformada de Mellin convierte Ĥ₀ en
   multiplicación por i(s − 1/2). Correcto como cálculo formal.

## Dónde se rompe el argumento

El paso final dice: como el espectro de Ĥ es real, los ceros son
ρₙ = 1/2 + iγₙ con γₙ real. Pero eso presupone lo que habría que demostrar:
que los γₙ son autovalores de este operador.

Y no lo son, por dos razones:

- El espectro de este operador no es discreto: vía Mellin es equivalente a
  multiplicar por una variable real, así que su espectro es **toda la recta
  real, continuo, sin autovalores**. No hay ninguna familia discreta γₙ que
  identificar con los ceros de ζ.
- En ningún punto del manuscrito se construye el puente entre ζ y el
  operador: no aparece la función zeta, ni una función espectral, ni una
  fórmula de traza que relacione los ceros con el espectro. Sin ese puente,
  que el espectro sea real no dice nada sobre dónde están los ceros.

Es el hueco clásico de los intentos Hilbert–Pólya: la autoadjunción es la
parte fácil; lo difícil es el operador *cuyos autovalores sean exactamente*
las partes imaginarias de los ceros. Este manuscrito demuestra lo primero y
da por hecho lo segundo.

## La conclusión sobre los coeficientes de Li

El manuscrito cierra afirmando que limsup (λₙ⁻)^(1/n) ≤ 1, presentado como
confirmación del puente espectral-aritmético. Pero esa cota no se deduce de
lo anterior: sin haber conectado el operador con ζ, no hay de dónde sacarla.

## Relación con el material que sí se toma en serio

El manuscrito que sigue siendo la referencia en esta línea es el de Alpöge
(«Remark», 4 páginas, 20 nov 2026, https://alpo.ge/remark.pdf), formalizado
en Lean: archivo completo verificado por SHA-256 el 2026-12-08
(`workspace/manuscripts/alpoge-riemann/`, 14 partes, 239.275.554 bytes).
Próximo paso posible, si Sergio lo elige: comparación punto por punto entre
este manuscrito espectral y el enfoque de Alpöge.

## Fuentes

- Manuscrito auditado (Google Doc): https://docs.google.com/document/d/12QeX1GbGX01OuFwQKR2a8W6XWRUlRvhHfSat9TxvDJ8/edit
- Alpöge, «Remark»: https://alpo.ge/remark.pdf
- Índice de manuscritos descargados: `workspace/manuscripts/README.md`
- Análisis entregado en el chat principal el 2026-12-09 a las 16:04 CET.
