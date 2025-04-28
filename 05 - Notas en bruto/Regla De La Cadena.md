---
date: 2025-04-17T19:07
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Regla De La Cadena
![[ReglaDeLaCadena.png]]
## 1. Concepto Fundamental
La regla de la cadena permite derivar funciones compuestas ($f \circ g$). Si:
- $y = f(u)$ (función exterior)
- $u = g(x)$ (función interior)

Entonces:
$$
\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}
$$

**Ejemplo clave (Stewart, Ej. 1):**  
Para $F(x) = \sqrt{x^2 + 1}$:
- Sea $u = x^2 + 1$, $y = \sqrt{u}$.
- Aplicando la regla:
  $$
  F'(x) = \frac{1}{2\sqrt{u}} \cdot 2x = \frac{x}{\sqrt{x^2 + 1}}
  $$

## 2. Aplicaciones Prácticas

### a) **Funciones Trigonométricas Compuestas**
**Ejemplo 2 (Stewart):**
- Derive $y = \sin(x^2)$:
  $$
  \frac{dy}{dx} = \cos(x^2) \cdot 2x
  $$
- Derive $y = \sin^2 x$ (que es $(\sin x)^2$):
  $$
  \frac{dy}{dx} = 2 \sin x \cdot \cos x = \sin(2x)
  $$

### b) **Regla de la Potencia Generalizada**
Si $y = [g(x)]^n$, entonces:
$$
\frac{dy}{dx} = n[g(x)]^{n-1} \cdot g'(x)
$$

**Ejemplo 3 (Stewart):**  
Para $y = (x^3 - 1)^{100}$:
$$
\frac{dy}{dx} = 100(x^3 - 1)^{99} \cdot 3x^2 = 300x^2(x^3 - 1)^{99}
$$


## 3. Combinación con Otras Reglas

### a) **Con la Regla del Producto**
**Ejemplo 6 (Stewart):**  
Derive $y = (2x + 1)^5(x^3 - x - 1)^4$:
1. Aplicar producto: $\frac{dy}{dx} = \frac{d}{dx}[(2x + 1)^5] \cdot (x^3 - x - 1)^4 + (2x + 1)^5 \cdot \frac{d}{dx}[(x^3 - x - 1)^4]$.
2. Usar regla de la cadena en cada término:
   - $5(2x + 1)^4 \cdot 2 \cdot (x^3 - x - 1)^4$
   - $(2x + 1)^5 \cdot 4(x^3 - x - 1)^3 \cdot (3x^2 - 1)$
![[ReglaDeLaCadenaEjemplo.png]]
### b) **Funciones Exponenciales**
**Ejemplo 7 (Stewart):**  
Para $y = e^{\sin x}$:
$$
\frac{dy}{dx} = e^{\sin x} \cdot \cos x
$$


## 4. Demostración Intuitiva (Stewart, p. 203)
Si $\Delta u$ es el cambio en $u$ debido a $\Delta x$, y $\Delta y$ es el cambio en $y$ debido a $\Delta u$, entonces:
$$
\frac{\Delta y}{\Delta x} = \frac{\Delta y}{\Delta u} \cdot \frac{\Delta u}{\Delta x}
$$
Tomando límites cuando $\Delta x \to 0$:
$$
\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}
$$

## 5. Errores Comunes
- **Olvidar derivar la función interior**:  
  Ejemplo: $\frac{d}{dx} \sin(x^2) \neq \cos(x^2)$ ❌ (Falta multiplicar por $2x$).
- **Aplicar mal la regla del producto**:  
  En $y = e^x \sin x$, no confundir con regla de la cadena (aquí se usa producto).
---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.0)