---
date: 2025-06-02T21:16
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Propiedades de la Integración Definida


1. **Inversión de Límites**:
   $$\int_{a}^{b} f(x)\,dx = -\int_{b}^{a} f(x)\,dx$$
   - Si $a = b$, entonces $\int_{a}^{a} f(x)\,dx = 0$.

2. **Integral de una Constante**:
   $$\int_{a}^{b} c\,dx = c(b - a)$$
   *Interpretación geométrica*: Área de un rectángulo de altura $c$ y ancho $(b-a)$.

3. **Linealidad**:
   - *Aditividad*: 
     $$\int_{a}^{b} [f(x) + g(x)]\,dx = \int_{a}^{b} f(x)\,dx + \int_{a}^{b} g(x)\,dx$$
   - *Homogeneidad*: 
     $$\int_{a}^{b} c f(x)\,dx = c \int_{a}^{b} f(x)\,dx \quad \text{(para cualquier constante } c)$$

4. **Aditividad en Intervalos**:
   $$\int_{a}^{b} f(x)\,dx = \int_{a}^{c} f(x)\,dx + \int_{c}^{b} f(x)\,dx \quad \text{(para } a < c < b)$$

## Propiedades de Comparación

5. **No Negatividad**:  
   Si $f(x) \geq 0$ en $[a, b]$, entonces:
   $$\int_{a}^{b} f(x)\,dx \geq 0$$

6. **Monotonía**:  
   Si $f(x) \leq g(x)$ en $[a, b]$, entonces:
   $$\int_{a}^{b} f(x)\,dx \leq \int_{a}^{b} g(x)\,dx$$

7. **Acotamiento**:  
   Si $m \leq f(x) \leq M$ en $[a, b]$, entonces:
   $$m(b - a) \leq \int_{a}^{b} f(x)\,dx \leq M(b - a)$$

---

## Ejemplos Clave

### Ejemplo 1: Uso de Linealidad
Calcular $\int_{0}^{1} (4 - 3x^2)\,dx$:
$$
\int_{0}^{1} (4 - 3x^2)\,dx = \int_{0}^{1} 4\,dx - 3 \int_{0}^{1} x^2\,dx = 4(1-0) - 3\left(\frac{1}{3}\right) = 4 - 1 = 3
$$

### Ejemplo 2: Propiedad de Aditividad
Dado $\int_{0}^{8} f(x)\,dx = 10$ y $\int_{0}^{5} f(x)\,dx = 7$, hallar $\int_{5}^{8} f(x)\,dx$:
$$
\int_{0}^{8} f(x)\,dx = \int_{0}^{5} f(x)\,dx + \int_{5}^{8} f(x)\,dx \implies 10 = 7 + \int_{5}^{8} f(x)\,dx \implies \int_{5}^{8} f(x)\,dx = 3
$$

### Ejemplo 3: Estimación con Acotamiento
Estimar $\int_{0}^{1} e^{-x^2}\,dx$ sabiendo que $e^{-1} \leq e^{-x^2} \leq 1$ para $x \in [0,1]$:
$$
\frac{1}{e} \leq \int_{0}^{1} e^{-x^2}\,dx \leq 1 \quad \text{(ya que } 1/e \approx 0.3679)
$$

![[Integral-Bounds-Example.png|400]]  
*Fig. 1: La integral está entre las áreas de los rectángulos verde y rojo.*

---

## Teorema Fundamental (Preview)
Estas propiedades son la base para el **Teorema Fundamental del Cálculo**, que relaciona integrales y derivadas:
$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a) \quad \text{donde } F'(x) = f(x)
$$

**Referencias**:  
- [[Stewart, Sección 5.2]]  
- [[Teorema Fundamental del Cálculo]]  
- [[Aplicaciones de Integrales Definidas]]  

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.2)