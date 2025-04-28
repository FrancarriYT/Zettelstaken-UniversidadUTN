---
date: 2025-04-02T12:47
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivada de la Potencia

La regla para derivar cualquier función polinómica es: $$\frac{d}{dx}(x^{n})=n.x^{n-1}$$
Siendo $n\in\mathbb{R}$

Las demostraciones de esto son:Para **cualquier número real** $n$, si $f(x) = x^n$, entonces:
$$
\frac{d}{dx}(x^n) = n \cdot x^{n-1}
$$
## Derivada de la Función Identidad
De esto podemos decir, que la derivada de la función identidad $(f(x) = x)$ es la siguiente:
$$
f(x) = x
$$
$$f(x)^{\prime}=1$$
![[DerivadaDeLaFuncionIdentidad.png]]

---

## Casos Particulares y Demostraciones

### 1. Exponente Entero Positivo (Stewart, p. 175)
**Demostración usando el Teorema del Binomio**:
Para $n \in \mathbb{Z}^+$:
$$
\begin{align*}
\frac{d}{dx}x^n &= \lim_{h \to 0} \frac{(x+h)^n - x^n}{h} \\
&= \lim_{h \to 0} \frac{x^n + nx^{n-1}h + \frac{n(n-1)}{2}x^{n-2}h^2 + \cdots + h^n - x^n}{h} \\
&= \lim_{h \to 0} \left( nx^{n-1} + \frac{n(n-1)}{2}x^{n-2}h + \cdots + h^{n-1} \right) \\
&= nx^{n-1}
\end{align*}
$$

**Ejemplo** (Stewart, Ej. 1a):  
Si $f(x) = x^6$, entonces $f'(x) = 6x^5$.
### 2. Exponente Entero Negativo (Stewart, Ej. Sección 3.1)
Para $n = -1$:
$$
\frac{d}{dx}\left(\frac{1}{x}\right) = -\frac{1}{x^2}
$$

**Generalización**:  
Si $f(x) = x^{-k}$ con $k \in \mathbb{Z}^+$:
$$
\frac{d}{dx}x^{-k} = -kx^{-(k+1)}
$$

**Ejemplo**:
$\frac{d}{dx}\left(\frac{1}{x^3}\right) = -3x^{-4} = -\frac{3}{x^4}$
### 3. Exponente Fraccionario (Stewart, Sec. 2.8 Ej. 3)
Para $n = \frac{1}{2}$:
$$
\frac{d}{dx}\sqrt{x} = \frac{1}{2}x^{-1/2} = \frac{1}{2\sqrt{x}}
$$

**Generalización**:  
Si $f(x) = x^{p/q}$ con $p,q \in \mathbb{Z}$:
$$
\frac{d}{dx}x^{p/q} = \frac{p}{q}x^{(p/q)-1}
$$
## Aplicaciones Geométricas

### Recta Tangente y Normal 
Para $f(x) = x^{1/2}$ en $x = 1$:
1. **Pendiente tangente**:  
   $f'(1) = \frac{1}{2\sqrt{1}} = \frac{1}{2}$
2. **Ecuación tangente**:  
   $y - 1 = \frac{1}{2}(x - 1)$
3. **Ecuación normal**:  
   $y - 1 = -2(x - 1)$ (pendiente perpendicular)

## Excepciones y Consideraciones
1. **En $x = 0$** :  
   - $f(x) = x^{1/2}$ no es derivable en $x = 0$ (tangente vertical)
1. **Dominio vs Derivabilidad**:  
   - $f(x) = x^{1/3}$ es derivable en $\mathbb{R} \setminus \{0\}$
1. **Funciones constantes**:  
   - Caso especial $n = 0$: $\frac{d}{dx}(c) = 0$

## Tabla de Derivadas Comunes
| Función         | Derivada              | Restricción        |
| --------------- | --------------------- | ------------------ |
| x^n             | $nx^{n-1}$            | $n \in \mathbb{R}$ |
| $\frac{1}{x^k}$ | $-kx^{-(k+1)}$        | $x \neq 0$         |
| $\sqrt{x}$      | $\frac{1}{2\sqrt{x}}$ | $x\geq0$           |
| $\sqrt[3]{x}$   | $\frac{1}{3}x^{-2/3}$ | $x \neq 0$         |

## Teorema Fundamental
**Relación con Continuidad** (Stewart, Teorema 4):  
Si $f$ es derivable en $x = a$, entonces $f$ es continua en $a$.  
*Corolario*: Toda función potencia es continua en su dominio.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.1)