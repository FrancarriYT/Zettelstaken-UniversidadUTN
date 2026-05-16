Etiquetas: 

**Algoritmos y Estructuras de Datos** es una disciplina fundamental en la formación de ingenieros, ya que se centra en la **creación de instrucciones para resolver problemas** y la **organización eficiente de la información** para su procesamiento computacional. Su objetivo es proporcionar las herramientas para comunicar secuencias de acciones a una computadora, manejar datos y controlar el flujo de ejecución de programas de manera coherente y eficaz.

---

## Unidad 1: Introducción General y Proceso de Programación
- **Concepto clave**: Esta unidad introduce la naturaleza de un programa y el proceso sistemático para su desarrollo, desde la concepción del problema hasta su mantenimiento.
- Enlace: [[Introducción General al Proceso de Programación]]
- Temario:
    - **Programa**: Es un conjunto de instrucciones diseñado para realizar una actividad o resolver un problema. Implica ejecutar una serie de acciones sobre datos específicos. Se compone de **estructuras de datos**, **operaciones primitivas elementales** y **estructuras de control**.
    - **Lenguaje de Programación**: Es el medio mediante el cual se comunica a la computadora la secuencia de instrucciones que debe ejecutar. Todo lenguaje debe manejar los elementos de un programa: estructuras de datos, operaciones primitivas elementales y estructuras de control.
    - **Características de un Lenguaje de Programación**: Todo lenguaje está compuesto por un **alfabeto** (conjunto de caracteres), un **vocabulario** (palabras válidas o reservadas, como `if`, `then`, `else`, `do`, `for`, `while` en Java) y una **gramática o sintaxis** (conjunto de reglas para construir las instrucciones).
    - **Proceso de Programación**: Implica una serie de pasos secuenciales y cronológicos que van desde la detección del problema hasta la implantación de la solución.
        1.  **Paso 1: Definición del Problema**: Consiste en identificar el problema y establecer sus límites. Se realizan preguntas al usuario para acotar el alcance y determinar las condiciones del contexto.
        2.  **Paso 2: Análisis del Problema**: Se busca entender el problema en detalle, identificando los **datos de entrada** disponibles, el **proceso** necesario y la **información resultante (salidas)**. También se determina el **procesador** que ejecuta la tarea.
        3.  **Paso 3: Diseño del Programa**: Se diseña la lógica para solucionar el problema. Esto incluye la elaboración del **algoritmo**, que es una secuencia ordenada y cronológica de pasos que llevan a la solución. Los algoritmos deben ser **simples, precisos, ordenados y tener principio y fin**. La **prueba de escritorio** es parte de esta fase, simulando el funcionamiento del algoritmo con datos propios para validar su operación correcta.
        4.  **Paso 4: Codificación del Programa**: Se traduce el algoritmo al lenguaje de programación elegido. El programa codificado debe ser editado, compilado, probado y depurado para que la computadora pueda entenderlo y ejecutarlo. Un compilador es un traductor del lenguaje de programación a lenguaje de máquina o código objeto.
        5.  **Paso 5: Implantación del Programa**: Una vez que el programa es correcto, se instala y se pone en funcionamiento, entrando en operación o producción.
        6.  **Paso 6: Mantenimiento del Programa**: El programa instalado debe ser supervisado continuamente para detectar posibles cambios o ajustes necesarios, o para adecuaciones de datos o procesos.
    - **Técnicas de Diseño de Programas**: Incluyen **Diagrama de Flujos u Organigrama** (técnica gráfica para expresar el orden de las instrucciones) y **Pseudocódigo** (emplea palabras clave en castellano para indicar operaciones).
    - **Estructura General de un Programa (en Pseudocódigo)**: Se busca que la escritura sea clara y estructurada. Un programa típico incluye `PROGRAMA nombredelprograma`, la sección `VAR` para la declaración de variables, `INICIO` para el cuerpo principal de acciones y `FINPROGRAMA`. Las palabras como `PROGRAMA`, `VAR`, `INICIO`, `FINPROGRAMA` son **palabras reservadas**. Se recomienda el uso de **comentarios** (indicados con `//`) para darle claridad y organización al código.

---

