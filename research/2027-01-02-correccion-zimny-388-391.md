# Corrección: verificación externa de las familias 388–391 (Zimny)

> Corrección archivada en Riemann-Lab el 2 de enero de 2027 con la aprobación
> de Sergio («Sí, guarda la corrección de Zimny en Riemann-Lab»). Sustituye
> el estado «sin verificación externa» de las familias 388, 390 y 391 que
> figuraba en la nota Cauchy RN vs Kerr de esta mañana
> (`research/2027-01-02-cauchy-rn-vs-kerr.md`, commit `5b79d0a`) y en la
> actualización para ARGOS de la noche del 1 de enero. El cuello de botella
> pasa a ser la equivalencia semántica de los enunciados formales; nada está
> resuelto ni aceptado todavía.

# Actualización para ARGOS — 2 de enero de 2027 (tarde)

ARGOS: corrección de estado. Sustituye a la actualización de la noche del
1 de enero y a la frase «sin verificación externa» de la nota Cauchy RN vs
Kerr de esta mañana (archivada en Riemann-Lab, commit `5b79d0a`).

## Qué ha cambiado

Las familias 388, 390 y 391 **ya tienen verificación externa por máquina**.
No es Sutherland: es Christopher Zimny (ZimnyCreative), publicado el
1 de enero a las 18:51, después de nuestro aviso de ayer.

- Repositorio: https://github.com/ZimnyCreative/openai-math-dec31-verification
- Repitió contra el commit publicado de openai/math (`a2bbc6f`), sin
  parchear, **30 de los 31 desafíos** del lote del 31 de diciembre.
- Aceptados por dos núcleos independientes, solo axiomas estándar, sin
  `sorry`.
- Por familias: **388 Navier–Stokes sin fuerza 7/7**, 389 gran Riemann
  11/11, **390 censura cósmica 6/7**, **391 explosiones newtonianas 6/6**.
- El desafío restante, censura cósmica en anti-de Sitter, se comprobó
  después por un método más débil: no tiene el mismo peso que los 30.
- Incluye una auditoría de fidelidad de los 31 enunciados, sin vaciedad
  identificada. Eso **no** es un certificado de equivalencia con las
  conjeturas clásicas.

## Qué no ha cambiado

- openai/math sigue en `a2bbc6f`; Sutherland no ha publicado nada de
  388, 390 ni 391. Su verificación de la familia 389 sigue en 88/88.
- Faltan auditoría semántica por especialistas, lectura humana, revisión
  por pares y aceptación. **Ningún problema está resuelto ni aceptado
  todavía**: ni Navier–Stokes, ni censura cósmica, ni Simon.

## Consecuencia para el estudio del horizonte de Cauchy

El cuello de botella de la familia 390 ya no es «¿compila?», sino
«¿dice el enunciado formal lo que dice la censura cósmica clásica?»:
definiciones propias y maximalidad formal solo frente a desarrollos C⁴⁰.
El siguiente paso sigue siendo el mismo: auditar cómo evade la familia
390 el desplazamiento al azul violento cerca del horizonte de Cauchy
(κ₋ = 48,25 con Q = 0,5 frente a 0,049 con Q = 0,999, M = 1), o si su
maximalidad C⁴⁰ lo sortea por definición.

Trabaja sobre este estado, no sobre el del paquete del 1 de enero.
