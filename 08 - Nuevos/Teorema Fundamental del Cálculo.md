---
date: 2025-06-21T14:20
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Teorema Fundamental del Cálculo

Este teorema establece la relación inversa entre derivación e integración para funciones continuas.
![[TeoremaFundamentaldelCálculo.png]]

## Parte 1: Derivada de una integral con límite variable

Sea $f$ continua en $[a,b]$ y definimos la función
$$
F(x) = \int_{a}^{x} f(t)\,dt.
$$
Entonces:
$$
\boxed{\color{pink}F'(x) = f(x)
\quad\text{para todo }x\in(a,b).}
$$

**Esquema de la demostración**  
1. Para $h\neq0$,
   $$
   F(x+h)-F(x) = \int_{a}^{x+h}f(t)\,dt - \int_{a}^{x}f(t)\,dt
   = \int_{x}^{x+h}f(t)\,dt.
   $$
2. Como $f$ es continua en $[x,x+h]$, existe $\xi\in[x,x+h]$ tal que
   $$
   \int_{x}^{x+h}f(t)\,dt = f(\xi)\,h.
   $$
3. Al dividir por $h$ y tomar límite,
   $$
   \lim_{h\to0}\frac{F(x+h)-F(x)}{h}
   = \lim_{h\to0}f(\xi) = f(x).
   $$

![[TeoremaFundamentalDelCalculoDemostracion.png]]
## Parte 2: Evaluación de la integral definida

Sea $F$ cualquier antiderivada de $f$ en $[a,b]$ (es decir, $F'(x)=f(x)$). Entonces:

$$
\boxed{\color{green}\int_{a}^{b} f(x)\,dx = F(b) - F(a)}
$$
**Comentario.**  
La parte 2 permite calcular $\int_{a}^{b}f(x)\,dx$ sin recurrir al límite de sumas de Riemann.

## Interpretación geométrica y física

- **Geométrica:**  
  $F(x)=\int_a^x f(t)\,dt$ es el área bajo la curva $y=f(t)$ desde $t=a$ hasta $t=x$.

- **Física:**  
  Si $v(t)$ es velocidad y $s(t)$ posición, $v(t)=s'(t)$ implica
  $$
  \int_{t_0}^{t_1}v(t)\,dt = s(t_1)-s(t_0).
  $$

## Ejemplos

1. **Derivada de integral compuesta**  
   $$
   G(x) = \int_{1}^{x^4} \sec(t)\,dt
   \;\;\Longrightarrow\;\;
   G'(x) = \sec(x^4)\cdot 4x^3.
   $$

2. **Cálculo de área**  
   $$
   \int_{0}^{1} x^2\,dx
   = \biggl[\frac{x^3}{3}\biggr]_{0}^{1}
   = \frac{1}{3}.
   $$

3. **Logaritmo**  
   $$
   \int_{3}^{6}\frac{1}{x}\,dx
   = \bigl[\ln(x)\bigr]_{3}^{6}
   = \ln(6)-\ln(3)=\ln(2).
   $$


## Condiciones de aplicación

- $f$ debe ser **continua** en $[a,b]$.  
- No aplicar cuando $f$ presenta discontinuidades no removibles en $[a,b]$.

#### Vease también o relacionado
- [[Propiedades de la integración definida]]  
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (7.3)