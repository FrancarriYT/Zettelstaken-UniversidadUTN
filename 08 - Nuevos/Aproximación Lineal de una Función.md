---
date: 2025-05-26T16:59
Status: 
tags: []
---
**Etiquetas**: [[

# Aproximación Lineal de una Función

A menudo realizamos cálculos aproximados cuando no podemos encontrar los valores exactos. Y muchas veces nos interesa **aproximar funciones**, que en principio son muy complicadas para trabajar, por medio de otras más sencillas.

La gráfica de una función 𝑓 y la de la recta tangente a 𝑓 en el punto (𝑎, 𝑓 (𝑎) ) son muy parecidas en un entorno del punto de tangencia.

![[Ejemploaproxlineal.png|400]]

## $\color{red} Definición:$ 

- Usamos la recta tangente a 𝑓 en el punto (𝑎,𝑓(𝑎)) como una aproximación a la curva 𝑦=𝑓(𝑥) cuando 𝑥 está cerca de 𝑎. Una ecuación de esta recta tangente es:

$$y = f^{´} (a) . (x - a) + f(a) $$ 
- La aproximación:

$$f(x)= f^{´} (a) . (x - a) + f(a) $$
Se denomina ==aproximación lineal de f en a==


- La función lineal 𝐿 dada por esta recta tangente, es decir:

$$L(x)= f^{´} (a) . (x - a) + f(a)$$ Se llama ==linealización de f en a== 




## Aproximación de una Función 


➢Si c es un número real cualquiera y Pn una función polinómica de IR en IR: 

$$P_n(x) = a_0 + a_1(x - c) + a_2(x - c)^2 + a_3(x - c)^3 + \dots + a_n(x - c)^n
$$


➢La derivada de la función Pn son: 

$$P_n'(x) = 1a_1 + 2a_2(x - c) + 3a_3(x - c)^2 + \dots + n a_n(x - c)^{n - 1}
$$


➢Si evaluamos las derivadas sucesivas de Pn son:

$$P_n^{(n)}(x) = n(n - 1)(n - 2)\dots 2 \cdot 1 \cdot a_n $$

➢Si evaluamos a la función Pn y sus sucesivas derivadas en c tendremos:

$$P_n^{(n)}(c) = n(n - 1)(n - 2)\dots 2 \cdot 1 \cdot a_n $$

➢Queda:

$$P_n(c) = a_0 \quad P_n'(c) = 1a_1 \quad P_n''(c) = 2a_2 \quad P_n'''(c) = 6a_3
$$

➢Si despejamos los coeficientes a₁: 

$$
a_0 = P_n(c) \quad 
a_1 = \frac{P_n'(c)}{1!} \quad 
a_2 = \frac{P_n''(c)}{2!} \quad 
a_3 = \frac{P_n'''(c)}{3!} \quad 
a_n = \frac{P_n^{(n)}(c)}{n!}
$$
$$P_n(x) = a_0 + a_1 (x - c) + a_2 (x - c)^2 + a_3 (x - c)^3 + \cdots + a_n (x - c)^n$$

➢Si reemplazamos estos coeficientes en (1):
$$ (2)$$
$$P_n(x) = P_n(c) + \frac{P_n'(c)}{1!}(x - c) + \frac{P_n''(c)}{2!}(x - c)^2 + \frac{P_n'''(c)}{3!}(x - c)^3 + \cdots + \frac{P_n^{(n)}(c)}{n!}(x - c)^n$$

➢Si consideramos que f es una función derivable, no necesariamente polinómica, tal que, las n derivadas sucesivas de f en c coinciden con las derivadas de la función polinómica Pn en c:

$$ (3)$$
$$f(c) = P_n(c) \, ; \quad f'(c) = P_n'(c) \, ; \quad f''(c) = P_n''(c) \, ; \quad \ldots \, ; \quad f^{(n)}(c) = P_n^{(n)}(c)$$

➢Reemplazando (3) en (2):

$$\color{red} P_n(x) = f(c) + \frac{f'(c)}{1!}(x - c) + \frac{f''(c)}{2!}(x - c)^2 + \frac{f'''(c)}{3!}(x - c)^3 + \cdots + \frac{f^{(n)}(c)}{n!}(x - c)^n$$