## Unidad 2: Tipos de Datos, Operaciones y Expresiones
- **Concepto clave**: Esta unidad aborda cómo se representan los objetos con los que opera una computadora y las acciones básicas que se pueden realizar con ellos.
- Enlace: [[Tipos de Datos, Operaciones y Expresiones]]
- Temario:
    - **Dato**: Representación de los objetos con los que opera una computadora.
    - **Estructuras de Datos**: Representación interna de datos en la computadora, que pueden manejarse como variables o constantes.
    - **Tipos de Datos Simples**:
        - **Numérico**:
            - **Entero**: Números sin componentes decimales, pueden ser positivos o negativos (ej. 450; -325).
            - **Real**: Números que contienen una parte decimal (incluyen el punto decimal), pueden ser positivos o negativos (ej. 465.25; -24.5).
        - **Cadena de Caracteres (CADENA)**: Compuesto por una serie de caracteres alfabéticos, numéricos y especiales, delimitados por comillas (ej. "Universidad Tecnológica Nacional", "Rodríguez 273 – Ciudad"). Sirven para representar nombres, descripciones, direcciones.
        - **Carácter (CAR)**: Un solo carácter, puede ser cualquier carácter del código ASCII (ej. "A", "#").
        - **Lógico (LOGICO)**: Compuesto por los valores lógicos **Verdadero** (V) o **Falso** (F). Generalmente se utiliza para manejar estructuras lógicas de control.
    - **Variables**: Valores que pueden cambiar a lo largo del programa. Tienen un **nombre** (identificador), un **contenido** (valor actual) y un **tipo de dato** que especifica qué tipo de información almacena. Las reglas para los nombres de variables incluyen usar combinaciones de letras (mayúsculas/minúsculas), dígitos y guiones bajos, siempre iniciando con una letra, y no deben ser palabras reservadas.
    - **Constantes**: Valores específicos que no varían durante la ejecución del algoritmo (ej. 34, “Mes”, “52”). Se declaran con el formato `CONST NOMCONSTANTE = Valor`.
    - **Operaciones Primitivas Elementales**: Acciones básicas que la computadora puede ejecutar.
        - **Declaraciones**: Acción no ejecutable donde se definen todas las variables, constantes y tipos de datos a utilizar.
        - **Lectura de Datos (Entrada)**: Permite leer valores desde un periférico de entrada (ej. teclado) y asignarlos a variables. Se conocen como operaciones de lectura (ej. `Leer (lista variables entrada)`).
        - **Operaciones Aritméticas Fundamentales**: Transforman datos para convertirlos en información. Se forman expresiones aritméticas para realizar cálculos. El formato general es `variable = expresión`.
        - **Escritura de Datos (Salida)**: Permite mostrar valores en un periférico de salida (ej. pantalla, impresora). Se conocen como operaciones de escritura (ej. `Escribir (lista variables/constantes/expresiones)`).
    - **Expresiones**: Combinaciones válidas de operandos (constantes, variables), operadores, paréntesis y nombres de funciones especiales. Cuando las variables toman valor, se puede obtener el resultado de la expresión.
        - **Tipos de Expresiones**: Aritméticas, Lógicas, De Relación, De Carácter.
    - **Operadores**:
        - **Aritméticos**: Suma (`+`), Resta (`-`), Multiplicación (`*`), División (`/`), Exponenciación (`^`).
        - **De Concatenación**: El operador `+` se usa para unir cadenas (se distingue de la suma por los operandos).
        - **Lógicos**: Conjunción `[AND]` o `[Y]`, Disyunción `[OR]` o `[O]`, Negación `[NO]`. Permiten formular condiciones complejas a partir de simples.
        - **De Relación**: Igual (`=`), Mayor (`>`), Menor (`<`), Mayor o Igual (`>=`), Menor o Igual (`<=`), Distinto (`<>`).
    - **Prioridades**: Las operaciones tienen un orden de precedencia: `^` (1), `*`, `/` (2), `+`, `-` (3), `<, >, <=, >=, =` (4), `[NO]` (5), `[Y]` (6), `[O]` (7). Los paréntesis tienen la prioridad más alta (`0`), resolviéndose de adentro hacia afuera.

---

