---
date: 2025-05-10T16:26
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Clases de Equivalencia

Dada una **relación de equivalencia** $R$ sobre un conjunto $A$, la **clase de equivalencia** de un elemento $a \in A$ es:
$$
\color{teal}{[a] = \{x \in A \mid x R a\}}
$$

**Notación alternativa**: $[a]_R$ cuando hay múltiples relaciones.

### Propiedades Clave
1. **Reflexividad**: $\color{purple}{a \in [a]}$ (todo elemento está en su propia clase).
2. **Simetría**: Si $\color{orange}{b \in [a]}$, entonces $\color{orange}{a \in [b]}$.
3. **Transitividad**: Si $\color{green}{b \in [a]}$ y $\color{green}{c \in [b]}$, entonces $\color{green}{c \in [a]}$.

## Ejemplo
**Relación**: Congruencia módulo 3 en $\mathbb{Z}$  
- Clase del $0$: $[0] = \{\ldots, -6, -3, 0, 3, 6, \ldots\}$  
- Clase del $1$: $[1] = \{\ldots, -5, -2, 1, 4, 7, \ldots\}$  
- Clase del $2$: $[2] = \{\ldots, -4, -1, 2, 5, 8, \ldots\}$  

**Partición resultante**:  
$\mathbb{Z} = [0] \cup [1] \cup [2]$ (unión disjunta).

### Teorema Fundamental
Las clases de equivalencia:
1. **Cubren** $A$: $\bigcup_{a \in A} [a] = A$.
2. **Son disjuntas**: $[a] \neq [b] \implies [a] \cap [b] = \emptyset$.
3. **Forman una partición** de $A$.

---
#### Vease también o relacionado
- [[Relaciones de Equivalencia]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)