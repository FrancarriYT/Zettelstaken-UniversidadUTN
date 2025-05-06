---
date: 2025-05-05T22:19
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivadas Sucesivas 

## Definición  
La **derivada n-ésima** de una función $f(x)$, denotada como $f^{(n)}(x)$, es el resultado de derivar $f(x)$ sucesivamente $n$ veces.  

## Ejemplo: Derivadas de $\cos(x)$  
**Patrón cíclico (cada 4 derivadas):**  
1. $f(x) = \cos(x)$  
2. $f'(x) = -\sin(x)$  
3. $f''(x) = -\cos(x)$  
4. $f'''(x) = \sin(x)$  
5. $f^{(4)}(x) = \cos(x)$ (se repite el ciclo)  
![[DerivadasSucesivasDelCoseno.png]]
### Fórmula General para $\cos(x)$:  
$$
f^{(n)}(x) = \cos\left(x + \frac{n\pi}{2}\right)
$$  

**Ejemplo 4 (Stewart):**  
- Para $n = 27$:  
  - $27 \div 4 = 6$ ciclos completos (24 derivadas) + 3 derivadas extra.  
  - Según el patrón: $f^{(27)}(x) = f^{(3)}(x) = \sin(x)$.  


# Demostración por Inducción: Derivada $n$-ésima de $e^{kx}$

**Teorema:**  
Para todo $n \in \mathbb{N}$ y $k \in \mathbb{R}$, la derivada $n$-ésima de $f(x) = e^{kx}$ es:
$$
\boxed{f^{(n)}(x) = k^n e^{kx}}
$$

### **Base ($n = 1$):**
La primera derivada es:
$$
f'(x) = \textcolor{blue}{k e^{kx}} \quad \text{(por regla de la cadena)}
$$
Esto coincide con la fórmula para $n=1$:  
$$
\textcolor{blue}{k^1 e^{kx} = k e^{kx}} \quad \checkmark
$$


### **Paso Inductivo:**  
1. **Hipótesis Inductiva (para $n = p$):**  
   Suponemos que:  
   $$
   \textcolor{green}{f^{(p)}(x) = k^p e^{kx}}
   $$

2. **Demostración para $n = p+1$:**  
   Derivamos la hipótesis inductiva $\textcolor{green}{f^{(p)}(x)}$:  
   $$
   f^{(p+1)}(x) = \frac{d}{dx} \left( \textcolor{green}{k^p e^{kx}} \right) = \textcolor{green}{k^p} \cdot \textcolor{red}{k e^{kx}} = \textcolor{blue}{k^{p+1} e^{kx}}
   $$  
   - **Paso clave:** Usamos que $\frac{d}{dx}e^{kx} = \textcolor{red}{k e^{kx}}$ (base inductiva).  

   Esto demuestra que la fórmula vale para $n = p+1$. $\quad \checkmark$

### **Conclusión:**  
Por el principio de inducción, la fórmula es válida para todo $n \in \mathbb{N}$.  

**Ejemplo:**  
Para $k=2$ y $n=3$:  
$$
f^{(3)}(x) = 2^3 e^{2x} = 8e^{2x} \quad
$$


## Ejemplos extra  

### 1. Función Exponencial ($e^{ax}$)  
- $f^{(n)}(x) = a^n e^{ax}$.  

### 2. Polinomios  
- Si $f(x) = x^m$, para $n > m$, $f^{(n)}(x) = 0$.  

### 3. Función Logarítmica ($\ln(1+x)$)  
- $f^{(n)}(x) = (-1)^{n-1} \frac{(n-1)!}{(1+x)^n}$.  


---
#### Vease también o relacionado
- [[Inducción Matemática]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (cap 3.3)