## Unidad 3: Estructuras de Control de Flujo
- **Concepto clave**: Esta unidad enseña a dirigir la secuencia de ejecución de las instrucciones de un programa mediante diferentes estructuras.
- Enlace: [[Estructuras de Control de Flujo]]
- Contenido:
    - **Programación Estructurada**: Conjunto de técnicas que aumentan la productividad y hacen que los programas sean más fáciles de escribir, verificar, leer y mantener. Incluye el uso de **recursos abstractos** y el **diseño descendente (top-down)**.
    - **Características de un Programa Estructurado**: Posee un solo punto de entrada y uno de salida, caminos claros desde la entrada hasta la salida, y todas las instrucciones son ejecutables sin lazos infinitos.
    - **Estructuras Básicas de Control**: Un programa puede ser escrito utilizando solo tres tipos:
        - **Secuenciales**: Permiten controlar la ejecución de un conjunto de acciones en orden secuencial. Ejemplos incluyen declaraciones de variables, lectura de datos, escritura y cálculo de expresiones.
        - **Selectivas (Selección)**: Permiten controlar la ejecución de acciones que requieren de condiciones. Evalúan una condición y, en función del resultado, realizan una acción u otra.
            - **Selección Simple (`SI ENTONCES`)**: Ejecuta una acción solo si la condición es verdadera. Si es falsa, no ejecuta ninguna acción.
            - **Selección Doble (`SI ENTONCES SINO`)**: Permite elegir entre dos opciones en función del cumplimiento de una condición. Se ejecuta una rama o la otra, nunca ambas.
            - **Selección Múltiple (`SEGÚN CASO`)**: Permite seguir más de dos caminos posibles, evaluando una expresión que puede tomar `n` valores distintos.
            - **Alternativas Anidadas (Selección Anidada)**: Se presenta cuando una selección está dentro de otra, y así sucesivamente, permitiendo decisiones secuenciales.
        - **Repetitivas (Ciclos o Bucles)**: Repiten una secuencia de instrucciones un número determinado de veces. A la repetición se le llama **iteración**.
            - **`REPETIR - HASTA QUE`**: Ejecuta las acciones al menos una vez (ciclo 1-X). La condición se evalúa al final y la salida del bucle ocurre cuando la condición es **Verdadera**.
            - **`MIENTRAS - HACER`**: Primero analiza la condición. Si es **Verdadera**, ejecuta las acciones. Si es **Falsa**, sale del bucle (ciclo 0-X). Puede que las acciones no se ejecuten ninguna vez.
            - **`VARIAR - DESDE - HASTA - PASO`**: Permite un ciclo con un número **exacto** de iteraciones, controlado por una variable (contador) que se incrementa o decrementa en cada paso.
            - **`ITERAR - SALIR SI`**: Es una combinación de `REPETIR` y `MIENTRAS`. Ejecuta acciones, luego evalúa una condición; si la condición es **Falsa**, ejecuta acciones alternativas antes de repetir el primer bloque. La salida ocurre cuando la condición es **Verdadera**.
- **Puesta a Punto y Pruebas de Programas**: Consiste en localizar, verificar y corregir errores. Una prueba exitosa detecta errores.
    - **Errores Típicos**:
        - **De sintaxis**: Originados en la compilación/interpretación debido a la sintaxis del lenguaje.
        - **De lógica**: Pueden detener la ejecución o producir resultados erróneos, incluso si la sintaxis es correcta.
    - **Prueba de Programa**: Se realizan pruebas con conjuntos de datos de muestra, cuya solución es conocida y correcta. La **traza** indica la secuencia de ejecución de las instrucciones y los estados de las variables en una tabla.
    - **Validación de Datos**: Asegurar que todos los datos de entrada sean correctos y estén dentro del rango válido.

---

