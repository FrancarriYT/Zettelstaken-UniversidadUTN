---
date: 2025-09-17T18:18
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Código de Hamming

Es un código **corrector** que no solo detecta sino que **corrige** errores. Mezcla bits de dato con bits de paridad estratégicamente colocados.

### Bits de Paridad Superpuestos

Cada bit de paridad ($p_i$) verifica la paridad de un subconjunto específico de bits. Al recibir la palabra, se recalculan estos bits. La combinación de los resultados (llamada **síndrome**) indica directamente la posición del bit erróneo.

## Procedimiento para un Código $(n, k)$

Donde $n$ es el total de bits transmitidos y $k$ es el número de bits de dato.

### 1. Determinar Número de Bits de Paridad ($r$)
Se debe cumplir la desigualdad:
$$2^r \geq k + r + 1$$

**Ejemplo:** Para $k = 4$ bits de dato:
$$2^r \geq 4 + r + 1$$
$$r = 3 \rightarrow 8 \geq 8 \quad \text{(se cumple)}$$

### 2. Posicionamiento de los Bits (de derecha a izquierda)
- **Bits de paridad:** en posiciones potencias de 2 $(1, 2, 4, 8, \dots)$
  - $p_0$: posición 1 ($2^0$)
  - $p_1$: posición 2 ($2^1$)
  - $p_2$: posición 4 ($2^2$)
- **Bits de dato:** en las posiciones restantes $(3, 5, 6, 7, \dots)$

### 3. Cálculo de los Bits de Paridad
Cada $p_i$ calcula paridad par de las posiciones cuyo número en binario tiene un `1` en la $i$-ésima posición.

### 4. Detección y Corrección
Al recibir:
1. Recalcular todos los bits de paridad
2. Calcular el síndrome (binario formado por los resultados: $p_2p_1p_0$)
3. Si síndrome $\neq 0$, su valor decimal indica la posición del error
![[SindromeMeme.png]]

## Ejemplo: Transmisión del Dato 1010

### Paso 1: Configuración Inicial
- **Dato a transmitir:** $d = 1010$
- **Bits de paridad necesarios:** $r = 3$
- **Posiciones (de derecha a izquierda):** 
  - $p_0$: pos 1
  - $p_1$: pos 2  
  - $d_3$: pos 3
  - $p_2$: pos 4
  - $d_5$: pos 5
  - $d_6$: pos 6
  - $d_7$: pos 7

**Estructura inicial:** $d_7 \ d_6 \ d_5 \ p_2 \ d_3 \ p_1 \ p_0 = 1 \ 0 \ 1 \ \_ \ 0 \ \_ \ \_$

### Paso 2: Cálculo de Bits de Paridad

|  Bit  | Verifica Posiciones | Cálculo                     |         Valor         |
| :---: | :-----------------: | :-------------------------- | :-------------------: |
| $p_0$ |       1,3,5,7       | $\_$, 0, 1, 1 → Paridad Par | $\textcolor{cyan}{0}$ |
| $p_1$ |       2,3,6,7       | $\_$, 0, 0, 1 → Paridad Par | $\textcolor{cyan}{1}$ |
| $p_2$ |       4,5,6,7       | $\_$, 1, 0, 1 → Paridad Par | $\textcolor{cyan}{0}$ |

### Paso 3: Palabra a Transmitir
$$1 \ 0 \ 1 \ \textcolor{cyan}{0} \ 0 \ \textcolor{cyan}{1} \ \textcolor{cyan}{0}$$

### Paso 4: Recepción con Error
**Supongamos error en posición 3 ($d_3$):** Se recibe $1 \ 0 \ 1 \ 0 \ \textcolor{red}{1} \ 1 \ 0$

### Paso 5: Detección del Error

| Bit | Verifica | Cálculo | Resultado | Error |
|:---:|:--------:|:--------|:---------:|:-----:|
| $p_0$ | 1,3,5,7 | 0, $\textcolor{red}{1}$, 1, 1 | Impar | $\textcolor{red}{1}$ |
| $p_1$ | 2,3,6,7 | 1, $\textcolor{red}{1}$, 0, 1 | Impar | $\textcolor{red}{1}$ |
| $p_2$ | 4,5,6,7 | 0, 1, 0, 1 | Par | $\textcolor{green}{0}$ |

**Síndrome:** $\textcolor{green}{0}\textcolor{red}{1}\textcolor{red}{1}_2 = 3_{10}$

### Paso 6: Corrección
El síndrome indica error en posición 3. Se invierte el bit en esa posición:

**Palabra corregida:** $1 \ 0 \ 1 \ 0 \ \textcolor{green}{0} \ 1 \ 0$

---
#### Vease también o relacionado

#### Referencias