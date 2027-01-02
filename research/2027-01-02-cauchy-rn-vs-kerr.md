> Nota preparada para la primera sesión diaria con el horizonte de Cauchy incluido en el estudio (2 de enero de 2027) y archivada en Riemann-Lab con la aprobación de Sergio ese mismo día.

# Tras el horizonte de Cauchy: mismo mapa de horizontes, futuros distintos

Nota breve para la primera sesión diaria con el horizonte de Cauchy incluido (2 de enero de 2027).
Todo en unidades geométricas \(G=c=1\), con masa \(M=1\).

## El cálculo

Toma un agujero de Reissner–Nordström con carga \(Q=0{,}8\) y uno de Kerr con giro \(a=0{,}8\).
Como \(Q^2=a^2\), sus horizontes coinciden exactamente:

\[
r_\pm = M \pm \sqrt{M^2-Q^2} = 1 \pm 0{,}6
\quad\Longrightarrow\quad
r_+ = 1{,}6,\qquad r_- = 0{,}4.
\]

\(r_+\) es el horizonte de sucesos y \(r_-\) el horizonte de Cauchy en ambos casos.
Pero lo que hay tras \(r_-\) no se parece:

| | Reissner–Nordström (\(Q=0{,}8\)) | Kerr (\(a=0{,}8\)) |
|---|---|---|
| Singularidad | Temporal, en \(r=0\): se puede evitar | Anillo en el plano ecuatorial; el disco interior se puede atravesar |
| Tras \(r_-\) | Extensiones analíticas no únicas, en una torre infinita de regiones | Región con \(r<0\) y curvas temporales cerradas cerca del anillo |
| Extra | Sin ergoregión | Ergoregión: en el ecuador llega hasta \(r=2\) |

## Por qué «suave» no significa «tranquilo»

En la solución exacta de Reissner–Nordström el horizonte de Cauchy es suave: el invariante de
Kretschmann \(K=R_{abcd}R^{abcd}\) no diverge en \(r_-\). Con los números de arriba,

\[
K(r_+) \approx 1{,}11\,M^{-4}, \qquad K(r_-) = 9\,218{,}75\,M^{-4},
\]

finito, aunque unas 8.300 veces mayor que en el horizonte exterior. Es el ejemplo concreto de lo
que señaló ARGOS: una medición local en \(r_-\) no encuentra ninguna divergencia que «anuncie» el
horizonte de Cauchy, porque ser horizonte de Cauchy es una propiedad global, no local.

La fragilidad viene por otro lado: el desplazamiento al azul. La gravedad superficial interior es

\[
|\kappa_-| = \frac{r_+-r_-}{2r_-^2} = 3{,}75\,M^{-1},
\qquad\text{frente a}\qquad
\kappa_+ = \frac{r_+-r_-}{2r_+^2} \approx 0{,}234\,M^{-1}.
\]

Una perturbación que cae se amplifica como \(e^{|\kappa_-|v}\): con \(M=1\), un factor
\(e^{3{,}75}\approx 42{,}5\) por unidad de tiempo avanzado, y \(e^{7{,}5}\approx 1\,808\) en dos
unidades. Por eso, con materia o radiación entrante, el interior genérico no se parece a la
extensión analítica tranquila: aparece la inflación de masa. La pregunta de la censura cósmica
fuerte es si, para datos genéricos, el desarrollo maximal es inextensible en la regularidad que
se exija; la respuesta depende de esa regularidad (\(C^0\), \(C^2\), \(H^1\)…).

## Estado honesto

- Esto es geometría clásica de soluciones exactas: comprobado con el cálculo de arriba.
- La familia 390 de OpenAI reclama el fallo de la censura cósmica débil y fuerte en el vacío,
  pero sigue sin verificación externa, con definiciones propias y sin lectura humana ni
  aceptación. Nada de esto la confirma ni la refuta.
- Siguiente paso natural del estudio: comparar qué regularidad exige cada formulación de la
  censura fuerte y dónde encaja exactamente la maximalidad \(C^{40}\) que declara la 390.
