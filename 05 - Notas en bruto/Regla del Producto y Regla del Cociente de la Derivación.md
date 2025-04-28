---
date: 2025-04-17T17:44
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Regla del Producto y Regla del Cociente de la Derivación
## 1. Regla del Producto

**Teorema:**  
Si $f$ y $g$ son derivables, entonces:
$$
\frac{d}{dx}[f(x)g(x)] = f'(x)g(x) + f(x)g'(x)
$$

**Ejemplo 1 (Stewart, Ej. 1):**  
Derivar $f(x) = x e^x$.  
**Solución:**  
Aplicando la regla del producto:
$$
f'(x) = \frac{d}{dx}(x) \cdot e^x + x \cdot \frac{d}{dx}(e^x) = 1 \cdot e^x + x \cdot e^x = e^x (x + 1)
$$

**Interpretación geométrica (Fig. 1):**  
El cambio en el área de un rectángulo ($uv$) bajo pequeñas variaciones $\Delta u$ y $\Delta v$.
![[ReglaDelProductoEjemplo.png]]

## 2. Regla del Cociente

**Teorema:**  
Si $f$ y $g$ son derivables y $g(x) \neq 0$, entonces:
$$
\frac{d}{dx}\left(\frac{f(x)}{g(x)}\right) = \frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}
$$

**Ejemplo 2 (Stewart, Ej. 4):**  
Derivar $y = \frac{x^2 + x - 2}{x^3 + 6}$.  
**Solución:**  
Aplicando la regla del cociente:
$$
y' = \frac{(2x + 1)(x^3 + 6) - (x^2 + x - 2)(3x^2)}{(x^3 + 6)^2}
$$

**Simplificación:**  
El numerador se expande a $-x^4 - 2x^3 + 6x^2 + 12x + 6$.

![[ReglaDelCocienteEjemplo.png]]

## 3. Casos Especiales y Estrategias

### a) Simplificar antes de derivar
**Ejemplo 3 (Stewart, Ej. 2):**  
Derivar $f(t) = \sqrt{t}(a + bt)$.  
**Alternativa:**  
Reescribir primero:  
$f(t) = a t^{1/2} + b t^{3/2}$  
Luego derivar término a término:  
$f'(t) = \frac{a}{2} t^{-1/2} + \frac{3b}{2} t^{1/2}$.

### b) Tangentes horizontales
**Ejemplo 4 (Stewart, Ej. 5):**  
Encontrar la recta tangente a $y = \frac{e^x}{1 + x^2}$ en $x = 1$.  
**Solución:**  
- Pendiente ($y'$ en $x=1$):  
  $$
  y' = \frac{e^x(1 + x^2) - e^x(2x)}{(1 + x^2)^2} \Rightarrow y'(1) = 0
  $$
- Ecuación: $y = \frac{e}{2}$ (tangente horizontal).


## 4. Errores Comunes

1. **Aplicar mal la regla del cociente:**  
   $\frac{d}{dx}\left(\frac{f}{g}\right) \neq \frac{f'}{g'}$ ❌  
   **Correcto:** Usar la fórmula completa.

2. **Olvidar derivar ambas funciones en el producto:**  
   $\frac{d}{dx}(fg) \neq f' \cdot g$ ❌  


## Más ejemplos

1. Derive usando la regla del producto:  
   $h(x) = (x^2 + 1)(x^3 - 4x)$.  
   **Solución:**  
   $h'(x) = (2x)(x^3 - 4x) + (x^2 + 1)(3x^2 - 4)$.

2. Encuentre la derivada de:  
   $y = \frac{\sin x}{1 + \cos x}$.  
   **Solución:**  
   $y' = \frac{\cos x (1 + \cos x) - \sin x (-\sin x)}{(1 + \cos x)^2} = \frac{\cos x + 1}{(1 + \cos x)^2}$.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.0)