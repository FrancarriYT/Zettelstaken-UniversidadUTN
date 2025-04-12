---
date: 2025-04-12T15:44
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Conjuntos Potencia
Dado un conjunto **A**, su **conjunto potencia** (o conjunto de partes), denotado por **𝒫(A)**, es la colección de todos los subconjuntos posibles de **A**, incluidos el conjunto vacío y el propio **A**:
$$
\mathcal{P}(A) = \{ X \mid X \subseteq A \}
$$
## Propiedades Fundamentales
1. **Cardinalidad**:
   - Si $|A| = n$ (finito), entonces $|\mathcal{P}(A)| = 2^n$.
   - Ejemplo: $|\{x, y\}| = 2$ ⇒ $|\mathcal{P}(\{x, y\})| = 2^2 = 4$.

2. **Relación con el conjunto vacío**:
   - Para cualquier conjunto $A$, se cumple que $\emptyset \in \mathcal{P}(A)$ y $A \in \mathcal{P}(A)$.

3. **Operaciones**:
   - $\mathcal{P}(A \cap B) = \mathcal{P}(A) \cap \mathcal{P}(B)$
   - $\mathcal{P}(A \cup B) \neq \mathcal{P}(A) \cup \mathcal{P}(B)$ (en general).

## Ejemplo Clave (EPP, Ejemplo 6.1.12)
Para el conjunto $A = \{x, y\}$, su conjunto potencia es:
$$
\mathcal{P}(\{x, y\}) = \big\{ \emptyset, \{x\}, \{y\}, \{x, y\} \big\}
$$

### Explicación:
1. **∅**: El conjunto vacío es subconjunto de todo conjunto.
2. **Subconjuntos unitarios**: $\{x\}$ y $\{y\}$.
3. **El propio conjunto**: $\{x, y\}$.


---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 6)