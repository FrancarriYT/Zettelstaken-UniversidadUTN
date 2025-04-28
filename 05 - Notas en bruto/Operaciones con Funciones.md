---
date: 2025-03-19T16:29
Status: 
tags: []
---
**Etiquetas**: [[Relaciones y Funciones]]

# Operaciones con Funciones

## Multiplicación por un Escalar

Sea $𝑘$ un escalar real, si multiplicamos una función $f$ por el escalar $𝑘$, obtenemos otra función que indicaremos $𝑘.f(x)$. 

Definición:

$$k.f:D_{k.f} \Rightarrow \mathbb{R} \text{ dada por } (k.f)(x) = k.f(x)$$

La *función* $𝑘. 𝑓$ estará definida como el producto de la constante $k$ por $𝑓(𝑥)$, esta función existirá siempre que exista 𝑓(𝑥) y como 𝑓(𝑥) existe para todos los valores de su dominio $𝐷𝑓$ , la *función* $𝑘. 𝑓(𝑥)$ tendrá como dominio todos los valores de $𝐷f$.

$$D_{k.f} = D_{f}$$

Ejemplo:

       $f(x) = \sqrt x$
    $k = 3$

$(k.f) (x) = k.f(x)$
        $= 3\sqrt x$

## Suma de Funciones

Si sumamos las funciones $𝑓$ y $𝑔$ obtenemos una nueva función llamada *función suma*, que indicaremos $𝑓 + g$ .

Definición:

$$f+g:D_{f+g} \Rightarrow \mathbb{R} \text{ dada por } (f+g)(x) = f(x) + g(x)$$

El dominio de la *función suma* estará formado por todos los valores de $x$ que pertenecen a ambos dominios a la vez.

$$D_{f+g} = D_{f} \cap D_{g}$$

Ejemplo:

      $f(x) = \sqrt x$
    $g(x) = x + 1$

$(f+g)(x) = f(x) + g(x)$
         $= \sqrt x + x + 1$

     $D_{f} = [0 ; +∞)$
     $D_{g} = \mathbb{R}$
$D_{f} \cap D_{g} = [0 ; +∞)$

## Resta de Funciones

Si restamos las funciones $𝑓$ y $𝑔$ obtenemos una nueva función llamada *función resta* que indicaremos $f - g$ .

Definición:

$$f-g:D_{f-g} \Rightarrow \mathbb{R} \text{ dada por } (f-g)(x) = f(x) - g(x)$$

Los valores de $x$ para los cuales la *función resta* estará definida son aquellos para los cuales están definidas tanto la función $f$ y $g$ .

$$D_{f-g} = D_{f} \cap D_{g}$$

Ejemplo:
      $f(x) = \sqrt x$
    $g(x) = x + 1$

$(f-g)(x) = f(x) - g(x)$
         $= \sqrt x - x + 1$

     $D_{f} = [0 ; +∞)$
     $D_{g} = \mathbb{R}$
$D_{f} \cap D_{g} = [0 ; +∞)$

## Multiplicación de Funciones

Si multiplicamos las funciones $𝑓$ y $𝑔$ obtenemos una nueva función llamada *función producto* que indicaremos $𝑓. 𝑔$ .

Definición:

$$f.g:D_{f.g} \Rightarrow \mathbb{R} \text{ dada por } (f.g)(x) = f(x) . g(x)$$

Al igual que en las *funciones suma y resta*, la *función producto* estará definida siempre que $𝑓$ y $𝑔$ estén definidas simultáneamente.

$$D_{f.g} = D_{f} \cap D_{g}$$

Ejemplo:
      $f(x) = \sqrt x$
    $g(x) = x + 1$

$(f.g)(x) = f(x) . g(x)$
         $= \sqrt x . (x + 1)$
         $= x\sqrt x + \sqrt x$

     $D_{f} = [0 ; +∞)$
     $D_{g} = \mathbb{R}$
$D_{f} \cap D_{g} = [0 ; +∞)$

## División de Funciones

Si dividimos las funciones $𝑓$ y $𝑔$ obtenemos una nueva función llamada *función cociente* que indicaremos $𝑓/g$ .

$$f/g:D_{f/g} \Rightarrow \mathbb{R} \text{ dada por } (\dfrac {f}{g}) (x) = \dfrac {f(x)}{g(x)}$$

La *función cociente* estará definida para aquellos valores de $x$ para los cuales están definidas tanto $𝑓(𝑥)$ como $𝑔(𝑥)$, pero además como no está definida la división por cero, debemos excluir los valores de $x$ para los cuales se anula la $g(x)$.

$$D_{f/g} = \left\{ x \in D_{f} \cap D_{g} / g(x) \neq 0 \right\}$$

Ejemplo:
      $f(x) = \sqrt x$
    $g(x) = x + 1$

$(f/g) (x) = \dfrac {f(x)}{g(x)}$
         $= \dfrac {\sqrt x}{x-1}$

     $D_{f} = [0 ; +∞)$
     $D_{g} = \mathbb{R}$
$D_{f/g} = [0 ; +∞) - \left\{ 1 \right\}$



---
#### Vease también o relacionado

#### Referencias