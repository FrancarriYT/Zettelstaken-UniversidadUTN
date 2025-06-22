---
date: 2025-06-21T14:48
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# La Derivación y la Integración como Procesos Inversos

Sea $f$ continua en $[a,b]$. El Teorema Fundamental del Cálculo consta de dos partes:

## Parte 1: Derivar la integral  
Defina  
$$
F(x)=\int_{a}^{x}f(t)\,dt.
$$
Entonces  
$$
\boxed{%
\color{red}{F'(x)=f(x)}
}
\quad\text{para todo }x\in(a,b).
$$  
En otras palabras, **si integras** $f$ **y luego derivás**, volvés a la función original $f$.

## Parte 2: Integrar la derivada  
Sea $F$ cualquier antiderivada de $f$ (es decir, $F'(x)=f(x)$). Entonces  
$$
\boxed{%
\color{cyan}{\int_{a}^{b}F'(x)\,dx=F(b)-F(a)}
}
$$  
Es decir, **si derivás** $F$ **y luego integrás** el resultado, recuperás la diferencia $F(b)-F(a)$.

Tomadas en conjunto, estas dos igualdades muestran que **derivación** e **integración** son procesos inversos:  
cada uno deshace lo que hace el otro.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.3)