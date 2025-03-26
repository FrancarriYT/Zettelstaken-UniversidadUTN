---
date: 2025-03-25T20:52
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Continuidad de Funciones

 La continuidad en las funciones se rige bajo los siguientes puntos:

## 1. Definición Formal de Continuidad
Una función $f$ es **continua en $x = a$** si:
1. $f(a)$ está definida (existe en el dominio)
2. $\lim_{x \to a} f(x)$ existe
3. $\lim_{x \to a} f(x) = f(a)$

![[DefiniciónContinuidadLímite.png]]
## 2. Continuidad Lateral
- **Continua por la derecha**: $\lim_{x \to a^+} f(x) = f(a)$
- **Continua por la izquierda**: $\lim_{x \to a^-} f(x) = f(a)$
![[ContinuidadLateralLímite.png]]
## 3. Continuidad en Intervalos

**Teorema**:
Una función $f$ es continua sobre un intervalo si:
1. Es continua en todo punto interior del intervalo
2. En los extremos del intervalo:
   - Continua por la **derecha** en $a$ para intervalos $[a,b)$ o $[a,b]$
   - Continua por la **izquierda** en $b$ para intervalos $(a,b]$ o $[a,b]$

**Ejemplo**:
- $f(x) = \sqrt{4-x^2}$ es continua en $[-2,2]$ porque:
  - Continua en $(-2,2)$
  - Continua por la derecha en $x=-2$ ($\lim_{x\to -2^+} \sqrt{4-x^2} = 0 = f(-2)$)
  - Continua por la izquierda en $x=2$ ($\lim_{x\to 2^-} \sqrt{4-x^2} = 0 = f(2)$)
![[EjemploContinuidadEnIntervalos.png]]
## 4. Álgebra de Funciones Continuas
**Teorema**: Si $f$ y $g$ son continuas en $x = a$, y $c$ es constante, entonces también son continuas en $a$:
1. $f + g$  
2. $f - g$  
3. $c \cdot f$  
4. $f \cdot g$  
5. $\frac{f}{g}$ (si $g(a) \neq 0$)

**Demostración**:  
- Para (1):  
  $\lim_{x \to a} (f+g)(x) = \lim_{x \to a} f(x) + \lim_{x \to a} g(x) = f(a) + g(a) = (f+g)(a)$  
- Análogo para los demás casos.
## 5. Continuidad de Polinomios y Funciones Racionales

**Teorema**:
a) **Funciones polinomiales**  
$$P(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_0$$  
son continuas en todo $\mathbb{R}$ (sobre $(-\infty, \infty)$).

**Demostración**:
1. $f(x) = x$ es continua (función identidad)
2. $x^n$ es continua (producto de continuas)
3. $a_kx^k$ es continua (constante × continua)
4. $P(x)$ es suma de funciones continuas

---

b) **Funciones racionales**  
$$R(x) = \frac{P(x)}{Q(x)}$$  
son continuas en su dominio (donde $Q(x) \neq 0$).

**Ejemplo**:
1. $f(x) = \frac{x^2+1}{x-3}$ es continua en $\mathbb{R}\setminus\{3\}$
2. $g(x) = \frac{1}{x^2+1}$ es continua en todo $\mathbb{R}$

**Caso especial**:
Discontinuidades removibles cuando $P(a)=Q(a)=0$ pero $\lim_{x\to a} R(x)$ existe.
## 7. Catálogo de Funciones Continuas
Las siguientes funciones son continuas **en sus dominios**:
- Polinomios  
- Funciones racionales  
- Funciones raíz ($\sqrt[n]{x}$)  
- Trigonométricas ($\sin x$, $\cos x$, $\tan x$ en su dominio)  
- Trigonométricas inversas ($\arcsin x$, $\arctan x$)  
- Exponenciales ($e^x$, $a^x$)  
- Logarítmicas ($\ln x$, $\log_a x$)
## 8. Límites y Composición
**Teorema**: Si:
1. $\lim_{x \to a} g(x) = b$  
2. $f$ es continua en $b$  

Entonces:  
$$
\lim_{x \to a} f(g(x)) = f\left(\lim_{x \to a} g(x)\right) = f(b)
$$

**Aplicación**:  
Calcular $\lim_{x \to 0} e^{\sin x} = e^{\lim_{x \to 0} \sin x} = e^0 = 1$.
## 9. Continuidad de Composiciones
**Teorema**: Si:
1. $g$ es continua en $a$  
2. $f$ es continua en $g(a)$  

Entonces $f \circ g$ es continua en $a$.

Ejemplos:  
- $e^{\cos x}$ es continua en $\mathbb{R}$ (porque $\cos x$ y $e^x$ lo son).  
- $\ln(1 + x^2)$ es continua en $\mathbb{R}$.
---
#### Vease también o relacionado
- [[Tipos de Discontinuidades]]
- [[Límites Trigonométricos Fundamentales]]
- [[Teorema del Valor Intermedio]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (Sección 2,5)