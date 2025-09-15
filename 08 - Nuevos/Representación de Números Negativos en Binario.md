---
date: 2025-09-15T18:17
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Representación de Números Negativos en Binario

### a) Valor Absoluto y Signo:
Supongamos un número binario de n bits. El bit más significativo se reserva para el signo (bit de signo Bs) y el resto para el valor absoluta (Mantisa M). Esta es la forma en que representamos los números negativos en decimal. Bit de Signo $\textcolor{Green} 0$ : $\textcolor{Green}+$ ($\textcolor{Green}{\text{positivo}}$), y $\textcolor{Red}1$: $\textcolor{Red}-$ ($\textcolor{Red}{\text{negativo}}$)
![[ValorAbsolutoSigno.png]]
### b) Mediante el Convenio de Complemento a 2:
El bit más significativo es el bit de signo. Los restantes (Mantisa M), si el número es negativo, son el complemento a 2. Bit de Signo $\textcolor{Green} 0$ : $\textcolor{Green} +$ ($\textcolor{Green}{\text{positivo}}$), $\textcolor{Red} 1$ : $\textcolor{Red} -$ ($\textcolor{Red}{\text{negativo}}$)
![[Complementoa2.png]]
### c) Mediante el Convenio de Complemento a 1: 
El bit más significativo es el bit de signo, los restantes (Mantisa M), si el número es negativo, son el complemento a 1. Bit de Signo $\textcolor{Green} 0$ : $\textcolor{Green} +$ ($\textcolor{Green}{\text{positivo}}$), $\textcolor{Red} 1$ : $\textcolor{Red} -$ ($\textcolor{Red}{\text{negativo}}$)
![[Complementoa1.png]]

### d) Mediante el Convenio de Exceso $2^{(n-1)}$
El bit más significativo es el bit de signo, los restantes (Mantisa M), si el número es negativo, son el complemento a 2. Bit de Signo $\textcolor{Green} 1$ : $\textcolor{Green} +$ ($\textcolor{Green}{\text{positivo}}$), $\textcolor{Red} 0$ : $\textcolor{Red} -$ ($\textcolor{Red}{\text{negativo}}$)

![[TablaDeArquitectura2n-1.png]]







---
#### Vease también o relacionado

#### Referencias