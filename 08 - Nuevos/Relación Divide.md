---
date: 2025-05-10T18:14
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación Divide
### Relación "Divide" (∣) en ℤ⁺

## Ejemplo 8.5.4: Relación "Divide" en Enteros Positivos

**Definición**:  
Para $a, b \in \mathbb{Z}^+$:  
$$
\color{pink}{a \mid b \iff \exists k \in \mathbb{Z} (b = k \cdot a)}
$$

**Propiedades**:
1. **Reflexividad**:  
   $a \mid a$ pues $a = 1 \cdot a$.

2. **Antisimetría**:  
   Si $a \mid b$ y $b \mid a$, entonces:  
   $b = k_1 a$ y $a = k_2 b$ $\implies$ $k_1 k_2 = 1$ $\implies$ $a = b$.

3. **Transitividad**:  
   Si $a \mid b$ y $b \mid c$, entonces $c = k b = k (m a) = (k m) a$ $\implies$ $a \mid c$.

**Ejemplo**:  
- Para $A = \{2, 4, 8\}$:  
  $2 \mid 4$, $4 \mid 8$, y $2 \mid 8$.  
- **No es total**: $2 \nmid 3$ y $3 \nmid 2$.

**Teorema vinculado**:  
- Fundamental de la Aritmética (factorización única).

---
#### Vease también o relacionado
- [[Relaciones de Orden Parcial]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)