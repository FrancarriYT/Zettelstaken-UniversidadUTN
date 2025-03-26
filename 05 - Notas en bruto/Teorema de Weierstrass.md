---
date: 2025-03-26T08:37
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Teorema de Weierstrass
![[TeoremaDeWeierstrass.png]]
## Enunciado Formal
Sea $f: [a,b] \rightarrow \mathbb{R}$ una función que cumple:
1. **Continua** en el intervalo cerrado $[a,b]$

Entonces:
1. $f$ **alcanza su máximo absoluto**: $\exists x_1 \in [a,b] \text{ tal que } f(x_1) \geq f(x), \forall x \in [a,b]$
2. $f$ **alcanza su mínimo absoluto**: $\exists x_2 \in [a,b] \text{ tal que } f(x_2) \leq f(x), \forall x \in [a,b]$

## Condiciones Clave
- **Intervalo cerrado**: Esencial para la validez del teorema
- **Continuidad**: La función no debe presentar discontinuidades en $[a,b]$

## Ejemplo
**Problema**: Considerar $f(x) = x^2 - 4x + 5$ en $[0,3]$
![[WeirerstrassEjemploPolinómico.png]]
**Aplicación del teorema**:
1. Continuidad: Polinomio → continua en todo $\mathbb{R}$
2. Extremos absolutos garantizados por Weierstrass
3. Cálculo concreto:
   - Punto crítico: $f'(x) = 2x - 4 = 0 \Rightarrow x = 2$
   - Evaluación:
     $$f(0) = 5$$
     $$f(2) = 1$$
     $$f(3) = 2$$
   - $\max = 5$ (en $x=0$), $\min = 1$ (en $x=2$)

## Casos cuando fallan las condiciones)
1. **Intervalo abierto**: $f(x) = \frac{1}{x}$ en $(0,1)$
   - Continua pero no acotada → No tiene máximo ni mínimo

2. **Discontinuidad**: 
   $$f(x) = \begin{cases} 
   x & \text{si } x \in [0,1) \\
   0 & \text{si } x = 1 
   \end{cases}$$
   - No alcanza máximo en $[0,1]$

## Aplicaciones Relevantes
1. **Optimización**: Garantiza existencia de soluciones en problemas de maximización/minimización.
2. **Análisis económico**: Demuestra existencia de equilibrios óptimos.
3. **Ingeniería**: Asegura valores extremos en modelos físicos continuos.
_Toda esta info sacada de Calculus ;)_
---
#### Vease también o relacionado
- [[Teorema del Valor Intermedio (TVI)]]
- [[Teorema de Bolzano]]
- [[Continuidad de Funciones]]
#### Referencias