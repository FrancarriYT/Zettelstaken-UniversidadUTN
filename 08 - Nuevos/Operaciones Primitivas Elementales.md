---
date: 2025-07-11T14:38
Status: 
tags: []
---
**Etiquetas**: [[Tipos de Datos, Operaciones y Expresiones]]

# Operaciones Primitivas Elementales


Las **$\textcolor{LimeGreen} {Operaciones \ Primitivas \ Elementales}$** son las **acciones básicas que la computadora puede ejecutar**. Estas operaciones son esenciales para manipular los $\textcolor{Purple} {datos}$  (ya sean $\textcolor{SeaGreen} {variables}$ o $\textcolor{Thistle} {constantes}$) y transformar la información en un sistema computacional. 

Las principales **$\textcolor{LimeGreen} {Operaciones \ Primitivas \ Elementales}$** incluyen:

1. **$\textcolor{Lavender} {Declaraciones}$**:
    ![[Variables.png]]
    - Es una **acción no ejecutable**. Su propósito es definir todas las $\textcolor{SeaGreen} {variables}$, $\textcolor{Thistle} {constantes}$, y $\textcolor{DarkGray} {tipos \ de \ datos}$ que se utilizarán en el algoritmo. Al declararlas, se especifica su $\textcolor{DarkGray} {tipo \ de \ dato}$ y se reserva la $\textcolor{LightGray} {memoria}$ necesaria.
    - **Formato de Declaración de $\textcolor{SeaGreen} {Variables}$**: `VAR nomvar1, nomvar2,…: tipo de variable1`. Por ejemplo, `VAR superficie, volumen: ENTERO; nombre, apellido: CADENA; estatura: REAL`. Las $\textcolor{SeaGreen} {variables}$ son valores que cambian a lo largo del programa.
    - **Formato de Declaración de $\textcolor{Thistle} {Constantes}$**: `CONST NOMCONSTANTE = Valor`. Por ejemplo, `CONST PI = 3.145926` o `CONST MAXIMO = 100`. Las $\textcolor{Thistle} {constantes}$ son valores específicos que no varían durante la ejecución del algoritmo.
2. **$\textcolor{JungleGreen} {Lectura \ de \ Datos \ (Entrada)}$**:

    ![[Leer.png]]
    - Permite **introducir valores desde un $\textcolor{CornflowerBlue} {periférico \ de \ entrada}$** (como el teclado, un lector de código de barras o un mouse) y asignarlos a $\textcolor{SeaGreen} {variables}$. Se conocen comúnmente como operaciones de lectura.
    - **Formato General**: `Leer (lista variables entrada)` o `Leer (nomVar1, nomVar2, …)`.
    - **Ejemplo**: Para solicitar el nombre de un empleado, sus horas trabajadas y el valor por hora, se usaría `Leer (nombreEmpleado, horasTrab, valorHora)`.
3. **$\textcolor{YellowGreen} {Operaciones \ Aritméticas \ Fundamentales}$**:
    
    - Estas operaciones son cruciales para **transformar los $\textcolor{purple} {datos}$ y convertirlos en información útil**. A través de ellas se forman $\textcolor{Cyan} {expresiones \ aritméticas}$ para realizar cálculos.
    - **Formato General**: `variable = expresión` o `variable = expresión/variable/constante`.
    - La **acción de asignación es destructiva**, lo que significa que el valor anterior de la $\textcolor{SeaGreen} {variable}$ se pierde al asignarle un nuevo valor. No se pueden asignar valores a una $\textcolor{SeaGreen} {variable}$ de un $\textcolor{DarkGray} {tipo \ diferente}$ al suyo.
	  ![[EjemploAsignaciónDestructiva.png]]
    - Las $\textcolor{Cyan} {expresiones}$ son combinaciones válidas de $\textcolor{Thistle} {constantes}$, $\textcolor{SeaGreen} {variables}$ ($\textcolor{RoyalBlue} {operandos}$), símbolos de operación, paréntesis y nombres de funciones especiales. Cuando las $\textcolor{SeaGreen} {variables}$ toman valor, se puede obtener el resultado de la $\textcolor{Cyan} {expresión}$.
    - **Operadores Aritméticos**: Incluyen suma (`+`), resta (`-`), multiplicación (`*`), división (`/`), y exponenciación (`^`). El signo `+` también puede usarse para concatenación, distinguiéndose por los $\textcolor{DarkGray} {tipos \ de \ operandos}$.
    - **Prioridad de Operadores**: Las operaciones se evalúan en un orden de precedencia establecido: 1) `^` (Exponenciación), 2) `*`, `/` (Multiplicación, División), 3) `+`, `-` (Suma, Resta). Los paréntesis (`()`) tienen la máxima prioridad (0), indicando que lo que está dentro de ellos debe resolverse primero, de adentro hacia afuera.
    - **Ejemplo**: Para calcular el sueldo (horas trabajadas por valor de la hora), se escribiría `sueldo = horasTrab * valorHora`.
4. **$\textcolor{TealBlue} {Escritura \ de \ Datos \ (Salida)}$**:
    
    - Permite **mostrar valores desde la computadora hacia un $\textcolor{SkyBlue} {periférico \ de \ salida}$**, como la pantalla o la impresora. Se conocen como operaciones de escritura.
    - **Formato General**: `Escribir (lista variables/constantes/expresiones)` o `Escribir (nomVar1, nomVar2, … nomVarN)`.
    - **Ejemplo**: `Escribir (nombreEmpl, sueldo)`. Si se desea incluir mensajes, se puede usar `Escribir(“Nombre:”, nombreEmpl, “Sueldo: $”, sueldo)`.

Estas operaciones, junto con la $\textcolor{Goldenrod} {organización \ interna \ de \ los \ datos}$ en la computadora (que representan las $\textcolor{RedOrange} {estructuras \ de \ datos}$) y las $\textcolor{WildStrawberry} {estructuras \ de \ control}$, forman los componentes esenciales de un programa, permitiendo su diseño claro, estructurado y mantenible.

![[EjemploOperacionesElementales.png]]
*Figura: Ejemplo de todo lo mencionado en esta guía, desde declaraciones de variables, Lectura de entrada, Operaciones elementales matemáticas y finalmente Escritura de datos, salida*
![[OperacionesPrimitivasResultadoEjemplo.png]]
*Figura: Resultado del código*

---
#### Vease también o relacionado

#### Referencias