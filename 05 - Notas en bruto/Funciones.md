---
date: 2025-03-13T19:12
Status: 
tags: 
---
**Etiquetas**: [[Relaciones y Funciones]]
# Funciones

Las **funciones** son una de las ideas más importantes en matemáticas. Surgen cuando una cantidad depende de otra. Formalmente, una función es una regla que asigna a cada elemento de un conjunto (llamado **dominio**) exactamente un elemento de otro conjunto (llamado **codominio**).

---

## Definición de Función

Una **función** $f$ es una regla que asigna a cada elemento $x$ de un conjunto $D$ (el dominio) exactamente un elemento, denotado por $f(x)$, en un conjunto $E$ (el codominio). Simbólicamente, se escribe:

$$
f: D \to E
$$

- **Variable independiente**: $x$ (pertenece al dominio $D$).
- **Variable dependiente**: $f(x)$ (pertenece al codominio $E$).

---

## Representación de Funciones

Las funciones pueden representarse de varias maneras:

1. **Verbalmente**: Una descripción en palabras.  
   Ejemplo: "El área $A$ de un círculo es función de su radio $r$."

2. **Numéricamente**: Una tabla de valores.  
   Ejemplo: 

| $x$ | $f(x)$ |
|:---:|:------:|
|  1  |   2    |
|  2  |   4    |
|  3  |   6    |

3. **Visualmente**: Una gráfica en el plano cartesiano.  
   Ejemplo: La gráfica de $f(x) = x^2$ es una parábola.
![[Parábola.png]]
4. **Algebraicamente**: Una fórmula explícita.  
   Ejemplo: $f(x) = 2x + 3$.

---

## Dominio y Rango

- **Dominio**: Conjunto de todos los valores de entrada ($x$) para los cuales la función está definida.  
  Ejemplo: Para $f(x) = \sqrt{x}$, el dominio es $(x \geq 0)$.

- **Rango**: Conjunto de todos los valores de salida ($f(x)$) que la función puede tomar.  
  Ejemplo: Para $f(x) = x^2$, el rango es $(f(x) \geq 0)$.

---

## Ejemplos de Funciones

1. **Función Lineal**:  
   $f(x) = 2x - 1$.  
   - Dominio: $(-\infty, \infty)$.  
   - Rango: $(-\infty, \infty)$.
![[FuncionLineal.png]]
1. **Función Cuadrática**:  
   $f(x) = x^2$.  
   - Dominio: $(-\infty, \infty)$.  
   - Rango: $(0, \infty)$.
![[FunciónCuadrática.png]]
1. **Función Raíz Cuadrada**:  
   $f(x) = \sqrt{x}$.  
   - Dominio: $(x \geq 0)$.  
   - Rango: $(f(x) \geq 0)$.
![[FuncionRaizCuadrada.png]]
---

## Notación y Evaluación de Funciones

Para evaluar una función en un punto específico, sustituimos el valor de $x$ en la expresión de la función. Por ejemplo, si $f(x) = 3x^2 - 2x + 1$, entonces:

- $f(2) = 3(2)^2 - 2(2) + 1 = 12 - 4 + 1 = 9$.
- $f(a + h) = 3(a + h)^2 - 2(a + h) + 1$.

---

## Prueba de la Recta Vertical (Unicidad)

Una curva en el plano cartesiano es la gráfica de una función si y solo si **ninguna recta vertical** corta la curva más de una vez. Esto garantiza que cada valor de $x$ tiene un único valor de $f(x)$ y que la función cumple el principio de unicidad.



---

## Véase también o relacionado
- [[Coordenadas Cartesianas]]

---
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]].
- [[Thomas, G. B. Cálculo, una variable. 12ª Ed]].