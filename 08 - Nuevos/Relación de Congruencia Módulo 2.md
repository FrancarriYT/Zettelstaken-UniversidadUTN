---
date: 2025-05-09T19:48
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación de Congruencia Módulo 2

Para $m, n \in \mathbb{Z}$, la relación $E$ se define como:  
$$ m E n \iff m - n \text{ es par} $$

### Propiedades Clave  

1. **Reflexiva**:  
   $\forall n \in \mathbb{Z}$, $n - n = 0$ (par) $\Rightarrow n E n$.  
2. **Simétrica**:  
   Si $m E n$, entonces $m - n$ es par $\Rightarrow n - m = -(m - n)$ también es par $\Rightarrow n E m$.  
3. **Transitiva**:  
   Si $m E n$ y $n E p$, entonces $m - p = (m - n) + (n - p)$ es par $\Rightarrow m E p$.  

### Ejemplos Resueltos  
#### Parte (a): Verificación de pares  
- **¿$4 E 0$?**  
  $$ 4 - 0 = 4 \text{ (par)} \Rightarrow \text{Sí}$$  
- **¿$2 E 6$?**  
  $$ 2 - 6 = -4 \text{ (par)} \Rightarrow \text{Sí}$$  
- **¿$3 E (-3)$?**  
  $$ 3 - (-3) = 6 \text{ (par)} \Rightarrow \text{Sí}$$  
- **¿$5 E 2$?**  
  $$ 5 - 2 = 3 \text{ (impar)} \Rightarrow \text{No}$$  

#### Parte (b): Enteros relacionados con 1  
Cinco ejemplos donde $n E 1$ (i.e., $n - 1$ es par):  
1. $n = 1$: $1 - 1 = 0$  
2. $n = 3$: $3 - 1 = 2$  
3. $n = -1$: $-1 - 1 = -2$  
4. $n = 5$: $5 - 1 = 4$  
5. $n = -3$: $-3 - 1 = -4$  

#### Parte (c): Demostración para enteros impares  
**Teorema**: Si $n$ es impar, entonces $n E 1$.  
**Demostración**:  
Sea $n = 2k + 1$ para algún $k \in \mathbb{Z}$. Entonces:  
$$ n - 1 = (2k + 1) - 1 = 2k \text{ (par)} $$  
Por definición de $E$, $n E 1$. $\blacksquare$  

### Interpretación  
- **Equivalencia**: $m E n \iff m \equiv n \pmod{2}$ (ambos pares o ambos impares).  
- **Clases de equivalencia**:  
  - $[0] = \{\ldots, -2, 0, 2, \ldots\}$ (pares)  
  - $[1] = \{\ldots, -1, 1, 3, \ldots\}$ (impares)
#### Vease también o relacionado
- [[Relaciones de Equivalencia]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.1)