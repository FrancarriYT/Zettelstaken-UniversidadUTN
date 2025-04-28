---
date: 2025-04-02T13:25
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Regla del Múltiplo, Suma y Diferencia de la Derivación

## 1. Regla del Múltiplo Constante
**Enunciado**:  
Si $c$ es una constante y $f$ es derivable, entonces:
$$
\frac{d}{dx}[c \cdot f(x)] = c \cdot \frac{d}{dx}f(x)
$$
![[ReglaDelMultiploConstante.png]]
**Interpretación Geométrica**:  
Al multiplicar $f(x)$ por $c$:
- La gráfica se estira verticalmente por un factor $c$.
- Las pendientes de las rectas tangentes se multiplican por $c$.

**Demostración**:
$$
\frac{d}{dx}[cf(x)] = \lim_{h \to 0} \frac{cf(x+h) - cf(x)}{h} = c \cdot \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} = c \cdot f'(x)
$$

**Ejemplo** (Stewart, Ej. 4a):  
$$
\frac{d}{dx}(3x^4) = 3 \cdot \frac{d}{dx}x^4 = 3 \cdot 4x^3 = 12x^3
$$

## 2. Regla de la Suma
**Enunciado**:  
Si $f$ y $g$ son derivables, entonces:
$$
\frac{d}{dx}[f(x) + g(x)] = \frac{d}{dx}f(x) + \frac{d}{dx}g(x)
$$

**Demostración**:
$$
\begin{align*}
\frac{d}{dx}[f(x) + g(x)] &= \lim_{h \to 0} \frac{[f(x+h) + g(x+h)] - [f(x) + g(x)]}{h} \\
&= \lim_{h \to 0} \left( \frac{f(x+h) - f(x)}{h} + \frac{g(x+h) - g(x)}{h} \right) \\
&= f'(x) + g'(x)
\end{align*}
$$

**Ejemplo** (Stewart, Ej. 5):  
$$
\frac{d}{dx}(x^8 + 12x^5 - 4x^4 + 10x^3 - 6x + 5) = 8x^7 + 60x^4 - 16x^3 + 30x^2 - 6
$$

## 3. Regla de la Diferencia
**Enunciado**:  
Si $f$ y $g$ son derivables, entonces:
$$
\frac{d}{dx}[f(x) - g(x)] = \frac{d}{dx}f(x) - \frac{d}{dx}g(x)
$$

**Demostración**:  
Se deduce de aplicar la regla de la suma y del múltiplo constante con $c = -1$.

**Ejemplo**:  
$$
\frac{d}{dx}(x^4 - 6x^2) = 4x^3 - 12x
$$
## Aplicaciones Clave

### 1. Tangentes Horizontales (Stewart, Ej. 6)
**Problema**: Hallar los puntos donde $y = x^4 - 6x^2 + 4$ tiene tangentes horizontales.  
**Solución**:
1. Derivar: $\frac{dy}{dx} = 4x^3 - 12x$.
2. Resolver $4x^3 - 12x = 0 \Rightarrow x = 0$ o $x = \pm\sqrt{3}$.
3. Puntos críticos: $(0, 4)$, $(\sqrt{3}, -5)$, $(-\sqrt{3}, -5)$.
![[Ejemplo máximo.png]]
### 2. Movimiento de Partículas (Stewart, Ej. 7)
**Problema**: Dada $s(t) = 2t^3 - 5t^2 + 3t + 4$ (posición en cm), encontrar la aceleración en $t = 2 s$.  
**Solución**:
1. Velocidad: $v(t) = \frac{ds}{dt} = 6t^2 - 10t + 3$ .
2. Aceleración: $a(t) = \frac{dv}{dt} = 12t - 10$ .
3. Evaluar: $a(2) = 12(2) - 10 = 14 cm/s²$.

## Resumen Visual
| Regla              | Fórmula                                | Ejemplo                                    |
| ------------------ | -------------------------------------- | ------------------------------------------ |
| Múltiplo Constante | $\frac{d}{dx}[c \cdot f] = c \cdot f'$ | $\frac{d}{dx}[5x^3] = 15x^2$               |
| Suma               | $\frac{d}{dx}[f + g] = f' + g'$        | $\frac{d}{dx}[x^2 + \sin x] = 2x + \cos x$ |
| Diferencia         | $\frac{d}{dx}[f - g] = f' - g'$        | $\frac{d}{dx}[e^x - x^4] = e^x - 4x^3$     |

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.1)