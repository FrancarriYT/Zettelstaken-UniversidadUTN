---
date: 2025-03-25T23:16
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Asíntotas Horizontales

Una recta $y = L$ es **asíntota horizontal** de $f(x)$ si:
$$
\lim_{x\to\infty} f(x) = L \quad\text{o}\quad \lim_{x\to-\infty} f(x) = L
$$
![[AsintotaHorizontal.png]]
## Casos Fundamentales

### 1. Funciones Racionales
Para $f(x)=\frac{P(x)}{Q(x)}$:
- Si **grado(P) < grado(Q)**:  
  $$\lim_{x\to\pm\infty} f(x) = 0$$
  *Ejemplo*: $f(x)=\frac{1}{x}$ tiene asíntota $y=0$.

- Si **grado(P) = grado(Q)**:  
  $$\lim_{x\to\pm\infty} f(x) = \frac{a_n}{b_n}$$
  *Ejemplo*: $f(x)=\frac{3x^2+2}{5x^2-x+1}$ tiende a $y=\frac{3}{5}$.

**Método**: Dividir numerador y denominador por $x^{\text{grado mayor}}$.

### 2. Funciones Exponenciales
- $e^x$:  
  $$\lim_{x\to-\infty} e^x = 0$$
  (Asíntota $y=0$ por izquierda)

- $e^{-x}$:  
  $$\lim_{x\to\infty} e^{-x} = 0$$
  (Asíntota $y=0$ por derecha)
![[AHFunciónExponencialEjemplo.png]]
**Figura**: Gráfico clásico de $e^x$ con asíntota horizontal en $y=0$.

### 3. Funciones Trigonométricas Inversas
- $\arctan(x)$:  
  $$\lim_{x\to\infty} \arctan(x) = \frac{\pi}{2}$$  
  $$\lim_{x\to-\infty} \arctan(x) = -\frac{\pi}{2}$$
  *Asíntotas*: $y=\pm\frac{\pi}{2}$
![[AsintotaHorizontalArcTan.png]]

**Visualización**: Curva "S" de $\arctan(x)$ entre dos horizontales.

## Ejemplo
Para $f(x)=\frac{\sqrt{2x^2+1}}{3x-5}$:
1. Dividir por $x$ (considerando $x>0$):
   $$\lim_{x\to\infty} \frac{\sqrt{2+\frac{1}{x^2}}}{3-\frac{5}{x}} = \frac{\sqrt{2}}{3}$$
2. Asíntota horizontal: $y=\frac{\sqrt{2}}{3}$


### Resumen Visual
| Función Tipo   | Comportamiento en ∞   | Asíntota Horizontal |
| -------------- | --------------------- | ------------------- |
| Racional (P<Q) | $\to 0$               | $y=0$               |
| Racional (P=Q) | $\to \frac{a_n}{b_n}$ | $y=\frac{a_n}{b_n}$ |
| $e^x$          | $\to 0$ (en -∞)       | $y=0$ (izquierda)   |
| $\arctan(x)$   | $\to \pm\pi/2$        | $y=\pm\pi/2$        |

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.6)