---
date: 2025-05-09T20:15
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Grafos Dirigidos de Relaciones

Una **relación sobre un conjunto** $A$ es una relación de $A$ a $A$ (subconjunto de $A \times A$).  
Su grafo dirigido representa:  
- **Nodos**: Elementos de $A$  
- **Flechas**: $(x,y) \in R$ (flecha de $x$ a $y$)  
- **Bucles**: Si $(x,x) \in R$ (flecha que sale y entra al mismo nodo. Como los llamamos en clase, lazos).
### Propiedades Visuales
1. **Reflexividad**: Todos los nodos tienen bucles.  
2. **Simetría**: Flechas bidireccionales entre nodos relacionados.  
3. **Transitividad**: Triángulos completos de flechas (si $x \to y$ y $y \to z$, entonces $x \to z$).
### Ejemplo 8.1.6 (Libro)
**Conjunto**: $A = \{3, 4, 5, 6, 7, 8\}$  
**Relación**:  
$$
x R y \iff 2 \mid (x - y)
$$

**Construcción del grafo**:  
1. **Bucles**:  
   Todo $x \in A$ tiene bucle porque $x - x = 0$ y $2 \mid 0$.  
   *(Ej: $3 R 3$, $4 R 4$, etc.)*  

2. **Flechas bidireccionales**:  
   - $3 R 5$ porque $3 - 5 = -2$ (divisible por 2).  
   - $5 R 3$ porque $5 - 3 = 2$ (divisible por 2).  
   *(Mismo para otros pares como $(4,6)$, $(7,5)$, etc.)*  

![[GrafosDirigidosdeRelacionesEj.png]]

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.1)