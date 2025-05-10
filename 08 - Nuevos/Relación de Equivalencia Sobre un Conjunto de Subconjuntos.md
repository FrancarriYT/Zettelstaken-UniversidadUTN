---
date: 2025-05-10T15:48
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación de Equivalencia Sobre un Conjunto de Subconjuntos

## 1. Relación por Mínimo en Subconjuntos
**Conjunto**: $X = \text{Subconjuntos no vacíos de } \{1,2,3\}$  
**Relación**: $A R B \iff \min(A) = \min(B)$  

**Demostración**:
- **Reflexiva**: $\forall A \in X, \min(A) = \min(A) \Rightarrow A R A$  
- **Simétrica**: Si $\min(A) = \min(B)$, entonces $\min(B) = \min(A)$  
- **Transitiva**: Si $\min(A) = \min(B)$ y $\min(B) = \min(C)$, entonces $\min(A) = \min(C)$  

**Ejemplo**:  
$\{1,3\} R \{1,2\}$ porque $\min(\{1,3\}) = 1 = \min(\{1,2\})$

---
#### Vease también o relacionado
- [[Relaciones de Equivalencia]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)