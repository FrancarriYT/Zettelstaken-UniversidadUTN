### Arquitectura de Computadoras

**Arquitectura de Computadoras** es una disciplina fundamental que se enfoca en el **diseño y la organización fundamental de los componentes de una computadora**, así como en la interacción entre ellos para lograr un procesamiento eficiente de la información. Su estudio permite comprender cómo el hardware y el software trabajan en conjunto para ejecutar tareas y resolver problemas complejos. A diferencia de los algoritmos que se centran en la secuencia de instrucciones para resolver problemas, la Arquitectura se adentra en la **estructura física y funcional de la máquina** que ejecuta esas instrucciones, y cómo se organiza la información dentro de ella.

---

## Unidad 1: Introducción a la Arquitectura de Computadoras

- **Concepto clave**: Esta unidad introduce la definición fundamental de una computadora a través de la Arquitectura de von Neumann, detallando sus componentes esenciales, su funcionamiento dinámico y las características de las máquinas digitales que la implementan. Se establece la base para entender cómo se organizan y procesan los datos e instrucciones a nivel de hardware y software [Guia didactica_tema_4, 262].

- Enlace: Introducción a la Arquitectura de Computadoras

- Temario:
    - **Definición de Computadora y Arquitectura de von Neumann**:
        - La estructura básica de una computadora, según John von Neumann (1903-1957), se compone de **cinco elementos principales** que cooperan fuertemente [Guia didactica_tema_4, 262]:
            1.  **La Unidad de Proceso Central (CPU)**: Considerada el "cerebro" o procesador. Incluye **varios registros** para almacenar temporalmente información (datos, direcciones, instrucciones), una **Unidad Aritmética y Lógica (ALU)** para operaciones lógico-aritméticas, y una **Unidad de Control (UC)** que coordina todo el sistema generando señales de control [Guia didactica_tema_4, 265, 698].
            2.  **La Unidad de Memoria (UM)**: Su función es **almacenar programas y datos**. Principalmente es una **memoria RAM** (Random Access Memory) de lectura/escritura, aunque puede contener una porción ROM (Read-Only Memory) para programas o datos permanentes. El acceso a la memoria se realiza solo a una porción de información llamada "palabra" [1, Guia didactica_tema_4, 263]. La UM posee un **Registro Buffer de Memoria (MBR)** para los datos (16 bits) y un **Registro de Direcciones de Memoria (MAR)** para las direcciones (12 bits) [Presentación9, 635].
            3.  **La Unidad de Entrada/Salida (UE/S)**: Se encarga de **interconectar la computadora con dispositivos externos** (periféricos) accesibles al usuario, como teclados, monitores o impresoras, permitiendo el ingreso o extracción de información [Guia didactica_tema_4, 263]. Las UE/S cuentan con **interfaces** (para adaptación de niveles eléctricos) y **controladores** (sistemas digitales para periféricos específicos) [Guia didactica_tema_4, 263, Guia didactica_tema_7, 435, 444].
            4.  **La Unidad de Buses (UB)**: Su función es **transportar información entre las unidades del sistema**. Se clasifican por el tipo de información que transportan: **Bus de Datos** (operandos o instrucciones), **Bus de Direcciones** (direcciones) y **Bus de Control** (señales de control) [Guia didactica_tema_4, 301, Presentación9, 639].
            5.  **El Programa Almacenado (PA)**: Es un **conjunto ordenado de instrucciones** almacenadas correlativamente en la Unidad de Memoria. Los programas tienen un comienzo y un fin, y sus instrucciones son propias de cada máquina, conocidas como "Set de Instrucciones" (ISA) [Guia didactica_tema_4, 264]. Los primeros cuatro elementos se refieren comúnmente al **hardware** y el quinto al **software**.
    - **Dinámica de von Neumann (El Ciclo de Máquina)**:
        - El funcionamiento de la computadora implica que las **instrucciones del programa se buscan y ejecutan secuencialmente** por la CPU hasta que el programa finaliza. Este proceso fundamental se denomina "ciclo de máquina" [Guia didactica_tema_4, 275].
        - El ciclo de máquina básico se compone de dos partes principales:
            1.  **Ciclo de Búsqueda (Fetch)**: La instrucción almacenada en la memoria, cuya dirección es apuntada por el Contador de Programa (PC), se localiza en la memoria y se copia en el Registro de Instrucciones (IR). Inmediatamente después, el número almacenado en el PC se incrementa en uno, para que apunte a la próxima instrucción a buscar [Guia didactica_tema_4, 276, Presentación9, 638, 639, 640].
            2.  **Ciclo de Ejecución (Execute)**: Una vez completado el ciclo de búsqueda, la instrucción que está en el IR se analiza, decodifica y ejecuta. Si la instrucción actual requiere acceder a la memoria para obtener un dato u operando, o para guardar un resultado, entonces se inicia el Ciclo de Ejecución para realizar este acceso y completar la instrucción [Guia didactica_tema_4, 277, Presentación9, 638].
    - **Máquinas Síncronas vs. Asíncronas**:
        - Las máquinas **síncronas** tienen Unidades de Control Síncronas, que emiten pulsos en periodos de tiempos fijos (frecuencia de reloj), y en cada pulso se realizan una o más tareas, manteniendo las tareas de cada dispositivo en orden y secuencia con hardware sencillo [Guia didactica_tema_4, 278, 279]. La desventaja es que ninguna tarea puede realizarse en menos tiempo que la duración de un ciclo de reloj [Guia didactica_tema_4, 279].
        - Las máquinas **asíncronas** (no cubiertas en detalle en las fuentes proporcionadas para la Unidad 1, pero mencionadas en el contexto de sistemas secuenciales generales [Guia didactica_tema_2, 197]) en teoría son más rápidas, pero su complejidad de hardware para detectar la finalización de acciones no justifica la ganancia de tiempo.
    - **La Máquina Elemental (BLUE) como modelo didáctico**:
        - Para estudiar la arquitectura de una computadora, se utiliza un modelo simplificado conocido como la "Máquina Elemental" o BLUE (Binary Load Up Equipment) [Presentacion de la Maquina Elemental, 450].
        - Sus características principales incluyen:
            - **Arquitectura de von Neumann** [Presentacion de la Maquina Elemental, 450].
            - Es una **Máquina Digital Binaria Automática Síncrona** [Guia didactica_tema_4, 265].
            - Utiliza **aritmética en complemento a 2** y sus datos son de 16 bits (15 bits de mantisa y un bit de signo) [Guia didactica_tema_4, 265].
            - Su memoria es de **4K x 16 bits** (4096 posiciones de memoria de 16 bits cada una) [Guia didactica_tema_4, 265].
            - Emplea **instrucciones de formato fijo de 16 bits**, con un campo de código de operación de 4 bits y un campo de dirección de 12 bits. Esto permite hasta **16 instrucciones distintas** [Guia didactica_tema_4, 270, Presentación9, 637].
            - Usa un **Bus común de 16 bits multiplexado** (para datos y direcciones) [Guia didactica_tema_4, 301, Presentación9, 636].
            - La **ALU** puede realizar operaciones sobre 1 o 2 operandos, incluyendo Suma, AND, OR, XOR, RAL (Rotación A la Izquierda), y NOT [Guia didactica_tema_4, 266, 303, Presentación9, 646, 721].
            - Capacidad para conectar más de 64 periféricos [Presentación9, 637].
            - Incluye una **consola externa** con llaves, pulsadores y luces para la interacción con el operador [Guia didactica_tema_4, 267, Presentación9, 635, 636].

