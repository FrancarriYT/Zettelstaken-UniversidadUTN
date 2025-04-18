---
date: 2025-04-12T15:48
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Producto Cartesiano

## Definición Formal
Dados **n** conjuntos **$A₁, A₂, ..., Aₙ$**, su **producto cartesiano** es el conjunto de todas las **n-tuplas ordenadas** donde el i-ésimo elemento pertenece a **$Aᵢ$**:
$$
A_1 \times A_2 \times \dots \times A_n = \{(a_1, a_2, \dots, a_n) \mid a_i \in A_i \text{ para cada } i\}
$$

### Casos Especiales:
- **Par ordenado** $(n=2)$:  
  $A \times B = \{(a, b) \mid a \in A \land b \in B\}$
- **Tripleta ordenada** $(n=3)$:  
  $A \times B \times C = \{(a, b, c) \mid a \in A \land b \in B \land c \in C\}$

---

## Igualdad de n-tuplas
Dos n-tuplas $(x_1, \dots, x_n)$ y $(y_1, \dots, y_n)$ son iguales **si y solo si** cada componente correspondiente coincide:
$$
(x_1, \dots, x_n) = (y_1, \dots, y_n) \iff x_i = y_i \text{ para todo } i
$$

**Ejemplo** (EPP 6.1.13):  
- $(1, 2, 3, 4) \neq (1, 2, 4, 3)$ porque $3 \neq 4$.  
- $\left(3, (-2)^2, \frac{1}{2}\right) = \left(\sqrt{9}, 4, \frac{3}{6}\right)$ porque $3=3$, $4=4$, y $\frac{1}{2} = \frac{3}{6}$.

---

## Ejemplos Clave (EPP 6.1.14)
Sean $A_1 = \{x, y\}$, $A_2 = \{1, 2, 3\}$, y $A_3 = \{a, b\}$:

1. **Producto $A_1 \times A_2$**:  
   $$
   \{(x,1), (x,2), (x,3), (y,1), (y,2), (y,3)\}
   $$

2. **Producto anidado $(A_1 \times A_2) \times A_3$**:  
   Contiene pares donde el primer elemento es a su vez un par:  
   $$
   \{((x,1),a), ((x,2),a), \dots, ((y,3),b)\}
   $$

3. **Producto triple $A_1 \times A_2 \times A_3$**:  
   Contiene tripletas ordenadas:  
   $$
   \{(x,1,a), (x,2,a), \dots, (y,3,b)\}
   $$

**Nota**:  
$(A_1 \times A_2) \times A_3 \neq A_1 \times A_2 \times A_3$ porque el primero contiene pares anidados y el segundo tripletas.

---

## Propiedades
1. **Cardinalidad** (para conjuntos finitos):  
   $$
   |A_1 \times \dots \times A_n| = |A_1| \times \dots \times |A_n|
   $$
   - Ejemplo: $|A_1 \times A_2| = 2 \times 3 = 6$.

2. **Producto con el conjunto vacío**:  
   $A \times \emptyset = \emptyset \times A = \emptyset$.

3. **No conmutatividad**:  
   $A \times B \neq B \times A$ (a menos que $A = B$).

4. **No asociatividad estricta**:  
   $(A \times B) \times C \neq A \times (B \times C)$ (estructuras diferentes).

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 6)