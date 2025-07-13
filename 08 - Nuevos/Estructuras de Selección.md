---
date: 2025-07-12T17:53
Status: 
tags: []
---
**Etiquetas**: [[Estructuras de Control de Flujo]]

# Estructuras de Selección

![[EstructurasDeSelección.png|350]]
Las **$\textcolor{WildStrawberry} {estructuras \ selectivas}$**  o condicionales son un tipo de $\textcolor{WildStrawberry} {estructura \ de \ control}$ que permiten **controlar la ejecución de acciones que requieren de condiciones para su realización**. Su propósito principal es **elegir entre diferentes caminos de ejecución** en función del cumplimiento de una determinada **condición**. La condición se evalúa y, si es `Verdadera`, se ejecuta un conjunto de acciones; si es `Falsa`, se ejecuta otro conjunto de acciones (o ninguna). Las $\textcolor{DarkCyan} {expresiones \ de \ relación}$ y lógicas, que producen valores `Verdadero` o `Falso`, son esenciales para definir estas condiciones.

La teoría de la programación estructurada establece que un programa puede ser construido utilizando, entre otras, las $\textcolor{WildStrawberry} {estructuras \ selectivas}$.

Los **tipos de $\textcolor{WildStrawberry} {estructuras \ selectivas}$** son:

- **$\textcolor{WildStrawberry} {Selección \ Simple}$**: Esta estructura ejecuta una determinada acción únicamente **cuando se cumple una condición**. Si la condición es `Verdadera`, se ejecutan las acciones especificadas; si es `Falsa`, no se ejecuta ninguna acción asociada a esta estructura.
    
    - _Ejemplo en pseudocódigo:_ `SI condición ENTONCES Acciones FINSI`.
    
- **$\textcolor{WildStrawberry} {Selección \ Doble}$**: Permite **elegir entre dos opciones** en función del resultado de una condición. Si la condición es `Verdadera`, se ejecuta un conjunto de acciones; si es `Falsa`, se ejecuta un conjunto de acciones diferente. Ambas rutas son mutuamente excluyentes, es decir, nunca se ejecutan las dos a la vez.
    
    - _Ejemplo en pseudocódigo:_ `SI condición ENTONCES Acciones 1 SINO Acciones 2 FINSI`.
    - _Símbolo en mayoría de lenguajes de programación para ambos casos:_ `if (...) { ... } else { ... }`.

- **$\textcolor{WildStrawberry} {Selección \ con \ Else-If}$**: Permite evaluar múltiples condiciones en cascada. Si la primera condición es falsa, evalúa una segunda condición, y así sucesivamente hasta encontrar una verdadera o ejecutar el bloque alternativo final.
    
    - _Ejemplo en pseudocódigo:_ `SI condición1 ENTONCES Acciones1 SINO SI condición2 ENTONCES Acciones2 SINO Acciones3 FINSI`.
    - **NOTA DE AUTOR IMPORTANTE: El else if no existe como tal en pseudocódigo y se consigue anidando Ifs entre sí (Poniendo uno dentro del otro) lo cual es un grave error de la lógica de la programación, sin embargo, el else if ha sido agregado en todos los lenguajes de programación moderna y NO daña saberlo**
    - _Símbolo en mayoría de lenguajes de programación:_ `if (...) { ... } else if (...) { ... } else { ... }`.
	 *Nota de autor: Los else-If, es bueno hacerlos principalmente cuando solemos tener 3 opciones o capaz más, pero no conviene hacerlos extendidos ya que sino el código se vuelve ilegible, enredado y encima ejecuta en escala muchas condiciones innecesarias hasta encontrar la correcta, por ende, es más adecuado usar la que se escribe a continuación :P* 
		![[SwitchElseIfMeme.png|300]]
- **$\textcolor{WildStrawberry} {Selección \ Múltiple}$**: Se utiliza cuando existen **más de dos alternativas posibles** a seguir. En este caso, se evalúa una expresión que puede tomar "n" valores distintos, y según el resultado de esa expresión, se sigue uno de los "n" caminos posibles.
	    ![[Switch.png|250]]
    - _Ejemplo en pseudocódigo:_ `SEGUN CASO selector HACER v1: acción 1 ... DE OTRO MODO acción n FINSEGUN`.
    - _Símbolo en mayoría de lenguajes de programación:_ `switch (...) { case ...: ... break; default: ... break; }`.
    - *Nota de autor: Si o sí se debe implementar el DE OTRO MODO o default (En Java por ejemplo), es el equivalente al Else de si no se elige ninguna de las opciones posibles. Por ejemplo se activaría si pedimos números del 1 al 3 y le ingresamos un 5.
- **$\textcolor{WildStrawberry} {Alternativas \ Anidadas}$**: Se presentan cuando una $\textcolor{WildStrawberry} {estructura \ selectiva}$ se encuentra **dentro de otra**. Esto implica tomar una decisión, y luego de esa decisión, tomar otra sucesivamente, construyendo una jerarquía de condiciones. :LiArrowDown01:
    

Como todas las $\textcolor{WildStrawberry} {estructuras \ de \ control}$ en la programación estructurada, las selectivas deben contribuir a que el programa posea un **solo punto de entrada y uno de salida**, existan **caminos claros** desde la entrada hasta la salida, y todas las instrucciones sean **ejecutables** sin generar lazos o bucles infinitos.

Ejemplos de cada estructura: [[Ejemplos De Cada Estructura de Selección]]


---
#### Vease también o relacionado
- [[Operadores de Relación]]
#### Referencias