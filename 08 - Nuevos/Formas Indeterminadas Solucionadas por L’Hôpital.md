---
date: 2025-06-01T20:21
Status: 
tags: []
---
**Etiquetas**: [[Aplicaciones del Cálculo Diferencial]]

# Formas Indeterminadas Solucionadas por L’Hôpital

###  **Productos Indeterminados**

Si $f(x) \to 0$ y $t(x) \to \infty$ (o $t(x) \to -\infty$), entonces **no es claro** cuál es el valor de 

$$
\lim_{x \to a} f(x)t(x)
$$

Hay una **lucha** entre $f$ y $t$:

- Si "gana" $f(x)$, el límite podría ser $0$.
- Si "gana" $t(x)$, el límite podría ser $\infty$ o $-\infty$.
- O podría haber un equilibrio que dé un número **finito y distinto de cero**.

Esta forma se llama **indeterminada de tipo** $0 \cdot \infty$. Para resolverla, convertimos el producto en un **cociente**:

- $f(x) \cdot t(x) = \dfrac{f(x)}{1/t(x)}$  
- ó $f(x) \cdot t(x) = \dfrac{t(x)}{1/f(x)}$

Así obtenemos formas tipo $\frac{0}{0}$ o $\frac{\infty}{\infty}$, y aplicamos la **regla de L’Hôpital**.


####  Ejemplo 6:

$$
\lim_{x \to 0^+} x \ln x
$$

- $x \to 0$  
- $\ln x \to -\infty$  
→ forma indeterminada $0 \cdot (-\infty)$

Convertimos:

$$
x \ln x = \dfrac{\ln x}{1/x}
$$

Ahora aplicamos L’Hôpital:

$$
\lim_{x \to 0^+} \dfrac{\ln x}{1/x} = 
\lim_{x \to 0^+} \dfrac{1/x}{-1/x^2} = 
\lim_{x \to 0^+} -x = 0
$$

###  **Diferencias Indeterminadas**

Cuando $f(x) \to \infty$ y $t(x) \to \infty$, entonces:

$$
\lim_{x \to a} [f(x) - t(x)]
$$

es una forma indeterminada de tipo $\infty - \infty$.

Intentamos convertir esta diferencia en cociente:

- Usamos común denominador
- Racionalización
- Factor común

Así obtenemos una forma tipo $\frac{0}{0}$ o $\frac{\infty}{\infty}$.

###  **Potencias Indeterminadas**

Formas:

1. $\displaystyle \lim_{x \to a} [f(x)]^{t(x)}$ con $f(x) \to 0$, $t(x) \to 0$ → $0^0$
2. $\displaystyle \lim_{x \to a} [f(x)]^{t(x)}$ con $f(x) \to \infty$, $t(x) \to 0$ → $\infty^0$
3. $\displaystyle \lim_{x \to a} [f(x)]^{t(x)}$ con $f(x) \to 1$, $t(x) \to \infty$ → $1^\infty$

Para resolverlas, tomamos logaritmos:

Sea $y = f(x)^{t(x)}$ ⇒ $\ln y = t(x) \ln f(x)$

Entonces:

$$
\lim_{x \to a} f(x)^{t(x)} = 
\lim_{x \to a} e^{t(x) \ln f(x)}
$$

Ahora resolvemos el **producto indeterminado** $t(x) \ln f(x)$.

####  Ejemplo 8:

$$
\lim_{x \to 0^+} (1 + \sin 4x)^{\cot x}
$$

- $1 + \sin 4x \to 1$
- $\cot x \to \infty$
→ Forma >$1^\infty$

Sea $y = (1 + \sin 4x)^{\cot x}$  
⇒ $\ln y = \cot x \cdot \ln(1 + \sin 4x)$

$$
\lim_{x \to 0^+} \ln y = 
\lim_{x \to 0^+} \dfrac{\ln(1 + \sin 4x)}{\tan x}
$$

Aplicamos L’Hôpital:

$$
\lim_{x \to 0^+} \dfrac{4 \cos 4x}{\sec^2 x} = 4
\Rightarrow \lim y = e^4
$$

####  Ejemplo 9:

$$
\lim_{x \to 0^+} x^x
$$

Forma indeterminada $0^0$.

Sea $y = x^x \Rightarrow \ln y = x \ln x$

Ya lo resolvimos antes:

$$
\lim_{x \to 0^+} x \ln x = 0 \Rightarrow \lim y = e^0 = 1
$$
---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.4)