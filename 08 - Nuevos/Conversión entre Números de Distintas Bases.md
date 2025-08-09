---
date: 2025-07-25T15:19
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Conversión entre Números de Distintas Bases

![[ConversiónDeBinarioADecimal.png]]
### Regla general

| Componente | Método | Resultado |
|---|---|---|
| **Parte entera** | $\textcolor{Blue}{\text{Divisiones sucesivas}}$ por la **nueva base** | Restos → dígitos **de abajo-arriba** |
| **Parte fraccionaria** | $\textcolor{Orange}{\text{Multiplicaciones sucesivas}}$ por la **nueva base** | Partes enteras → dígitos **de arriba-abajo** |

### Parte entera – Ejemplo paso a paso  
Convertir **$\textcolor{Green}{25_{10}}$** a binario:

| División | Resto |
|---|---|
| $25 \div 2 = 12$ | **$\textcolor{Red}{1}$** |
| $12 \div 2 = 6$  | **$\textcolor{Red}{0}$** |
| $6 \div 2 = 3$   | **$\textcolor{Red}{0}$** |
| $3 \div 2 = 1$   | **$\textcolor{Red}{1}$** |
| $1 \div 2 = 0$   | **$\textcolor{Red}{1}$** |

Leyendo los restos **de abajo-arriba**:

$$
\boxed{25_{10} = 11001_2}
$$

### Parte fraccionaria 
Convertir **$\textcolor{Purple}{0{,}21_{10}}$** a binario:

| Multiplicación | Parte entera |
|---|---|
| $0{,}21 \times 2 = 0{,}42$ | **$\textcolor{Blue}{0}$** |
| $0{,}42 \times 2 = 0{,}84$ | **$\textcolor{Blue}{0}$** |
| $0{,}84 \times 2 = 1{,}68$ | **$\textcolor{Blue}{1}$** |
| $0{,}68 \times 2 = 1{,}36$ | **$\textcolor{Blue}{1}$** |
| $0{,}36 \times 2 = 0{,}72$ | **$\textcolor{Blue}{0}$** |
| … | … |

Tomando las partes enteras **de arriba-abajo**:

$$
\boxed{0{,}21_{10} \approx 0{,}\textcolor{Red}{0011010}_2}
$$

### Número mixto  
Si $N$ tiene **entera y fraccionaria**, se aplican **ambos métodos** y se concatenan:

$$
\boxed{
N_{10} = \underbrace{25}_{\text{entera}} + \underbrace{0{,}21}_{\text{fracc.}} \Longrightarrow
N_2 = 11001{.}0011010\ldots
}
$$

> **Recordatorio**: la parte fraccionaria puede ser **periódica**; se **trunca** según la precisión requerida.


---
#### Vease también o relacionado

#### Referencias