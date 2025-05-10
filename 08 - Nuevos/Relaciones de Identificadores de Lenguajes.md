---
date: 2025-05-10T15:54
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Relaciones de Identificadores de Lenguajes

**Conjunto**: $L = \text{Identificadores en un lenguaje}$  
**Relación**: $s R t \iff \text{Los primeros 8 caracteres de } s \text{ y } t \text{ coinciden}$  

**Demostración**:
- **Reflexiva**: Todo identificador coincide consigo mismo  
- **Simétrica**: Si $s$ coincide con $t$ en primeros 8 caracteres, entonces $t$ coincide con $s$  
- **Transitiva**: Cadena de coincidencias implica transitividad  

**Ejemplo**:  
`NumerodeTornillos` $R$ `NumerodePernos` (si el compilador solo considera 8 caracteres)  

### Estructura Común
| Propiedad   | Ejemplo Subconjuntos | Ejemplo Circuitos | Ejemplo Identificadores |
|-------------|----------------------|-------------------|-------------------------|
| **Reflexiva** | $\min(A) = \min(A)$ | $C \equiv C$ | `id` $R$ `id` |
| **Simétrica** | Si $\min(A) = \min(B)$ ⇒ $\min(B) = \min(A)$ | $C_1 \equiv C_2$ ⇒ $C_2 \equiv C_1$ | `s` $R$ `t` ⇒ `t` $R$ `s` |
| **Transitiva** | $\min(A) = \min(B) = \min(C)$ ⇒ $\min(A) = \min(C)$ | $C_1 \equiv C_2 \equiv C_3$ ⇒ $C_1 \equiv C_3$ | `s` $R$ `t` $R$ `u` ⇒ `s` $R$ `u` |


---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)