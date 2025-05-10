---
date: 2025-05-09T20:58
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Relaciones de Equivalencia

## Definición Central
Una relación $R$ sobre un conjunto $A$ es de **equivalencia** si cumple:
1. ** Reflexiva**: $\forall x \in A, \, \color{green}{x R x}$  
2. ** Simétrica**: $\forall x,y \in A, \, \color{purple}{x R y \implies y R x}$  
3. ** Transitiva**: $\forall x,y,z \in A, \, (\color{orange}{x R y} \land \color{orange}{y R z}) \implies \color{orange}{x R z}$

### Relación Inducida por Partición
Dada una **partición** de $A$ (subconjuntos disjuntos que cubren $A$):
$$
x R y \iff \text{$\exists$ subconjunto } \color{teal}{A_i} \text{ con } \color{teal}{x,y \in A_i}
$$

#### Ejemplo 8.3.1
- **Conjunto**: $A = \{0,1,2,3,4\}$  
- **Partición**: $\{\color{red}{0,3,4}\}, \{\color{blue}{1}\}, \{\color{magenta}{2}\}$  
- **Pares en $R$**:
  - $\color{red}{(0,0), (0,3), (3,4), \dots}$ (todos en $\color{red}{A_1}$)
  - $\color{blue}{(1,1)}$
  - $\color{magenta}{(2,2)}$

## Demostración Visual 
| Propiedad       | Explicación                                                            | Ejemplo                                                           |
| --------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- |
| ** Reflexiva**  | Cada elemento vive en su propio grupo                                  | $\color{red}{0 R 0}$                                              |
| ** Simétrica**  | Relación bidireccional                                                 | $\color{red}{0 R 3} \Rightarrow \color{red}{3 R 0}$               |
| ** Transitiva** | Si $x$ y $y$ son amigos, y $y$ y $z$ son amigos → $x$ y $z$ son amigos | $\color{red}{(0 R 3 \land 3 R 4)} \Rightarrow \color{red}{0 R 4}$ |


### Ejemplo Clave 
Fracciones equivalentes:
- $\frac{1}{2} \sim \frac{2}{4} \sim \frac{3}{6}$  
- **🟢** $\frac{a}{b} \sim \frac{a}{b}$  
- **🟣** Si $\frac{a}{b} \sim \frac{c}{d}$ → $\frac{c}{d} \sim \frac{a}{b}$  
- **🟠** Si $\frac{a}{b} \sim \frac{c}{d}$ y $\frac{c}{d} \sim \frac{e}{f}$ → $\frac{a}{b} \sim \frac{e}{f}$

**Aplicaciones**:
- Clasificar números módulo $n$ (ej: pares/impares)  
- Agrupar figuras geométricas por congruencia  

---
#### Vease también o relacionado

#### Referencias
[[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)