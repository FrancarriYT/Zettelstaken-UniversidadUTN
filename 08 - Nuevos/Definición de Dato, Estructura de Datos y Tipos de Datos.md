---
date: 2025-07-11T13:49
Status: 
tags: []
---
**Etiquetas**: [[Tipos de Datos, Operaciones y Expresiones]]

# Definición de Dato, Estructura de Datos y Tipos de Datos

![[TiposDeDatos.png|450]]

En el ámbito de la computación, un $\textcolor{purple} {dato}$ es la **representación formal de los objetos** con los que opera una computadora. Constituyen la información bruta que un programa procesa para cumplir su objetivo. La manera en que estos datos son organizados y gestionados internamente es crucial para la eficiencia y lógica de cualquier sistema.

La $\textcolor{RedOrange} {estructura \ de \ datos}$ es un **tipo de dato complejo** que se forma por un conjunto de elementos, usualmente del mismo tipo, pero organizados de una manera específica. Las estructuras de datos representan la $\textcolor {GoldenRod} {organización \ interna \ de \ los \ datos}$ en la computadora, permitiendo una manipulación eficiente y lógica. Un programa se compone fundamentalmente de $\textcolor{RedOrange} {estructura \ de \ datos}$, $\textcolor{LimeGreen} {Operaciones \ primitivas \ elementales}$ y $\textcolor{WildStrawberry} {Estructuras \ de \ control}$.

![[TodosLosTiposDeDatos.png]]
#### Tipos de Datos Fundamentales

Los datos pueden ser manejados como $\textcolor{SeaGreen} {variables}$ o $\textcolor{Thistle} {constantes}$ y se clasifican principalmente en dos grandes categorías:

1. **Tipos de Datos Simples (o Primitivos)**: Son aquellos que solo pueden almacenar un único valor a la vez. Incluyen:
    - **Numéricos**:
        - **Enteros (Int)**: Representan números sin componentes decimales, pudiendo ser positivos o negativos. Se utilizan para cantidades discretas y exactas, como contadores o identificadores.
        - **Reales (Float o Double)**: Representan números con parte decimal, también positivos o negativos. Son esenciales para cálculos que requieren precisión, como medidas o valores monetarios.
    - **Cadena de Caracteres (CADENA/STRING)**: Compuestos por una serie de caracteres (alfabéticos, numéricos, especiales). Se utilizan para representar textos como nombres, descripciones o direcciones, y sus valores se delimitan por comillas.
    - **Carácter (CAR o Char)**: Representa un solo carácter, abarcando cualquier símbolo del código ASCII, como "A" o "#".
    - **Lógicos (LOGICO o Booleano)**: Contemplan solo dos valores: **Verdadero** (`[V]`) o **Falso** (`[F]`). Son fundamentales para el manejo de $\textcolor{WildStrawberry} {estructuras \ lógicas \ de \ control}$, permitiendo que el programa tome decisiones en base a condiciones binarias.
    
```mermaid
graph TD
    A[Dato] --> B[Tipos de Datos]
    B --> C[Simples o Primitivos]
    B --> D[Estructuras de Datos]

    C --> C1[Numéricos]
    C1 --> C1a[Enteros]
    C1a --> C1a_desc[Sin decimales]

    C1 --> C1b[Reales]
    C1b --> C1b_desc[Con decimales]

    C --> C2[Texto]
    C2 --> C2a[Cadena]
    C2a --> C2a_desc[Texto entre comillas]

    C2 --> C2b[Carácter]
    C2b --> C2b_desc[Un solo carácter]

    C --> C3[Lógico]
    C3 --> C3_desc[V o F]

    D --> D1_desc[Organización de múltiples datos]

    A --> E[Variables / Constantes]
    E --> E1[Variables]
    E --> E2[Constantes]
```




---
#### Vease también o relacionado

#### Referencias