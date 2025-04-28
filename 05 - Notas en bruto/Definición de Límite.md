---
date: 2025-03-19T20:57
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Definición de Límite
![[LimiteImagen.png]]
## Introducción

En cálculo, el concepto de **límite** es fundamental para entender cómo las funciones se comportan cuando la variable independiente se acerca a un valor específico. Los límites nos permiten analizar el comportamiento de una función cerca de un punto, incluso si la función no está definida en ese punto (Cuando la función TIENDE a ese punto).
## Definición Formal de Límite

Sea $f(x)$ una función definida en un intervalo abierto que contiene a $a$, excepto posiblemente en $a$ misma. Decimos que el **límite de $f(x)$ cuando $x$ tiende a $a$** es $L$, y lo escribimos como:

$$
\lim_{x \to a} f(x) = L
$$

si para todo $\epsilon > 0$, existe un $\delta > 0$ tal que:

$$
0 < |x - a| < \delta \implies |f(x) - L| < \epsilon
$$

En términos más simples, esto significa que podemos hacer que $f(x)$ esté tan cerca de $L$ como queramos, tomando $x$ suficientemente cerca de $a$, pero sin que $x$ sea igual a $a$.
![[LímiteConEpsilonYDelta.png]]
## Definición Simbólica Lógica
La definición formal de límite se expresa de dos maneras equivalentes:

1. **Usando entornos**:
   $$
   \lim_{x \to c} f(x) = L \iff \forall \epsilon > 0, \, \exists \delta > 0 \text{ / } \forall x \in D_f \land x \in E^*(c, \delta) \implies f(x) \in E(L, \epsilon)
   $$

2. **Usando desigualdades**:
   $$
   \lim_{x \to c} f(x) = L \iff \forall \epsilon > 0, \, \exists \delta > 0 \text{ / } \forall x \in D_f \land 0 < |x - c| < \delta \implies |f(x) - L| < \epsilon
   $$

Explicación: 
1. **$\forall \epsilon > 0$**: Para cualquier valor positivo de $\epsilon$ (por pequeño que sea).  
2. **$\exists \delta > 0$**: Existe un valor positivo de $\delta$ que depende de $\epsilon$.  
3. **$\forall x \in D_f \land x \in E^*(c, \delta)$**: Para todo $x$ en el dominio de $f$ que esté en el entorno reducido de $c$ (es decir, $0 < |x - c| < \delta$).  
4. **$\implies f(x) \in E(L, \epsilon)$**: Entonces $f(x)$ estará en el entorno de $L$ (es decir, $|f(x) - L| < \epsilon$).
## Interpretación Geométrica

La definición se visualiza mediante dos "entornos":  
1. **Entorno reducido en $X$**:  
   $$E^*(c, \delta) = \{x \in \mathbb{R} \mid 0 < |x - c| < \delta\}$$  
   - Define qué tan cerca debe estar $x$ de $c$, excluyendo $c$ mismo.  

2. **Entorno en $Y$**:  
   $$E(L, \epsilon) = \{y \in \mathbb{R} \mid |y - L| < \epsilon\}$$  
   - Define qué tan cerca debe estar $f(x)$ de $L$.

**Relación**: Para todo $\epsilon > 0$, existe un $\delta > 0$ tal que si $x$ está en el entorno reducido de $c$, entonces $f(x)$ está en el entorno de $L$.
## Épsilon y Delta

### 1. Papel de $\epsilon$ (Precisión Deseada)
- **Objetivo**: Asegurar que $f(x)$ esté arbitrariamente cerca de $L$.  
- **Ejemplo**: Si $\epsilon = 0.01$, queremos que $f(x)$ esté entre $L - 0.01$ y $L + 0.01$.  
- **Nota**: $\epsilon$ es elegido por la persona que resuelve y puede ser tan pequeño como se desee.

### 2. Papel de $\delta$ (Control de la Distancia)
- **Objetivo**: Encontrar una distancia $\delta$ alrededor de $c$ que garantice que $f(x)$ cumple con el $\epsilon$ dado.  
- **Ejemplo**: Si $\delta = 0.005$, todos los $x$ en $(c - 0.005, c + 0.005)$ (excepto $c$) harán que $f(x)$ esté dentro de $\epsilon = 0.01$.  
- **Nota**: $\delta$ depende de $\epsilon$ y de la función $f(x)$.

### 3. Entorno Reducido
- **Definición**:  
  $$E^*(c, \delta) = \{x \in \mathbb{R} \mid 0 < |x - c| < \delta\}$$  
- **Importancia**: El límite ignora el valor de $f(c)$ (si existe), centrándose en el comportamiento **alrededor** de $c$.

---
## Ejemplo 1: Límite de una Función Polinómica

Consideremos la función $f(x) = x^2 - x + 2$. Queremos encontrar:

$$
\lim_{x \to 2} f(x)
$$

Solución:
1. Evaluamos la función en $x = 2$:
   $$
   f(2) = (2)^2 - (2) + 2 = 4 - 2 + 2 = 4
   $$
2. Como $f(x)$ es una función polinómica, es continua en todos los puntos, por lo que:
   $$
   \lim_{x \to 2} f(x) = f(2) = 4
   $$
![[LímitePolinomicoEjemplo.png]]
## Propiedades de los Límites

1. **Límite de una constante**:
   $$
   \lim_{x \to a} c = c
   $$
2. **Límite de la función identidad**:
   $$
   \lim_{x \to a} x = a
   $$
3. **Límite de la suma**:
   $$
   \lim_{x \to a} [f(x) ± g(x)] = \lim_{x \to a} f(x) ± \lim_{x \to a} g(x)
   $$
4. **Límite del producto**:
   $$
   \lim_{x \to a} [f(x) \cdot g(x)] = \lim_{x \to a} f(x) \cdot \lim_{x \to a} g(x)
   $$
5. **Límite del cociente**:
   $$
   \lim_{x \to a} \frac{f(x)}{g(x)} = \frac{\lim_{x \to a} f(x)}{\lim_{x \to a} g(x)} \quad \text{(si $\lim_{x \to a} g(x) \neq 0$)}
   $$
6. **Límite de la potencia**:
   $$
   \lim_{x \to a} [f(x)]^n = \left[\lim_{x \to a} f(x)\right]^n \quad \text{(para } n \in \mathbb{R}\text{)}
   $$

7. **Límite de la raíz**:
   $$
   \lim_{x \to a} \sqrt[n]{f(x)} = \sqrt[n]{\lim_{x \to a} f(x)} \quad \text{(si } \lim_{x \to a} f(x) \geq 0 \text{ cuando } n \text{ es par)}
   $$

8. **Límite de la composición**:
   $$
   \lim_{x \to a} g(f(x)) = g\left(\lim_{x \to a} f(x)\right) \quad \text{(si } g \text{ es continua en } \lim_{x \to a} f(x)\text{)}
   $$


#### Adicional
Cabe recalcar que los límites también pueden poseer las siguientes características: 
- [[Límites Laterales]]
- [[Indeterminaciones]]
#### Vease también o relacionado
. [[Ejemplos de Límite (Stewart)]]

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]