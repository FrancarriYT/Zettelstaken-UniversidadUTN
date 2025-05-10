---
date: 2025-05-10T18:05
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Relaciones de Orden Parcial
## Definición Fundamental
Una relación $R$ sobre un conjunto $A$ es de **orden parcial** si cumple:
1. **Reflexividad**: $\forall a \in A, \ a R a$  
2. **Antisimetría**: $\forall a,b \in A, \ (a R b \land b R a) \Rightarrow a = b$  
3. **Transitividad**: $\forall a,b,c \in A, \ (a R b \land b R c) \Rightarrow a R c$  

**Notación**: $(A, \preceq)$ denota un conjunto con orden parcial.

## Propiedades
### Antisimetría
- **Definición formal**:  
  ${(a \preceq b \land b \preceq a) \Rightarrow a = b}$
- **Interpretación gráfica**:  
  En diagramas de Hasse, no existen ciclos de longitud $>1$.

### Ejemplo 8.5.1
Para $A = \{0,1,2\}$:
- **$R_1 = \{(0,2),(1,2),(2,0)\}$**: No antisimétrica ($0 \preceq 2 \land 2 \preceq 0$ pero $0 \neq 2$).
- **$R_2 = \{(0,0),(0,1),(0,2),(1,1),(1,2)\}$**: Antisimétrica (no hay pares simétricos distintos).
![[RelacionesdeOrdenParcialEj.png]]
## Teorema: Relación "Divide"
### Casos
1. **En $\mathbb{Z}^+$ ($R_1$)**:
   - **Antisimétrica**: Si $a \mid b \land b \mid a$, entonces $a = b$ (por factorización única).
   - Demostración: $b = k_1a$, $a = k_2b$ $\Rightarrow$ $k_1k_2=1$ $\Rightarrow$ $k_1=k_2=1$.

2. **En $\mathbb{Z}$ ($R_2$)**:
   - **No antisimétrica**: Contraejemplo con $2 \mid -2$ y $-2 \mid 2$ pero $2 \neq -2$.

## Ejemplo: Orden Parcial en $\mathcal{P}(\{a,b\})$
```mermaid
graph TD
    Empty["∅"] --> A["{a}"]
    Empty --> B["{b}"]
    A --> AB["{a,b}"]
    B --> AB
```
## Teorema 8.5.2: Dualidad

Si $(A, \preceq)$ es un orden parcial, entonces $(A, \succeq)$ también lo es, donde:
$$
\color{pink}{a \succeq b \iff b \preceq a}
$$

**Demostración**:
1. **Reflexividad**:  
   $\forall a \in A, \ a \preceq a \implies a \succeq a$ (por definición de $\succeq$).

2. **Antisimetría**:  
   Si $a \succeq b$ y $b \succeq a$, entonces:  
   $b \preceq a \land a \preceq b \implies a = b$ (por antisimetría de $\preceq$).

3. **Transitividad**:  
   Si $a \succeq b$ y $b \succeq c$, entonces:  
   $b \preceq a \land c \preceq b \implies c \preceq a$ (transitividad de $\preceq$)  
   $\implies a \succeq c$.

---
#### Vease también o relacionado

#### Referencias
-[[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)