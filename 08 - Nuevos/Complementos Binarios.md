---
date: 2025-07-25T15:40
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Complementos Binarios


Para un número binario con **m bits enteros** y **k bits fraccionarios**:

| Tipo                     | Expresión                         | Observación             |
| ------------------------ | --------------------------------- | ----------------------- |
| **Complemento a 1** (C1) | $\boxed{C_1(N)=2^{\,m}-N-2^{-k}}$ | Invertir todos los bits |
| **Complemento a 2** (C2) | $\boxed{C_2(N)=2^{\,m}-N}$        | C1 + 1                  |

### Método rápido en binario puro (sin fracción)

| Acción | Complemento a 1                                       | Complemento a 2                                    |
| ------ | ----------------------------------------------------- | -------------------------------------------------- |
| Paso 1 | **$\textcolor{Green}{\text{Invertir bits}}$** (0 ↔ 1) | **$\textcolor{Green}{\text{Invertir bits}}$**      |
| Paso 2 | —                                                     | **$\textcolor{Red}{\text{Sumar 1}}$** al resultado |

### Ejemplo concreto  
Convertir **$\textcolor{Blue}{10011}$** (5 bits):

| Operación | Resultado |
|---|---|
| **C1** | $\overline{10011}=01100$ |
| **C2** | $01100+1=\boxed{01101}$ |
Verificación con la fórmula:

$$
C_2(10011)=2^{5}-10011=100000-10011=\boxed{01101}
$$

### Con fracciones  
Regla **idéntica**: se completan con ceros a la derecha para tener **m+k** bits.

Ejemplo:  
Para **$\textcolor{Purple}{1100011{,}110}$** (m = 7, k = 3):

- **C1**: Invertir **todos** los bits → **$\textcolor{Orange}{0011100{,}001}$**  
- **C2**: C1 + **$\textcolor{Red}{0{,}001}$** → **$\textcolor{Orange}{0011100{,}010}$**

### ¿Para qué sirven?
- **$\textcolor{Teal}{\text{Restar}}$** mediante **suma** (hardware más simple).  
- **$\textcolor{Magenta}{\text{Representar números negativos}}$** sin doble signo.

> **Resumen**:  
> **Complemento a 2** es el **estándar** en computadoras por tener **un solo cero** y **sumador universal**.

---
#### Vease también o relacionado

#### Referencias