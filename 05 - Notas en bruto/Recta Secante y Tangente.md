---
date: 2025-03-18T19:40
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Recta Secante y Tangente
![[RectaSecanteYTangente.png]]
## Definición de Recta Secante
Una **recta secante** (del latín *secans*, que significa "cortar") es una recta que interseca una curva en **dos o más puntos**. Geométricamente, se utiliza para aproximar la pendiente de la recta tangente en un punto específico.
![[RectaSecante.png]]
- **Fórmula de la pendiente de la recta secante**:
  $m_{PQ} = \frac{f(x) - f(a)}{x - a}$
  Donde:
  - $P(a, f(a))$ es el punto fijo.
  - $Q(x, f(x))$ es un punto cercano a $P$.

---

## Definición de Recta Tangente
Una **recta tangente** (del latín *tangens*, que significa "tocar") es una recta que toca una curva en un **único punto**, compartiendo la misma dirección que la curva en ese punto. La pendiente de la recta tangente se define como el límite de las pendientes de las rectas secantes cuando $Q$ se acerca a $P$.
![[RectaTangente.png]]
- **Pendiente de la recta tangente**:
  $m = \lim_{x \to a} \frac{f(x) - f(a)}{x - a}$
  O, equivalentemente:
  $m = f'(a)$
  Donde $f'(a)$ es la derivada de $f$ en $( x = a )$.
![[PendienteRectaTangente.png]]
---

## Ejemplo: Recta Tangente a una Parábola
Consideremos la parábola \( y = x^2 \) y el punto \( P(1, 1) \).

1. **Pendiente de la recta secante**:

   $m_{PQ} = \frac{x^2 - 1}{x - 1}$ Para $Q(1.5, 2.25)$:
   
   $m_{PQ} = \frac{2.25 - 1}{1.5 - 1} = 2.5$

2. **Pendiente de la recta tangente**:
   
   $m = \lim_{x \to 1} \frac{x^2 - 1}{x - 1} = 2$

3. **Ecuación de la recta tangente**:

   $y - 1 = 2(x - 1) \quad \Rightarrow \quad y = 2x - 1$

---

## Visualización del Proceso de Límite
Cuando $Q$ se aproxima a $P$ a lo largo de la curva, las rectas secantes $PQ$ giran alrededor de P y se aproximan a la recta tangente $t$. Este proceso se ilustra en la siguiente figura (*Sección 2.1 Stewart unidad 2, figura 3*):

![[ProcesoLímiteTangencial.png]]

---

## Aplicaciones
- **Recta secante**: Aproximación de tasas de cambio promedio.
- **Recta tangente**: Cálculo de tasas de cambio instantáneas, optimización y modelado de fenómenos físicos.
---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.7)