---

## Unidad 2: Representación Numérica y Codificación

- **Concepto clave**: Esta unidad aborda cómo la información numérica y alfanumérica se representa y organiza dentro de los sistemas digitales, incluyendo los fundamentos de los sistemas de numeración, la justificación del sistema binario y las diversas técnicas de codificación y detección/corrección de errores.

- Enlace: Representación Numérica y Codificación

- Temario:
    - **Sistemas de Numeración**:
        - Un Sistema de Numeración es un conjunto de reglas y convenios que permiten la representación de todos los números mediante signos o palabras [Guia didactica_tema_1, 92].
        - Se distinguen sistemas como el Romano (por suma/diferencia de símbolos) y el Decimal (posicional), siendo este último el de interés matemático [Guia didactica_tema_1, 92, 93].
        - En sistemas posicionales, un número se expresa como un polinomio, donde el valor de cada dígito depende de su posición y de la base [Guia didactica_tema_1, 94, 95].
    - **Confiabilidad y Costo del Sistema Binario**:
        - Un sistema físico es más Confiabilidad de Sistemas Físicos cuanto más independiente es su funcionamiento de factores como temperatura, envejecimiento y dispersión de componentes [Guia didactica_tema_1, 97, 99].
        - Los componentes electrónicos (transistores, diodos) son afectados por estos factores [Guia didactica_tema_1, 97].
        - El sistema binario (prendido/apagado) es más **confiable** que sistemas con múltiples estados (ej. 10 intensidades de luz) [Guia didactica_tema_1, 98, 99, 100].
        - El Costo de Sistemas Digitales es proporcional a la base del sistema y a la cantidad de cifras, siendo la **base óptima** (desde el punto de vista del costo) entre 2 y 3, lo que refuerza el uso del sistema binario en sistemas digitales [Guia didactica_tema_1, 100, 101, 102, 103, 164].
    - **Conversión entre Bases**:
        - Existen procedimientos generales para convertir números entre distintas bases, tanto para la parte entera como para la parte fraccionaria [Guia didactica_tema_1, 104, 105, 106].
    - **Representación de Números Negativos en Binario**:
        - Los números negativos pueden representarse de distintas formas: Valor Absoluto y Signo, Complemento a 2, Complemento a 1, y Exceso 2n-1 [Guia didactica_tema_1, 107, 108, 109].
        - El Complemento a 2 tiene la ventaja de un solo cero, simplificando la aritmética [Guia didactica_tema_1, 109, Presentación2, 535].
    - **Punto Fijo y Punto Flotante**:
        - La Notación en Punto Fijo asigna un número limitado de bits a la parte entera y fraccionaria, lo que restringe el rango de representación [Guia didactica_tema_1, 111, 112, Presentación2, 539].
        - La Notación en Punto Flotante (similar a la notación científica) divide el número en tres campos: Signo de la Mantisa, Exponente (en exceso 2n-1), y Mantisa (normalizada), permitiendo representar un amplio rango de valores [Guia didactica_tema_1, 112, 113, 114, 116, 117, Presentación2, 539].
        - Las Operaciones Aritméticas en Punto Flotante requieren igualar exponentes antes de sumar o restar mantisas, y normalizar el resultado [Guia didactica_tema_1, 115, 116, Presentación2, 548, 549].
    - **Códigos Binarios (Continuos, Cíclicos, Gray)**:
        - Un Código Binario es una representación biunívoca entre elementos de dos conjuntos, donde un grupo de *n* bits puede asumir 2*n* combinaciones [Guia didactica_tema_1, 118, 119, Presentación3, 550].
        - Un código es Continuo si combinaciones binarias adyacentes difieren en un solo bit [Guia didactica_tema_1, 120, Presentación3, 551].
        - Un código es Cíclico si la última combinación es adyacente a la primera [Guia didactica_tema_1, 120, Presentación3, 551].
        - El Código Gray es un ejemplo típico de código continuo y cíclico, utilizado para reducir errores en transiciones rápidas [Guia didactica_tema_1, 120, 121, Presentación3, 551, 552, 553, 554].
    - **Códigos BCD (Ponderados, No Ponderados)**:
        - El Código BCD (Binary-Coded-Decimal) permite convertir cada dígito decimal a su equivalente binario [Guia didactica_tema_1, 122].
        - Los Códigos BCD Ponderados asignan un "peso" a cada posición binaria, de modo que la suma algebraica de los pesos de los 'unos' sea el número decimal (ej. BCD natural 8421, BCD AIKEN 2421) [Guia didactica_tema_1, 123, Presentación3, 557, 558].
        - Los Códigos BCD Libres o no Ponderados tienen correspondencia arbitraria, sin "pesos" (ej. BCD Exceso 3) [Guia didactica_tema_1, 123, Presentación3, 558].
    - **Códigos Alfanuméricos (ASCII)**:
        - Los Códigos Alfanuméricos permiten representar números, letras y símbolos especiales en formato binario [Guia didactica_tema_1, 124, 125, Presentación3, 554].
        - El Código ASCII (American Standard Code for Information Interchange) es un estándar ampliamente usado, incluyendo una versión estándar de 7 bits y una extendida de 8 bits [Guia didactica_tema_1, 125, 126, 127, Presentación3, 555, 556].
    - **Códigos Detectores y Correctores de Error**:
        - Los Códigos Detectores de Error permiten identificar alteraciones en los datos causadas por fallas físicas [Guia didactica_tema_1, 129, 130, 559, 560, 561].
        - La Distancia Mínima (Dm) de un código es el menor número de bits que deben cambiarse para pasar de una combinación válida a otra [Guia didactica_tema_1, 131]. Para detectar *E* errores, Dm debe ser *E+1* [Guia didactica_tema_1, 134, 135, Presentación3, 561].
        - Los Códigos con Paridad (par o impar) agregan un bit de paridad para lograr Dm = 2, permitiendo detectar errores de 1 bit [Guia didactica_tema_1, 135, 136, 137, 138, Presentación3, 562, 563, 564].
        - Los Códigos Correctores de Error no solo detectan errores, sino que también identifican su posición para corregirlos. Requieren Dm > 2 [Guia didactica_tema_1, 139, 140, Presentación3, 566, 567, 568, 569, 570, 571, 572].
        - El Código de Hamming es un ejemplo de código corrector de 1 bit, que añade bits de control para localizar errores [Guia didactica_tema_1, 141, 142, 143, 144, Presentación3, 567, 568, 569, 570, 571, 572, 573, 574].
        - Otros métodos incluyen Verificación de Redundancia Longitudinal (LRC) y Códigos Bidimensionales o Códigos Multidimensionales [Guia didactica_tema_1, 145, 146, 147, 148, 149].
    - **Encriptación o Cifrado**:
        - La Encriptación o Cifrado protege la información transformando el Texto Plano en Texto Cifrado mediante un Algoritmo de Cifrado y una Clave de Cifrado [Guia didactica_tema_1, 150, 151, Presentación3, 574, 575, 576, 577].
        - Las técnicas principales son la Sustitución (reemplazo de caracteres) y la Permutación (reorganización de caracteres) [Guia didactica_tema_1, 152, 153].
    - **Códigos de Barras**:
        - Los Códigos de Barras son representaciones visuales de datos que pueden ser leídas automáticamente por scanners, ofreciendo bajo costo, baja tasa de error y eficiencia en la recolección de datos [Guia didactica_tema_1, 157, 158, 159].
        - Se definen por características como Densidad, WNR (Wide to Narrow Ratio), y Quiet Zone [Guia didactica_tema_1, 160, 161].
        - Existen diversas Simbologías de Códigos de Barras (numéricas, alfanuméricas, de longitud fija/variable, discretas/continuas, con/sin autoverificación) [Guia didactica_tema_1, 161, 162].

