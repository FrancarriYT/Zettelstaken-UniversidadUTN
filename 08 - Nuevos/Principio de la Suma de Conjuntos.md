---
date: 2025-04-12T21:01
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Principio de la Suma de Conjuntos

## Definición Formal
Si un conjunto finito $A$ es la unión de $k$ subconjuntos mutuamente disjuntos $A_1, A_2, \dots, A_k$, entonces:
$$
N(A) = N(A_1) + N(A_2) + \dots + N(A_k)
$$

## Aplicaciones

### Ejemplo 1: Contraseñas de longitud ≤ 3 (EPP 9.3.1)
- **Problema**: Contar contraseñas de 1 a 3 letras (con repetición).  
- **Solución**:  
  - Contraseñas de longitud 1: $26$  
  - Contraseñas de longitud 2: $26^2$  
  - Contraseñas de longitud 3: $26^3$  
  - **Total**:  
    $$
    26 + 26^2 + 26^3 = 18{,}278 \text{ contraseñas.}
    $$
![[EjemploContraseñas.png]]
### Ejemplo 2: Enteros divisibles por 5 (EPP 9.3.2)
- **Problema**: Contar enteros de 3 dígitos divisibles por 5.  
- **Solución**:  
  - **Subconjuntos**:  
    - Terminan en $0$: $9 \times 10 = 90$ (dígitos: 1-9 y 0-9).  
    ![[ReglaDeLaSumaConjuntosEjemplo2.png]]
    - Terminan en $5$: $9 \times 10 = 90$.  
    ![[EjemploPrincipioDeLaSuma.png]]
  - **Total**:  
    $$
    90 + 90 = 180 \text{ enteros.}
    $$


#### Vease también o relacionado

#### Referencias