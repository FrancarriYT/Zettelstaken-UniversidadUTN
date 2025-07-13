---
date: 2025-07-12T15:23
Status: 
tags: []
---
**Etiquetas**: [[Tipos de Datos, Operaciones y Expresiones]]

# Operadores Matemáticos


Los **$\textcolor{DarkSlateGray} {operadores \ aritméticos}$** son $\textcolor{DarkSlateGray} {símbolos \ de \ operación}$ que se utilizan para realizar cálculos matemáticos, dando como resultado un valor numérico.

#### $\textcolor{DarkSlateGray} {Operadores \ Aritméticos \ Comunes}$:

- **Suma**: `+`
- **Resta**: `-`
- **Multiplicación**: `*`
- **División**: `/`
- **Exponenciación**: `^`
- **Concatenación**: `+` (Este operador, aunque usa el mismo símbolo de la suma, se distingue por el $\textcolor{DarkGray} {tipo \ de \ datos}$ de los $\textcolor{RoyalBlue} {operandos}$ que une, generalmente cadenas de caracteres).

#### $\textcolor{RosyBrown} {Prioridad \ de \ Operadores}$:

Cuando una $\textcolor{OrangeRed} {expresión \ aritmética}$ contiene múltiples $\textcolor{DarkSlateGray} {operadores}$, estos se evalúan siguiendo un **orden de $\textcolor{RosyBrown} {precedencia}$** (o $\textcolor{RosyBrown} {prioridad}$) preestablecido:

1. **$\textcolor{SaddleBrown} {Paréntesis}$ `()`**: Tienen la **máxima prioridad** (prioridad 0). Las operaciones dentro de los $\textcolor{SaddleBrown} {paréntesis}$ se resuelven primero, desde los más internos hacia los más externos.
2. **Exponenciación `^`**: Es la siguiente en prioridad.
3. **Multiplicación `*` y División `/`**: Estas operaciones tienen la misma prioridad y se evalúan después de la exponenciación.
4. **Suma `+` y Resta `-`**: Son las operaciones de menor prioridad en la escala aritmética.
![[OperadoresMatemáticosPrioridadEjemplo.png]]
*Figura: Ejemplo de la prioridad de los operadores matemáticos.*
#### La $\textcolor{Orange} {Operación \ de \ Asignación}$:

El resultado de una $\textcolor{OrangeRed} {expresión \ aritmética}$ se guarda típicamente en una $\textcolor{SeaGreen} {variable}$ mediante la **$\textcolor{Orange} {operación \ de \ asignación}$**.

- El formato general es: **`variable = expresión/variable/constante`**.
- La acción de asignar es **destructiva** como escribimos previamente, lo que significa que el valor anterior que tuviera la $\textcolor{SeaGreen} {variable}$ se pierde al asignarle un nuevo valor.
- Es importante que el valor que se asigna sea del mismo $\textcolor{DarkGray} {tipo \ de \ dato}$ que la $\textcolor{SeaGreen} {variable}$.
- 
> *Nota de autor: Capaz por ahora no se entienda, pero posta que hay algo que capaz no entendemos del igual (=). En una ecuación como `x = 5` y después `x = 4`, en matemáticas eso sería cualquiera, porque básicamente estás diciendo que `5 = 4`, y claramente eso no tiene sentido, es un absurdo. $\bot$
>
> Pero en programación no funciona así. Acá el igual es más como una orden: le decimos a la compu “x ahora va a valer 5” y después “no, mejor que valga 4”. No estamos diciendo que `5 = 4`, sino que el valor que tenía `x` se reemplaza.
>
> Por ejemplo:
>
> x <- 5
> x <- 4
>
> Eso significa que x primero valía 5, pero después le pusimos 4 encima. El 5 se perdió, chau bot. 
> Y si lo que queremos es **preguntar** si x vale 4, ahí no usamos un `=`, sino dos signos de igual: `==` y esta operación devuelve un booleano (Verdadero o falso).
>
> O sea que `t == 6` no asigna nada, simplemente pregunta: “¿es cierto que t vale 6?”.*

---
#### Vease también o relacionado

#### Referencias