---
date: 2025-03-26T08:27
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Teorema del Valor Intermedio (TVI)

## Enunciado Formal
Sea $f$ una función que cumple:
1. **Continua** en $[a,b]$
2. **Toma valores distintos** en los extremos ($f(a) \neq f(b)$)

Entonces, para cualquier $N$ entre $f(a)$ y $f(b)$:
$$
\exists \, c \in (a,b) \quad \text{tal que} \quad f(c) = N
$$

## Interpretación Geométrica
![[ValorIntermedioStewart.png]]
*Figura 8 de Stewart:*
- **a)** Una solución única
- **b)** Múltiples soluciones posibles

## Ejemplo (Stewart, Ej.10)
**Problema**: Probar que $4x^3 - 6x^2 + 3x - 2 = 0$ tiene solución en $(1,2)$

**Demostración**:
1. Definimos $f(x) = 4x^3 - 6x^2 + 3x - 2$
2. Verificamos:
   - $f(1) = -1$ (negativo)
   - $f(2) = 12$ (positivo)
3. Como $f$ es polinómica → continua en $[1,2]$
4. Aplicando TVI con $N=0$:
   - $\exists c \in (1,2)$ donde $f(c)=0$

**Refinamiento** (usando calculadora):
- $f(1.2) = -0.128$
- $f(1.3) = 0.548$
- ⇒ La raíz está en $(1.2, 1.3)$
![[TVIEjemplo10Stewart.png]]
## Aplicaciones Importantes
1. **Localización de raíces**: Base del método de bisección
2. **Existencia de soluciones**: En ecuaciones no lineales
3. **Análisis gráfico**: Fundamenta cómo funcionan calculadoras gráficas

## Casos Especiales
- **Teorema de Bolzano**: Caso particular cuando $N=0$
- **Funciones discontinuas**: El teorema no aplica
- **Sin cambio de signo**: Pueden existir raíces (pero TVI no lo garantiza)
---
#### Vease también o relacionado
- [[Teorema de Bolzano]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.6)