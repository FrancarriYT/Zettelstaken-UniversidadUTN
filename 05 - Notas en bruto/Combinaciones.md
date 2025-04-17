---
date: 2025-04-12T21:16
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Combinaciones

### Definición
Una **r-combinación** de un conjunto de $n$ elementos es un subconjunto no ordenado de $r$ elementos. Se denota por $\binom{n}{r}$.

**Fórmula**:
$$
\binom{n}{r} = \frac{n!}{r!(n - r)!}
$$

**Ejemplo** (EPP 9.5.4):  
- Equipos de 5 personas de un grupo de 12:
  $$
  \binom{12}{5} = \frac{12!}{5!7!} = 792
  $$



## Aplicaciones 

### 1. Equipos con Restricciones
- **Equipos que incluyen/excluyen miembros específicos** (EPP 9.5.5):  
  - Si dos miembros (A y B) deben estar juntos o ausentes:  
    $$
    \binom{10}{3} + \binom{10}{5} = 120 + 252 = 372
    $$
  - Si dos miembros (C y D) no pueden trabajar juntos:  
    $$
    \binom{12}{5} - \binom{10}{3} = 792 - 120 = 672
    $$
![[EjemploCombinatoria.png]]
### 2. Equipos con Composición Específica
- **3 hombres y 2 mujeres** (EPP 9.5.7a):  
  $$
  \binom{5}{3} \cdot \binom{7}{2} = 10 \cdot 21 = 210
  $$

### 3. Manos de Póquer
- **Dos pares** (EPP 9.5.8a):  
  - Elegir 2 denominaciones, 2 cartas de cada, y 1 carta restante:  
    $$
    \binom{13}{2} \cdot \binom{4}{2}^2 \cdot \binom{44}{1} = 78 \cdot 36 \cdot 44 = 123{,}552
    $$


## Permutaciones con Objetos Indistinguibles

**Teorema** (EPP 9.5.2):  
Si hay $n$ objetos con $n_1$ de tipo 1, $n_2$ de tipo 2, ..., $n_k$ de tipo $k$, el número de permutaciones es:
$$
\frac{n!}{n_1! \cdot n_2! \cdots n_k!}
$$

**Ejemplo**:  
- Permutaciones de "BANANA":  
  $$
  \frac{6!}{3!2!} = 60
  $$


## Números de Stirling de Segunda Clase

### Definición
$S(n, r)$ = Número de formas de particionar un conjunto de $n$ elementos en $r$ subconjuntos no vacíos.

**Ejemplos** (EPP 9.5.12):  
- $S(4, 2) = 7$  
- $S(4, 3) = 6$

### Relación de Recurrencia
$$
S(n, r) = S(n-1, r-1) + r \cdot S(n-1, r)
$$
**Condiciones iniciales**:  
- $S(n, 1) = 1$  
- $S(n, n) = 1$


## Precauciones 

### Evitar el Doble Conteo
- **Ejemplo incorrecto** (EPP 9.5.11):  
  Al contar equipos con al menos un hombre, no usar:  
  $$
  \binom{5}{1} \cdot \binom{11}{4} = 1{,}650 \quad (\text{¡Error!})
  $$
  **Solución correcta**: Usar regla de la diferencia:  
  $$
  \binom{12}{5} - \binom{7}{5} = 792 - 21 = 771
  $$

#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (9)