---

## Unidad 3: Circuitos Digitales

- **Concepto clave**: Esta unidad profundiza en los fundamentos de los sistemas digitales, desde la lógica booleana y la minimización de funciones, hasta la implementación con compuertas lógicas y el diseño de circuitos combinacionales y secuenciales, que son los bloques constructivos de una computadora.

- Enlace: Circuitos Digitales

- Temario:
    - **Álgebra de Boole: Postulados y Teoremas**:
        - El Álgebra de Boole es un conjunto de elementos binarios (0 y 1) relacionados por operaciones lógicas como producto (AND) y suma (OR) [Guia didactica_tema_2, 165].
        - Se basa en postulados como la identidad, conmutatividad, distributividad y complementación [Guia didactica_tema_2, 166].
        - Incluye teoremas importantes como la Dualidad y las Leyes de De Morgan [Guia didactica_tema_2, 166, 167].
    - **Funciones Lógicas y Tablas de Verdad**:
        - Una Función Lógica es una variable binaria que depende de otras variables binarias relacionadas por operaciones lógicas, adoptando valores 0 o 1 según las entradas [Guia didactica_tema_2, 168, 169].
        - Se pueden expresar en Forma Canónica como Sumatoria de Minterms (productos de todas las variables) o Productoria de Maxterms (sumas de todas las variables) [Guia didactica_tema_2, 172, 174, Unidad Tematica 2 070920, 651, 652].
        - A cada término canónico se le puede asignar un número decimal según pesos de variables, permitiendo una Notación Compacta de las funciones [Guia didactica_tema_2, 175, 176, 177, Unidad Tematica 2 070920, 653].
    - **Minimización de Funciones Lógicas (Karnaugh)**:
        - La Minimización de Funciones Lógicas busca la expresión más simple (menor cantidad de variables y operaciones) de una función, basándose en postulados del álgebra [Guia didactica_tema_2, 179, Unidad Tematica 2 070920, 654].
        - El Método de Karnaugh es un método gráfico para la minimización, que usa tablas donde las filas y columnas siguen un código Gray [Guia didactica_tema_2, 180, 181, 579, 580, 581, 582, 583, 584, 585, 586, 587, 588, Unidad Tematica 2 070920, 655].
        - Se agrupan los 'unos' en potencias de dos (1, 2, 4, 8, etc.) adyacentes (vertical u horizontal, no diagonal), buscando la mayor cantidad de unos posible en cada grupo para simplificar la función [Guia didactica_tema_2, 181, 182, 183, 184, 588, 589, 590, 591, 592, Unidad Tematica 2 070920, 656].
    - **Compuertas Lógicas**:
        - Las Compuertas Lógicas son la base constructiva de la electrónica digital y se usan para la implementación práctica de funciones lógicas (ej. AND, OR, NOT, NAND, NOR, XOR, XNOR) [Guia didactica_tema_2, 185, 186, 187].
    - **Sistemas Digitales Combinacionales**:
        - Un Sistema Combinacional es aquel cuyas salidas dependen **únicamente de las entradas en un momento dado**, es decir, cada combinación de entradas se corresponde con una única combinación de salidas [Guia didactica_tema_2, 188, 189, Presentación6, 594, 595].
        - Su diseño implica minimizar funciones lógicas e implementarlas con compuertas [Guia didactica_tema_2, 189, 190, Presentación6, 596].
    - **Circuitos Combinacionales MSI**:
        - Los Circuitos Combinacionales MSI (Medium Scale Integration) son circuitos integrados más complejos (hasta 100 compuertas) que simplifican el diseño de funciones lógicas complejas, reduciendo la cantidad de CIs, el tiempo de diseño y las conexiones [Guia didactica_tema_2, 190, 191, Presentación6, 596, Unidad Tematica 2 070920, 659].
        - Incluyen:
            - **Codificadores**: Permiten codificar líneas de entrada (ej. binario o BCD), con o sin prioridad. Generalmente tienen una salida adicional para indicar ausencia de activación [Guia didactica_tema_2, 191, 192, Presentación6, 597, Unidad Tematica 2 070920, 658].
            - **Decodificadores**: Realizan la función opuesta a los codificadores, activando una salida cuando se inyecta la codificación correspondiente en la entrada. Son útiles para implementar funciones lógicas ya que cada salida es un minterm [Guia didactica_tema_2, 193, 194, Presentación6, 598, 599, Unidad Tematica 2 070920, 660, 661].
            - **Multiplexores (MUX)**: Disponen de múltiples líneas de entrada (canales) y una sola línea de salida, seleccionando qué entrada aparece en la salida en función de líneas de selección. También pueden usarse para implementar funciones lógicas [Guia didactica_tema_2, 194, 195, 600, 601, 602, Unidad Tematica 2 070920, 661, 662].
            - **Demultiplexores**: Cumplen la función opuesta a los multiplexores, dirigiendo una entrada a una de múltiples salidas según las líneas de selección [Presentación6, 602].
            - **Sumadores**: Circuitos que realizan la suma aritmética de números binarios. Incluyen Semisumadores (1 bit) y Sumadores Totales, pudiendo ser con acarreo anticipado para mayor velocidad [Unidad Tematica 2 070920, 663, 664].
            - **Restadores**: La resta binaria se puede realizar mediante la suma con el complemento a 2 del sustraendo [Guia didactica_tema_2, 196, Unidad Tematica 2 070920, 664].
    - **Sistemas Digitales Secuenciales**:
        - Un Sistema Secuencial es aquel cuyas salidas no solo dependen de las entradas actuales, sino también de **cómo han evolucionado estas anteriormente**, lo que implica que deben poseer Memoria Interna [Guia didactica_tema_2, 188, 197, 199, Presentación6, 595, Presentación7, 603, 604, Unidad Tematica 2 070920, 665].
        - Se basan en un sistema combinacional realimentado, donde las Variables Internas almacenan el estado previo [Guia didactica_tema_2, 197, 198, Presentación7, 605, 606, 607, 608, Unidad Tematica 2 070920, 665].
        - Pueden ser Sistemas Secuenciales Asíncronos (SSA) o Sistemas Secuenciales Síncronos (SSS), dependiendo de cómo se maneja el retardo y la sincronización (con o sin reloj) [Guia didactica_tema_2, 198, Presentación7, 606].
    - **Biestables (SR, JK, T, D)**:
        - Los Biestables (o Flip-Flops) son los secuenciales más simples, capaces de memorizar un bit, con dos estados estables. Son los circuitos base para construcciones más complejas [Guia didactica_tema_2, 203, 204, Presentación7, 604, 610, 611, Unidad Tematica 2 070920, 666].
        - Se clasifican en:
            - Biestables Asíncronos: Entradas actúan directamente sobre el biestable [Guia didactica_tema_2, 204, Presentación7, 611, Unidad Tematica 2 070920, 666].
            - Biestables Síncronos: Cuentan con una entrada de sincronismo o reloj [Guia didactica_tema_2, 205, Presentación7, 611, Unidad Tematica 2 070920, 667]. Se subdividen en:
                - Biestables Síncronos activados por nivel: Tabla de verdad válida solo en presencia de un nivel activo del reloj [Guia didactica_tema_2, 205, Presentación7, 611, Unidad Tematica 2 070920, 667].
                - Biestables Maestro-Esclavo: Dos biestables activados por nivel, la información pasa del maestro al esclavo con el flanco de bajada del reloj [Guia didactica_tema_2, 206, Presentación7, 611, Unidad Tematica 2 070920, 667, 668].
                - Biestables activados por flancos: Entradas actúan solo en presencia de un flanco (subida o bajada) del reloj [Guia didactica_tema_2, 206, 207, Presentación7, 612, Unidad Tematica 2 070920, 668].
        - Tipos específicos de Biestables: Biestable SR, Biestable JK, Biestable T, Biestable D [Guia didactica_tema_2, 208, 209, Presentación7, 618, 619, 620, 621, Unidad Tematica 2 070920, 669, 670, 671].
    - **Aplicaciones de Biestables: Registros, Contadores**:
        - **Registros**: Los biestables se usan para construir Registros, que almacenan múltiples bits de información y permiten transferencias entre ellos [Guia didactica_tema_2, 210, 211, 212, 213, Presentación7, 623, Unidad Tematica 2 070920, 671].
        - **Contadores**: Un Contador es un sistema secuencial (formado por biestables y lógica combinacional) capaz de almacenar la cantidad de impulsos recibidos. Pueden ser Contadores Asíncronos o Contadores Síncronos [Guia didactica_tema_2, 214, 215, 216, Presentación7, 623, 624, 626, 627, 628, Unidad Tematica 2 070920, 672, 673]. Tienen aplicaciones como divisores de frecuencia o generadores de direcciones [Guia didactica_tema_2, 214].
    - **Multiplicación y División Binaria**:
        - Las operaciones de Multiplicación Binaria y División Binaria implican circuitos de naturaleza combinacional y secuencial. La multiplicación es una sucesión de sumas [Guia didactica_tema_2, 217, 218, Presentación2, 537, 538, Unidad Tematica 2 070920, 673].

