---
date: 2025-05-26T18:11
Status: 
tags: []
---
 **Etiquetas**: [[Aproximación Lineal de una Función]]

# Polinomio de Taylor y polinomio de Mc Laurin

- ### Polinomio de Mc Laurin

➢Si se elige c = 0:

$$
P_n(x) = f(0) + \frac{f'(0)}{1!}x + \frac{f''(0)}{2!}x^2 + \cdots + \frac{f^{(n)}(0)}{n!}x^n$$

se tiene el ==**Polinomio de Mc Laurin de grado 𝒏 para 𝒇 en 𝟎.**==




- ### Polinomio de Taylor 

    ➢ Sea **𝑓** una función cualquiera definida en un entorno de c y con derivada finita de orden (n) en c. 
    ➢ Si llamamos Rn (x) al término que hay que agregar al polinomio de Taylor para obtener f (x), se obtiene la Fórmula de Taylor, que está dada por:
$$ \color{red}f(x) = \color{yellow}P_n(x) \color{blue}+ R_n(x) $$

$$\color{yellow} P_n(x) = f(c) + \frac{f'(c)}{1!}(x - c) + \frac{f''(c)}{2!}(x - c)^2 + \frac{f'''(c)}{3!}(x - c)^3 + \cdots + \frac{f^{(n)}(c)}{n!}(x - c)^n$$

$$ \color{red}f(x) = \color{yellow} f(c) + \frac{f'(c)}{1!}(x - c) + \frac{f''(c)}{2!}(x - c)^2 + \frac{f'''(c)}{3!}(x - c)^3 + \cdots + \frac{f^{(n)}(c)}{n!}(x - c)^n \color{blue}+ R_n(x) $$

se la denomina ==**Polinomio de Taylor de grado 𝒏 para 𝒇 en 𝒄.**==

➢ Se entiende que Pn (x) es el Polinomio de Taylor de grado n para aproximar a la función f en un entorno de c y Rn (x) es el resto o término complementario, que hay que sumarle a Pn (x) para salvar el error que se comete en la aproximación.


### $\color{red} Ejemplo:$ 

$$ P_5(x)$$

$$P_5(x) = f(1) + \frac{f'(1)}{1!}(x - 1) + \frac{f''(1)}{2!}(x - 1)^2 + \frac{f'''(1)}{3!}(x - 1)^3 + \frac{f^{(4)}(1)}{4!}(x - 1)^4 + \frac{f^{(5)}(1)}{5!}(x - 1)^5$$

$$P_5(x) = e^1 + \frac{e^1}{1!}(x - 1) + \frac{e^1}{2!}(x - 1)^2 + \frac{e^1}{3!}(x - 1)^3 + \frac{e^1}{4!}(x - 1)^4 + \frac{e^1}{5!}(x - 1)^5$$

$$P_5(x) = e + e(x - 1) + \frac{e}{2}(x - 1)^2 + \frac{e}{6}(x - 1)^3 + \frac{e}{24}(x - 1)^4 + \frac{e}{120}(x - 1)^5$$
---
#### Vease también o relacionado

#### Referencias