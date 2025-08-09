---
date: 2025-07-16T17:23
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Sistemas de Numeración

![[SistemasDeNumeración.png]]

### Del Número Natural al Real
Desde la infancia contamos objetos; eso nos lleva al **$\textcolor{Green}{\text{número natural}}$**.  
Más tarde, las necesidades prácticas forzaron la aparición de: 

- **$\textcolor{Orange}{\mathbb{Z}}$** enteros  
- **$\textcolor{Red}{\mathbb{Q}}$** racionales  
- **$\textcolor{Purple}{\mathbb{R}}$** reales  

### ¿Qué es un **Sistema de Numeración**?
Conjunto de **$\textcolor{Teal}{\text{reglas y símbolos}}$** que permite representar **cualquier número** mediante **combinaciones posicionales**.
#### Ejemplos  
- **Romano**: símbolos aditivos y sustractivos  
  $\textcolor{Gray}{\text{I, V, X, L, C, D, M}}$  
- **Decimal posicional**: un mismo símbolo cambia de valor según su **lugar**.

### Algoritmo de Numeración (forma posicional)
Cualquier número $N$ en base $b$ se escribe como el **$\textcolor{Magenta}{\text{polinomio posicional}}$**:

$$
\boxed{
N = \sum_{i=-k}^{n} a_i\,b^{\,i}
}
$$

- $a_i$ → dígitos (símbolos) con $0 \le a_i < b$  
- $b$ → **base** (cantidad de símbolos distintos)  
- $n+1$ → cifras **enteras**  
- $k$ → cifras **fraccionarias**

#### Ejemplo
Para $\textcolor{Blue}{24{,}2_{10}}$:

$$
\begin{aligned}
24{,}2 &= \textcolor{Red}{2}\cdot 10^{1} + \textcolor{Green}{4}\cdot 10^{0} + \textcolor{Orange}{2}\cdot 10^{-1} \\
&= 20 + 4 + 0{,}2
\end{aligned}
$$

Observa cómo el **valor del dígito depende de su posición**.

### ¿Decimal vs. Otras Bases?
Las **$\textcolor{Purple}{\text{leyes algebraicas}}$** valen en **cualquier base**.  
La pregunta es:

> “¿Es base 10 la más adecuada para **$\textcolor{Brown}{\text{sistemas físicos digitales}}$**?”


---
#### Vease también o relacionado

#### Referencias