---

## Unidad 4: Memorias Electrónicas

- **Concepto clave**: Esta unidad explora los distintos tipos de memorias electrónicas, sus características, parámetros de rendimiento y cómo se organizan y extienden para satisfacer las necesidades de almacenamiento de una computadora, diferenciando entre memorias de acceso aleatorio y serie.

- Enlace: Memorias Electrónicas

- Temario:
    - **Visión General y Parámetros**:
        - Las Memorias Electrónicas son dispositivos de almacenamiento de datos e instrucciones [Guia didactica_tema_3, 222].
        - Parámetros generales incluyen: Unidad de Almacenamiento (bit, byte, palabra), Capacidad de Almacenamiento (Kb, Mb, Gb), Tiempo de Acceso (ta) (tiempo para leer/escribir una palabra), Tipo de Acceso (aleatorio o serie), Tiempo de Ciclo (tc) (tiempo mínimo entre accesos sucesivos), Medio Físico (electrónicas, magnéticas, ópticas), y Estabilidad (volatilidad, almacenamiento dinámico, lectura destructiva) [Guia didactica_tema_3, 224, 225, 226, 227, 228, MEMORIA ELECTRÓNICA, 1, 2, 3, Presentación8, 629, 630, 674, 675, 676, 677].
    - **Clasificación de Memorias Electrónicas**:
        - Se clasifican principalmente en Memorias de Acceso Aleatorio (RAM) (lectura/escritura, volátiles) y Memorias de Sólo Lectura (ROM) (no volátiles, escritura lenta/una vez) [Guia didactica_tema_3, 228, 229, Presentación8, 631, Unidad Tematica 3 280920, 678, 679].
    - **Memorias de Acceso Aleatorio (RAM)**:
        - Las RAM son un conjunto de posiciones (palabras) formadas por celdas (biestables asíncronos en lectura/escritura) a las que se accede directamente [Guia didactica_tema_3, 230, 231, 233, Presentación8, 631, Unidad Tematica 3 280920, 680, 681, 683].
        - Pueden organizarse en Organización 2D o Organización 3D para optimizar el direccionamiento y reducir la complejidad de los decodificadores [Guia didactica_tema_3, 231, 232, 234, Unidad Tematica 3 280920, 681, 682, 683].
    - **Memorias RAM de Lectura/Escritura Estáticas (SRAM)**:
        - Su celda básica es un biestable asíncrono con compuertas de selección y control [Guia didactica_tema_3, 233, Unidad Tematica 3 280920, 683].
        - Las Líneas de Acceso de Memoria incluyen bus de direcciones, bus de datos (bidireccional con buffers triestado), y señales de control (lectura/escritura, habilitación de chip) [Guia didactica_tema_3, 235, 236, 237, Unidad Tematica 3 280920, 684, 685, 686].
        - El Ciclo de Lectura/Escritura de una SRAM implica una temporización precisa de estas señales [Guia didactica_tema_3, 237, 238, 239, 240, 241, Unidad Tematica 3 280920, 686, 687, 688].
    - **Memorias RAM de Lectura/Escritura Dinámicas (DRAM)**:
        - Su celda básica es la capacidad parásita de un transistor MOS, requiriendo un Proceso de Refresco periódico debido a las pérdidas de carga [Guia didactica_tema_3, 242, Unidad Tematica 3 280920, 689].
        - Son más lentas que las SRAM pero con mayor densidad. Utilizan Direccionamiento Multiplexado (RAS/CAS) para reducir el bus de direcciones [Guia didactica_tema_3, 242, 243, Unidad Tematica 3 280920, 689, 690].
        - Son eficientes para accesos a direcciones consecutivas dentro de una misma fila [Guia didactica_tema_3, 244, 245, Unidad Tematica 3 280920, 691].
    - **Memorias RAM de Sólo Lectura (ROM)**:
        - Una vez programadas, solo permiten operaciones de lectura. Son no volátiles y se usan para almacenar códigos, generadores de caracteres, o funciones complejas [Guia didactica_tema_3, 245, Unidad Tematica 3 280920, 678, 679].
        - Tipos incluyen ROM (grabadas por fabricante), PROM (grabadas una vez por usuario con fusibles), EPROM (borrado con luz UV), EEPROM (borrado eléctrico posición a posición), y FLASH (borrado eléctrico de una sola vez) [Guia didactica_tema_3, 229, 246, 247, 248, Unidad Tematica 3 280920, 679, 680].
    - **Extensión de Longitud de Palabra y Capacidad**:
        - La capacidad de una memoria puede extenderse aumentando la Extensión de Longitud de Palabra (conectando CIs en paralelo para ampliar el bus de datos) o la Extensión de la Cantidad de Palabras (usando decodificadores para seleccionar CIs) [Guia didactica_tema_3, 249, 250, 251, 252, 253, Presentación8, 631, 632, 633, 634].
    - **Memorias de Acceso Serie (SAM, FIFO, LIFO, Registros de Desplazamiento)**:
        - El Tiempo de Acceso en Memorias Serie depende de la posición física de la palabra, ya que se debe pasar por todas las posiciones anteriores [Guia didactica_tema_3, 254, 255, 256, Presentación8, 630, Unidad Tematica 3 280920, 676, 678].
        - Pueden tener Organización Bit a Bit o Organización Posición a Posición [Guia didactica_tema_3, 255, 256, Unidad Tematica 3 280920, 692].
        - Tipos:
            - Registros de Desplazamiento: Desplazan la información una posición por orden. Pueden ser Estáticos (con biestables, conservan info indefinidamente) o Dinámicos (con capacidades parásitas, requieren refresco/recirculación constante) [Guia didactica_tema_3, 257, 258, 259, Unidad Tematica 3 280920, 693, 694, 695].
            - Memorias FIFO (First Input First Output): La primera información que entra es la primera que sale. La lectura es destructiva y cada operación causa un desplazamiento [Guia didactica_tema_3, 260, 261, Unidad Tematica 3 280920, 696].
            - Memorias LIFO (Last Input First Output) (o pila): La última información que entra es la primera que sale [Unidad Tematica 3 280920, 680].

