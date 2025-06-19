---
date: 2025-06-18T19:55
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Núcleo de una TL

Sean $V$ y $W$ espacios vectoriales y sea $T: V → W$ una transformación lineal. 
El núcleo de $T$ es el conjunto de vectores de $V$ cuya imagen es el vector nulo de $W$.

En símbolos: $N(T)$ = {$v ∈ V : T(v) = 0_w$}

![[Nucleo de una TL.png]]

(Notemos que el núcleo de una T.L nunca es vacío, ya que siempre el vector $0_V$ pertenece al núcleo, porque $T(0_V) = 0_W$).

#### Propiedad:

a) El núcleo de una transformación lineal $T: V → W$ es un subespacio del dominio $V$.

$\color{red}Demostración$

. Se cumple que $Nuc_T$ ≠ ∅, ya que $0_v$ ∈ $Nuc_T$
. ¿Se cumple que, para todos $u$, $v$ ∈ $Nuc_T$ , $u + v$ ∈ $Nuc_T$? 

Sean $u$, $v$ ∈ $Nuc_T$. Es decir, $T(u) = 0_W$ y $T(v) = 0_W$

$$T(u + v) = T(u) + T(v) = 0_W + 0_W = 0_W$$
Luego, $u + v$ ∈ $Nuc_T$

. ¿Se cumple que, para todo $u$ ∈ $Nuc_T$ y $k$ ∈ $\mathbb{R}$, $ku$ ∈ $Nuc_T$? 

Sean $u$ ∈ $Nuc_T$ y $k$ ∈ $\mathbb{R}$

$$T(ku) = k . T(u) = k . 0_W$$
Luego $ku$ ∈ $Nuc_T$

![[Prop de Nucleo de una TL.png]]


# Imagen de una TL

Sean $V$ y $W$ espacios vectoriales y sea $T: V → W$ una transformación lineal. 
La imagen de $T$ es el conjunto de vectores de $W$ que son imagen de algún vector de $V$.

En símbolos: $Im(T)$ = {$w$ ∈ $W$: $∃_v$ ∈ $V$ tal que $T(v) = w$}

![[Imagen de una TL.png]]

(Notemos que la imagen de una T.L nunca es vacía, ya que siempre el vector $0_W$ pertenece al conjunto imagen, porque $0_W$ es imagen de $0_V$).

Propiedad:

a) La imagen de una transformación lineal $T: V→ W$ es un subespacio del codominio $W$.

$\color{red}Demostración$

. Se cumple que $Im_T$ ≠ ∅, ya que $0_v$ ∈ $Im_T$ 
. ¿Se cumple que, para todos $W_1$, $W_2$ ∈ $Im_T$ , $W_1 + W_2$ ∈ $Im_T$? 

Sean $W_1$, $W_2$ ∈ $Im_T$.
∃ $u$ ∈ $V$ tal que $T(u) = W_1$
∃ $v$ ∈ $V$ tal que $T(v) = W_2$

$$T(u + v) = T(u) + T(v) = W_1 + W_2$$
Entonces, $W_1 + W_2$ es imagen de $u+v$
Por lo tanto, $W_1 + W_2$ ∈ $Im_T$

. ¿Se cumple que, para todo $W_1$ ∈ $Im_T$ y $k$ ∈ $\mathbb{R}$, $kW_1$ ∈ $Im_T$? 
Sean $W_1$ ∈ $Im_T$ y $k$ ∈ $\mathbb{R}$
$∃_u$ ∈ $V$ tal que

$$T(ku) = k . T(u) = k . W_1$$

Entonces, $kW_1$ es imagen de $ku$
Por lo tanto, $kW_1$ ∈ $Im_T$


# Núcleo e Imagen de una TL Identidad

Sea $V$ un espacio vectorial. 
La función:
$$Id: V → V / Id(v) = v$$

. Tenemos que: $Nuc_{Id}$ = {$v ∈ V : Id(v) = 0_w$}
. Por lo tanto:

$\color{pink}Nuc_{Id}$ $\color{pink}=$ {$\color{pink}0_V$}
$\color{pink}Im_{Id} = V$


# Núcleo e Imagen de una TL Nula

Sean $V$ y $W$ espacios vectoriales. La función
La función:

$T: V → W / T(v) = 0_w$

$\color{pink}Im_{T}$ $\color{pink}=$ $\color{pink}V$
$\color{pink}Im_{T}$ = {$\color{pink}0_W$}







---
#### Vease también o relacionado

#### Referencias