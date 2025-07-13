---
date: 2025-07-11T14:15
Status: 
tags: []
---
**Etiquetas**: [[Tipos de Datos, Operaciones y Expresiones]]

# Variables y Constantes

![[VariablesyConstantes.png|450]]

Para trabajar con datos, se emplean $\textcolor{SeaGreen} {variables}$ y $\textcolor{Thistle} {constantes}$ , ambas requieren ser **declaradas** antes de su uso para especificar su tipo y reservar memoria.

- $\textcolor{SeaGreen} {variables}$: Son identificadores que **almacenan valores que pueden cambiar** a lo largo de la ejecución del programa. Cada dato que se ingresa, genera o calcula debe ser manejado como una variable. Sus características clave son:
    
    - **Nombre**: Un identificador único para referenciar la variable.
    - **Contenido**: El valor actual almacenado en la variable.
    - **Tipo de dato**: Define el tipo de valor que puede almacenar (e.g., ENTERO, REAL, CADENA), lo cual es crucial para las operaciones que se pueden realizar con ella.
    - **Reglas para Nombres**: Deben iniciar con una letra, pueden contener combinaciones de letras (mayúsculas/minúsculas), dígitos y guion bajo, y no deben ser **palabras reservadas** del lenguaje (ej. `SI`, `ENTONCES`, `PARA`). Se recomienda que sean **significativos** para mejorar la legibilidad del código.
    - **Declaración**: Se realiza en la sección `VAR` del programa, siguiendo el formato `VAR nomvar1, nomvar2,…: tipo de variable1`.
![[Variables.png]]
Donde:
![[VariablesAsignacion.png]]

- $\textcolor{Thistle} {constantes}$: Son identificadores que almacenan **valores específicos que no varían** durante la ejecución del algoritmo. Se declaran usando `CONST NOMCONSTANTE = Valor`. Su uso mejora la legibilidad y facilita el mantenimiento del código al centralizar valores inmutables.
![[Constantes.png|350]]

### Datos a Tener en Cuenta:

**1-** La $\textcolor{SeaGreen} {variable}$ y  $\textcolor{Thistle} {constante}$  puede ser definida y posteriormente inicializada, o definida e inicializada al mismo tiempo. En el ámbito del pseudocódigo, suele usarse la primera debido a que la segunda opción es soportada solamente por los lenguajes de programación actuales y no el pseudocódigo.
![[DeclaraciónDeVariables.png]]
*Figura: Declaración de variables en Pseint y posterior inicialización de valores*
*Nota de autor: Tener en cuenta que no se pueden usar las variables sin inicializar para ningún tipo de operación lógica, elemental, estructura de control condicional, etc.*

**2-** Las  $\textcolor{SeaGreen} {variables}$ se escriben en **camelCase** mientras que las  $\textcolor{Thistle} {constantes}$  se escriben en **UPPER_CASE** .

 En camelCase se utiliza una combinación de letras minúsculas y mayúsculas, donde la primera letra es minúscula y las palabras siguientes comienzan con una letra mayúscula. Por ejemplo: miVariable .

 En UPPER_CASE se utilizan letras mayúsculas y las palabras se separan con guiones bajos     " _ ". Por ejemplo: VALOR_MAXIMO .


---
#### Vease también o relacionado

#### Referencias