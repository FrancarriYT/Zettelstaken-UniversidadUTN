---
date: 2025-05-09T19:51
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación Sobre el Conjunto Potencia

**Contexto**:  
Sea $X = \{a, b, c\}$ y $\mathcal{P}(X)$ su conjunto potencia. La relación $S$ se define como:  
$$ A S B \iff |A| \geq |B| \quad \forall A, B \in \mathcal{P}(X) $$

### Ejemplos Resueltos  
#### Parte (a): Comparación de cardinalidades  
- **¿$\{a, b\} S \{b, c\}$?**  
  $$ |\{a, b\}| = 2 \geq |\{b, c\}| = 2 \Rightarrow \text{Sí}$$  
- **¿$\{a\} S \emptyset$?**  
  $$ |\{a\}| = 1 \geq |\emptyset| = 0 \Rightarrow \text{Sí}$$  
- **¿$\{b, c\} S \{a, b, c\}$?**  
  $$ |\{b, c\}| = 2 < |\{a, b, c\}| = 3 \Rightarrow \text{No}$$  
- **¿$\{c\} S \{a\}$?**  
  $$ |\{c\}| = 1 \geq |\{a\}| = 1 \Rightarrow \text{Sí}$$  

### Propiedades  
1. **Reflexiva**:  
   $\forall A \in \mathcal{P}(X)$, $|A| \geq |A| \Rightarrow A S A$.  
2. **No simétrica**:  
   Contraejemplo: $\{a, b\} S \{a\}$ pero $\{a\} \not S \{a, b\}$.  
3. **Transitiva**:  
   Si $|A| \geq |B|$ y $|B| \geq |C|$, entonces $|A| \geq |C|$.  

### Representación Matricial  
Para $X = \{a, b, c\}$, la matriz $M_S$ tendría:  
- Filas y columnas etiquetadas por los 8 subconjuntos de $\mathcal{P}(X)$.  
- $M_S[i][j] = 1$ si $|A_i| \geq |A_j|$, $0$ en otro caso.  

**Ejemplo mínimo**:  

|             | ∅     | {a}   | {a,b} |
|-------------|-------|-------|--------|
| ∅           | 🟩 1   | 🟥 0   | 🟥 0   |
| {a}         | 🟩 1   | 🟩 1   | 🟥 0   |
| {a,b}       | 🟩 1   | 🟩 1   | 🟩 1   |
(A simple vista parece una Matriz triangular inferior jaja)

---
#### Vease también o relacionado
- [[Conjuntos Potencia]]
- [[Relaciones
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.1)