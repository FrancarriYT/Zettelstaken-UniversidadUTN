---
date: 2025-03-18T19:58
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivada de una Función

## Definición Formal

La derivada de una función es la medida instantánea de cómo cambia su valor respecto a cambios en su entrada. Es el límite del cociente entre el cambio en la función y el cambio en la variable, conforme este último se vuelve infinitamente pequeño. En otras palabras, es la pendiente de la curva en un punto, mostrando la tasa de cambio **inmediata**.
## Definición Matemática
Sea $f: A \subseteq \mathbb{R} \to \mathbb{R}$ una función real y $a \in A$ un punto interior. La derivada de $f$ en $a$ se define como:

$$ f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h} $$

siempre que este límite exista y sea finito.

## Formulación Equivalente
Alternativamente, puede expresarse como:

$$ f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} $$

## Ejemplo
**Problema**: Calcular la derivada de $f(x) = x^2$ en $x = 3$

**Solución**:
1. Aplicamos la definición:
   $$ f'(3) = \lim_{h \to 0} \frac{(3+h)^2 - 9}{h} $$
2. Desarrollamos el numerador:
   $$ = \lim_{h \to 0} \frac{9 + 6h + h^2 - 9}{h} $$
3. Simplificamos:
   $$ = \lim_{h \to 0} (6 + h) = 6 $$

## Interpretaciones Fundamentales
1. **Geométrica**: Pendiente de la recta tangente a la curva en el punto $(a, f(a))$
2. **Física**: Razón de cambio instantáneo de la cantidad representada por $f$

## Notación
- Lagrange: $f'(a)$
- Leibniz: $\left.\frac{df}{dx}\right|_{x=a}$
- Newton: $\dot{f}(a)$ (para derivadas temporales)

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.7)