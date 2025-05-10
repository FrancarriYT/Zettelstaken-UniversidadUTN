---
date: 2025-05-10T18:18
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Orden Lexicográfico

## Definición
Dado un conjunto $A$ con un orden parcial $R$, el **orden lexicográfico** $\preceq$ sobre el conjunto de cadenas $S$ en $A$ se define para dos cadenas $a_1a_2...a_m$ y $b_1b_2...b_n$ como:

1. **Igualdad extendida**:  
   Si $m \leq n$ y $a_i = b_i$ para todo $i \leq m$, entonces $a_1...a_m \preceq b_1...b_n$.  
   *Ejemplo*: "play" $\preceq$ "playhouse".

2. **Primera diferencia**:  
   Si existe $k \leq \min(m,n)$ donde:  
   - $a_i = b_i$ para $i < k$  
   - $a_k \neq b_k$ pero $a_k R b_k$,  
   entonces $a_1...a_m \preceq b_1...b_n$.  
   *Ejemplo*: "playhouse" $\preceq$ "playmate" (si 'h' $R$ 'm').

3. **Cadena nula**:  
   La cadena vacía $\epsilon$ satisface $\epsilon \preceq s$ para toda $s \in S$.

## Teorema 8.5.1
$\preceq$ es un orden parcial en $S$ si $R$ es un orden parcial en $A$.

### Ejemplo 8.5.6
Sea $A = \{x, y\}$ con $R = \{(x,x), (x,y), (y,y)\}$ (orden $x \preceq y$):

| Comparación          | Resultado | Regla aplicada |
|----------------------|-----------|----------------|
| $x \preceq xx$       | Sí        | (1)            |
| $xx \preceq xxx$     | Sí        | (1)            |
| $x \preceq y$        | Sí        | (2): $x R y$   |
| $xx \preceq xyx$     | Sí        | (2): $x R y$   |
| $\epsilon \preceq xy$| Sí        | (3)            |
## Propiedades Clave
- **No es un orden total** si $R$ no lo es:  
  Ejemplo: "$yx$" y "$xy$" no son comparables si $x$ y $y$ son incomparables en $R$.
- **Generaliza el orden de diccionario**:  
  Cuando $A$ es el alfabeto con $R$ estándar ($a \leq b \leq c \leq ...$).


```mermaid
graph TD
    ϵ["ε (cadena vacía)"] --> x
    ϵ --> y
    x --> xx
    x --> xy
    y --> yx
    y --> yy
    xx --> xxx
    xx --> xxy
    xy --> xyx
    xy --> xyy
```
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)