---

## Unidad 5: Arquitectura Básica (Máquina Elemental BLUE)

- **Concepto clave**: Esta unidad se centra en la Máquina Elemental (BLUE) como modelo fundamental para comprender la arquitectura de una computadora, detallando la estructura y función de sus componentes clave como la CPU, el juego de instrucciones, el ciclo de máquina y el bus de comunicación.

- Enlace: Máquina Elemental (BLUE)

- Temario:
    - **Componentes de la CPU (BLUE)**:
        - La CPU de la BLUE cuenta con varios Registros Internos de la BLUE:
            - **ACC (Acumulador)**: 16 bits, de propósito general para operaciones [Guia didactica_tema_4, 265].
            - **PC (Contador de Programa)**: 12 bits, guarda la dirección de la próxima instrucción [Guia didactica_tema_4, 265].
            - **IR (Registro de Instrucciones)**: 16 bits, guarda la instrucción actual [Guia didactica_tema_4, 265].
            - **MAR (Registro de Direcciones de Memoria)**: 12 bits, para direccionar memoria [Guia didactica_tema_4, 265, Presentación9, 635].
            - **MBR (Registro Buffer de Memoria)**: 16 bits, para datos que van o vienen de memoria [Guia didactica_tema_4, 265, Presentación9, 635].
            - **Y, Z**: Registros internos de la ALU [Guia didactica_tema_4, 265, Presentación9, 635].
            - **1 (Bit)**: Registro especial para generar un '1' [Guia didactica_tema_4, 266].
        - **ALU (Unidad Aritmética y Lógica)**: Realiza operaciones lógico-aritméticas sobre los operandos en Y y Z, generando señal de overflow (OV) si se excede la capacidad de representación [Guia didactica_tema_4, 266, 699, Presentación9, 646].
        - **UC (Unidad de Control)**: Coordina el sistema, generando señales de control sincrónicamente con un reloj. Puede ser cableada o microprogramada [Guia didactica_tema_4, 266, 699].
    - **Consola y Dispositivos Externos (BLUE)**:
        - La Consola de la BLUE permite la interacción del operador mediante:
            - **Llaves (Switch Register - SR)**: 16 bits, para entrada manual [Guia didactica_tema_4, 267, Presentación9, 635].
            - **Pulsadores**: START, STOP, CARGAR PC (carga SR en PC), DEPOSITAR (carga SR en memoria apuntada por PC), EXAMINAR (carga memoria en IR), RESET (borra RAM y registros) [Guia didactica_tema_4, 267, Presentación9, 635, 636].
        - Los Dispositivos Externos de la BLUE (P0 a P63) son periféricos que manejan caracteres de 8 bits [Guia didactica_tema_4, 267, Presentación9, 637].
    - **Juego de Instrucciones (ISA) de la BLUE**:
        - La BLUE tiene un Formato de Instrucción Fijo de 16 bits, con 4 bits para el código de operación, lo que permite 16 instrucciones [Guia didactica_tema_4, 270, Presentación9, 637, Unidad Tematica 4 210723, 700].
        - Instrucciones destacadas incluyen: **HLT** (parar), **ADD** (sumar, detecta overflow), **XOR**, **AND**, **IOR**, **NOT** (complemento a 1), **LDA** (cargar AC), **STA** (almacenar AC), **SRJ** (salto a subrutina, guarda PC en AC), **JMA** (salto condicional si AC negativo), **JMP** (salto incondicional), **INP** (entrada de datos, espera por periférico), **OUT** (salida de datos), **RAL** (rotación a la izquierda), **CSA** (copiar llaves a AC), **NOP** (no hace nada) [Guia didactica_tema_4, 268, 269, 270, 271, 272, 273, 274, Unidad Tematica 4 210723, 701, 702, 703, 704].
    - **Ciclo de Máquina (Búsqueda y Ejecución) de la BLUE**:
        - El Ciclo de Máquina de la BLUE es el procedimiento para buscar y ejecutar una instrucción, dividido en Ciclo de Búsqueda y Ciclo de Ejecución [Guia didactica_tema_4, 275, 704, 705].
        - **Ciclo de Búsqueda**: Carga la instrucción del PC a la memoria, la copia al IR, e incrementa el PC [Guia didactica_tema_4, 276, 284, 285, 286, Presentación9, 638, 639, 640, 641, 705]. Algunas instrucciones de un ciclo (HLT, NOP, JMP, JMA, SRJ, CSA, NOT, RAL) se ejecutan completamente dentro de este ciclo [Guia didactica_tema_4, 286, 287, 710, 711].
        - **Ciclo de Ejecución**: Se activa si la instrucción requiere acceder a memoria para un operando (LDA, STA, ADD, XOR, AND, IOR) o si son instrucciones de E/S (INP, OUT), que pueden requerir múltiples ciclos para esperar al periférico [Guia didactica_tema_4, 277, 288, 289, Presentación9, 638, 642, 643, 644, 645, 706, 711, 712, 713].
    - **Flujo de Información y Bus Común (BLUE)**:
        - La mayoría de las operaciones de la BLUE implican Transferencia entre Registros a través de un Bus Común multiplexado, que transporta datos, instrucciones o direcciones en diferentes momentos [Guia didactica_tema_4, 300, 301, 302, 719, 720].
        - Las señales de control se diseminan por un Bus de Control especial [Guia didactica_tema_4, 301, 720].
    - **Unidad de Control (Cableada y Microprogramada) de la BLUE**:
        - **Unidad de Control Cableada**: Implementada con lógica combinacional y biestables (RUN, STATE, TRA) para coordinar las acciones de la máquina mediante pulsos de reloj y señales de control [Guia didactica_tema_4, 280, 281, 282, 283, 290, 291, 707, 708, 709, 713, 714].
        - **Unidad de Control Microprogramada**: Consiste en una "máquina interior" (similar a von Neumann) con una Micro-ROM (firmware) que almacena microprogramas. Cada macroinstrucción es ejecutada por una secuencia de microinstrucciones. No tiene contador de programa propio; la dirección de la próxima microinstrucción se define por campos de la microinstrucción (Acción, Test, Envíe, Reciba, Falso, Éxito) [Guia didactica_tema_4, 292, 293, 294, 295, 296, 297, 298, 299, 715, 716, 717, 718, 719].
    - **Unidad Aritmética y Lógica (ALU) de la BLUE**:
        - La ALU de la BLUE realiza operaciones AND, OR, IOR, XOR, ADD (en complemento a 2), NOT y RAL. Las operaciones se realizan simultánea y permanentemente, y la unidad de control selecciona la salida necesaria [Guia didactica_tema_4, 303, 721].

