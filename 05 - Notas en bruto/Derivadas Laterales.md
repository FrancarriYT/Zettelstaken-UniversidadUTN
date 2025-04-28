---
date: 2025-04-10T19:24
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivadas Laterales

Las derivadas laterales estudian la tasa de cambio *por un solo lado* de un punto, esencial para funciones no derivables en ciertos puntos o definidas a trozos.

## 1. Definiciones Formales

### a) Derivada lateral por la derecha
$$
f'_+(a) = \lim_{h \to 0^+} \frac{f(a+h) - f(a)}{h}
$$

### b) Derivada lateral por la izquierda
$$
f'_-(a) = \lim_{h \to 0^-} \frac{f(a+h) - f(a)}{h}
$$

**Teorema:**  
$f$ es derivable en $a$ $\iff$ $f'_+(a) = f'_-(a)$ y existen.
![[TangentesPorDerivadasLaterales.png]]
## 2. Casos de Estudio

### a) Puntos angulosos
**Ejemplo 1:**  
$f(x) = |x|$ en $x=0$:
- $f'_+(0) = \lim_{h \to 0^+} \frac{h}{h} = 1$
- $f'_-(0) = \lim_{h \to 0^-} \frac{-h}{h} = -1$
  
**Conclusión:** No es derivable en $x=0$ (derivadas laterales distintas).
![[DerivadasLateralesEjemplo.png]]
### b) Derivabilidad en extremos de dominio
**Ejemplo 2:**  
$f(x) = \sqrt{x}$ en $x=0$:
- $f'_+(0) = \lim_{h \to 0^+} \frac{\sqrt{h}}{h} = +\infty$
- $f'_-(0)$ no existe (fuera del dominio).

**Interpretación:** Tangente vertical en $x=0$.
## 3. Aplicaciones Prácticas

### a) Optimización de funciones a trozos
**Ejemplo 3:**  
Sea:
$$
f(x) = 
\begin{cases} 
x^2 & \text{si } x \leq 1 \\
2x - 1 & \text{si } x > 1
\end{cases}
$$
- **Punto crítico ($x=1$):**
  - $f'_-(1) = 2$
  - $f'_+(1) = 2$  
  $\Rightarrow$ Derivable ($f'(1)=2$).

### b) Análisis de continuidad diferenciable
**Ejemplo 4:**  
$f(x) = x^{2/3}$ en $x=0$:
- $f'_+(0) = \lim_{h \to 0^+} \frac{h^{2/3}}{h} = +\infty$
- $f'_-(0) = \lim_{h \to 0^-} \frac{(-h)^{2/3}}{h} = -\infty$

**Conclusión:** Punto cúspide (no derivable).

## 4. Teoremas Relacionados

### a) Relación con límites laterales
Si $f$ es continua en $a$ y existen $f'_+(a)$ y $f'_-(a)$, entonces:
$$
\lim_{x \to a^+} f'(x) = f'_+(a) \quad \text{y} \quad \lim_{x \to a^-} f'(x) = f'_-(a)
$$
*(Siempre que los límites existan)*.

### b) Derivabilidad y monotonía
- Si $f'_+(a) > 0$ $\Rightarrow$ $f$ es creciente *por la derecha* en $a$.
- Si $f'_-(a) < 0$ $\Rightarrow$ $f$ es decreciente *por la izquierda* en $a$.

## Ejercicios Propuestos

1. Para $f(x) = \lfloor x \rfloor$ (función piso), calcule $f'_+(2)$ y $f'_-(2)$.  
   **Solución:**  
   $f'_+(2) = 0$, $f'_-(2) = 0$ (aunque $f$ no es derivable en enteros).

2. Analice la derivabilidad en $x=0$ de:
   $$
   f(x) = 
   \begin{cases} 
   e^x - 1 & \text{si } x \geq 0 \\
   \ln(1 - x) & \text{si } x < 0
   \end{cases}
   $$
   **Solución:**  
   $f'_+(0) = 1$, $f'_-(0) = -1$ $\Rightarrow$ No derivable.

---
#### Vease también o relacionado

#### Referencias
- [[Thomas, G. B. Cálculo, una variable. 12ª Ed]] (cap 3.0)