---
date: 2025-03-20T10:09
Status: 
tags: []
---
**Etiquetas**: [[Relaciones y Funciones]]

# Composición de Funciones (F. Compuesta)

Sean $f$ y $g$ dos funciones reales con dominios $Df$ y $Dg$ se define:

- $(f o g)(x) = f[g(x)]$
- $(g o f)(x) = g[f(x)]$
- $(f o f)(x) = f[f(x)]$
- $(g o g)(x) = g[g(x)]$

El dominio y la imagen nos ayuda a saber si se puede componer la función, se puede definir de la siguiente forma:
(Un truco para reconocerlo es la imagen de la función de la derecha y luego el dominio de la función de la izquierda). 

- $¿(f o g)(x) = f[g(x)]?$
     $¿Img ⊂ Domf?$

- $¿(g o f)(x) = g[f(x)]?$
     $¿Imf ⊂ Domg?$

- $¿(f o f)(x) = f[f(x)]?$
     $¿Imf ⊂ Domf?$

- $¿(g o g)(x) = g[g(x)]?$
     $¿Img ⊂ Domg?$

Despues debemos definir el dominio de ambas funciones, puede ser $Dom(fog)$, $Dom(gof)$, $Dom(fof)$, $Dom(gog)$.

Ejemplo:

     $f(x) = \sqrt x$
     $g(x) = x - 1$

$Df = [0;+∞) ,Imf = [0;+∞)$
$Dg = \mathbb{R} ,Img = \mathbb{R}$

$a)$
$$¿(f o g)(x) = f[g(x)]?$$

$$¿Img ⊂ Domf?$$

$$\mathbb{R}⊄[0;+∞) \text{\textcolor{red}{ (No se puede hacer)}}$$


$b)$
$$¿(g o f)(x) = g[f(x)]?$$$$¿Imf ⊂ Domg?$$
$$[0;+∞)⊂\mathbb{R} \text{\textcolor{lightgreen}{ (Se puede hacer)}}$$

$(g o f)(x) = g[f(x)]$
        $= g(\sqrt x)$
         $= \sqrt x - 1$
$$Dom(g o f) = Domf = [0;+∞)$$

$c)$
$$¿(f o f)(x) = f[f(x)]?$$$$¿Imf ⊂ Domf?$$
$$[0;+∞)⊂ [0;+∞) \text{\textcolor{lightgreen}{ (Se puede hacer)}}$$

$(f o f)(x) = f[f(x)]$
        $= f(\sqrt x)$
         $= \sqrt[4]{x}$
$$Dom(f o f) = Domf = [0;+∞)$$

$d)$
$$¿(g o g)(x) = g[g(x)]?$$$$¿Img ⊂ Domg?$$
$$\mathbb{R}⊂ \mathbb{R} \text{\textcolor{lightgreen}{ (Se puede hacer)}}$$

$(g o g)(x) = g[g(x)]$
        $= g(x-1)$
         $= x - 2$
$$Dom(g o g) = Domg = \mathbb{R}$$



















---
#### Vease también o relacionado

#### Referencias