---

## Unidad 6: Arquitectura Convencional

- **Concepto clave**: Esta unidad introduce conceptos avanzados en el diseño de computadoras, explorando cómo se evoluciona desde la máquina elemental hacia arquitecturas más sofisticadas como la Máquina Elemental Indexada (MEI) y los microprocesadores convencionales como el Intel 8088. Se abordan los formatos de instrucciones, modos de direccionamiento, interrupciones, y el rol del sistema operativo.

- Enlace: Arquitectura Convencional

- Temario:
    - **Formatos de Instrucciones**:
        - Una instrucción para una operación diódica (dos operandos, un resultado) requiere cuatro piezas de datos: ubicación de los dos operandos, ubicación del resultado y ubicación de la próxima instrucción [Guia didactica_tema_5, 306, Presentación Unidad Tematica 5, 462].
        - **Formato de Cuatro Direcciones**: Las primeras máquinas incluían las cuatro direcciones en la instrucción misma (ej. ADD A,B,C,D) [Guia didactica_tema_5, 306, 307, Presentación Unidad Tematica 5, 463].
        - **Formato de Tres Direcciones**: Elimina la dirección de la próxima instrucción, asumiendo que se obtendrá secuencialmente con un contador de programa (como en la Máquina Elemental) [Guia didactica_tema_5, 307, 308, Presentación Unidad Tematica 5, 463].
    - **Modos de Direccionamiento**:
        - Los Modos de Direccionamiento son medios que facilitan la programación, indicando al procesador cómo calcular la Dirección Absoluta (Real o Efectiva) de un operando, que puede estar en memoria, en un registro de la CPU o en la propia instrucción [Guia didactica_tema_5, 308, 309, Presentación Unidad Tematica 5, 464, Presentación10, 505].
        - Tipos comunes:
            - **Modo de Direccionamiento Inmediato**: El operando está directamente en la instrucción (no presente en la BLUE) [Guia didactica_tema_5, 311, Presentación Unidad Tematica 5, 464].
            - **Modo de Direccionamiento por Registro**: El operando está en un registro de la CPU (ej. NOT, RAL, CSA en la BLUE) [Guia didactica_tema_5, 311, Presentación Unidad Tematica 5, 464, Presentación10, 505].
            - **Modo de Direccionamiento Directo**: La dirección del operando está en la instrucción (ej. LDA XXXX, ADD XXXX en la BLUE) [Guia didactica_tema_5, 312, 313, Presentación Unidad Tematica 5, 465, Presentación10, 506].
            - **Modo de Direccionamiento Indirecto por Memoria**: La instrucción especifica la dirección de una ubicación de memoria que a su vez contiene la dirección del operando (no presente en la BLUE) [Guia didactica_tema_5, 313, Presentación Unidad Tematica 5, 466, Presentación10, 504].
            - **Modo de Direccionamiento Indirecto por Registro**: La dirección del operando (o parte de ella) está en registros dedicados a tal fin. Muy útil para modificar direcciones, lazos repetitivos, reubicación de código y manejo de estructuras de datos [Guia didactica_tema_5, 314, 315, 316, Presentación Unidad Tematica 5, 467, 468, Presentación10, 504, 506].
    - **Máquina Elemental Indexada (MEI): Nuevo Hardware y Software**:
        - La Máquina Elemental Indexada (MEI) mejora la BLUE para facilitar la programación y el rendimiento [Presentacion de la Maquina Elemental, 450, Presentación Unidad Tematica 5, 462, Presentación10, 502].
        - Incorpora Nuevos Registros:
            - **Registros Índice (RIF, RID)**: Dos registros de 16 bits (Fuente y Destino) que permiten el direccionamiento indexado (la dirección efectiva se calcula sumando el contenido del registro índice al campo de dirección de la instrucción) [Guia didactica_tema_5, 318, Presentación Unidad Tematica 5, 469, Presentación10, 504, 508].
            - **Registro Base (RB)**: Un registro de 16 bits que se suma a la dirección efectiva en cada referencia a memoria en tiempo de ejecución, facilitando la Reubicación de Programas en entornos de Multiprogramación [Guia didactica_tema_5, 322, 323, 324, 325, Presentacion de la Maquina Elemental, 452, 453, 454, Presentación Unidad Tematica 5, 473, 474, 475, 476, Presentación10, 510, 511].
        - **Sumador de Direcciones**: Un sumador dedicado en la CPU (no la ALU) para calcular direcciones efectivas (sumando W, X y RB) [Guia didactica_tema_5, 326, Presentación10, 502, 507].
        - **Decodificador del Campo Modificador**: Un nuevo decodificador en la Unidad de Control que permite decodificar simultáneamente el código de operación y el modo de direccionamiento [Guia didactica_tema_5, 321, Presentación10, 507].
        - El Formato de Instrucción de la MEI no es fijo; puede tener 5 bits para el código de operación, 16 bits para el campo de dirección y 2 bits para el campo modificador, ocupando una o dos posiciones de memoria [Guia didactica_tema_5, 318, 319, Presentación10, 509, 512, 513].
        - Las Instrucciones de la MEI pueden requerir de 1 a 4 ciclos de máquina para ejecutarse, dependiendo de la instrucción y su modo de direccionamiento [Guia didactica_tema_5, 327, 328, 329, 330, 331, 332, 333, 334, 478, 479, 480, 481, 482].
    - **Sistema de Interrupciones**:
        - Las Interrupciones son un mecanismo para manejar operaciones de E/S sin inmovilizar la CPU, permitiendo que un periférico notifique a la CPU cuando está listo [Guia didactica_tema_5, 335, Presentación sobre entradas-salidas, 460].
        - Implica tres estados de máquina: Búsqueda (F), Ejecución (E) e Interrupción (I) [Guia didactica_tema_5, 336].
        - Un Ciclo de Interrupción implica guardar el contexto (contenido de registros, excepto PC) en memoria, determinar la causa de la interrupción, saltar a una Subrutina de Atención de Periférico y restaurar el contexto al finalizar [Guia didactica_tema_5, 337, 338, 339, Presentacion de la Maquina Elemental, 456, Presentación Unidad Tematica 5, 483, 484, 501]. La instrucción **RTI** (Retorno de Interrupción) habilita el sistema de interrupciones y retorna al programa principal [Guia didactica_tema_5, 339, Presentación Unidad Tematica 5, 484].
        - La determinación de quién causó la interrupción puede ser por Polling (la CPU pregunta a cada periférico en secuencia) o por Vectores de Interrupción (el periférico suministra una dirección directamente) [Guia didactica_tema_5, 338, 342, 456, Presentación Unidad Tematica 5, 485, 486].
        - Un Registro Máscara (RM) puede enmascarar solicitudes de interrupción, y las Banderas de Dispositivo (BD) indican solicitudes activas [Guia didactica_tema_5, 340, 341].
        - Las Interrupciones Anidadas (interrupciones dentro de interrupciones) son posibles si el contexto se guarda en una estructura LIFO (Pila), gestionada por un Registro Puntero de Pila (SP) [Guia didactica_tema_5, 353, 354, Presentacion de la Maquina Elemental, 456, Presentación Unidad Tematica 5, 491, 501].
        - Las instrucciones de E/S (INP, OUT) ahora solo generan una señal de transferencia (TRA) sin esperar la señal Ready del periférico, asumiendo el manejo por interrupción [Guia didactica_tema_5, 347, 348, 349, 350, 351, 352, Presentación Unidad Tematica 5, 487, 488, 489, 490].
    - **Microprocesador Intel 8088 (Ejemplo de Máquina Convencional)**:
        - La Organización de la Memoria del 8088 se basa en segmentos, con direcciones físicas de 20 bits formadas por un selector de segmento y un offset [Guia didactica_tema_5, 365, 366, Presentación Unidad Tematica 5, 497, 498].
        - El Conjunto de Registros del 8088 incluye registros generales (AX, BX, CX, DX), registros índice/base (BP, SI, DI), registros de segmento (CS, DS, ES, SS), el puntero de pila (SP), y el puntero de instrucciones (IP) [Guia didactica_tema_5, 362, 363, 364, Presentación Unidad Tematica 5, 497, Presentación11, 515, 516, 517, 518]. El Registro de Banderas (F) de 16 bits indica el estado de la CPU (acarreo, paridad, cero, signo, trap, interrupción, dirección, overflow) [Guia didactica_tema_5, 364, Presentación Unidad Tematica 5, 497].
        - El Conjunto de Instrucciones del 8088 se divide en categorías (transferencia de datos, aritméticas, lógicas, etc.) y soporta diversos tipos de datos (entero, ordinal, puntero, cadena, BCD) [MICROPROCESADOR 8088, 449, Guia didactica_tema_5, 369, 370, Presentación Unidad Tematica 5, 499, 500].
        - Los Modos de Direccionamiento del 8088 son más avanzados, incluyendo basado indexado con desplazamiento (ej. [BP + SI + 3]) [Guia didactica_tema_5, 367, 368].
        - Las Operaciones de E/S del 8088 se realizan a través del acumulador (AL/AX) con instrucciones IN y OUT, y pueden usar direccionamiento directo o por registro (DX como puntero) [Guia didactica_tema_5, 370, 371, 372, 373].
        - Las Interrupciones en el 8088 se manejan con vectores, y el contexto se guarda en la Pila (Stack) [Guia didactica_tema_5, 374, 375, Presentación Unidad Tematica 5, 501].
        - La Unidad de Control Microprogramada del 8088 ejecuta microinstrucciones una por ciclo de reloj, con un formato que incluye campos de fuente, destino, tipo de operación, ALU, registro y condición [Guia didactica_tema_5, 358, 359, 360, 361, Presentación Unidad Tematica 5, 495, 496].

