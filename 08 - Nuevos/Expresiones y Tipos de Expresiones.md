---
date: 2025-07-12T15:08
Status: 
tags: []
---
**Etiquetas**: [[Expresiones y Tipos de Expresiones]]

# Expresiones y Tipos de Expresiones

![[ExpresionesyTiposDeExpresiones.png|500]]

Como hemos mencionado, un programa se construye fundamentalmente a partir de $\textcolor{RedOrange} {estructuras \ de \ datos}$, $\textcolor{LimeGreen} {Operaciones \ primitivas \ elementales}$ y $\textcolor{WildStrawberry} {estructuras \ de \ control}$. Dentro de las $\textcolor{LimeGreen} {Operaciones \ primitivas \ elementales}$, las operaciones aritméticas fundamentales son esenciales para transformar los $\textcolor{purple} {datos}$ y convertirlos en información, y es a través de ellas que se forman las **$\textcolor{Cyan} {expresiones}$**.

### ¿Qué es una $\textcolor{Cyan} {Expresión}$?


Una **$\textcolor{Cyan} {expresión}$** es una **combinación válida de $\textcolor{RoyalBlue} {operandos}$ y $\textcolor{DarkSlateGray} {operadores}$**. Estas combinaciones pueden incluir $\textcolor{Thistle} {constantes}$, $\textcolor{SeaGreen} {variables}$, $\textcolor{DarkSlateGray} {símbolos \ de \ operación}$, $\textcolor{SaddleBrown} {paréntesis}$ y $\textcolor{Indigo} {nombres \ de \ funciones \ especiales}$. Cuando las $\textcolor{SeaGreen} {variables}$ en una $\textcolor{Cyan} {expresión}$ adquieren un valor, es posible obtener el resultado de dicha $\textcolor{Cyan} {expresión}$.

- Los $\textcolor{RoyalBlue} {operandos}$ son los elementos sobre los cuales actúan los $\textcolor{DarkSlateGray} {operadores}$; en el contexto de las $\textcolor{Cyan} {expresiones}$, son las $\textcolor{SeaGreen} {variables}$ y $\textcolor{Thistle} {constantes}$.
- Las $\textcolor{OrangeRed} {expresiones \ aritméticas}$ se deben escribir en una sola línea para que la computadora las reconozca, y se evalúan siguiendo un **orden de $\textcolor{RosyBrown} {precedencia}$** (o $\textcolor{RosyBrown} {prioridad}$) de las operaciones.

### $\textcolor{RosyBrown} {Prioridad \ de \ Operadores}$

La $\textcolor{RosyBrown} {prioridad}$ de los $\textcolor{DarkSlateGray} {operadores}$ define el orden en que se resuelven las operaciones dentro de una $\textcolor{Cyan} {expresión}$:

- **1. $\textcolor{SaddleBrown} {Paréntesis}$ (`()`):** Tienen la máxima prioridad (0), lo que significa que las operaciones dentro de ellos se resuelven primero, de adentro hacia afuera.
- **2. Exponenciación (`^`)**.
- **3. Multiplicación (`*`), División (`/`)**.
- **4. Suma (`+`), Resta (`-`)**. El signo `+` también puede actuar como $\textcolor{DarkSlateGray} {operador}$ de concatenación, diferenciándose por los tipos de $\textcolor{RoyalBlue} {operandos}$.
- **5. $\textcolor{DarkCyan} {Operadores \ de \ relación}$ (`<`, `>`, `<=`, `>=`, `=`, `<>`)**.
- **6. $\textcolor{OliveGreen} {Operador \ lógico}$ Negación (`[NO]`)**.
- **7. $\textcolor{OliveGreen} {Operador \ lógico}$ Conjunción (`[Y]`)**.
- **8. $\textcolor{OliveGreen} {Operador \ lógico}$ Disyunción (`[O]`)**.

### Tipos de $\textcolor{Cyan} {Expresiones}$

Las **$\textcolor{Cyan} {expresiones}$** se clasifican según los tipos de $\textcolor{RoyalBlue} {operandos}$ y $\textcolor{DarkSlateGray} {operadores}$ que las componen:

- **$\textcolor{OrangeRed} {Expresiones \ Aritméticas}$**: Son aquellas que combinan $\textcolor{RoyalBlue} {operandos}$ numéricos con $\textcolor{DarkSlateGray} {operadores}$ aritméticos para obtener un resultado numérico.
- **$\textcolor{OliveGreen} {Expresiones \ Lógicas}$**: Utilizan $\textcolor{RoyalBlue} {operandos}$ que son valores lógicos (`Verdadero` o `Falso`), o resultados de $\textcolor{DarkCyan} {expresiones \ de \ relación}$, combinados con $\textcolor{DarkSlateGray} {operadores}$ lógicos (`[AND]`, `[OR]`, `[NO]`). El resultado de una $\textcolor{OliveGreen} {expresión \ lógica}$ siempre será `Verdadero` o `Falso` (Booleano).
- **$\textcolor{DarkCyan} {Expresiones \ de \ Relación}$**: Comparan dos $\textcolor{RoyalBlue} {operandos}$ (ya sean numéricos o de carácter) utilizando $\textcolor{DarkSlateGray} {operadores}$ de relación. El resultado de estas $\textcolor{Cyan} {expresiones}$ es siempre un valor lógico booleano (`Verdadero` o `Falso`).
- **$\textcolor{Firebrick} {Expresiones \ de \ Carácter}$**: Involucran $\textcolor{RoyalBlue} {operandos}$ de tipo carácter o cadena de caracteres, a menudo empleando el $\textcolor{DarkSlateGray} {operador}$ de concatenación (`+`).

---
#### Vease también o relacionado

#### Referencias