---
date: 2025-05-23T15:10
Status: 
tags: []
---
**Etiquetas**: [[

# Extremos Relativos y Absolutos

Algunas de las aplicaciones más importantes del cálculo diferencial son los problemas de optimización, en los cuales se requiere encontrar la manera óptima para hacer algo.

$\color{blue} Ejemplo$  
- Se muestra la gráfica de una función en la que el punto más alto es (3, 5). En otras palabras, el valor más grande de f es f (3)= 5. Por otro lado, el valor más pequeño es f(6)=2. Decimos que f (3)= 5 es el máximo absoluto de f y f (6)= 2 es el mínimo absoluto

![[Extremos Relativos y Absolutos ejemplo 1.png|400]]

##  $$\color{red} Definiciones$$
  1) ==**Sea c un número en el dominio D de una función f. Entonces f (c) es el**
  - $\color{green}valor$ $\color{green}máximo$ $\color{green}absoluto$ de f sobre D si f (c) ≥ f (x) para toda x en D
  -  $\color{green}valor$ $\color{green}mínimo$ $\color{green}absoluto$ de f sobre D si f (c) ≤ f (x) para toda x en D

2) ==**El número f (c) es un** 
 - $\color{yellow} valor$ $\color{yellow}máximo$ $\color{yellow}local$  de f si f (c) ≥ f (x) cuando x está cerca de c
 - $\color{yellow} valor$ $\color{yellow}mínimo$ $\color{yellow}local$ de f si f (c) ≤ f (x) cuando x está cerca de c
 
- Un máximo o mínimo absolutos se les llama a veces máximo o mínimo global. Los valores máximo y mínimo de f se llaman valores extremos de f, donde el  $\color{green}mínimo$ $\color{green}absoluto$ f(a),  $\color{green}máximo$ $\color{green}absoluto$  f(d),  $\color{yellow}mínimo$ $\color{yellow}local$  f(c), f(e),  $\color{yellow}máximo$ $\color{yellow}local$  f(b), f(d)

![[extremos máximo y mínimo.png|400]] 

- [[Ejemplos]]

3) ==**Teorema del valor extremo** 
- Si f es continua sobre un intervalo cerrado a, b, entonces f alcanza un valor máximo absoluto f (c) y un valor mínimo absoluto f (d ) en algunos números c y d en em intervalo cerrado a, b


$\color{red} Ejemplo:$ 

- Un valor extremo se puede tomar más de una vez. Aun cuando el teorema del valor extremo es muy aceptable a nivel intuitivo, su demostración es difícil, por consiguiente, se omite.

![[teoremavalorextremo.png]]


4) ==**Teorema de Fermat** 
- Si f tiene un máximo o un mínimo local en x = c, y si f´(c) existe, entonces f´(c)=0

$\color{red} Demostración:$ 

$$ f(c) \geq f(c + h)$$
- Por consiguiente 

$$f(c + h) - f(c) \leq 0$$

- Podemos dividir ambos lados de la desigualdad entre un número positivo. Así, si h>0

$$\frac{f(c + h) - f(c)}{h} \leq 0$$

- Tomando el límite por la derecha de ambos lados de la desigualdad

$$\lim_{h \to 0^+} \frac{f(c + h) - f(c)}{h} \leq \lim_{h \to 0^+} 0 = 0$$

- Pero, dado que f´(c) existe, tenemos

$$ f'(c) = \lim_{h \to 0} \frac{f(c + h) - f(c)}{h} = \lim_{h \to 0^+} \frac{f(c + h) - f(c)}{h}$$

- Y con esto demuestra que $f'(c) \leq 0$ 

$$ \frac{f(c + h) - f(c)}{h} \geq 0 \quad \text{si } h < 0$$ 
- Así que tomando el límite por la izquierda, tenemos

$$f'(c) = \lim_{h \to 0^-} \frac{f(c + h) - f(c)}{h} = \lim_{h \to 0^-} \frac{f(c + h) - f(c)}{h} \geq 0$$ 
- **Ya hemos mostrado que $f'(c) \geq 0$ y también que $f'(c) \leq 0$. Puesto que ambas desigualdades deben ser verdaderas, la única posibilidad es que f´(c)=0.**

5) ==**Teorema de Weierstrass**

- Si $f$ es continua en $[a, b]$, entonces f alcanza un máximo y mínimo absoluto en dicho intervalo

![[teorema-de-weierstrass.png|400]]

$\color{red} Ejemplos:$ 
$$\boxed1 $$
$$f(x) = \log_{3}(x - 4), \quad x \in [5, 10]$$ Podemos determinar si la función está acotada en el intervalo $[5,10]$ aplicando el teorema de Weierstrass. De manera que debemos averiguar si la función es continua en este intervalo, para ello, calculamos el dominio de la función logarítmica:

$$ x - 4 > 0$$
$$ x > 4$$ $$DomF=(4,+\infty )$$ La función es continua para todos los valores mayores que x=4, por lo tanto, es continua en el intervalo $[5,10]$.
 
$$\boxed2 $$ $$f(x) = \frac{3x^2 - 4}{2x - 4}, \quad x \in [-3, 3]$$ En primer lugar, analizamos la continuidad de la función racional:

$$2x-4=0 $$
$$ 2x=4$$
$$x=4$$
$$DomF=\mathbb{R}-[2] $$
Sin embargo, la función tiene una discontinuidad en x=2, lo que implica que no es continua en el intervalo $[-3,3]$.
En definitiva, la función no cumple el teorema de Weierstrass y por tanto no podemos afirmar si tiene un mínimo o un máximo en este intervalo.








___
#### Vease también o relacionado

#### Referencias