---
date: 2025-06-02T19:45
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# El problema del Área y la Suma De Riemman

¿Cómo calcular el área $S$ bajo una curva $y = f(x)$ entre $x = a$ y $x = b$?  
Si $f$ es **continua** y $f(x) \geq 0$, $S$ está acotada por:
- La función $f(x)$ (límite superior)
- El eje $x$ (límite inferior)
- Las rectas verticales $x = a$ y $x = b$

![[ElproblemadelÁrea1.png]]


##  **Método de Aproximación con Rectángulos**
La estrategia clave: **dividir, aproximar y tomar límite**:
1. **Dividir** $[a,b]$ en $n$ subintervalos de ancho $\Delta x = \frac{b-a}{n}$
2. **Aproximar** cada franja $S_i$ con un rectángulo
3. **Sumar** las áreas de los rectángulos
4. **Tomar límite** cuando $n \to \infty$

###  **Elección de Alturas**
- **Puntos derechos**: $R_n = \sum_{i=1}^{n} f(x_i) \Delta x$
- **Puntos izquierdos**: $L_n = \sum_{i=1}^{n} f(x_{i-1}) \Delta x$
- **Puntos medios**: $M_n = \sum_{i=1}^{n} f(\overline{x}_i) \Delta x$
![[ElProblemaDelÁrea2.png]]
##  **Ejemplo 1: Área bajo $y = x^2$ en $[0,1]$**

1. $\Delta x = \frac{1-0}{n} = \frac{1}{n}$
2. Puntos derechos: $x_i = \frac{i}{n}$
3. Suma superior:  
   $$ R_n = \sum_{i=1}^{n} \left(\frac{i}{n}\right)^2 \cdot \frac{1}{n} = \frac{1}{n^3} \sum_{i=1}^{n} i^2 $$
4. Usando $\sum i^2 = \frac{n(n+1)(2n+1)}{6}$:  
   $$ R_n = \frac{(n+1)(2n+1)}{6n^2} $$
5. **Límite cuando $n \to \infty$**:  
   $$ \lim_{n \to \infty} R_n = \lim_{n \to \infty} \frac{(1+1/n)(2+1/n)}{6} = \frac{2}{6} = \frac{1}{3} $$


![[ElProblemaDelÁreaEj1.png]]

##  **Definición Formal del Área**
El área exacta se define como el *límite de las sumas de Riemann*:  
$$ A = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*) \Delta x $$  ![[SumaDeRiemman.png|500]]
donde $x_i^* \in [x_{i-1}, x_i]$ es cualquier punto muestra.

> **Teorema**: Si $f$ es continua en $[a,b]$, el límite existe y es independiente de la elección de $x_i^*$.

*Sugerencia: Ver el video del Traductor de Ingeniería en este segundo para entender facilmente la sumatoria de Riemman.*
[[Video. (62) INTEGRALES - Clase Completa desde cero]]
![[TraductorDeIngenieriaRiemman.png]]
##  **Ejemplo 2: Área bajo $y = e^{-x}$ en $[0,2]$**
### a) Expresión con puntos derechos
- $\Delta x = \frac{2}{n}$
- $x_i = \frac{2i}{n}$
- Suma:  
  $$ R_n = \sum_{i=1}^{n} e^{-2i/n} \cdot \frac{2}{n} $$
- Área:  
  $$ A = \lim_{n \to \infty} \frac{2}{n} \sum_{i=1}^{n} e^{-2i/n} $$
![[SumaDeRiemmanEj.png]]
### b) Estimación con puntos medios
**Para $n = 4$:**

$$
\begin{array}{|c|c|c|}
\hline
\text{Subintervalo} & \text{Punto medio } \overline{x}_i & \text{Altura } f(\overline{x}_i) \\
\hline
[0, 0.5] & 0.25 & e^{-0.25} \approx 0.7788 \\
[0.5, 1] & 0.75 & e^{-0.75} \approx 0.4724 \\
[1, 1.5] & 1.25 & e^{-1.25} \approx 0.2865 \\
[1.5, 2] & 1.75 & e^{-1.75} \approx 0.1738 \\
\hline
\end{array}
$$

$$
M_4 = (0.7788 + 0.4724 + 0.2865 + 0.1738) \cdot 0.5 \approx 0.8557
$$

---
#### Vease también o relacionado
- [[Definición de Sumatoria o Notación Sigma ∑]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.0)