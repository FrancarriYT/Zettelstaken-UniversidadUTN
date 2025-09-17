---
date: 2025-09-17T17:28
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Codigos Detectores de Errores

![[Codigos Detectores de Errores.png]]
Los equipos y el canal de transmisión están expuestos a **ruidos internos y externos** que pueden alterar la información (cambiar un 0 por un 1 o viceversa).

- **Detección de Error:** Solo se identifica que hubo un error → Se necesita **retransmitir** la información (Protocolos ARQ).
- **Corrección de Error:** Se identifica y corrige el error localmente → **No** se requiere retransmisión (FEC - Forward Error Correction).

###  Distancia de Hamming

- **Distancia de Hamming ($d$):** Número de bits en los que difieren dos palabras de código cualesquiera.
	- Ej: $d(1010, 1100) = 2$ (difieren en el 2do y 3er bit).

- **Distancia Mínima ($D_m$):** La menor de todas las distancias de Hamming entre cualquier par de palabras en el código.
	- Es el indicador más importante del poder de un código.

>  Si un código utiliza **todas** las combinaciones binarias posibles (ej: 2 bits para 00, 01, 10, 11), su $D_m = 1$ y **NO** puede detectar ni corregir errores. La detección requiere dejar combinaciones binarias sin usar (inválidas).

### Capacidad vs Distancia Mínima
La capacidad de un código está determinada únicamente por su $D_m$:

- **Detección de $d$ errores:** Se requiere $D_m \geq d + 1$
- **Corrección de $c$ errores:** Se requiere $D_m \geq 2c + 1$

| $D_m$ | Puede Detectar | Puede Corregir |
|:-----:|:--------------:|:--------------:|
| 1     | 0 errores      | 0 errores      |
| 2     | 1 error        | 0 errores      |
| 3     | 2 errores      | 1 error        |
| 4     | 3 errores      | 1 error        |

---
#### Vease también o relacionado

#### Referencias