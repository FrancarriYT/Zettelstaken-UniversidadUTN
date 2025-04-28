---
date: 2025-04-12T14:37
Status: 
tags: []
---
**Etiquetas**: [[Teoría de Conjuntos]]

# Operaciones Entre Conjuntos

## Definiciones Básicas
Dado un conjunto universo $U$ y subconjuntos $A$, $B ⊆ U$:

1. **Unión ($A ∪ B$)**:  
   Conjunto de elementos que pertenecen a $A$ o a $B$.  
   Formalmente: $A ∪ B = {x ∈ U | x ∈ A ∨ x ∈ B}$

2. **Intersección ($A ∩ B$)**:  
   Conjunto de elementos comunes a $A$ y $B$.  
   Formalmente: $A ∩ B = {x ∈ U | x ∈ A ∧ x ∈ B}$

3. **Diferencia ($B - A$)**:  
   Conjunto de elementos que están en $B$ pero no en $A$.  
   Formalmente: $B \ A = {x ∈ U | x ∈ B ∧ x ∉ A}$

4. **Complemento ($Aᶜ$)**:  
   Conjunto de elementos en $U$ que no están en $A$.  
   Formalmente: $Aᶜ = {x ∈ U | x ∉ A}$
![[DiagramaDeVennDeOperacionesEntreConjuntos.png]]
## Propiedades Algebraicas

### Propiedades Básicas:
- **Conmutatividad**:
  $A ∪ B = B ∪ A$
  $A ∩ B = B ∩ A$

- **Asociatividad**:
  $(A ∪ B) ∪ C = A ∪ (B ∪ C)$  
  $(A ∩ B) ∩ C = A ∩ (B ∩ C)$

- **Distributividad**:
  $A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C)$  
  $A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C)$

- **Leyes de Identidad**:
  $A ∪ ∅ = A$  
  $A ∩ U = A$

- **Leyes de Complemento**:
  $A ∪ Aᶜ = U$  
  $A ∩ Aᶜ = ∅$

### Leyes de De Morgan:
1. $(A ∪ B)ᶜ = Aᶜ ∩ Bᶜ$
2. $(A ∩ B)ᶜ = Aᶜ ∪ Bᶜ$

## Ejemplos con Conjuntos Discretos

Para $A$ = {$1, 2, 3$} y $B$ = {$3, 4, 5$} con $U$ = {$1, 2, 3, 4, 5$}:

1. $A ∪ B =$ {$1, 2, 3, 4, 5$}
2. $A ∩ B =$ {$3$}
3. $B - A =$ {$4, 5$}
4. Aᶜ = {4, 5}

## Ejemplos con Intervalos Reales

Para $A = (-1, 0]$ y $B = [0, 1)$:

1. $A ∪ B = (-1, 1)$
2. $A ∩ B = {0}$
3. $B - A = (0, 1)$
4. $Aᶜ = (-∞, -1] ∪ (0, ∞)$
## Extra
![[IntervalosAcotados.png]]
## Notación Histórica
Los símbolos $∪$ (unión) y $∩$ (intersección) fueron introducidos por Giuseppe Peano en 1889. La notación de complemento $Aᶜ$ también se escribe como $A'$ o $Ā$.
![[GiuseppePeano.png]]

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 6)