---

## Unidad 7: Arquitectura Avanzada

- **Concepto clave**: Esta unidad aborda técnicas para mejorar el rendimiento de las computadoras más allá de las limitaciones físicas, como el procesamiento paralelo, el pipeline, la memoria caché, el acceso directo a memoria (DMA), y la evolución de arquitecturas RISC y CISC.

- Enlace: Arquitectura Avanzada

- Temario:
    - **Objetivos de Diseño y Limitaciones de Velocidad**:
        - Un objetivo clave es que las computadoras sean lo más rápidas posible, pero existen Limitaciones de Velocidad del Hardware como la velocidad de propagación de señales (aprox. 20 cm/ns) y la disipación de calor [Guia didactica_tema_6, 376, 377, Unidad Tematica 6, 722].
        - Aumentar la velocidad solo con tecnologías más rápidas es costoso y limita la producción en serie [Guia didactica_tema_6, 377, Unidad Tematica 6, 722].
        - La alternativa es usar Procesamiento Paralelo (varias CPUs trabajando coordinadamente) [Guia didactica_tema_6, 377, Unidad Tematica 6, 722].
    - **Pipeline**:
        - La Unidad de Control (UC) tradicional realiza tareas secuencialmente (Búsqueda, Ejecución - que incluye decodificación, cálculo de direcciones, búsqueda de operandos, ejecución y guardar resultado) [Guia didactica_tema_6, 378, Unidad Tematica 6, 723].
        - Pipeline es una técnica que subdivide la ejecución de la instrucción en tareas que tardan tiempos similares, asignando Unidades Funcionales a cada tarea y operándolas simultánea y coordinadamente para aumentar la velocidad de procesamiento [Guia didactica_tema_6, 379, 380, Unidad Tematica 6, 724].
        - La Predicción de la Dirección de Salto (estática por compilador o dinámica por UC) es crucial para mitigar la penalización de los saltos condicionales en el pipeline, reduciendo el porcentaje de penalización [Guia didactica_tema_6, 381, 382, 383, 384, 385, Unidad Tematica 6, 725, 726, 727].
        - En la Máquina Elemental con Pipeline, la UC se reestructura en Unidad Funcional de Búsqueda (UFB) y Unidad Funcional de Ejecución (UFE) que operan simultáneamente, reduciendo el ciclo de máquina a 6 pulsos y aprovechando el bus de manera más constante [Guia didactica_tema_6, 386, 387, 388, 389, 390, 391, Unidad Tematica 6, 728, 729, 730, 731, 732].
    - **Memoria Caché**:
        - El Principio de Localidad establece que el 90% de las referencias a memoria caen en un área pequeña, lo que justifica el uso de la memoria caché [Guia didactica_tema_6, 392, 393, Unidad Tematica 6, 733].
        - La Memoria Caché es una memoria adicional pequeña y rápida, cercana a la CPU con un bus privado. Cuando la UC realiza una lectura, se dispara un ciclo simultáneo a la caché y a la memoria principal. Si el dato está en caché, se usa de inmediato; si no, se trae de la memoria principal y se escribe en caché para futuras referencias [Guia didactica_tema_6, 393, 394, 395, Unidad Tematica 6, 733, 734, 735].
        - El Manejo de la Caché requiere asegurar la Consistencia entre Caché y Memoria Principal. Las técnicas incluyen Escritura en Memoria (actualización simultánea) y Retrocopiado (actualización solo cuando necesario, con un bit que indica modificación) [Guia didactica_tema_6, 395, 396, Unidad Tematica 6, 735, 736].
    - **DMA (Acceso Directo a Memoria)**:
        - El Acceso Directo a Memoria (DMA) permite transferencias de bloques de datos entre memoria y periféricos sin intervención de la CPU, aumentando la velocidad de transferencia [Guia didactica_tema_6, 397, 398, Unidad Tematica 6, 737, 738].
        - Un Controlador DMA gestiona la transferencia, requiriendo registros para dirección inicial, cantidad de palabras y datos [Guia didactica_tema_6, 398, Unidad Tematica 6, 737, 738].
        - El Robo de Ciclo es una técnica donde el controlador DMA "roba" ciclos de bus a la CPU para transferir datos, permitiendo que el programa siga ejecutándose, aunque más lentamente [Guia didactica_tema_6, 399, Unidad Tematica 6, 739].
    - **Evolución de Arquitecturas: CISC vs. RISC**:
        - La Microprogramación de Wilkes (años 50) llevó a la idea de CPU con microcódigo complejo para mejorar el rendimiento y añadir instrucciones [Guia didactica_tema_6, 400, Unidad Tematica 6, 739, 740].
        - **CISC (Complex Instruction Set Computer)**: Arquitecturas con un repertorio de instrucciones extenso y complejo, a menudo implementadas con microcódigo (ROM de Control). Tienen muchos modos de direccionamiento y formatos de instrucción variables. Su complejidad puede limitar la eficiencia del pipeline [Guia didactica_tema_6, 11, 402, 403, 404, 405, 418, 419, Unidad Tematica 6, 741, 742, 743, 744, 745]. Buscan reducir el "salto semántico" entre lenguajes de alto nivel y lenguaje de máquina [Guia didactica_tema_6, 418, 757, 758].
        - **RISC (Reduced Instruction Set Computer)**: Surgieron en los años 70 al observar que la mayoría de los programas usan instrucciones simples. Caracterizadas por un número reducido de instrucciones que se completan en un solo ciclo de reloj usando intensivamente el pipeline [Guia didactica_tema_6, 12, 13, 20, 406, 407, 408, 409, 422, Unidad Tematica 6, 746, 747, 748, 760].
            - **Arquitectura de Carga/Almacenamiento**: Las únicas instrucciones que acceden a memoria son LOAD y STORE; las demás operan con registros [Guia didactica_tema_6, 12, 410, 421, Unidad Tematica 6, 748, 749, 750, 751, 759].
            - **Registros Múltiples**: Gran parte del chip RISC se dedica a registros (cientos de ellos, escalares y vectoriales) para reducir LOADs y STOREs, facilitando el manejo de llamadas a procedimientos mediante Traslape de Registros [Guia didactica_tema_6, 13, 414, 415, 416, 426, Unidad Tematica 6, 754, 755, 756, 761].
            - Requiere un Compilador Inteligente para traducir lenguajes de alto nivel a sus instrucciones simples, a diferencia de los CISC que buscan más complejidad en hardware para simplificar el compilador [Guia didactica_tema_6, 420, Unidad Tematica 6, 759].
        - La comparación RISC vs. CISC es compleja, pero los cálculos de desempeño a menudo favorecen a RISC [Guia didactica_tema_6, 426, 427, 428, 761].
    - **Unidad de Manejo de Memoria (MMU)**: Se encarga de proporcionar las direcciones físicas de memoria, convirtiendo las referencias de dirección en direcciones físicas, y manejando la segmentación o paginación de la memoria, además de la protección [Guia didactica_tema_6, 429].
    - **Pentium (Superescalar)**: Procesador superescalar con dos pipelines para instrucciones enteras, capaz de ejecutar dos instrucciones por pulso, requiriendo cachés separadas para datos e instrucciones y unidades duplicadas [Guia didactica_tema_6, 430, 431, 432].

