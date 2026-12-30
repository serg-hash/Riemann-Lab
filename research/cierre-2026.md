# Cierre de 2026 — nuestro laboratorio

> Archivado en Riemann-Lab con la aprobación de Sergio el 2026-12-30.

*Balance de diciembre de 2026, preparado el 30 de diciembre. Estado honesto: ningún problema del milenio está resuelto ni aceptado. Lo que ha cambiado es la verificación por máquina, y mucho.*

## Lo que pasó este mes

- **8–12 dic.** Montamos el laboratorio: manuscritos revisados y memorizados, sesiones diarias a las 9:45 (los seis problemas) y a las 11:00 (Yang–Mills y esferas exóticas), todo guardado en `serg-hash/Riemann-Lab`.
- **12 dic.** Lote grande de OpenAI: Riemann extendida (familia 384), abc (383), Schanuel (382) y la familia infinita de esferas exóticas. Sutherland comprobó las exportaciones Lean: 14 de 15 desafíos con solo los axiomas estándar, con matices. Auditamos el enunciado de Riemann extendida y quedó archivado.
- **14 dic.** Familia 385: Beal, una nueva prueba de Fermat, Erdős–Mollin–Walsh, Nagell–Ljunggren y Catalan sobre ℚ. Verificación externa completa de Sutherland y segunda pasada de Lynch. Lo archivamos a tu petición.
- **19–20 dic.** Familia 386: Birch y Swinnerton-Dyer en versión débil (igualdad de rangos) para curvas elípticas sobre ℚ, más finitud de Sha y Tate. Sutherland 48/48 en máquinas aisladas, y el 24 repitió todo con un protocolo más estricto: 48/48 otra vez.
- **23 dic.** El Clay Institute publicó su actualización: llama histórica la anunciación de Alpöge sobre Riemann y comparable el documento BSD, pero exige comprensión humana rigurosa y aceptación amplia, sin prisa y sin conceder nada.
- **25–27 dic.** Familia 387: BSD fuerte con el coeficiente principal exacto, también para variedades abelianas sobre cuerpos de números — justo la pieza que la 386 dejaba abierta — más holomorfía de Artin y cohomología aritmética sintética.
- **29 dic.** Sutherland completó la verificación de la 387: **88/88**, solo axiomas estándar (9 desafíos necesitaron dos parches de los autores en archivos de solución, ningún enunciado cambiado). Rubinstein avanzó como segundo verificador: los 11 pares desafío/solución pasan sus comprobaciones, con el Comparator oficial aún en curso. Y Langlands para GLn llegó a 5/8, sin rechazos.

## Estado al cerrar el año

- **Riemann:** dos rutas formalizadas y verificadas por máquina (Alpöge y OpenAI). Sin lectura humana completa ni aceptación.
- **BSD:** la afirmación más fuerte del mes, verificada por máquina dos veces (386 y 387). Falta la equivalencia de las definiciones propias (Sha, periodo, Tamagawa, Néron–Tate) con las clásicas, la lectura humana y la aceptación del Clay.
- **Yang–Mills:** sigue abierto. El trabajo de Bhattacharjee estrechó la ventana (la familia levantada cabe hasta β_W = 0,669029, aritmética reproducida 6/6), pero las piezas dobladas que comparten enlace quedan fuera y todo sigue condicionado a la cota (P) sin validar.
- **Esferas exóticas:** afirmación seria con dos rutas, generalizada a familia infinita el 12 dic.; sigue sin recompilación por terceros de esa versión ni revisión humana completa.
- **Navier–Stokes:** el certificado del apéndice B de Alpöge–Buckmaster sigue sin publicar; la afirmación queda condicional.
- **P vs NP y Hodge:** sin cambio de estado este mes.

## Lo que vigilamos en enero

1. Que Rubinstein cierre el Comparator oficial de la familia 387 y que Langlands GLn complete sus 8 comprobaciones (la vigilancia cada 3 horas avisa solo si hay novedad, con audio breve).
2. Cualquier lote nuevo en openai/math.
3. La equivalencia semántica de las definiciones de la 387, que es donde una afirmación así puede torcerse sin que Lean se entere.
4. Validación externa de la cota (P) en Yang–Mills, o que las piezas dobladas restantes se acoten en vez de excluirse.
5. Recompilación por terceros de las esferas exóticas del 12 de diciembre.

*Pendiente de hoy: la sesión de las 9:45 aterriza la corrección del archivo de ayer (Sutherland 88/88, no 70/88) fusionada contra el README vigente.*
