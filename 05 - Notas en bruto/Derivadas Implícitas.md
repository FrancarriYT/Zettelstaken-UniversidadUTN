---
date: 2025-04-17T19:36
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivadas Implícitas

## 1. Concepto Básico
Cuando una ecuación relaciona $x$ e $y$ pero **no** está resuelta para $y$ (ejemplo: $x^2 + y^2 = 25$), usamos derivación implícita:
1. **Derivar ambos lados** respecto a $x$.
2. **Tratar $y$ como función de $x$** (usando regla de la cadena).
3. **Resolver para $\frac{dy}{dx}$**.
![[DerivadasImplicitasEjemplo.png]]
## 2. Ejemplos Clave (Stewart)

### a) Circunferencia (Ejemplo 1)
**Ecuación:** $x^2 + y^2 = 25$  
**Pasos:**
1. Derivar:  
   $$2x + 2y \frac{dy}{dx} = 0$$
2. Despejar $\frac{dy}{dx}$:  
   $$\frac{dy}{dx} = -\frac{x}{y}$$
3. **Tangente en $(3,4)$:**  
   Pendiente $m = -\frac{3}{4}$ → Ecuación: $3x + 4y = 25$.

### b) Folium de Descartes (Ejemplo 2)
**Ecuación:** $x^3 + y^3 = 6xy$  
**Derivación:**
$$3x^2 + 3y^2 \frac{dy}{dx} = 6y + 6x \frac{dy}{dx}$$
**Solución para $\frac{dy}{dx}$:**
$$\frac{dy}{dx} = \frac{2y - x^2}{y^2 - 2x}$$
**Aplicación:**
- Tangente en $(3,3)$: $\frac{dy}{dx} = -1$ → Recta: $x + y = 6$.
- Tangente horizontal: $2y - x^2 = 0$ → Punto $(2^{4/3}, 2^{5/3})$.

![[FoliumDeDescartesEjemplo.png]]

## 3. Derivadas de Orden Superior
**Ejemplo 4 (Stewart):** $x^4 + y^4 = 16$  
1. **Primera derivada:**
   $$4x^3 + 4y^3 \frac{dy}{dx} = 0 \implies \frac{dy}{dx} = -\frac{x^3}{y^3}$$
2. **Segunda derivada:**
   $$\frac{d^2y}{dx^2} = -\frac{3x^2(y^3) - x^3(3y^2 \frac{dy}{dx})}{y^6}$$
   Sustituyendo $\frac{dy}{dx}$:
   $$\frac{d^2y}{dx^2} = -\frac{48x^2}{y^7} \quad (\text{usando } x^4 + y^4 = 16)$$

![[DerivadasImplícitasEjemploStewartFig10.png]]

## 4. Casos con Trigonometría (Ejemplo 3)
**Ecuación:** $\sin(x + y) = y^2 \cos x$  
**Derivación:**
$$\cos(x + y) \left(1 + \frac{dy}{dx}\right) = 2y \frac{dy}{dx} \cos x - y^2 \sin x$$
**Solución para $\frac{dy}{dx}$:**
$$\frac{dy}{dx} = \frac{y^2 \sin x - \cos(x + y)}{2y \cos x - \cos(x + y)}$$
![[DerivadaImplícitaTrigonométricaEjemplo.png]]

## 5. Errores Comunes
- **Olvidar la regla de la cadena** en términos con $y$:  
  Ejemplo: $\frac{d}{dx}(y^2) = 2y \frac{dy}{dx}$ (no $2y$).
- **No simplificar usando la ecuación original**.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.0)