---
date: 2025-04-29T14:41
Status: 
tags: []
---
**Etiquetas**: [[Teorema de Rouché- Frobenius o Kronecker]]

# Teorema de Rouché- Frobenius o Kronecker

1) Si el rango de la matriz original es distinta al rango de la matriz ampliada, entonces el SEL se clasifica como Sistema Incompatible.
$$P(A)\neq P(A)´\to S.I$$
$Ejemplo$:

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 1 &\vdots 2 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $3$  
✔ $\text{Rango matriz de matriz ampliada }$ = $3$ 
✔ $\text{Numero de incognitas }$ = $3$ 

$\color{red}Contraejemplo:$

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 0 &\vdots 1 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $2$  
❌ $\text{Rango matriz de matriz ampliada }$ = $3$ 
✔ $\text{Numero de incognitas }$ = $3$ 

2) Si los rangos son iguales, pero inferiores a la cantidad de incógnitas, entonces el SEL se clasifica como Sistema Compatible Indeterminado.
$$P(A)= P(A)´ < n \to S.C.I$$

$Ejemplo$:

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 0 &\vdots 0 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $2$  
✔ $\text{Rango matriz de matriz ampliada }$ = $2$ 
❌ $\text{Numero de incognitas }$ = $3$ 

$\color{red}Contraejemplo:$

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 1 &\vdots 2 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $3$  
✔ $\text{Rango matriz de matriz ampliada }$ = $3$ 
✔ $\text{Numero de incognitas }$ = $3$ 

Es un SCD → NO ES SCI

3) Si el rango de la matriz A es igual al rango de la matriz ampliada e igual al números de incógnitas, entonces el SEL se clasifica como Sistema Compatible Determinado.
$$P(A)= P(A)´ = n \to S.C.D$$

$Ejemplo$:

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 0 &\vdots 1 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $2$  
❌ $\text{Rango matriz de matriz ampliada }$ = $3$ 

$\color{red}Contraejemplo:$

$$\begin{bmatrix} 1 & 0 & 2 &\vdots 5 \\ 0 & 1 & 1 &\vdots 3 \\ 0 & 0 & 0 &\vdots 0 \end{bmatrix}$$

✔ $\text{Rango matriz de coeficientes }$ = $2$  
✔ $\text{Rango matriz de matriz ampliada }$ = $2$ 
✔ $\text{Numero de incognitas }$ = $3$ 

Es un SCI → NO ES SI



---
#### Vease también o relacionado

#### Referencias