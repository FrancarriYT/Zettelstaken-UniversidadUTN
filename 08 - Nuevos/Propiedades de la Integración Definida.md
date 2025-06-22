---
date: 2025-06-02T21:16
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Propiedades de la Integración Definida


## Propiedades básicas

### 1. Inversión de Límites  
$$
\int_{a}^{b} f(x)\,dx = -\int_{b}^{a} f(x)\,dx
\quad\text{y en particular:}\quad
\int_{a}^{a} f(x)\,dx = 0
$$

### 2. Integral de una Constante  
$$
\int_{a}^{b} c\,dx = c(b - a)
$$  
**Interpretación geométrica**: Área de un rectángulo de altura constante $c$ y base $(b-a)$.
![[PropiedadesdelaIntegraciónDefinida.png]]
### 3. Linealidad  
- **Suma**:  
  $$
  \int_{a}^{b} [f(x) + g(x)]\,dx = \int_{a}^{b} f(x)\,dx + \int_{a}^{b} g(x)\,dx
  $$
- **Escalar**:  
  $$
  \int_{a}^{b} c f(x)\,dx = c \int_{a}^{b} f(x)\,dx
  $$

### 4. Aditividad en Intervalos  
Si $a < c < b$, entonces:  
$$
\int_{a}^{b} f(x)\,dx = \int_{a}^{c} f(x)\,dx + \int_{c}^{b} f(x)\,dx
$$



## Propiedades de comparación de la integral

### 5. No Negatividad  
Si $f(x) \geq 0$ en $[a, b]$, entonces:
$$
\int_{a}^{b} f(x)\,dx \geq 0
$$

### 6. Orden de funciones  
Si $f(x) \geq g(x)$ en $[a, b]$, entonces:
$$
\int_{a}^{b} f(x)\,dx \geq \int_{a}^{b} g(x)\,dx
$$

### 7. Acotamiento inferior y superior  
Si $m \leq f(x) \leq M$ en $[a, b]$, entonces:
$$
\boxed{
m(b-a) \leq \int_{a}^{b} f(x)\,dx \leq M(b-a)
}
$$

> **Interpretación geométrica**:  
> El área bajo la curva de $f$ está acotada entre los rectángulos de área $m(b-a)$ y $M(b-a)$.  
>  
> Si $f$ es continua en $[a,b]$, se puede tomar $m = \min f(x)$ y $M = \max f(x)$ para acotar la integral.
![[GraficoIntegralConLimSUPERIOREInferior.png]]

## Ejemplos

### Ejemplo 1: Uso de Linealidad  
Calcular $\int_{0}^{1} (4 - 3x^2)\,dx$:

$$
\int_{0}^{1} (4 - 3x^2)\,dx = \int_{0}^{1} 4\,dx - 3 \int_{0}^{1} x^2\,dx
= 4(1) - 3\left(\frac{1}{3}\right) = 4 - 1 = 3
$$

### Ejemplo 2: Aditividad  
Si se sabe que:
$$
\int_{0}^{8} f(x)\,dx = 10 \quad \text{y} \quad \int_{0}^{5} f(x)\,dx = 7,
$$  
entonces:
$$
\int_{5}^{8} f(x)\,dx = 10 - 7 = 3
$$

### Ejemplo 3: Estimación con Acotamiento  
Estimar $\int_{0}^{1} e^{-x^2}\,dx$ sabiendo que $e^{-1} \leq e^{-x^2} \leq 1$ para $x \in [0,1]$:

$$
\frac{1}{e} \leq \int_{0}^{1} e^{-x^2}\,dx \leq 1
\quad \text{(ya que } \frac{1}{e} \approx 0.3679)
$$

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (5.2)