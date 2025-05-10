---
date: 2025-05-10T18:16
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación Menor o Igual a

**Definición**:  
Para $x, y \in S \subseteq \mathbb{R}$:  
$$
\color{yellow}{x \leq y \iff x < y \lor x = y}
$$

**Propiedades**:
1. **Reflexividad**:  
   $x \leq x$ pues $x = x$.

2. **Antisimetría**:  
   Si $x \leq y$ y $y \leq x$, entonces (por tricotomía):  
   $x = y$.

3. **Transitividad**:  
   Si $x \leq y$ y $y \leq z$, entonces:  
   - Caso 1: $x = y \land y = z \implies x = z$.  
   - Caso 2: $x < y \land y < z \implies x < z$ (transitividad de $<$).

**Ejemplo**:  
- En $S = [0, 1]$: $0 \leq 0.5 \leq 1$.

**Aplicaciones**:  
- Optimización (encontrar mínimos/máximos).  
- Análisis de intervalos.  

**Teorema**:  
- **Tricotomía**: $\forall x, y \in \mathbb{R}$, exactamente uno de estos es cierto:  
  $x < y$, $x = y$, o $x > y$.
![[RelaciónMenoroIguala.png]]
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)