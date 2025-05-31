---
date: 2025-05-30T19:01
Status: 
tags: []
---
**Etiquetas**: [[

# Puntos de Inflexión

Un punto de inflexión es un punto en la gráfica de una función donde la **curvatura cambia de signo**; es decir, la función cambia de cóncava a convexa o viceversa.


![[puntodeinflexión.png|2000]] 

- Para encontrar el punto de inflexión de una función f derivable debe hallarse la función f’’(derivada segunda) y determinar si existen valores de x para los cuales se presenta una de las siguientes situaciones:

$$1)f''(x_0) = 0$$
 $$2) \text{No existe }  f''(x_0)$$
$$\color{yellow} x_0 \color{red}\text{ puede ser la abscisa de un punto de inflexión}$$

- Para que $(x_0, f(x_0))$ sea un punto de inflexión de la curva $f$, 
el signo de $f''(x)$ a izquierda de $\color{yellow} x_0$ debe ser opuesto al que toma a su derecha, 
en un entorno reducido de $\color{yellow} x_0$.

### Pasos para encontrar puntos de inflexión con derivadas

1. **Calcula la segunda derivada de la función:**  
    Si la función es $f(x)$, calcula $f′′(x)$.
    
2. **Encuentra los puntos donde la segunda derivada es cero o no está definida:**  
    Resuelve $f′′(x)=0$ o busca valores donde $f′′(x)$ no existe.
    
3. **Verifica el cambio de concavidad:**  
    Para cada punto $x=c$ que encontraste, analiza el signo de $f′′(x)$ a la izquierda y a la derecha de $c$:
    
    - Si $f′′(x)$ cambia de positivo a negativo o de negativo a positivo en $x=c$, entonces $c$ es un punto de inflexión.
        
    - Si no hay cambio de signo, entonces no es punto de inflexión.

## $\color{red} Ejemplo:$ 

$$g : \mathbb{R} \to \mathbb{R} \quad / \quad g(x) = \sqrt[3]{x}$$
Posibles puntos de Inflexión

$$
g'(x) = \frac{1}{3} x^{-2/3} 
\quad \Rightarrow \quad 
\boxed{\cancel{g''(x) = 0}}$$

$$g''(x) = -\frac{2}{9}x^{-5/3} = -\frac{2}{9 \sqrt[3]{x^5}} 
\quad \Rightarrow \quad 
\boxed{\text{No existe } g''(x)} 
\quad x_p = 0$$
Análisis del signo de $g''(x)$

![[analisisdepuntosdeinflexio.png|550]]

$\color{blue} Gráfica$ 

![[graficadepuntosdeinflexion.jpeg]]


## Generalización del Tercer Criterio

Sea $a$ un punto interior del dominio de $f$ y sea $f$ una función con n derivadas finitas y continuas en $x = a$, todas nulas hasta el orden $n - 1 \quad \text{y} \quad f^{(n)}(a) \ne 0$ entonces: 

❖ Si $n$ es par y $f^{(n)}(a)$ > 0 , entonces $f (a)$ es un mínimo local.

❖  Si $n$ es par y $f^{(n)}(a)$ < 0 , entonces $f (a)$ es un máximo local.

❖Si $n$ es impar, entonces $(a; f(a))$ es un punto de inflexión.




---
#### Vease también o relacionado

#### Referencias