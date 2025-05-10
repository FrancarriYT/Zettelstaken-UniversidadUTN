---
date: 2025-05-10T17:37
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Clases de Equivalencia]]

# Clases de Equivalencia en Congruencia Módulo n

## Definición Fundamental
Para un entero fijo $n \geq 2$, la **relación de congruencia módulo $n$** sobre $\mathbb{Z}$ se define como:
$$
a \equiv b \pmod{n} \iff n \mid (a - b)
$$
**Clases de equivalencia** asociadas:
$$
\color{blue}{[a] = \{x \in \mathbb{Z} \mid x \equiv a \pmod{n}\} = \{a + kn \mid k \in \mathbb{Z}\}}
$$

## Teorema 8.4.1: Equivalencias Modulares
Para enteros $a,b,n$ con $n > 1$, son equivalentes:
1. $\color{green}{n \mid (a - b)}$  
2. $\color{purple}{a \equiv b \pmod{n}}$  
3. $\color{teal}{a = b + kn}$ para algún $k \in \mathbb{Z}$  
4. $\color{orange}{a \text{ y } b \text{ tienen el mismo residuo al dividir por } n}$  
5. $\color{red}{a \mod n = b \mod n}$  

**Demostración (esquema)**:
- $(1) \Rightarrow (2)$: Por definición de congruencia.  
- $(2) \Rightarrow (3)$: Reordenando $n \mid (a-b)$.  
- $(3) \Rightarrow (4)$: Aplicando el teorema del cociente-residuo.  
- $(4) \Leftrightarrow (5)$: Por definición de $\mod n$.  
- $(5) \Rightarrow (1)$: Restando las ecuaciones de división.  

### Estructura General para Cualquier $n$
1. **Número de clases**: Exactamente $n$ clases distintas:  
   $$\{[0], [1], \ldots, [n-1]\}$$  
2. **Representación canónica**:  
   - $[r] = \{r + kn \mid k \in \mathbb{Z}\}$ donde $0 \leq r < n$.  

3. **Partición de $\mathbb{Z}$**:  
   $$\mathbb{Z} = [0] \cup [1] \cup \cdots \cup [n-1] \quad \text{(unión disjunta)}$$

## Teorema 8.4.2: Congruencia como Relación de Equivalencia
Para $n > 1$, la congruencia módulo $n$ es:
1. **Reflexiva**: $a \equiv a \pmod{n}$  
2. **Simétrica**: $a \equiv b \pmod{n} \Rightarrow b \equiv a \pmod{n}$  
3. **Transitiva**: $a \equiv b \pmod{n}$ y $b \equiv c \pmod{n} \Rightarrow a \equiv c \pmod{n}$  

**Consecuencias**:
- **Residuos completos**: $\{0, 1, \ldots, n-1\}$ forman un sistema de representantes.  
- **Biyección**: Hay una correspondencia 1-1 entre clases de equivalencia y residuos posibles.  

## Ejemplo para $n=4$
| Clase          | Elementos                           | Residuo |
|----------------|-------------------------------------|---------|
| $\color{green}{[0]}$ | $\{\ldots, -8, -4, 0, 4, 8, \ldots\}$ | 0       |
| $\color{red}{[1]}$   | $\{\ldots, -7, -3, 1, 5, 9, \ldots\}$ | 1       |
| $\color{purple}{[2]}$ | $\{\ldots, -6, -2, 2, 6, 10, \ldots\}$ | 2       |
| $\color{orange}{[3]}$ | $\{\ldots, -5, -1, 3, 7, 11, \ldots\}$ | 3       |

### Aplicaciones
1. **Aritmética Modular**:  
   - $[a] + [b] = [a + b]$  
   - $[a] \cdot [b] = [a \cdot b]$  
   *(Ejemplo: En $\mathbb{Z}/5\mathbb{Z}$, $[3] + [4] = [2]$)**
```mermaid
graph TD
    Z["ℤ (Todos los enteros)"] -->|Partición| C0["[0] = Múltiplos de n"]
    Z --> C1["[1] = 1 + kn"]
    Z --> Cdots["⋯"]
    Z --> Cn1["[n-1] = (n-1) + kn"]
    C0 -->|Representantes| 0
    C1 -->|Representantes| 1
    Cn1 -->|Representantes| n-1
```
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)