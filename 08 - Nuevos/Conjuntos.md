---
date: 2025-04-12T13:58
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Conjuntos

Un **conjunto** es una colección bien definida de objetos distintos llamados **elementos**. La teoría de conjuntos moderna fue desarrollada por Georg Cantor a finales del siglo XIX.

### Notación Fundamental:
- **Pertenencia**: 
  - $a \in S$ (a es elemento de S)
  - $a \notin S$ (a no es elemento de S)
- **Representación**:
  - Por extensión: $\{1, 2, 3\}$
  - Por comprensión: $\{x \in S \mid P(x)\}$ (elementos de S que satisfacen P)

## Operaciones Básicas
1. **Unión**: $A \cup B = \{x \mid x \in A \lor x \in B\}$
   - Ejemplo: $\{1,2\} \cup \{2,3\} = \{1,2,3\}$

2. **Intersección**: $A \cap B = \{x \mid x \in A \land x \in B\}$
   - Ejemplo: $\{1,2\} \cap \{2,3\} = \{2\}$

3. **Diferencia**: $A \setminus B = \{x \mid x \in A \land x \notin B\}$
   - Ejemplo: $\{1,2\} \setminus \{2,3\} = \{1\}$

4. **Complemento**: Si $A \subseteq U$, entonces $A^c = U \setminus A$

## Propiedades Algebraicas
Se aplican las mismas leyes que estudiamos en la unidad 1 de proposiciones como [[Leyes Lógicas]].

| Propiedad          | Unión                     | Intersección              |
|--------------------|---------------------------|---------------------------|
| Conmutativa        | $A \cup B = B \cup A$     | $A \cap B = B \cap A$     |
| Asociativa         | $(A \cup B) \cup C = A \cup (B \cup C)$ | $(A \cap B) \cap C = A \cap (B \cap C)$ |
| Distributiva       | $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$ | $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ |
| Leyes de De Morgan | $(A \cup B)^c = A^c \cap B^c$ | $(A \cap B)^c = A^c \cup B^c$ |
## Conjuntos Especiales
- **Vacío**: $\emptyset = \{\}$
- **Universal**: $U$ (depende del contexto)
- **Unitario (Singleton)**: $\{a\}$
- **Potencia**: $\mathcal{P}(A) = \{X \mid X \subseteq A\}$
---
#### Vease también o relacionado
- [[Leyes Lógicas]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 6)