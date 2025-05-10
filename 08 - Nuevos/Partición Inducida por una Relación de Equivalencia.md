---
date: 2025-05-10T17:06
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Partición Inducida por una Relación de Equivalencia

## Enunciado
Si $R$ es una relación de equivalencia sobre un conjunto $A$, entonces:
1. **Cobertura total**: $\bigcup_{a \in A} [a] = A$
2. **Disjunción**: Para $[a] \neq [b]$, se cumple $[a] \cap [b] = \emptyset$

*(Las clases de equivalencia forman una partición de $A$)*
## Demostración Estructurada

### Parte 1: Unión de clases = $A$
1. **Contención ($A \subseteq \bigcup [a]$)**:
   - Sea $x \in A$. Por reflexividad, $x R x$ ⇒ $x \in [x]$.
   - Como $[x]$ es alguna clase $A_i$, entonces $x \in \bigcup_{i=1}^n A_i$.

2. **Contención ($\bigcup [a] \subseteq A$)**:
   - Cada $A_i = [a_i]$ es subconjunto de $A$ por definición.
   - La unión de subconjuntos de $A$ está contenida en $A$.

**Conclusión**: $\boxed{A = \bigcup_{i=1}^n A_i}$

### Parte 2: Clases distintas son disjuntas
- Sean $A_i = [a]$ y $A_j = [b]$ con $[a] \neq [b]$.
- Por el **Lema 8.3.3**: 
  $$
  [a] \cap [b] \neq \emptyset \implies [a] = [b]
  $$
- Como $[a] \neq [b]$, se cumple $\boxed{[a] \cap [b] = \emptyset}$.

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)