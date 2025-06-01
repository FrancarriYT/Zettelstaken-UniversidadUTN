---
date: 2025-06-01T19:44
Status: 
tags: []
---
**Etiquetas**: [[Aplicaciones del Cálculo Diferencial]]

# Regla de L'Hôpital

##  **Enunciado**
Sean $f$ y $g$ derivables cerca de $a$ (excepto quizás en $a$), con:
1. $\lim_{x \to a} f(x) = \lim_{x \to a} g(x) = 0$ **ó** $\pm\infty$
2. $g'(x) \neq 0$ cerca de $a$

Entonces:
$$
\boxed{
\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)} \quad \text{si el límite existe}
}
$$

##  **Casos de Aplicación**
###  **Tipo 0/0**
**Ejemplo 1**:  
$$ \lim_{x \to 1} \frac{\ln x}{x - 1} $$
1. Verificar indeterminación: $\ln(1) = 0$ y $(1 - 1) = 0$.
2. Aplicar L'Hôpital:
$$ \lim_{x \to 1} \frac{1/x}{1} = 1 $$

### **Tipo ∞/∞**
**Ejemplo 2**:  
$$ \lim_{x \to \infty} \frac{e^x}{x^2} $$
1. Derivar numerador y denominador sucesivamente:
$$ \frac{e^x}{2x} \to \frac{e^x}{2} \to \infty $$

###  **Otras Indeterminaciones**
- **$0 \cdot \infty$**: Convertir a $\frac{0}{1/\infty}$ ó $\frac{\infty}{1/0}$.
- **$\infty - \infty$**: Usar álgebra para reescribir.

##  **Advertencias**
1. **Siempre verificar** que sea una indeterminación antes de aplicar.  
   *Ejemplo fallido*: $\lim_{x \to \pi^-} \frac{\sin x}{1 - \cos x}$ (denominador ≠ 0).

2. **No es una regla del cociente**: Derivar numerador y denominador **por separado**.

3. **Puede requerir aplicaciones múltiples** (Ejemplo 2).

##  **Ejemplos Avanzados**
### **Ejemplo 3 (Trigonométrico)**
$$ \lim_{x \to 0} \frac{\tan x - x}{x^3} $$
1. Aplicar L'Hôpital 3 veces:
$$ \frac{\sec^2 x - 1}{3x^2} \to \frac{2\sec^2 x \tan x}{6x} \to \frac{2\sec^4 x + 4\sec^2 x \tan^2 x}{6} = \frac{1}{3} $$
![[RegladeL'Hôpital.png]]
### **Ejemplo 4 (Exponencial vs. Polinomial)**
$$ \lim_{x \to \infty} \frac{\ln x}{\sqrt[3]{x}} = 0 $$
*(Funciones logarítmicas crecen más lento que raíces)*
![[RegldeL'HôpitalEj2.png]]

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.4)