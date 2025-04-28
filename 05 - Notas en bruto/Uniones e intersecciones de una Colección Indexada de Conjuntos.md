---
date: 2025-04-12T15:10
Status: 
tags: []
---
**Etiquetas**: [[Teoría de Conjuntos]]

# Uniones e intersecciones de una Colección Indexada de Conjuntos
## Definición Formal

Dada una colección indexada de conjuntos {$Aᵢ$} para $i ∈ I$ (donde $I$ es un conjunto de índices) y un conjunto universo $U$:

1. **Unión Generalizada**:
   $$\bigcup_{i \in I} A_i = \{x \in U \mid \exists i \in I, x \in A_i\}$$
   *Contiene todos los elementos que pertenecen a al menos un Aᵢ*

2. **Intersección Generalizada**:
   $$\bigcap_{i \in I} A_i = \{x \in U \mid \forall i \in I, x \in A_i\}$$
   *Contiene solo los elementos comunes a todos los Aᵢ*

## Caso Finito (n términos)

Para conjuntos $A₀, A₁, ..., Aₙ$:

- **Unión finita**:
  $$\bigcup_{i=0}^n A_i = A_0 \cup A_1 \cup \cdots \cup A_n$$

- **Intersección finita**:
  $$\bigcap_{i=0}^n A_i = A_0 \cap A_1 \cap \cdots \cap A_n$$

## Ejemplo 6.1.7 (EPP)

Para intervalos reales definidos como:
$$A_i = \left(-\frac{1}{i}, \frac{1}{i}\right) \quad \text{para cada } i \in \mathbb{Z}^+$$

### Resultados:
1. **Unión finita** (3 términos):
   $$A_1 \cup A_2 \cup A_3 = (-1, 1) \cup \left(-\frac{1}{2}, \frac{1}{2}\right) \cup \left(-\frac{1}{3}, \frac{1}{3}\right) = (-1, 1)$$

2. **Intersección finita** (3 términos):
   $$A_1 \cap A_2 \cap A_3 = \left(-\frac{1}{3}, \frac{1}{3}\right)$$

3. **Unión infinita**:
   $$\bigcup_{i=1}^\infty A_i = (-1, 1)$$

4. **Intersección infinita**:
   $$\bigcap_{i=1}^\infty A_i = \{0\}$$

## Propiedades Clave

1. **Distributividad Generalizada**:
   $$B \cap \left(\bigcup_{i \in I} A_i\right) = \bigcup_{i \in I} (B \cap A_i)$$
   $$B \cup \left(\bigcap_{i \in I} A_i\right) = \bigcap_{i \in I} (B \cup A_i)$$

2. **Leyes de De Morgan Generalizadas**:
   $$\left(\bigcup_{i \in I} A_i\right)^c = \bigcap_{i \in I} A_i^c$$
   $$\left(\bigcap_{i \in I} A_i\right)^c = \bigcup_{i \in I} A_i^c$$

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]]