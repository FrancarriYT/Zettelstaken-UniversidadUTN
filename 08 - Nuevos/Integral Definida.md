---
date: 2025-06-02T19:58
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Integral Definida



##  **Definición Formal de la Integral Definida**
Dada una función $f$ continua en $[a, b]$, la integral definida de $f$ desde $a$ hasta $b$ es:
$$
\boxed{\int_{a}^{b} f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*) \Delta x}
$$
donde:
- $\Delta x = \frac{b-a}{n}$ (ancho de subintervalos)
- $x_i^* \in [x_{i-1}, x_i]$ (puntos muestra)
- $x_i = a + i\Delta x$ (partición regular)

**Interpretación**:  
Si $f(x) \geq 0$, la integral representa el área bajo la curva $y=f(x)$ entre $x=a$ y $x=b$.
![[IntegralDefinidaVsRiemman.png]]
##  **Origen: Sumas de Riemann**
Las {sumas de Riemann} son aproximaciones del área mediante rectángulos como vimos en [[El problema del Área y la Suma De Riemman]]

**Teorema clave**:  
Si $f$ es integrable en $[a, b]$, todas las sumas convergen al mismo límite cuando $n \to \infty$.
![[IntegralDefinida1.png]]

##  **Propiedades de la Integral Definida**
1. **Linealidad**:
   $$\int_{a}^{b} [c_1f(x) + c_2g(x)]\,dx = c_1\int_{a}^{b} f(x)\,dx + c_2\int_{a}^{b} g(x)\,dx$$

2. **Aditividad**:
   $$\int_{a}^{c} f(x)\,dx = \int_{a}^{b} f(x)\,dx + \int_{b}^{c} f(x)\,dx$$

3. **Inversión de límites**:
   $$\int_{a}^{b} f(x)\,dx = -\int_{b}^{a} f(x)\,dx$$

##  **Ejemplo 1: Cálculo Directo**
Calcular $\int_{0}^{3} (x^3 - 6x)\,dx$ usando la definición.
![[IntegralDefinidaEj1.png]]
**Solución**:
1. Partición con $\Delta x = \frac{3}{n}$ y $x_i = \frac{3i}{n}$.
2. Suma de Riemann derecha:
   $$
   R_n = \sum_{i=1}^{n} \left[\left(\frac{3i}{n}\right)^3 - 6\left(\frac{3i}{n}\right)\right] \frac{3}{n}
   $$
3. Simplificar usando fórmulas de sumatoria:
   $$\lim_{n \to \infty} R_n = \frac{81}{4} - \frac{54}{2} = -6.75$$

**Interpretación geométrica**:  
Área neta entre la curva y el eje $x$ (áreas positivas menos negativas).

![[IntegralDefinidaEj1_2.png]]

##  **Teorema de Existencia**
Si $f$ es continua en $[a, b]$ o tiene discontinuidades de salto finitas, entonces es integrable.

##  **Aplicación: Áreas Netas**
Para funciones que cambian de signo:
$$
\int_{a}^{b} f(x)\,dx = \text{Área sobre el eje } x - \text{Área bajo el eje } x
$$

**Ejemplo 2**:  
$\int_{-1}^{3} (x-1)\,dx = A_{\text{triángulo superior}} - A_{\text{triángulo inferior}} = 2 - 0.5 = 1.5$

![[IntegralDefinidaEj2.png]]

---
#### Vease también o relacionado
- [[Regla del Punto Medio]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.2)