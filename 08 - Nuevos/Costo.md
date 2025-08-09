---
date: 2025-07-16T17:41
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Costo


> **Nota de autor: “Barato no es sinónimo de poco; es sinónimo de óptimo.” :BoBxMoney:**

### ¿Qué hace subir la cuenta del costo?

El **costo total** de un sistema digital depende de **dos factores**:

1. **$\textcolor{Red}{\text{Complejidad por símbolo}}$** – más niveles → más caro.  
2. **$\textcolor{Blue}{\text{Cantidad de cifras}}$** – más dígitos → más circuitos.

### Modelo a seguir

Sea:  
- $b$ = base (símbolos distintos por posición)  
- $n+1$ = cantidad de cifras requeridas  
- $M$ = máximo número representable  
- $k$ = constante de proporcionalidad

Se cumple:

$$
\boxed{
M = b^{\,n+1} \quad\Longrightarrow\quad n+1 = \frac{\ln M}{\ln b}
}
$$

Reemplazando en la **función de costo**:

$$
\boxed{
\text{Costo}(b) = k \cdot b \cdot (n+1) = k \cdot \ln M \cdot \frac{b}{\ln b}
}
$$

### Búsqueda del mínimo

Derivamos e igualamos a cero:

$$
\frac{d}{db}\!\left(\frac{b}{\ln b}\right)=0
\quad\Longrightarrow\quad
\boxed{b_{\text{óptima}} = e \approx 2{,}718}
$$

| Base | $\dfrac{b}{\ln b}$ | Costo relativo |
|---|---|---|
| $2$ | $\dfrac{2}{\ln 2}\approx 2{,}89$ | **$\textcolor{Green}{\text{bajo}}$** |
| $3$ | $\dfrac{3}{\ln 3}\approx 2{,}73$ | **$\textcolor{Green}{\text{bajo}}$** |
| $10$ | $\dfrac{10}{\ln 10}\approx 4{,}34$ | **$\textcolor{Red}{\text{alto}}$** |

### Decisión final

- **$\textcolor{Green}{\text{Base 2}}$** está **muy cerca** del óptimo $e$.  
- Además, gana en **$\textcolor{Blue}{\text{confiabilidad}}$**.

> **Conclusión ingenieril**:  
> **Binario** = **costo casi óptimo** + **máxima robustez**.  
> Por eso **domina** la construcción de sistemas digitales.

$$
\boxed{
\text{Base elegida} = 2
}
$$


---
#### Vease también o relacionado

#### Referencias