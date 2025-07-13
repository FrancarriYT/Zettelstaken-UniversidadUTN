---
date: 2025-07-09T16:38
Status: 
tags: []
---
**Etiquetas**: [[Introducción General al Proceso de Programación]]

# Definición de Lenguaje de Programación

![[lenguajesDeProgramación.png| 400]]
Un **lenguaje de programación** es el **medio fundamental** a través del cual se **comunica a la computadora la secuencia de instrucciones** que debe ejecutar para llevar a cabo actividades o resolver un problema específico. Su propósito es traducir las ideas y lógica de un programador a un formato que la máquina pueda interpretar y procesar.

### Características Intrínsecas de un Lenguaje

Todo lenguaje de programación está compuesto por elementos específicos que definen su sintaxis y semántica, permitiendo la construcción coherente de programas:
*   **Alfabeto**: Es el conjunto de caracteres válidos (alfabéticos, numéricos, especiales) que el lenguaje reconoce y puede utilizar para construir sus expresiones e instrucciones.
*   **Vocabulario**: Se refiere al conjunto de palabras válidas o **palabras reservadas** que tienen un significado predefinido y no pueden ser utilizadas para otros propósitos (por ejemplo, nombres de variables). Algunos ejemplos en Java incluyen `if`, `then`, `else`, `do`, `for`, `while` . En pseudocódigo, palabras como `PROGRAMA`, `INICIO`, `FINPROGRAMA`, `SI`, `ENTONCES`, `SINO`, `FINSI` también son palabras reservadas.
*   **Gramática o Sintaxis**: Es el conjunto de reglas que dictan cómo se deben combinar los elementos del alfabeto y el vocabulario para construir instrucciones y sentencias válidas. El incumplimiento de estas reglas resulta en **errores de sintaxis**, que son detectados en la fase de compilación o interpretación del programa.
![[DefinicióndeLenguajedeProgramación.png]]
### El Lenguaje en el Proceso de Programación

Elaborar un programa implica seguir una serie de pasos secuenciales y cronológicos, donde la **codificación** es el paso en el cual el algoritmo diseñado se convierte en instrucciones del lenguaje de programación elegido. Una vez codificado, el programa debe ser ***editado, compilado, probado y depurado***. La compilación es el proceso de traducir el código fuente escrito en el lenguaje de programación a **lenguaje de máquina** o **código objeto**, que es el formato que la computadora puede entender y ejecutar directamente.
![[JavaTodosLosComponentes.png]]
*Figura: El entorno de desarrollo de Java, donde hay muchas estructuras y procesos internos como el Garbage Collector (GC), después la Java Virtual Machine (JVM) que procesa el código, JAVA Standard Edition (SE) que son los conjuntos de clases y APIs para el desarrollo, el Java Runtime Environment (JRE) que un entorno de ejecución que contiene la JVM y las bibliotecas necesarias para ejecutar aplicaciones Java, JavaC el compilador de java y Java Development Kit (JDK) que es, finalmente, el conjunto de herramientas que se nos proporciona a los desarrolladores para tener todo lo necesario para desarrollar, compilar y depurar aplicaciones Java.*

Es fundamental que la escritura del programa sea lo más **clara y estructurada posible**. Un **buen estilo de programación** no solo facilita la lectura y comprensión del código, sino que también es crucial para su validación, codificación eficiente y, especialmente, para su **mantenimiento futuro**. Esto incluye el uso de **comentarios** (`//` en pseudocódigo y C++) para documentar y organizar el código, y el **indentado** (uso de espacios al principio de las líneas) para mejorar la legibilidad y la estructura visual del programa.
![[CódigoEstructurado.png]]


![[EjemploDeComentario.png]]
*Figura: Ejemplo de comentario*

![[EjemploDeIdentacion.png]]
*Figura: Ejemplo de identación*


Desde una perspectiva teórica, un lenguaje de programación tiene un considerable **poder expresivo**, lo que le permite representar cualquier algoritmo o idea. Sin embargo, existen limitaciones fundamentales a lo que una computadora puede calcular. La **Tesis de Church-Turing** postula que si una máquina de Turing (modelo matemático que representa una computadora teórica con capacidad para ejecutar cualquier algoritmo) no puede resolver un problema (lo que significa que no existe un algoritmo para ese problema), entonces ninguna otra computadora podrá hacerlo. Esto implica que las limitaciones no provienen de la tecnología o del lenguaje de programación en sí, sino de la naturaleza misma de los procesos computacionales.

---
#### Vease también o relacionado

#### Referencias