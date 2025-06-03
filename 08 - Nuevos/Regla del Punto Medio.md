---
date: 2025-06-02T21:11
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Regla del Punto Medio

## Definición de la Regla del Punto Medio
Dada una integral definida $\int_{a}^{b} f(x)\,dx$, la aproximación por la $\color{pink}{Regla\ del\ Punto\ Medio}$ con $n$ subintervalos es:

$$
M_n = \sum_{i=1}^{n} f(\overline{x}_i) \Delta x
$$

donde:
- $\Delta x = \frac{b-a}{n}$ (ancho de cada subintervalo)
- $\overline{x}_i = \frac{x_{i-1} + x_i}{2}$ (punto medio del i-ésimo intervalo)
- $x_i = a + i\Delta x$ (partición regular)

## Ejemplo de Aplicación
**Problema**: Aproximar $\int_{1}^{2} \frac{1}{x}\,dx$ con $n=5$ usando la regla del punto medio.

**Solución**:
1. **Partición**:
   $\Delta x = \frac{2-1}{5} = 0.2$  
   Puntos medios: $\overline{x}_1=1.1$, $\overline{x}_2=1.3$, $\overline{x}_3=1.5$, $\overline{x}_4=1.7$, $\overline{x}_5=1.9$

2. **Cálculo**:
   $$
   M_5 = 0.2 \left(\frac{1}{1.1} + \frac{1}{1.3} + \frac{1}{1.5} + \frac{1}{1.7} + \frac{1}{1.9}\right) \approx 0.691908
   $$

![[RegladelPuntoMedio.png]]

## Ventajas sobre Otras Aproximaciones
1. **Precisión**: Generalmente más exacta que las sumas izquierdas/derechas para un mismo $n$.
2. **Error**: El error disminuye como $O(\frac{1}{n^2})$.

## Comparación con el Valor Real
Para la integral $\int_{0}^{3} (x^3 - 6x)\,dx$:
- Valor exacto: $-6.75$
- $M_{40} \approx -6.7563$ (error: $0.0063$)
- $R_{40} \approx -6.3998$ (error: $0.3502$)

## Implementación Práctica
1. Dividir $[a,b]$ en $n$ subintervalos iguales.
2. Calcular los puntos medios $\overline{x}_i$.
3. Evaluar $f$ en cada $\overline{x}_i$ y sumar los resultados multiplicados por $\Delta x$.

**Fórmula compacta**:
$$
M_n = \Delta x \sum_{i=1}^{n} f\left(a + \left(i-\frac{1}{2}\right)\Delta x\right)
$$

> **Nota**: Cuando $f$ es cóncava hacia arriba, $M_n$ sobreestima el valor real; si es cóncava hacia abajo, lo subestima.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.2)