---
date: 2025-04-12T15:20
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Particiones de Conjuntos

### 1. Conjuntos Disjuntos
Dos conjuntos A y B son **disjuntos** si no comparten elementos:
$$A \cap B = \emptyset$$

**Ejemplo** (EPP 6.1.9):  
Para $A = \{1, 3, 5\}$ y $B = \{2, 4, 6\}$:  
$A \cap B = \emptyset$ → Son disjuntos.

### 2. Conjuntos Mutuamente Disjuntos
Una familia de conjuntos $\{A_1, A_2, \dots\}$ es **mutuamente disjunta** si:
$$\forall i \neq j, \quad A_i \cap A_j = \emptyset$$

**Ejemplo** (EPP 6.1.10):  
- **Caso válido**: $A_1 = \{3, 5\}$, $A_2 = \{1, 4, 6\}$, $A_3 = \{2\}$  
  (Todos los pares son disjuntos).  
- **Caso inválido**: $B_1 = \{2, 4, 6\}$, $B_2 = \{3, 7\}$, $B_3 = \{4, 5\}$  
  (B₁ y B₃ comparten el 4).

---

## Definición de Partición
Una **partición** de un conjunto $A$ es una colección de subconjuntos no vacíos $\{A_1, A_2, \dots\}$ que cumple:  
1. **Cobertura total**:  
   $$A = \bigcup_{i} A_i$$  
2. **Disjuntividad mutua**:  
   $$A_i \cap A_j = \emptyset \quad \text{para todo } i \neq j$$
![[ParticiónDeUnConjunto.png]]
### Ejemplos Clave (EPP 6.1.11)

#### a. Partición Finita
Para $A = \{1, 2, 3, 4, 5, 6\}$:  
- $A_1 = \{1, 2\}$, $A_2 = \{3, 4\}$, $A_3 = \{5, 6\}$  
  - Cumple: $A = A_1 \cup A_2 \cup A_3$ y los subconjuntos son disjuntos.

#### b. Partición Infinita (Clases de Congruencia)
Para $\mathbb{Z}$ (enteros):  
- $T_0 = \{3k \mid k \in \mathbb{Z}\}$  
- $T_1 = \{3k + 1 \mid k \in \mathbb{Z}\}$  
- $T_2 = \{3k + 2 \mid k \in \mathbb{Z}\}$  

**Justificación**:  
- Por el **Teorema del Cociente-Residuo**, todo entero pertenece a exactamente uno de estos conjuntos.  
- $\mathbb{Z} = T_0 \cup T_1 \cup T_2$ y son mutuamente disjuntos.
## Propiedades de las Particiones
1. **Cardinalidad**: Si $A$ es finito, la suma de los tamaños de los subconjuntos de la partición es $|A|$.  
2. **Relación de Equivalencia**: Toda partición induce una relación de equivalencia donde los subconjuntos son las clases de equivalencia.
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 6)