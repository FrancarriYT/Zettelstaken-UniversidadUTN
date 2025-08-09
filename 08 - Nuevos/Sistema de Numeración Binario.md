---
date: 2025-07-25T15:12
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Sistema de Numeración Binario

![[SistemaDeNumeraciónBinario.png]]
Conjunto de reglas que emplea **$\textcolor{Blue}{\text{símbolos 0 y 1}}$** (bits).  
Cada posición vale **$\textcolor{Green}{2^{\,i}}$**.

### Agrupaciones prácticas
| Nombre | Bits | Potencia | Ejemplo |
|---|---|---|---|
| **Bit** | 1 | $2^0$ | 1 |
| **Nibble** | 4 | $2^4=16$ | 1101 |
| **Byte (octeto)** | 8 | $2^8=256$ | 1010 0011 |

### Equivalencias rápidas  
Aprovechando potencias de 2:

| Decimal | Binario | Octal ($2^3$) | Hex ($2^4$) |
|---|---|---|---|
| 10 | 1010 | 12 | A |
| 25 | 11001 | 31 | 19 |
| 255 | 11111111 | 377 | FF |

$$
\boxed{
\begin{aligned}
\text{Binario} &\leftrightarrow \text{Hex: 4 bits} \to 1 \text{ cifra} \\
\text{Binario} &\leftrightarrow \text{Octal: 3 bits} \to 1 \text{ cifra}
\end{aligned}
}
$$

### Ejemplo
$$
\text{Binario: } \underbrace{0010}_{2}\underbrace{1001}_{9}\underbrace{1110}_{\text{E}}\underbrace{0101}_{5} = \textcolor{Purple}{\text{29E5}_{16}}
$$

### Prefijos binarios “potencias de 2”
| Prefijo | Valor decimal | Potencia |
|---|---|---|
| **1 Kilo** (K) | 1 024 | $2^{10}$ |
| **1 Mega** (M) | 1 048 576 | $2^{20}$ |
| **1 Giga** (G) | 1 073 741 824 | $2^{30}$ |
| **1 Tera** (T) | 1 099 511 627 776 | $2^{40}$ |

> **Nota**: 1 Kbit = 1024 bits, 1 Kbyte = 1024 bytes.

### Operaciones aritméticas
Reglas del álgebra decimal se aplican **directamente** porque ambos sistemas usan **el mismo algoritmo posicional**.

$$
\boxed{
\text{Binario} \equiv \text{Decimal con base } 2
}
$$
![[AlgebraBinariaEjemplo.png]]

---
#### Vease también o relacionado

#### Referencias