## Unidad 4: Subprogramas y Recursividad
- **Concepto clave**: Esta unidad profundiza en la modularización de programas y la resolución de problemas mediante la auto-referencia.
- Enlace: [[Subprogramas y Recursividad]]
- Contenido:
    - **Programación Modular**: Se divide el programa en módulos (partes independientes), cada uno ejecutando una única tarea. Existe un programa principal que controla y transfiere el control a los submódulos. Se conoce como el método "divide y vencerás".
    - **Subprogramas**: Bloques de código con nombre que ejecutan una tarea específica. Ofrecen ventajas como menor escritura, mayor claridad, modularidad, reutilización de código y mejor distribución de tareas.
        - **Tipos de Subprogramas**:
            - **Procedimiento**: Realiza una serie de acciones y puede modificar sus parámetros, pero no devuelve un único valor directamente como resultado de la llamada.
            - **Función**: Calcula y devuelve un único valor. Las funciones pueden ser utilizadas directamente en expresiones.
        - **Parámetros**: Valores o variables que un subprograma necesita para realizar su tarea.
            - **Parámetros Formales**: Nombres de las variables que se usan en la definición del subprograma para recibir los valores.
            - **Parámetros Reales (Argumentos)**: Los valores o expresiones que se pasan al subprograma cuando se le invoca. Un parámetro real puede ser una constante, una variable o una expresión.
        - **Pasaje de Parámetros**:
            - **Por Valor (o Por Protegido)**: Se comunica una copia de la variable, por lo que cualquier modificación en el subprograma no afecta la variable original. Si un parámetro formal se define por valor, el parámetro real puede ser una constante, variable o expresión.
            - **Por Referencia (o Por Ref.)**: Se comunica la dirección de memoria de la variable original. Esto permite que el subprograma modifique directamente el valor de la variable original. Si un parámetro formal se define por referencia, el parámetro real debe ser una variable.
    - **Variables Globales y Locales**:
        - **Globales**: Se declaran y definen en el programa principal y su alcance es amplio, influenciando a todos los subprogramas.
        - **Locales**: Se declaran y definen dentro de un subprograma, con un alcance limitado solo a ese subprograma. Desaparecen cuando el control regresa al programa principal.
    - **Recursividad**: Es una técnica de programación donde un subprograma se llama a sí mismo para resolver un problema.
        - **Naturaleza Recursiva**: Para que un problema sea resoluble recursivamente, debe poder expresarse en términos de una versión más pequeña de sí mismo.
        - **Relación de Recurrencia**: Describe cómo se resuelve el problema en función de versiones más simples de sí mismo.
        - **Caso(s) Base(s)**: Son las condiciones de salida, donde la recursión termina y se proporciona una solución directa sin más llamadas recursivas, evitando lazos infinitos.

---

## Unidad 5 y 6: Estructuras de Datos Estáticas (Arreglos y Registros)
- **Concepto clave**: Estas unidades se enfocan en la organización de colecciones de datos con un tamaño predefinido, permitiendo un acceso estructurado a la información.
- Contenido:
    - **Estructuras de Datos Estáticas**: Su tamaño se define antes de que se ejecute el programa (ej. arreglos).
    - **Arreglos (Arrays)**:
        - Son tipos de datos formados por un conjunto de elementos de un **mismo tipo de datos**.
        - Pueden ser manejados como variables o como constantes.
        - **[[Arreglos Unidimensionales (Vectores)]]**: Formados por una única dimensión de elementos del mismo tipo de dato. Se declaran especificando un nombre, un tamaño y el tipo de dato de los elementos (ej. `VAR nomVector: MATRIZ[tamaño] DE TIPO_DATO`). Para acceder a un elemento se usa un **índice o subíndice** (ej. `vector[posicion]`).
        - **[[Arreglos Bidimensionales (Matrices)]]**: Formados por un conjunto de elementos del mismo tipo de dato, organizados en filas y columnas. Se declaran con dos dimensiones (ej. `MATRIZ[FILAS][COLUMNAS] DE ENTERO`).
        - **[[Arreglos Tridimensionales]]**: Estructuras con tres dimensiones (filas, columnas, planos).
        - **Operaciones Comunes**: Asignación, lectura/escritura, recorrido (acceso secuencial), ordenamiento (ej. [[Ordenamiento por selección]], [[Ordenamiento burbuja]]), búsqueda (lineal o secuencial, binaria).
    - **Registros**:
        - Es una estructura de datos que permite almacenar un número determinado de valores de **diferente tipo de dato**.
        - Los componentes de un registro se denominan **campos**, y cada uno tiene un nombre y tipo propio.
        - Son útiles para representar objetos con características heterogéneas, donde los elementos no pueden formar un arreglo (ej. un empleado con tarea, número de empleado y sueldo).
        - **Declaración de Registros**: Se definen con la palabra clave `REGISTRO` y se listan sus campos y tipos de datos (ej. `TIPO regempleado = REGISTRO tarea: CADENA numEmpl: ENTERO sueldo: REAL FINREGISTRO`).
        - **Acceso a Campos**: Para referenciar un campo, se cita el nombre de la variable del registro y el del campo, separados por un **punto (`.`)** (ej. `empleados[I].codigo`). Los registros pueden incluir arreglos o anidar otros registros.

