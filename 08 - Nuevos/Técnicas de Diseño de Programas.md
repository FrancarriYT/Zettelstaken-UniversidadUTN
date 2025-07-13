---
date: 2025-07-10T16:59
Status: 
tags: []
---
**Etiquetas**: [[Introducción General al Proceso de Programación]]

# Técnicas de Diseño de Programas


Cuando nos embarcamos en la emocionante tarea de crear un programa, el diseño es, sin duda, una de las fases más críticas. Antes de escribir una sola línea de código en un lenguaje es **esencial planificar la lógica** que nuestro programa seguirá para resolver un problema. Aquí es donde las **técnicas de diseño de programas** se vuelven nuestras mejores aliadas, transformando una idea abstracta en un plan concreto. :LiCircleHelp:

Estas técnicas nos proporcionan herramientas y métodos para visualizar, estructurar y detallar los pasos de un algoritmo de forma clara y entendible. Son una parte fundamental del Diseño del Problema dentro del [[Proceso de Programación]] , donde definimos la **secuencia ordenada y cronológica de pasos** que el algoritmo debe seguir. Al usarlas, nos aseguramos de que nuestro algoritmo sea: :LiArrowBigDown: 
*   **Simple**: Fácil de entender en cada paso, evitando complejidades innecesarias. 
*   **Preciso**: No deja lugar a ambigüedades, cada instrucción tiene un propósito claro.
*   **Ordenado**: Los pasos siguen una secuencia lógica y coherente, reflejando el flujo de ejecución.
*   **Con principio y fin claros**: Todo algoritmo debe tener un punto de inicio y un punto de terminación definidos.

## Herramientas Clave para el Diseño de Lógica

Existen dos técnicas principales y altamente efectivas para representar y planificar la lógica de un programa:

### 1. Diagrama de Flujos (o Organigrama)
![[DiagramaDeFlujo-2.png]]
Imagina que estás dibujando un **mapa detallado** de cómo funcionará tu programa. Eso es un diagrama de flujos . Es una **técnica gráfica** que utiliza **símbolos estandarizados** (como rectángulos para acciones, rombos para decisiones, círculos para conectores y flechas para indicar la dirección del flujo) para representar las operaciones, las decisiones que se toman y el camino que seguirá el control del programa.

Su gran ventaja es la **claridad visual y la intuición**. Permite ver de un vistazo cómo se ejecutará cada instrucción, cómo se manejarán las condiciones y las posibles bifurcaciones de decisiones. Es especialmente útil para algoritmos donde la secuencia de pasos o las condiciones de control son complejas, ya que facilita el seguimiento del flujo lógico.


```mermaid
graph TD
    A[Inicio] --> B[Ingresar número]
    B --> C{¿Número > 0?}
    C -- Sí --> D[Mostrar: Es positivo]
    C -- No --> E{¿Número < 0?}
    E -- Sí --> F[Mostrar: Es negativo]
    E -- No --> G[Mostrar: Es cero]
    D --> H[Fin]
    F --> H
    G --> H
````


_Este diagrama de flujos ilustra la lógica para determinar si un número ingresado por el usuario es positivo, negativo o cero. Los **rombos** representan **decisiones** y los **rectángulos con bordes redondeados** representan **acciones o entradas/salidas**. Las **flechas** indican la **secuencia de ejecución**._

### 2. Pseudocódigo

Si el diagrama de flujos es el "mapa visual", el pseudocódigo es como el **"borrador" de el código**, escrito en un lenguaje más cercano al humano que al de la máquina. Es una **técnica textual** que utiliza **palabras clave en castellano (sentencias)** para describir las operaciones que el programa debe realizar. La gran ventaja es que te permite concentrarte en la **lógica del algoritmo** sin preocuparte por las reglas de sintaxis estrictas de un lenguaje de programación específico.

El pseudocódigo es ideal para **detallar la lógica paso a paso** de manera concisa y comprensible, actuando como un puente entre la idea inicial y la codificación final. Facilita la planificación de cada acción, cada condición y cada repetición de manera estructurada.

**Ejemplo de Pseudocódigo:**

```
PROGRAMA ClasificarNumero
VAR
    numero: ENTERO      // Variable para almacenar el número a clasificar

INICIO
    // Solicitar al usuario que ingrese un número
    ESCRIBIR("Por favor, ingrese un número entero:")
    LEER(numero)

    // Evaluar el número para determinar si es positivo, negativo o cero
    SI (numero > 0) ENTONCES
        ESCRIBIR("El número ingresado es positivo.")
    SINO
        // Si no es positivo, verificar si es negativo
        SI (numero < 0) ENTONCES
            ESCRIBIR("El número ingresado es negativo.")
        SINO
            // Si no es ni positivo ni negativo, entonces es cero
            ESCRIBIR("El número ingresado es cero.")
        FINSI
    FINSI

FINPROGRAMA
```

_Este pseudocódigo describe la misma lógica que el diagrama de flujos anterior, pero de forma textual, utilizando sentencias claras y sencillas que se asemejan a las instrucciones de un lenguaje de programación, pero sin su rigidez sintáctica._

Ambas técnicas son complementarias y NO excluyentes de la otra, en la fase de diseño.


---
#### Vease también o relacionado

#### Referencias