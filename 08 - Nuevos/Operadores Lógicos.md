---
date: 2025-07-12T16:20
Status: 
tags: []
---
**Etiquetas**: [[Tipos de Datos, Operaciones y Expresiones]]

# Operadores Lógicos

![[OperadoresLógicos.png]]
Las **$\textcolor{DarkCyan} {expresiones \ lógicas}$** son un tipo de $\textcolor{Cyan} {expresión}$ cuyo resultado es siempre un **$\textcolor{DarkGray} {valor \ lógico}$**: `Verdadero` (`[V]`) o `Falso` (`[F]`). Estos $\textcolor{DarkGray} {datos \ lógicos}$ se utilizan, por ejemplo, al manejar $\textcolor{WildStrawberry} {estructuras \ de \ control}$ que requieren evaluar condiciones.

Los **$\textcolor{DarkCyan} {operadores \ lógicos}$** son $\textcolor{DarkSlateGray} {símbolos \ de \ operación}$ que permiten **formular condiciones complejas a partir de condiciones simples**. Esto significa que toman uno o más $\textcolor{DarkGray} {valores \ lógicos}$ (o los resultados de $\textcolor{DarkCyan} {expresiones \ de \ relación}$) y producen un único $\textcolor{DarkGray} {valor \ lógico}$ como resultado.
![[OperadoresLógicos-1.png|450]]

#### $\textcolor{DarkCyan} {Operadores \ Lógicos \ Comunes}$:

Los principales $\textcolor{DarkCyan} {operadores \ lógicos}$ son:

- **Negación ($\textcolor{DarkSlateGray} {[NO]}$)**: Invierte el $\textcolor{DarkGray} {valor \ lógico}$ de su único $\textcolor{RoyalBlue} {operando}$. 
    
    - _Símbolo en pseudocódigo:_ `[NO]`.
    - _Símbolo en mayoría de lenguajes de programación:_ `!`.
- **Conjunción ($\textcolor{DarkSlateGray} {[Y]}$)**: Devuelve `Verdadero` si y solo si **todos** sus $\textcolor{RoyalBlue} {operandos}$ son `Verdadero`.
    
    - _Símbolo en pseudocódigo:_ `[Y]` (o `[AND]`).
    - _Símbolo en mayoría de lenguajes de programación:_ `&&`.
- **Disyunción ($\textcolor{DarkSlateGray} {[O]}$)**: Devuelve `Verdadero` si **al menos uno** de sus $\textcolor{RoyalBlue} {operandos}$ es `Verdadero`.
    
    - _Símbolo en pseudocódigo:_ `[O]` (o `[OR]`).
    - _Símbolo en mayoría de lenguajes de programación:_ `||`.

![[BooleanosEj.png]]
*Figura: Ejemplo de uso de los booleanos.*

---
#### Vease también o relacionado

#### Referencias