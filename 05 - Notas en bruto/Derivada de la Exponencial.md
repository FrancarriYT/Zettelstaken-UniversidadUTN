---
date: 2025-04-02T13:48
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivada de la Exponencial

## 1. Derivada General de $a^x$
Para cualquier $a > 0$, la derivada de $f(x) = a^x$ es:
$$
f'(x) = \lim_{h \to 0} \frac{a^{x+h} - a^x}{h} = a^x \cdot \lim_{h \to 0} \frac{a^h - 1}{h} =
\begin{array}{|c|}
\hline
a^x \cdot f'(0) \\
\hline
\end{array}
$$

**Interpretación**:
- La derivada es proporcional a la función original.
- El factor $f'(0)$ es la pendiente de la tangente en $x=0$.

---

## 2. El Número Especial $e$
**Definición**:
$e$ es el único número tal que:
$$
\begin{array}{|c|}
\hline
\lim_{h \to 0} \frac{e^h - 1}{h} = 1 \quad \Rightarrow \quad \frac{d}{dx}e^x = e^x \\
\hline
\end{array}
$$


**Propiedad Clave**:
- La función $y = e^x$ es igual a su propia derivada.
- Pendiente de la tangente en cualquier punto $(x, e^x)$ es $e^x$.

**Valor Aproximado**:
$$
e \approx 2.71828
$$

---

## 3. Ejemplos (Stewart, Ej. 8-9)
![[EjemplosDerivadaExponencial1.png]]
### Ejemplo 8: Función $f(x) = e^x - x$
**Derivadas**:
1. Primera derivada:
   $$
   f'(x) = \frac{d}{dx}(e^x) - \frac{d}{dx}(x) = e^x - 1
   $$
2. Segunda derivada:
   $$
   f''(x) = e^x
   $$

**Análisis Gráfico** (Fig. 8):
- $f'(0) = 0$ → Tangente horizontal en $x=0$.
- $f'(x) > 0$ para $x > 0$ → Función creciente.
- $f'(x) < 0$ para $x < 0$ → Función decreciente.

---

### Ejemplo 9: Tangente Paralela a $y=2x$
**Problema**: Encontrar el punto en $y = e^x$ donde la tangente es paralela a $y = 2x$.

**Solución**:
1. Pendiente de $y = e^x$: $m = e^x$.
2. Igualar a la pendiente de $y = 2x$:
   $$
   e^x = 2 \quad \Rightarrow \quad x = \ln 2
   $$
3. Punto de tangencia:
   $$
   (\ln 2, e^{\ln 2}) = (\ln 2, 2)
   $$
![[EjemploDerivadaDeLaExponencial2.png]]
**Visualización** (Fig. 9):
- La recta tangente en $(\ln 2, 2)$ tiene pendiente $2$.

---

## 4. Comparación con Otras Bases (Stewart, Tabla p. 180)
| Base $(a)$ | $f'(0) = \lim_{h \to 0} \frac{a^h - 1}{h}$ | Derivada $\frac{d}{dx}a^x$ |
|------------|--------------------------------------------|----------------------------|
| $a=2$      | $0.693147$                                 | $0.693147 \cdot 2^x$       |
| $a=3$      | $1.098612$                                 | $1.098612 \cdot 3^x$       |
| $a=e$      | $1$                                        | $e^x$                      |

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.1)