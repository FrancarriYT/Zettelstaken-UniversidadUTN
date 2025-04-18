## Regla de Cramer 

La Regla de Cramer (conocida también como el método de determinantes) permite hallar la solución de SEL de 𝑛 ecuaciones con 𝑛 incógnitas que tenga solución única.  

Sea 𝐴. 𝑋 = 𝐵 un sistema de 𝑛 ecuaciones con 𝑛 incógnitas. Si el det(A) ≠ 0, entonces la solución del sistema es única y está dada por: 

$$x_{1}=\frac{det(A_{1})}{det(A)},x_{2}=\frac{det(A_{2})}{det(A)},...x_{n}=\frac{det(A_{n})}{det(A)}$$

Ejemplo: Resolver el siguiente sistema aplicando, de ser posible, regla de  
Cramer

    x +  y = 3
    x + 2y = 6

La forma matricial del sistema es:

$$\begin{bmatrix} 1 & 1 \\ 1 & 2 \\ \end{bmatrix}\begin{bmatrix} x \\y \end{bmatrix}=\begin{bmatrix} 3 \\ 6\end{bmatrix}$$ Entonces: 
$$ A=\begin{bmatrix} 1 & 1 \\ 1 & 2 \\ \end{bmatrix}→ det 𝐴 = 1 ≠ 0$$
$$ A_{1}=\begin{bmatrix} 3 & 1 \\ 6 & 2 \\ \end{bmatrix}→ det 𝐴_{1} = 0$$
$$ A_{2}=\begin{bmatrix} 1 & 3 \\ 1 & 6 \\ \end{bmatrix}→ det 𝐴_{2} = 3$$
A partir de los determinantes de las matrices 𝐴𝑗, es posible clasificar  
el SEL:  

-  det 𝐴 ≠ 0 → 𝑆𝐶𝐷  
- det 𝐴 = 0 𝑝𝑢𝑒𝑑𝑒 𝑜𝑐𝑢𝑟𝑟𝑖𝑟:  

✓ det 𝐴𝑗 = 0, 𝑝𝑎𝑟𝑎 𝑡𝑜𝑑𝑜 𝑗 → 𝑆𝐶𝐼  
✓ det 𝐴𝑗 ≠ 0, 𝑝𝑎𝑟𝑎 𝑡𝑜𝑑𝑜 𝑗 → 𝑆𝐼 

El sistema es compatible indeterminado porque 

$$𝑑𝑒𝑡 𝐴 = det 𝐴1 = det 𝐴2 = 0$$ 