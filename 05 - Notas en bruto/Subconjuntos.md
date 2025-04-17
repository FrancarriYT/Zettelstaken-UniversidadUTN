---
date: 2025-04-12T14:16
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]] 

# Subconjuntos

Un Subconjunto es un conjunto cuyos elementos pertenecen a otro conjunto determinado.
1. **Subconjunto**:
   $$A \subseteq B \equiv \forall x (x \in A \to x \in B)$$
   
2. **Subconjunto propio**:
Un subconjunto propio de un conjunto es un subconjunto que no es igual al conjunto que lo contiene. Por tanto,
   $$A \subsetneq B \equiv A \subseteq B \land \exists y (y \in B \land y \notin A)$$

## Métodos de Demostración

### 1. Método del Elemento (para $A \subseteq B$)
1. Sea $x \in A$ arbitrario
2. Demostrar que $x \in B$

**Ejemplo** (EPP 6.1.2):
- Sean:
  $$A = \{6r + 12 \mid r \in \mathbb{Z}\}$$
  $$B = \{3s \mid s \in \mathbb{Z}\}$$
- Para probar $A \subseteq B$:
  1. Sea $x \in A$ ⇒ $x = 6r + 12$ para algún $r \in \mathbb{Z}$
  2. Factorizando: $x = 3(2r + 4)$ ⇒ $x \in B$

### 2. Refutación (para $B \not\subseteq A$)
Exhibir un **contraejemplo**:
- Tomar $3 \in B$ ($3 = 3×1$)
- Supongamos $3 \in A$ ⇒ $3 = 6r + 12$ ⇒ $r = -1.5 \notin \mathbb{Z}$
- Por tanto, $3 \notin A$ pero $3 \in B$

## Casos Especiales
1. **Conjuntos anidados**:
   - $\{1\} \subsetneq \{1, \{1\}\}$ (EPP 6.1.1)
   - Aquí $1 \in \{1, \{1\}\}$ pero $\{1\} \notin \{1\}$


---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]]