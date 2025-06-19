---
date: 2025-06-18T18:59
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Transformación Lineal Identidad

Sea $V$ un espacio vectorial. 
La función:
$$Id: V → V / Id(v) = v$$
La **transformación lineal identidad** es la transformación que a cada vector del dominio le asigna como imagen el mismo vector.

![[TL Identidad.png]]

1. **Aditividad**:  
   $\color{pink}{Id(\mathbf{u} + \mathbf{v}) = u + v = Id(\mathbf{u}) + Id(\mathbf{v})}\quad \forall \mathbf{u},\mathbf{v} \in V$
2. **Homogeneidad**:  
   $\color{red}{Id(c\mathbf{u}) = k . u = c . Id(\mathbf{u})}\quad \forall c \in \mathbb{R}, \mathbf{u} \in V$

- En $\mathbb{R}^2$
  $T: \mathbb{R}^2 → \mathbb{R}^2$ dada por:
  $T((x,y)) = (x,y)$

- En $\mathbb{R}^3$
  $T: \mathbb{R}^3 → \mathbb{R}^3$ dada por:
  $T((x,y,z)) = (x,y,z)$



# Transformación Lineal Nula

Sean $V$ y $W$ espacios vectoriales. La función
La función:

$T: V → W / T(v) = 0_w$

La **transformación lineal nula** es la transformación que a cada vector del dominio le asigna como imagen el vector nulo del codominio.

![[TL Nula.png]]



# Transformación Lineal Matricial

Sea $A$ una matriz de tamaño $mxn$. 
Definimos la función:
$$T: \mathbb{R}^n → \mathbb{R}^m / T(X) = AX$$

$\color{lightblue}A_{mxn} . X_{nx1} = T(X)_{mx1}$

$\color{red}Demostración$: Veamos que efectivamente 𝑻 es transformación lineal:
Sean $X$, $Y$ ∈ $\mathbb{R}^n$ :

$T(X + Y) = A . (X + Y)$
        $= AX + AY  \text{  (por propiedad de producto de matrices)}$
        $= T(X) + T(Y)$ 

Sean $X$ ∈ $\mathbb{R}^n$ y $k$ ∈ $\mathbb{R}$:

$T(kX) = A(kX)$
        $= k(AX)  \text{  (por propiedad de producto de matrices)}$
        $= k . T(X)$ 





---
#### Vease también o relacionado

#### Referencias