---

## Unidad 8: Estructuras de Datos Dinámicas Lineales y No Lineales
- **Concepto clave**: Esta unidad explora estructuras cuyo tamaño puede variar durante la ejecución del programa, adaptándose a las necesidades de almacenamiento.
- Contenido:
    - **Estructuras Dinámicas**: No tienen una limitación de tamaño predefinida y su tamaño puede crecer o encogerse en tiempo de ejecución. Pueden implementarse mediante punteros o arreglos.
    - **Estructuras Dinámicas Lineales**: Los elementos están dispuestos de forma que, generalmente, es necesario moverse a través de ellas una posición a la vez.
        - **[[Pilas (Stacks)]]**: Estructura lineal donde la inserción (apilar) y eliminación (desapilar) de elementos se hacen por un **solo extremo**, llamado **cima o tope**. Sigue el modelo **LIFO** (Last In, First Out - último en entrar, primero en salir).
        - **[[Colas (Queues)]]**: Estructura lineal donde la inserción (encolar) se realiza por el **final** de la lista y la eliminación (desencolar) se hace por el **principio**. Sigue el modelo **FIFO** (First In, First Out - primero en entrar, primero en salir).
        - **[[Listas Contiguas]]**: Estructuras lineales cuyos elementos están en un orden determinado y se almacenan en posiciones de memoria consecutivas. Insertar o eliminar elementos (salvo en los extremos) requiere la traslación de otros elementos.
        - **[[Listas Enlazadas]]**: Permiten almacenar elementos en posiciones de memoria **no consecutivas**. Cada elemento contiene la posición o dirección del siguiente elemento de la lista.
            - **Simplemente Enlazadas**: Cada elemento solo tiene un puntero al siguiente.
            - **Doblemente Enlazadas**: Cada elemento contiene dos punteros, uno al sucesor y otro al predecesor, permitiendo avanzar o retroceder en la lista.
            - **Tipos de Enlaces**: **Implícitos** (dados por el número de subíndice en arreglos) y **Explícitos** (donde un elemento indica la posición relacionada en otro arreglo).
    - **Estructuras de Datos No Lineales**: Cada elemento puede tener diferentes "siguientes" elementos.
        - **[[Árboles]]**: Estructuras de datos muy utilizadas para representar información homogénea organizada con una relación jerárquica (ej. árboles genealógicos, organigramas). Cada elemento se llama **nodo**. Existe un **nodo raíz** (especial) y **nodos terminales u hoja** (sin ramificaciones). Un nodo apunta a uno o más nodos, y es apuntado por solo uno. Los **árboles binarios** son de grado 2, con dos hijos (subárbol izquierdo y derecho).
        - **[[Grafos]]**: Se obtienen al eliminar la restricción de que un nodo solo puede ser apuntado por un único nodo (ej. redes de caminos, enlaces aéreos). Un **ciclo** es una trayectoria que inicia y finaliza en el mismo nodo, sin aristas repetidas.

---

## Otros Conceptos Importantes

- **[[Complejidad Computacional]]**: Es la parte de la teoría de la computación que estudia los **recursos** (principalmente **tiempo de cómputo** y **espacio de memoria**) requeridos para resolver un problema durante su cálculo. Un cálculo difícil requerirá más recursos.
    - **Clasificación de Problemas**: Se dividen en problemas con solución y problemas sin solución. Los problemas solucionables pueden requerir una gran cantidad de recursos.
    - **Orden de Complejidad**: La eficiencia de un algoritmo se expresa como una función del tamaño del problema. Un algoritmo más eficiente es el más rápido o el que ocupa menos memoria. Los problemas con orden de complejidad lineal se resuelven en un tiempo directamente relacionado con su tamaño.
    - **Medición**: En lugar de calcular el tiempo exacto, se calcula la **cantidad de operaciones** en función del tamaño de la entrada.
    - **Análisis de Algoritmos**: Se suele hablar de dos tipos:
        - **Análisis del peor caso**: Calcula la función de crecimiento asumiendo la peor de todas las entradas posibles. Es el más fácil de razonar para el costo computacional.
        - **Análisis del caso promedio**: Es el promedio de cuánto tardaría el algoritmo para cada una de las entradas posibles.
    - **Costo Computacional**: Para analizarlo, se siguen tres pasos: 1. Suponer el peor de los casos, 2. Asignar un costo a cada operación o línea de código, 3. Ver cuántas veces será ejecutada cada línea de código.
    - **[[Tesis de Church-Turing]]**: Afirma que si una Máquina de Turing no puede resolver un problema, ninguna otra computadora podrá hacerlo, lo que implica que las limitaciones son inherentes a los procesos computacionales y no a la tecnología.