---

## Unidad 8: Entradas y Salidas (E/S)

- **Concepto clave**: Esta unidad aborda la comunicación entre la computadora y el mundo exterior, explorando la función de los módulos de E/S, las diferentes técnicas de transferencia de datos, y los principios de señales y medios de transmisión que hacen posible la interacción con periféricos.

- Enlace: Entradas y Salidas (E/S)

- Temario:
    - **Módulos de E/S**:
        - La Unidad de Entradas y Salidas (UE/S) es un conjunto de módulos de E/S especializados que controlan la comunicación entre el sistema de buses y los Dispositivos Periféricos [Guia didactica_tema_7, 434, 435, Presentación sobre entradas-salidas, 458].
        - Los Módulos de E/S deben incluir funciones de control y temporización, comunicarse con el procesador y el periférico, tener almacenamiento temporal (buffer) para diferencias de velocidad, y detectar errores [Guia didactica_tema_7, 15, 436, Presentación sobre entradas-salidas, 458, 764].
        - Cada periférico tiene su propia Lógica de Control y puede requerir Transducción o Adecuación de Señales [Guia didactica_tema_7, 14, 435, 762, 763].
        - Se clasifican por el sentido de la transferencia (entrada o salida) [Guia didactica_tema_7, 763, 764, Presentación Unidad Tematica 5, 486].
        - La complejidad de los módulos de E/S ha crecido, llegando a comportarse como un procesador en sí mismo, con repertorio de instrucciones propias de E/S [Guia didactica_tema_7, 439, 440, 768].
    - **Canales y Procesadores de E/S**:
        - Un Canal de E/S o Procesador de E/S es un módulo de E/S complejo que se encarga de la mayoría de los detalles de procesamiento, presentando a la CPU una interfaz de alto nivel y minimizando su intervención [Guia didactica_tema_7, 16, 437, 440, 765, 768]. Puede incluir memoria local propia [Guia didactica_tema_7, 440].
    - **Técnicas para Operaciones de E/S**:
        - Se utilizan tres técnicas principales para las operaciones de E/S: E/S Programada (intercambio de datos entre procesador y periférico), E/S Mediante Interrupciones (el módulo E/S notifica a la CPU cuando está listo), y Acceso Directo a Memoria (DMA) (transferencia sin intervención de la CPU) [Guia didactica_tema_7, 438, Presentación sobre entradas-salidas, 460].
        - La CPU proporciona una dirección para el módulo/dispositivo y una orden de control (rebobinar, test, leer/escribir) [Presentación sobre entradas-salidas, 459]. La E/S puede ser Asignada en Memoria (dispositivos y memoria comparten espacio de direcciones) o Aislada (espacios separados, con instrucciones específicas de E/S) [Presentación sobre entradas-salidas, 460].
    - **Datos y Señales**:
        - Un Dato es un ente abstracto que contiene información, cuya Representación Física se logra mediante Señales (ondas electromagnéticas) [Guia didactica_tema_7, 16, 441, 769].
        - Las señales pueden ser Continuas (intensidad varía suavemente) o Discretas (intensidad cambia bruscamente, ej. binarias) [Guia didactica_tema_7, 441, 769].
        - El Ancho de Banda (AB) es el ancho efectivo del espectro de una señal, donde se concentra la mayor parte de su energía [Guia didactica_tema_7, 17, 442, 770].
    - **Señalización Digital**:
        - La Señalización Digital (o codificación) transforma datos digitales en señales digitales, con técnicas como NRZ, NRZI, Bipolar AMI, Pseudoternario, y Manchester [Guia didactica_tema_7, 443].
    - **Interfaces de E/S**:
        - La comunicación entre el módulo de E/S y el periférico puede ser a través de Interfaces Paralelas (múltiples líneas, bits simultáneos) o Interfaces Serie (una línea, bits uno a uno) [Guia didactica_tema_7, 444, 771].
        - Las interfaces paralelas se usaban para alta velocidad, pero las series de alta velocidad son ahora más comunes [Guia didactica_tema_7, 771].
    - **Transmisión Serie Síncrona**:
        - La Transmisión Serie Síncrona envía un bloque de bits sin bits de comienzo/parada, y puede ser con línea de sincronización (reloj dedicado) o autosincronizada [Guia didactica_tema_7, 445, 772, 773].
        - Una Trama en transmisión síncrona incluye una cabecera de control (metadatos), el bloque de datos y una cola de control (bits de verificación/checksum), logrando mayor eficiencia que la asíncrona [Guia didactica_tema_7, 445, 773, 774].
    - **Medios de Enlace**:
        - Los Medios de Enlace son el soporte físico para transportar información. Pueden ser Medios Guiados (par trenzado, fibra óptica) o Medios No Guiados (no detallados en las fuentes) [Guia didactica_tema_7, 446, 775].
        - El Par Trenzado (UTP, STP) es un medio barato y común en ambientes computacionales [Guia didactica_tema_7, 446, 775].
        - La Fibra Óptica transporta información digital mediante haces de luz [Guia didactica_tema_7, 775].
    - **Conectividad USB**:
        - El Puerto USB es un estándar plug and play que permite conectar hasta 127 dispositivos, transfiriendo datos y energía [Guia didactica_tema_7, 447, 448].
