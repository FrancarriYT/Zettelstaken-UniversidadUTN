---
date: 2025-05-12T22:08
Status: 
tags: []
---
**Etiquetas**: [[

# Ejemplos de Estructuras Algebraicas

### 1) Sea el conjunto $A={a,b,c}$ y $*$ la operación binaria descrita por medio de la tabla:

| $*$ | $a$ | $b$ | $c$ |
| --- | --- | --- | --- |
| $a$ | $b$ | $c$ | $a$ |
| $b$ | $c$ | $a$ | $b$ |
| $c$ | $a$ | $b$ | $a$ |
$\textcolor{green}{SI}$ Es conmutativa y $\textcolor{red}{NO}$ asociativa
Justificación:$$(a*b)*c=c*c=a, \quad \text{pero}\quad a*(b*c)=a*b=c$$
### 2) Conjunto $A={0,1}$ con O.Bin $\lor$ y $\land$

| $\lor$ | $0$ | $1$ |
| ------ | --- | --- |
| $0$    | $0$ | $1$ |
| $1$    | $1$ | $1$ |

| $\land$ | $0$ | $1$ |
| ------- | --- | --- |
| $0$     | $0$ | $0$ |
| $1$     | $0$ | $1$ |
Denominadas como Operaciones Booleanas

## Ejemplos de Semigrupo
### 1) $(\mathbb{N}, +)$ $\textcolor{green}{SI}$ es semigrupo ya que $+: \mathbb{N} \times \mathbb{N} \to \mathbb{N}$ es asociativa $\forall a,b,c \in \mathbb{N}$ $$a+(b+c)=(a+b)+c$$ 2) ($\mathbb{Q}^*, /)$ $\textcolor{red}{NO}$ es un semigrupo porque $/:\mathbb{Q}^*\times \mathbb{Q}^* \to \mathbb{Q}^*$ es una O.Bin no asociativa, contraejemplo con $8,4,2 \in \mathbb{Z}$:$$8/(4/2)\neq (8/4)/2$$$$4 \neq 1$$ ($\mathbb{Q}^*=\mathbb{Q}-${0})
## Ejemplos de Monoide
### 1) ($\mathbb{N}\cup {0},+)$ $\textcolor{green}{SI}$ es un monoide porque $+$ es una O.Bin y $0$ es el elemento identidad ya que $\forall a\in \mathbb{N} \cup 0, a+0=0+a=a$ 
### 2) $(\mathbb{N}, +)$ $\textcolor{red}{NO}$ es un monoide, porque no tiene E.I, veamoslo:$$¿ \exists e \in \mathbb{N} : e+a=a+e=a?$$$$e+a=a, \quad e=a+(-a) \quad e=0 \notin \mathbb{N} $$
---
#### Vease también o relacionado

#### Referencias