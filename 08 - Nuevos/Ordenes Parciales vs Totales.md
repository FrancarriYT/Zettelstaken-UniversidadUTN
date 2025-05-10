---
date: 2025-05-10T18:41
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Ordenes Parciales vs Totales
### 1. Elementos Comparables
Dado un orden parcial $\preceq$ en $A$:
- **Comparables**: $a,b \in A$ son comparables si $\color{green}{a \preceq b}$ o $\color{green}{b \preceq a}$  
  *Ejemplo*: En $(\mathbb{R}, \leq)$, $2 \leq 3$ (comparables).

- **No comparables**: Si $\color{red}{a \npreceq b}$ y $\color{red}{b \npreceq a}$  
  *Ejemplo*: En $(\mathcal{P}(\\{a,b\\}), \subseteq)$, $\\{a\\}$ y $\\{b\\}$ son no comparables.

### 2. Tipos de Órdenes
| Tipo              | Definición                                                                          | Ejemplo                       |
| ----------------- | ----------------------------------------------------------------------------------- | ----------------------------- |
| **Orden parcial** | Reflexivo, antisimétrico y transitivo (puede haber no comparables)                  | $(\mathcal{P}(X), \subseteq)$ |
| **Orden total**   | Orden parcial donde $\color{blue}{\forall a,b \in A: a \preceq b \lor b \preceq a}$ | $(\mathbb{Z}, \leq)$          |
## Estructuras 

### Cadenas (Subconjuntos Totales)
- **Definición**: Subconjunto $B \subseteq A$ donde todos los pares son comparables.  
- **Longitud**: $|B| - 1$  
  *Ejemplo*: En $(\mathbb{N}, \mid)$, $\\{1,2,4,8\\}$ es cadena de longitud 3.

---
#### Vease también o relacionado

#### Referencias
-[[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)