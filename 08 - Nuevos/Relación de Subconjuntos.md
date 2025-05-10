---
date: 2025-05-10T18:13
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación de Subconjuntos

**Definición**:  
Para una colección de conjuntos $\mathcal{C}$, la relación $\subseteq$ sobre $\mathcal{C}$ se define como:  
$$
\color{blue}{U \subseteq V \iff \forall x (x \in U \to x \in V)}
$$

**Propiedades**:
1. **Reflexividad**:  
   $\forall U \in \mathcal{C}, \ U \subseteq U$ (todo conjunto es subconjunto de sí mismo).

2. **Antisimetría**:  
   Si $U \subseteq V$ y $V \subseteq U$, entonces $U = V$ (por definición de igualdad de conjuntos).

3. **Transitividad**:  
   Si $U \subseteq V$ y $V \subseteq W$, entonces $U \subseteq W$ (por lógica de implicaciones).

**Diagrama**:  
```mermaid
graph TD
    A["{1}"] --> AB["{1,2}"]
    B["{2}"] --> AB
    AB --> ABC["{1,2,3}"]
```
---
#### Vease también o relacionado
- [[Relaciones de Orden Parcial]]
#### Referencias