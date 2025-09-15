---
date: 2025-09-15T19:14
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Punto Flotante
![[Punto Flotante.png]]

Se rige bajo la norma **IEEE 754**, la cual establece 3 tipos de representaciones:
![[Simple y Doble Precisión.png]]

## ¿Cómo se normaliza un número en Punto Flotante?
N.A: Por términos de simplicidad vamos a trabajar con precisión simple
![[Simple Precisión.png]]
N.A: En el caso de la UTN trabajaremos con 128 no con 127 como veremos en otros lados por lo que no es confiable trabajar con ayudas externas

## Ejemplo: 
Convertiremos el número $754$ a Punto Flotante en simple precisión en base 2
### Paso 1: Identificar el signo del número
$754 = +754 \rightarrow \textcolor{Cyan}{\text{positivo}} \rightarrow \textcolor{Cyan}0$ 
### Paso 2: Transformar el número a binario
$(754)_{10} \rightarrow 10 1111 0010 \rightarrow 0.\textcolor{Red}{10 1111 0010} \times 2^{\textcolor{Yellow}{10}}$ 

### Paso 3: Obtenemos el exponente
Por ser el exponente de 8 bits, según la formula ($2^{n-1}$), trabajamos con $2^{8-1} = 2^7 = 128$
$\textcolor{Yellow}{\text{Exponente}} = \textcolor{Yellow}{10} + 128 = 138 \rightarrow \textcolor{Yellow}{1000 1010}$ 
### Paso 4: Ordenamos los valores finales
$$\boxed{\textcolor{Cyan}0}\boxed{ \textcolor{Yellow}{10001010} } \boxed{\textcolor{Red}{1011110010000000000000}}$$
$\textcolor{Cyan}{\text{Signo}}$, $\textcolor{Yellow}{\text{Exponente}}$, $\textcolor{Red}{\text{Mantisa}}$ 
N.A: Cuando el número no llegue a ocupar nuestros 23 bits de mantisa, completaremos con $0$ a la derecha ya que no afectan al resultado por estar después de la coma.

---
#### Vease también o relacionado

#### Referencias