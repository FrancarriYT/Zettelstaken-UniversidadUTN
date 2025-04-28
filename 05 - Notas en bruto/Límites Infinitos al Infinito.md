---
date: 2025-03-25T23:39
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Límites Infinitos al Infinito

Se dice que:
$$
\lim_{x\to\infty} f(x) = \infty
$$ 
si para todo $M > 0$ existe un $N > 0$ tal que:
$$
\text{si } x > N \text{, entonces } f(x) > M
$$

**Notaciones equivalentes**:
- $\lim_{x\to-\infty} f(x) = \infty$
- $\lim_{x\to\infty} f(x) = -\infty$
- $\lim_{x\to-\infty} f(x) = -\infty$

## Casos Fundamentales

### 1. Funciones Polinomiales
Para $f(x) = x^n$ con $n \geq 1$:
$$
\lim_{x\to\infty} x^n = \infty
$$
$$
\lim_{x\to-\infty} x^n = \begin{cases} 
\infty & \text{(n par)} \\
-\infty & \text{(n impar)}
\end{cases}
$$

**Ejemplo** (Stewart, Ej. 9):
$$
\lim_{x\to\infty} x^3 = \infty \quad \text{y} \quad \lim_{x\to-\infty} x^3 = -\infty
$$
![[EjemploFunnciónCúbicaLímite.png]]
*Figura 11: Comportamiento de $y = x^3$ en infinito*

### 2. Funciones Exponenciales
Comparación de crecimiento:
$$
\lim_{x\to\infty} \frac{e^x}{x^n} = \infty \quad \text{(para cualquier } n)
$$

**Ejemplo** (Stewart, Fig. 12):
$$
\lim_{x\to\infty} e^x = \infty \quad \text{vs} \quad \lim_{x\to-\infty} e^x = 0
$$
![[EjemploFuncionExponencialAlInfinito.png]]
### 3. Funciones Racionales
Para $f(x) = \frac{P(x)}{Q(x)}$:
- Si **grado(P) > grado(Q)**: $\lim_{x\to\pm\infty} f(x) = \pm\infty$ (según signos)
  
**Ejemplo** (Stewart, Ej. 10):
$$
\lim_{x\to\infty} (x^2 - x) = \infty
$$

## Técnicas de Cálculo

### División por Término Dominante
**Ejemplo** (Stewart, Ej. 11):
$$
\lim_{x\to\infty} \frac{x^2 + x}{3 - x} = \lim_{x\to\infty} \frac{x + 1}{\frac{3}{x} - 1} = -\infty
$$

### Comportamiento Asintótico
**Ejemplo 12** (Stewart):  
Para $y = (x-2)^4(x+1)^3(x-1)$:
$$
\lim_{x\to\infty} y = \infty \quad \text{y} \quad \lim_{x\to-\infty} y = -\infty
$$
![[ComportamientoAsintótico.png]]
## Definición Épsilon-N
(Stewart, Def. 7 y 8):
$$
\lim_{x\to\infty} f(x) = L \iff \forall \epsilon > 0, \exists N \text{ tal que } x > N \implies |f(x) - L| < \epsilon
$$
![[LímiteEpsilon.N.png]]
**Ejemplo 13** (Stewart):  
Para $\frac{3x^2}{x^2 + 1}$ con $\epsilon = 0.1$, se cumple cuando $x > 7$.
![[Ejemplo13Límite.png]]

---
#### Vease también o relacionado
- [[Asíntotas Horizontales]]
- [[Límites Infinitos]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.6)