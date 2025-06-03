---
date: 2025-06-02T19:22
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Derivadas Primitivas o Antiderivadas


##  **Definición Fundamental**
Una función $F$ es **antiderivada** de $f$ en un intervalo $I$ si:
$$ \boxed{F'(x) = f(x) \quad \forall x \in I} $$

### 📌 **Teorema de la Familia de Antiderivadas**
Si $F$ es antiderivada de $f$ en $I$, entonces la **antiderivada general** es:
$$\color{pink} F(x) + C \quad \text{($C$ = constante arbitraria)} $$

##  **Interpretación Geométrica**
![[DerivadasPrimitivasOAntiderivadas.png]]
*Las antiderivadas forman familias de curvas paralelas verticalmente.*

##  **Proceso de Antiderivación**
### Ejemplo 1: Función Polinómica
Encuentre antiderivada de $f(x) = 4x^3 - 2x + 5$.
$$ \int (4x^3 - 2x + 5)  dx = \color{orange}x^4 - x^2 + 5x + C $$

### Ejemplo 2: Función Trigonométrica
Encuentre antiderivada de $f(x) = \sin x + \cos x$.
$$ \int (\sin x + \cos x)  dx = \color{green}-\cos x + \sin x + C $$

##  **Aplicación en Física: Movimiento Rectilíneo**
| Derivada        | Antiderivada      | Significado Físico |
|-----------------|-------------------|-------------------|
| $a(t)$          | $\rightarrow v(t)$ | Aceleración $\to$ Velocidad |
| $v(t)$          | $\rightarrow s(t)$ | Velocidad $\to$ Posición |

##  **Resolución de Ecuaciones Diferenciales**
### Ejemplo: 
Resolver $f'(x) = 2x$ con $f(0) = 1$
1. Solución general: $f(x) = \int 2x  dx = x^2 + C$
2. Aplicar condición: $f(0) = 0^2 + C = 1 \Rightarrow C = 1$
3. Solución particular: $\boxed{f(x) = x^2 + 1}$

##  **Relación con Integral Definida (Teorema Fundamental)**
Si $F$ es antiderivada de $f$ en $[a,b]$, entonces:
$$ \int_a^b f(x)  dx = \boxed{F(b) - F(a)} $$

> **Tabla Completa**: Para todas las fórmulas de antiderivadas, ver [[Tabla Completa de Antiderivadas]].
---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.9)