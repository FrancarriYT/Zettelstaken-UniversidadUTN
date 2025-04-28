---
date: 2025-04-28T18:08
Status: 
tags: []
---
**Etiquetas**: [[Sistemas de Ecuaciones Lineales (SEL)]]

# Clasificación de sistemas lineales según la solución

### Teorema de Rouché- Frobenius o Kronecker
 
- Vector x: 
$$x=\begin{bmatrix} x_{1} \\ x_{2} \\ . \\ . \\ x_{n} \end{bmatrix}$$
1) Si el conjunto solución S no contiene ninguna solución o no existen soluciones para la   n–upla (x1, x2, …, xn) o vector x, S es el conjunto vacío y se escribe S = { } o S = 0 (nulo) . En este caso, el SEL se clasifica como **incompatible o inconsistente S.I**

Si el rango de la matriz original es distinta al rango de la matriz ampliada, entonces el SEL se clasifica como Sistema Incompatible.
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


2) Si el conjunto solución S contiene infinitas soluciones para la n – upla de las incógnitas (x1, x2, …, xn) o vector de incógnitas o variables , el sistema se clasifica como **compatible indeterminado.

Si los rangos son iguales, pero inferiores a la cantidad de incógnitas, entonces el SEL se clasifica como Sistema Compatible Indeterminado.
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


3) Si el conjunto S no es vacío, el SEL es compatible. El conjunto solución S puede tener una única solución para la n- upla y el SEL se clasifica como **compatible determinado.

Si el rango de la matriz A es igual al rango de la matriz ampliada e igual al números de incógnitas, entonces el SEL se clasifica como Sistema Compatible Determinado.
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






- [[Teorema de Rouché- Frobenius o Kronecker]] 
