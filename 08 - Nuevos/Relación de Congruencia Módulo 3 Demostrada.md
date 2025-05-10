---
date: 2025-05-09T20:43
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Relaciones]]

# Relación de Congruencia Módulo 3 Demostrada

# Congruencia Módulo 3

## Definición
$$
m \, T \, n \iff \color{blue}{3 \mid (m - n)}
$$
*(Relación de equivalencia en $\mathbb{Z}$)*

### Propiedades Clave

#### 1. Reflexividad
**Demostración**:
- Para todo $m \in \mathbb{Z}$:  
  $\color{green}{m - m = 0 = 3 \cdot 0} \implies m \, T \, m$  
  *(Todo número es congruente consigo mismo)*

#### 2. Simetría
**Demostración**:
- Si $m \, T \, n$:  
  $\color{purple}{m - n = 3k} \implies n - m = 3(-k) \implies n \, T \, m$  
  *(La relación es recíproca)*

#### 3. Transitividad
**Demostración**:
- Si $m \, T \, n$ y $n \, T \, p$:  
  $\begin{cases}\color{orange}{m - n = 3r} \\\color{orange}{n - p = 3s}\end{cases} \implies m - p = 3(r + s) \implies m \, T \, p$  
  *(Suma de múltiplos de 3)*
## Resumen

| Propiedad  | ¿Verdad? | Explicación                                                     |
| ---------- | -------- | --------------------------------------------------------------- |
| Reflexiva  | ✅        | $\color{green}{0}$ es múltiplo de 3                             |
| Simétrica  | ✅        | $\color{purple}{\text{Signo invertido}}$ mantiene divisibilidad |
| Transitiva | ✅        | $\color{orange}{\text{Suma}}$ de múltiplos es múltiplo          |

**Corolario**:  
$\boxed{T \text{ es relación de equivalencia}}$

### Ejemplos
- $\color{blue}{5 \equiv 2 \pmod{3}}$ porque $5-2=3$  
- $\color{red}{-1 \equiv 2 \pmod{3}}$ porque $-1-2=-3$  

*(Generalizable a módulo $n \in \mathbb{Z}^+$)*
#### Vease también o relacionado
- [[Relación de Congruencia Módulo 2]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.2)