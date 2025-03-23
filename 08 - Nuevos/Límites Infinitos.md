---
date: 2025-03-23T11:30
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Límites Infinitos

A veces, al calcular límites, nos encontramos con situaciones en las que la función crece o decrece sin límite a medida que nos acercamos a un punto específico. Estos casos se conocen como **límites infinitos** y son fundamentales para entender el comportamiento de funciones, especialmente en funciones racionales o con asíntotas verticales.

## Ejemplo 

$$\operatorname*{lim}_{x\rightarrow0}\frac{1}{x^{2}}=?$$
 - **Análisis**:  
  - Cuando $x$ se acerca a 0, $x^2$ también se acerca a 0, y $( \frac{1}{x^2})$ se hace muy grande.  
  - Observando la tabla de valores:
 

| $x$ (Izq) | $y = \frac{1}{x^2}$ |     | $x$ (Der) | $y = \frac{1}{x^2}$ |
| --------- | ------------------- | --- | --------- | ------------------- |
| -0,1      | 100                 |     | 0,1       | 100                 |
| -0.01     | 10000               |     | 0,01      | 10000               |
| -0,001    | 1000000             |     | 0,001     | 1000000             |
 - **Conclusión**:  
    - Los valores de $y$ crecen sin límite a medida que $x$ se acerca a 0 por ambos lados.  
    - Por lo tanto, podemos escribir:  
      $$
      \lim_{x \to 0^-} \frac{1}{x^2} = \lim_{x \to 0^+} \frac{1}{x^2} = \infty
      $$  
    - Sin embargo, **infinito no es un número**, por lo que el límite **no existe** en el sentido tradicional.
![[LímiteInfinito.png]]
## Definición Formal de Límites Infinitos

Sea $f$ una función definida por ambos lados de $a$ , excepto posiblemente en $a$ misma. Entonces:
1. **Límite infinito positivo**:
$$\operatorname*{lim}_{x\rightarrow a} f(x)=\infty$$
 significa que los valores de $f(x)$ pueden ser arbitrariamente grandes (tan grandes como queramos), tomando $x$ suficientemente cerca de $a$, pero no igual a $a$.
![[LimiteInfinitoPositivo.png]]
1. **Límite infinito negativo**:  
   $$
   \lim_{x \to a} f(x) = -\infty
   $$  
   significa que los valores de $f(x)$ pueden ser negativos arbitrariamente grandes (tan grandes en magnitud como queramos), tomando $x$ suficientemente cerca de $a$, pero no igual a $a$.
![[LímiteInfinitoNegativo.png]]
## Límites Laterales Infinitos

En algunos casos, el comportamiento de la función puede ser diferente por la izquierda y por la derecha de \( a \). Por ejemplo:

1. **Límite lateral infinito positivo**:  
   $$
   \lim_{x \to a^-} f(x) = \infty \quad \text{o} \quad \lim_{x \to a^+} f(x) = \infty
   $$

2. **Límite lateral infinito negativo**:  
   $$
   \lim_{x \to a^-} f(x) = -\infty \quad \text{o} \quad \lim_{x \to a^+} f(x) = -\infty
   $$
Un ejemplo de esto podría ser la función $f(x)=\frac{1}{x}$ la cual cumple con estas condiciones.

## Asíntotas Verticales

Los límites infinitos están estrechamente relacionados con las **asíntotas verticales**. Una recta $x = a$ es una asíntota vertical de la curva $y = f(x)$ si al menos uno de los siguientes límites es infinito:

1. $$
   \lim_{x \to a^-} f(x) = \infty \quad \text{o} \quad \lim_{x \to a^-} f(x) = -\infty
   $$

2. $$
   \lim_{x \to a^+} f(x) = \infty \quad \text{o} \quad \lim_{x \to a^+} f(x) = -\infty
   $$
### Ejemplo: Asíntota Vertical en $( x = 3 )$

Consideremos la función:  
$$
f(x) = \frac{2x}{x - 3}
$$
![[EjemploLímiteInfinito.png]]
- **Análisis**:  
  - Cuando $x$ se acerca a 3 por la derecha ($x \to 3^+), ( x - 3 )$ es un número positivo pequeño, y $f(x)$ tiende a $+\infty$.  
  - Cuando $x$ se acerca a 3 por la izquierda $( x \to 3^- ), ( x - 3)$ es un número negativo pequeño, y $f(x)$ tiende a  $-\infty$ .  
  - Por lo tanto, $( x = 3 )$ es una asíntota vertical.
---
#### Vease también o relacionado
- [[Límites Laterales]]
#### Referencias
 - [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]