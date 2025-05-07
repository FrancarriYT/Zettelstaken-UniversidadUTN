---
date: 2025-04-17T17:24
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Infinitésimos y Funciones Equivalentes en Límites
## 1. Infinitésimos (Funciones Infinitamente Pequeñas)

**Definición:**  
Una función $f(x)$ es un **infinitésimo** en $x \to a$ si:
$$
\lim_{x \to a} f(x) = 0
$$

**Ejemplo clave:**  
- $x$ cuando $x \to 0$.
- $\sin x$ cuando $x \to 0$.
- $1 - \cos x$ cuando $x \to 0$.
## 2- Definición Ampliada  
Una función $\alpha(x)$ se denomina **infinitésimo** en $x \to a$ si:  
$$\boxed{\lim_{x \to a} \alpha(x) = 0}$$  
Es decir, valores que tienden a cero al acercarse $x$ a un punto $a$ (usualmente $a = 0$ o $a = \infty$).
## 3. Funciones Equivalentes Infinitésimas

**Definición:**  
Dos infinitésimos $f(x)$ y $g(x)$ en $x \to a$ son **equivalentes** $( f \sim g)$ si:
$$
\lim_{x \to a} \frac{f(x)}{g(x)} = 1
$$

**Equivalencias fundamentales** (cuando $x \to 0$):  
1. $\sin x \sim x$  
   $$ \lim_{x \to 0} \frac{\sin x}{x} = 1 $$
2.  $\tan x \sim x$
3. $1 - \cos x \sim \frac{x^2}{2}$  
4. $\ln(1 + x) \sim x$
5. $e^x - 1 \sim x$
## 3.1 Origen Geométrico: Circunferencia Trigonométrica  
El concepto surge al comparar magnitudes "diminutas" en geometría. En el **círculo unitario**:  
- Para $x \to 0$ (en radianes), el **arco** $x$, $\textcolor{blue}{\sin(x)}$, y $\textcolor{green}{\tan(x)}$ son infinitésimos relacionados.  
- **Desigualdad:  
  $$\textcolor{blue}{\sin(x)} \leq x \leq \textcolor{green}{\tan(x)} \quad \text{(para } 0 < x < \pi/2\text{)}$$  

### Teorema de la Compresión 
1. **Dividir la desigualdad entre $\sin(x)$**:  
   $$1 \leq \frac{x}{\sin(x)} \leq \frac{1}{\cos(x)}$$  
2. **Tomar límite cuando $x \to 0$**:  
   $$\lim_{x \to 0} 1 = 1 \quad \text{y} \quad \lim_{x \to 0} \frac{1}{\cos(x)} = 1$$  
3. **Conclusión**:  
   $$\boxed{\lim_{x \to 0} \frac{\sin(x)}{x} = 1}$$  
![[InfinitesimoTrigonometrico.png]]
![[InfinitesimosCirculoTrig2.png]]

## 4. Aplicación en Cálculo de Límites

**Regla práctica:**  
En productos o cocientes, los infinitésimos equivalentes pueden reemplazarse para simplificar.

**Ejemplo 1**:  
Calcular:
$$
\lim_{x \to 0} \frac{\sin 3x}{x}
$$
**Solución:**  
Usando $\sin 3x \sim 3x$ cuando $x \to 0$:
$$
\lim_{x \to 0} \frac{3x}{x} = 3
$$

**Ejemplo 2** (Stewart, Ej. 2.6):  
Calcular:
$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2}
$$
**Solución:**  
Reemplazando $1 - \cos x \sim \frac{x^2}{2}$:
$$
\lim_{x \to 0} \frac{\frac{x^2}{2}}{x^2} = \frac{1}{2}
$$
Ejemplo 3 explicado completo:

 $$\lim_{x \to 0} \frac{3x}{\sin(x)}$$

1. **Identificar infinitésimos**:  
   - Numerador: $\textcolor{red}{3x} \to 0$  
   - Denominador: $\textcolor{red}{\sin(x)} \to 0$  

2. **Aplicar equivalencia $\sin(x) \approx x$**:  
   $$\frac{3x}{\sin(x)} \approx \frac{3x}{x} = 3$$  

3. **Demostración formal** (multiplicando por $x/x$):  
   $$
   \lim_{x \to 0} \frac{3x}{\sin(x)} = \lim_{x \to 0} \left( 3 \cdot \frac{x}{\sin(x)} \right) = 3 \cdot \underbrace{\lim_{x \to 0} \frac{x}{\sin(x)}}_{=1} = \boxed{3}
   $$

## 4. Órdenes de Infinitésimos

**Definición:**  
Si $\lim_{x \to a} \frac{f(x)}{g(x)} = 0$, $f$ es de **orden superior** a $g$ en $a$.

**Ejemplo:**  
- $x^2$ es de orden superior a $x$ cuando $x \to 0$, pues:
  $$
  \lim_{x \to 0} \frac{x^2}{x} = 0
  $$

## 5. Advertencias

1. **No aplicar equivalencias en sumas/restas**:  
   Ejemplo incorrecto:
   $$
   \lim_{x \to 0} \frac{\sin x - x}{x^3} \neq \lim_{x \to 0} \frac{x - x}{x^3} \quad (\text{Usar otros métodos como serie Taylor en estos casos}).
   $$
2. **Verificar condiciones**:  
   Las equivalencias solo valen en $x \to 0$ para las formas estándar.

---
#### Vease también o relacionado

#### Referencias