---
date: 2025-07-11T13:30
Status: 
tags: []
---
**Etiquetas**: [[Introducción General al Proceso de Programación]]

# Estructura General de un Programa

![[EstructuraGeneralDeUnPrograma.png]]
Es fundamental que la escritura de un programa sea lo más clara y estructurada posible. Esto facilita enormemente su entendimiento, tanto durante la fase de codificación en un lenguaje de programación como en su posterior mantenimiento y validación. Un buen estilo de programación contribuye a la $\textcolor{orange} {legibilidad, calidad \ y \ mejor \ comprensión}$ del programa.

La estructura general básica de un programa es la siguiente:

```
PROGRAMA nombredelprograma
VAR
    declaración de variables
INICIO
    Acciones
FINPROGRAMA
```

Donde:

- **`PROGRAMA nombredelprograma`**: Indica el inicio del programa y le asigna un nombre. El **`nombredelprograma`** debe seguir las mismas reglas que una variable.
- **`VAR`**: Es la sección donde se realiza la **declaración de variables**. Aquí se enumeran todas las variables que se utilizarán en el programa. El formato para la declaración es: `VAR nomvar1, nomvar2,…: tipo de variable1`.
    - **Ejemplo**:
        
        ```
        VAR
            superficie, volumen: ENTERO
            nombre, apellido: CADENA
            estatura: REAL
        ```
        
    - También se puede declarar en una sola línea usando punto y coma: `VAR superficie, volumen: ENTERO; nombre, apellido: CADENA; estatura: REAL` debido a que como tal, los punto y coma son lo que definen el fin de una línea de código, sin embargo en pseudocódigo esto puede ser confuso al no utilizar puntos y coma al final de cada renglón y no suele usarse. 
- **`INICIO`**: Marca el comienzo de las **acciones** o lógica principal del programa.
- **`Acciones`**: Representan el conjunto de instrucciones que el programa ejecutará para realizar una actividad o resolver un problema.
- **`FINPROGRAMA`**: Indica el punto de terminación definido del programa.

Es importante destacar que **todas las palabras en negrita** en la estructura (`PROGRAMA`, `VAR`, `INICIO`, `FINPROGRAMA`) son consideradas palabras reservadas del pseudocódigo.

![[EstructuraGeneralDeUnProgramaEjemplo.png]]
*Figura: Código de Pseudocódigo de Pseint que presenta los elementos mencionados.*

#### Vease también o relacionado

#### Referencias