---
date: 2025-07-12T19:02
Status: 
tags: []
---
**Etiquetas**: [[Estructuras de Control de Flujo]]

# Estructuras Repetitivas

![[EstructurasRepetitivas-1.png|400]]
*NOTA: EL IF ELSE NO ES UN BUCLE*
Las **$\textcolor{WildStrawberry} {estructuras \ repetitivas}$**, también conocidas como **ciclos** o **bucles**, son un tipo de $\textcolor{WildStrawberry} {estructura \ de \ control}$ que permiten que un **conjunto de operaciones se ejecute un número determinado de veces o mientras se cumpla una condición específica**. El acto de repetir la ejecución de una secuencia de acciones se denomina **iteración**. Estas estructuras son esenciales cuando ciertas partes de un programa necesitan ser ejecutadas múltiples veces para lograr una tarea.

La teoría de la programación estructurada identifica cuatro tipos principales de estructuras repetitivas:

- **$\textcolor{WildStrawberry} {REPETIR \ - \ HASTA}$ (Ciclo 1-X o Do-While)**:
    
    - Esta estructura garantiza que las acciones dentro del bucle **se ejecuten al menos una vez**.
    - La condición para finalizar la repetición se evalúa **al final del bucle**. Las acciones se repiten **hasta que la condición sea `Verdadera`**.
    - Se le conoce como "cola inteligente" porque la condición está al final.
    - _Símbolo en la mayoría de lenguajes de programación:_ `do { ... } while (condición);`.
    - _Ejemplo en pseudocódigo:_
        
        ```
        REPETIR
            Acciones
        HASTA QUE condición
        ```
        
        Un uso común es para **validar la entrada de datos**, asegurando que el usuario ingrese un valor válido antes de continuar, como se ve en un ejemplo donde se lee un `divisor` hasta que sea `> 0`.
- **$\textcolor{WildStrawberry} {MIENTRAS}$ (Ciclo 0-X o While)**:
    
    - En esta estructura, la condición se evalúa **al principio del bucle**.
    - Si la condición es `Verdadera`, se ejecutan las acciones; si es `Falsa`, el bucle no se ejecuta en absoluto y el control pasa a la siguiente instrucción después del bucle.
    - Se le conoce como "cabeza inteligente" porque la condición está al principio.
    - _Símbolo en la mayoría de lenguajes de programación:_ `while (condición) { ... }`.
    - _Ejemplo en pseudocódigo:_
        
        ```
        MIENTRAS condición HACER
            Acciones
        FIN MIENTRAS
        ```
        
        Es útil cuando no se sabe de antemano cuántas veces se ejecutará el bucle, o si es posible que no se ejecute ninguna vez. Un ejemplo de división entera por restas sucesivas muestra cómo el bucle `MIENTRAS` continúa restando el divisor del resto siempre que el `resto` sea mayor o igual al `divisor`.
- **$\textcolor{WildStrawberry} {PARA/VARIAR}$ (Ciclo Exacto o For)**:
    
    - Esta estructura se utiliza cuando se conoce de antemano el **número exacto de veces que se debe repetir** un conjunto de acciones.
    - Controla una variable (contador) que inicia en un valor, se incrementa (o decrementa) en cada iteración y se detiene al alcanzar un valor final.
    - **Es fundamental no modificar las variables de control (`var1`, `VI`, `VF`, `Inc`) dentro de las acciones del bucle** para asegurar su correcto funcionamiento.
    - _Símbolo en la mayoría de lenguajes de programación:_ `for (inicialización; condición; incremento) { ... }`.
    - *Nota de autor: Las sumatorias matemáticas que conocemos se representan con bucles for, y así es como funcionan en nuestra calculadora:![[SumatoriaYProductorioEnProgramación.png]]*
		    En pseudocódigo el código para una sumatoria: $\sum_{i=1}^{4}i$ es:
     ![[EjemploSumatoriaFor.png]]
        
    - _Ejemplo en pseudocódigo para **recorrer una matriz** (bucles anidados usando `I` y `J`):_ Para recorrer y manipular elementos en arreglos bidimensionales (matrices), se utilizan **bucles `VARIAR` anidados**. El primer bucle (externo) generalmente controla las filas (usando un índice como `I`), y el segundo bucle (interno) controla las columnas (usando un índice como `J`). Para arreglos tridimensionales, se usarían tres bucles anidados, uno para cada dimensión (fila, columna, plano).
        
- **$\textcolor{WildStrawberry} {ITERAR \ MIXTO}$ (Combinación de Repetir y Mientras)**:
    
    - Esta estructura ejecuta las acciones una vez, luego evalúa una condición.
    - Si la condición es `Falsa`, se ejecutan unas acciones alternativas y el ciclo vuelve a la primera parte (`Acciones 1`). Si la condición es `Verdadera`, el bucle finaliza.
    - _Ejemplo en pseudocódigo:_
        
        ```
        ITERAR
            Acciones 1
            SALIR SI condición
            Acciones 2
        FINITERAR
        ```
        
        Es útil cuando se necesita procesar datos hasta que se cumpla una condición de salida específica, como un valor centinela (ej. `0`) que indica el fin de la entrada de datos.

Es crucial recordar que, como toda estructura en la programación estructurada, los bucles deben contribuir a que el programa tenga un **único punto de entrada y un único punto de salida**, existan **caminos claros** desde la entrada hasta la salida, y **no deben existir lazos o bucles infinitos** que impidan la finalización del programa.

|Estructura|Ciclo|Condición de Salida|Posición de la Condición|
|:--|:--|:--|:--|
|Repetir|1 – X|Verdadera|Final ("cola inteligente")|
|Mientras|0 – X|Falsa|Principio ("cabeza inteligente")|
|Iterar|Acciones 1: 1-X; Acciones 2: 0-X|Verdadera|Medio|
|Variar|Exacto|No tiene condición|No tiene condición|


---
#### Vease también o relacionado

#### Referencias