- **[[Herramientas de Desarrollo]]**:
    - **IDE (Integrated Development Environment - Entorno Integrado de Desarrollo)**: Es una herramienta que integra un editor de texto para escribir código fuente, un compilador y otras características adicionales para brindar comodidad y velocidad al programador. Un ejemplo es **[[ZinjaI]]**, un IDE de software libre para C++.
    - **[[Depuración (Debugging)]]**: Es el proceso de encontrar y corregir **errores de lógica** (no de sintaxis) en un programa. Permite observar detalladamente cómo evolucionan los datos y qué acciones se ejecutan, pausando el programa, avanzando paso a paso e inspeccionando variables.
        - **Puntos de Interrupción (Breakpoints)**: Puntos en el código donde el depurador debe detener el programa, usualmente indicados con un círculo rojo. Pueden tener una condición asociada para detenerse solo si se cumple.
        - **Inspección de Variables**: Permite ver el contenido de las variables durante la ejecución. Se puede hacer colocando el puntero del ratón sobre la variable o agregándola al "Panel de Inspecciones".
        - **Control de Ejecución en Depuración**:
            - **`F5`**: Iniciar depuración o continuar la ejecución.
            - **`F7` (Step Over)**: Avanza a la siguiente línea dentro del ámbito actual, ejecutando llamadas a funciones en un solo paso.
            - **`F6` (Step In)**: Permite "meterse" dentro de una función para depurar su código interno.
            - **`Shift+F6` (Step Out)**: Permite continuar la ejecución hasta salir del ámbito actual (finalizar la función).
            - **`Shift+F5`**: Detiene definitivamente el programa sin finalizar la ejecución.
        - **Traza o Prueba de Escritorio**: Simulación manual del algoritmo para verificar su funcionamiento paso a paso con datos de ejemplo y comparar los resultados esperados con los obtenidos.

- **[[Algoritmos de Ordenamiento]]**: Permiten organizar una cantidad determinada de números almacenados en un vector o matriz.
    - **[[Algoritmos Iterativos]]**: Son métodos simples de entender y programar, basados en ciclos y sentencias. Ejemplos: [[Método de la Burbuja]] (simple, mejorada, optimizada), [[Ordenamiento por Inserción]], [[Ordenamiento por Selección]], [[Método Shellsort]].
    - **[[Algoritmos Recursivos]]**: Más complejos, rápidos y efectivos. Generalmente utilizan la técnica "Divide y Vencerás" mediante llamadas recursivas a sí mismos. Ejemplos: [[Ordenamiento por Mezclas (Mergesort)]], [[Método Rápido (Quicksort)]].
    - **Comparación de Complejidad**: Los algoritmos tienen operaciones mínimas y máximas. El **Quicksort** es considerado uno de los más eficientes, especialmente en el caso promedio (`Ω(n log n)`), mientras que el método de la burbuja es uno de los más lentos (`Ω(n²)`), especialmente para grandes conjuntos de datos.

---

## Bibliografía de Referencia
Las siguientes son referencias académicas fundamentales utilizadas como base para los conceptos de esta materia, extraídas de los materiales del curso:
- **[[Brookshear, J. Glean. Teoría de la computación. 1993]]**.
- **[[Cortéz, Augusto. Teoría de la Complejidad Computacional y Teoría de la Computabilidad. 2004]]**.
- **[[Grimaldi, Ralph. Matemática discreta y combinatoria. 1997]]**.
- **[[Hopcroft, Jhon; Ullman, Jeffrey. Introducción a la teoría de autómatas. 1993]]**.
- **[[Peña Mari, Ricardo. Diseño de programas. Formalismo y abstracción. 1998]]**.
- **[[Weiss, Mark Allen. Estructura de datos y algoritmos. 1995]]**.