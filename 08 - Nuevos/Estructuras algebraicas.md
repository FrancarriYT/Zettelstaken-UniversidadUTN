---
date: 2025-05-12T17:45
Status: 
tags: []
---
**Etiquetas**: [[

# Estructuras Algebraicas

## Operación Binaria 0️⃣1️⃣1️⃣0️⃣
### Nota: 
Cuando se use $*$ como operación significa que puede ser cualquiera de las mismas (+, -, x, :, etc.)

### Definición: 
En un conjunto no vacío ($A\neq \emptyset$) , A es una función  $*: A\times A \to A$ se escribe $a * b$ (en vez de $* (a,b)$ y cumple con:
#### -Asociativa: $\forall a,b,c \in A : (a*b)*c=a*(b*c)$ 

#### -Conmutativa: $\forall a,b,c \in A : a*b=b*a$ 

## Semigrupo

### Definición: 
Sea $S \neq \emptyset$ y $*$ una operación binaria sobre $S$, el sistema algebraico $(S,*)$ es un $\textcolor{red}{semigrupo}$ si $*$ es asociativa:$$(\forall a,b,c \in S):(a*b)*c=a*(b*c)$$
## Monoide
### Definición: 
Sea $(S,*)$ un semigrupo, si existe el elemento identidad respecto a la operación binaria $*$ sobre $S$, entonces es un $\textcolor{red}{monoide}$ que cumple$$(\forall a,b,c \in S):(a*b)*c=a*(b*c)$$ y $$(\exists e \in S)(\forall a \in S): e*a=a*e=a$$
## Grupo
### Definición: 
Sea $G\neq \emptyset$ y $*$ una operación binaria sobre $G$, el sistema algebraico $(G,*)$ es grupo si cumple:$$(\forall a,b,c \in G):(a*b)*c=a*(b*c)$$$$(\forall a,b,c \in G):(a*b)*c=a*(b*c)$$$$(\forall a \in G)(\exists a^{-1} \in G): a * a^{-1} = a^{-1} * a = e$$
## Particularidades de $(G,*)$ 

Si $(G,*)$ es conmutativo, se le llama abeliano o conmutativo
Si $G$ es un conjunto finito, se dice que $(G,*)$ lo es. Donde al número de elementos se le llama orden del grupo

Luego están las [[Propiedades de Estructuras Algebraicas]] y los [[Ejemplos de Estructuras Algebraicas]]
### En resumen
```mermaid
graph TD
  OB[Operación Binaria] 
    -->|Asociativa| S[Semigrupo]
  S 
    -->|Elemento identidad e| M[Monoide]
  M 
    -->|Elemento inverso a⁻¹| G[Grupo]
  G 
    -->|Conmutativa| A[Abeliano]
  G 
    -->|Finito| F[Finito]

```
## Potencia
### Sea $(S,*)$ un semigrupo. $\forall a \in S$ se define
$$a^1=a$$$$a^n=a*a^{n-1}, \quad n=2,3.., \quad n\in \mathbb{N}$$
### Donde se cumple $\forall a \in S$ y $n,m \in \mathbb{N}$, se verifica$$i. a^n*a^m=a^{n+m}$$$$ii.(a^n)^m=a^{n.m}$$
### Sea $(G,*)$ un grupo. $\forall a \in G$ se define:$$a^0=e$$$$a^{-n}=(a^{-1})^n, \quad \forall n \in \mathbb{N}$$
Entonces un grupo definido $G,a^n$  esta definido $\forall n \in \mathbb{Z}$

---
#### Vease también o relacionado
[[Propiedades de Estructuras Algebraicas]]
[[Ejemplos de Estructuras Algebraicas]]
#### Referencias
