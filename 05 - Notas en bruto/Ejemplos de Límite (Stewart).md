---
date: 2025-03-19T21:33
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Ejemplos de Límite (Stewart)

A continuación, se presentan varios ejemplos de límites extraídos del libro **Cálculo de una variable: Trascendentes tempranas** de James Stewart.

---

## Ejemplo 1: Límite de una función racional

**Ejemplo 2.1.1 (Stewart, p. 87):**  
Consideremos la función $f(x) = \frac{x - 1}{x^2 - 1}$. Queremos encontrar:

$$
\lim_{x \to 1} f(x)
$$
![[LímiteEjemplo1Stewart.png]]
Solución:
1. La función no está definida en $x = 1$, pero podemos simplificarla:
   $$
   f(x) = \frac{x - 1}{(x - 1)(x + 1)} = \frac{1}{x + 1} \quad \text{(para $x \neq 1$)}
   $$
2. Por lo tanto:
   $$
   \lim_{x \to 1} f(x) = \lim_{x \to 1} \frac{1}{x + 1} = \frac{1}{2}
   $$

---

## Ejemplo 2: Límite con indeterminación $\frac{0}{0}$
![[LímiteEjemplo2Stewart.png]]
Consideremos el límite:

$$
\lim_{x \to 2} \frac{x^2 - 4}{x - 2}
$$

Solución:
1. Evaluamos directamente:
   $$
   \frac{2^2 - 4}{2 - 2} = \frac{0}{0} \quad \text{(Indeterminación)}
   $$
2. Factorizamos el numerador:
   $$
   \frac{(x - 2)(x + 2)}{x - 2} = x + 2 \quad \text{(para $x \neq 2$)}
   $$
3. Por lo tanto:
   $$
   \lim_{x \to 2} \frac{x^2 - 4}{x - 2} = \lim_{x \to 2} (x + 2) = 4
   $$

---

## Ejemplo 3: Límite de una función trigonométrica

Consideremos el límite:

$$
\lim_{x \to 0} \frac{\sin(x)}{x}
$$
![[LímiteEjemplo3Stewart.png]]
Donde $x \neq 0$
Solución:
1. Usando una tabla de valores o una gráfica, observamos que:
   $$
   \lim_{x \to 0} \frac{\sin(x)}{x} = 1
   $$
2. Este límite es fundamental en cálculo y se demuestra formalmente en capítulos posteriores del libro.

---

## Ejemplo 4: Límite con comportamiento oscilante

**Ejemplo 2.1.4 (Stewart, p. 90):**  
Consideremos la función $f(x) = \sin\left(\frac{\pi}{x}\right)$. Queremos encontrar:

$$
\lim_{x \to 0} f(x)
$$

Solución:
1. La función oscila infinitamente entre $-1$ y $1$ cuando $x$ tiende a $0$.
2. Por lo tanto, el límite no existe:
   $$
   \lim_{x \to 0} \sin\left(\frac{\pi}{x}\right) \quad \text{no existe.}
   $$

---

## Ejemplo 5: Límite de una función definida por partes

**Ejemplo 2.1.5 (Stewart, p. 91):**  
Consideremos la función definida por partes:

$$
f(x) = 
\begin{cases} 
x + 1 & \text{si } x < 1 \\
x^2 & \text{si } x \geq 1 
\end{cases}
$$

Queremos encontrar $\lim_{x \to 1} f(x)$.

Solución:
1. Límite por la izquierda:
   $$
   \lim_{x \to 1^-} f(x) = \lim_{x \to 1^-} (x + 1) = 2
   $$
2. Límite por la derecha:
   $$
   \lim_{x \to 1^+} f(x) = \lim_{x \to 1^+} x^2 = 1
   $$
3. Como $2 \neq 1$, el límite $\lim_{x \to 1} f(x)$ **no existe**.

---
#### Vease también o relacionado
- [[Definición de Límite]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]