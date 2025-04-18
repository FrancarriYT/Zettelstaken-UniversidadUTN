---
date: 2025-04-12T20:49
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Permutaciones

## Definición
Una **permutación** de un conjunto de objetos es un ordenamiento único de todos los elementos en un renglón.  
**Ejemplo**:  
Para el conjunto $\{a, b, c\}$, las permutaciones son:  
`abc`, `acb`, `bac`, `bca`, `cab`, `cba` (6 en total).

## Permutaciones de un Conjunto de $n$ Elementos
El número de permutaciones de un conjunto con $n$ elementos es:  
$$
n! = n \times (n-1) \times (n-2) \times \dots \times 2 \times 1
$$

**Ejemplo** (EPP 9.2.8):  
- Palabra "EQUIPO" (6 letras distintas):  
  $$
  6! = 720 \text{ permutaciones.}
  $$

## Permutaciones Circulares
Cuando los objetos se disponen en un **círculo**, dos arreglos son iguales si uno es rotación del otro.  
**Fórmula**:  
$$
(n-1)! 
$$

**Ejemplo** (EPP 9.2.9):  
- 6 diplomáticos alrededor de una mesa:  
  $$
  5! = 120 \text{ formas.}
  $$
  *(Imagen del libro: Figura 9.2.5 muestra la disposición circular)*.
![[EjemploPermutacionesDiplomático.png]]

## r-Permutaciones (Permutaciones Parciales)
Una **r-permutación** es una selección **ordenada** de $r$ elementos de un conjunto de $n$.  osea, es SIMILAR pero NO igual a una combinatoria. Ver [[Combinaciones]]
**Fórmula**:  
$$
P(n, r) = \frac{n!}{(n - r)!}
$$
![[RPermutaciones.png]]
**Casos Especiales**:  
- $P(n, n) = n!$ (permutación completa).  
- $P(n, 1) = n$.

**Ejemplos**:  
1. $P(5, 2) = 5 \times 4 = 20$ (EPP 9.2.10a).  
2. 4-permutaciones de 7 objetos:  
   $$
   P(7, 4) = 7 \times 6 \times 5 \times 4 = 840.
   $$

## Permutaciones con Restricciones
### Letras Específicas Juntas
**Ejemplo** (EPP 9.2.8b):  
- En "EQUIPO", si "EQ" deben estar juntas:  
  Tratar "EQ" como una unidad → 5 elementos a permutar:  
  $$
  5! = 120 \text{ formas.}
  $$

### Probabilidad con Restricciones
- Probabilidad de que "EQ" estén juntas en "EQUIPO":  
  $$
  \frac{120}{720} = \frac{1}{6} \approx 16.67\%.
  $$


## Propiedades Algebraicas
**Teorema** (EPP 9.2.12):  
Para $n \geq 2$:  
$$
P(n, 2) + P(n, 1) = n^2
$$

**Demostración**:  
$$
P(n, 2) = n(n-1), \quad P(n, 1) = n \\[5pt]
n(n-1) + n = n^2 - n + n = n^2.
$$

## Aplicaciones Clave
1. **Selección de Cargos** (Ejemplo EPP 9.2.11):  
   - Elegir 3 letras de "BYTES" y ordenarlas:  
     $$
     P(5, 3) = 5 \times 4 \times 3 = 60.
     $$
   - Si la primera letra es "B":  
     $$
     P(4, 2) = 4 \times 3 = 12.
     $$
   ![[PermutacionesEjemplo.png]]
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]]