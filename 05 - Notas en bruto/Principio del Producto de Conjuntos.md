---
date: 2025-04-12T18:00
Status: 
tags: []
---
**Etiquetas**: [[Matemática Discreta]]

# Principio del Producto de Conjuntos

## Definición Formal
Si un proceso puede dividirse en $k$ pasos independientes donde:
- Paso 1 tiene $n_1$ opciones,
- Paso 2 tiene $n_2$ opciones,
- ...,
- Paso $k$ tiene $n_k$ opciones,

el **número total de resultados posibles** es:
$$
n_1 \times n_2 \times \dots \times n_k
$$
![[ProductoDeConjuntos.png]]

## Conexión con Producto Cartesiano
Para $k$ conjuntos finitos $A_1, A_2, \dots, A_k$:
$$
|A_1 \times A_2 \times \dots \times A_k| = |A_1| \times |A_2| \times \dots \times |A_k|
$$

**Ejemplo**:
- Si $A = \{x, y\}$ y $B = \{1, 2, 3\}$:
  $$
  |A \times B| = 2 \times 3 = 6 \quad \text{(Pares: } (x,1), (x,2), \dots, (y,3)\text{)}
  $$

## Aplicaciones Clave

### 1. Conteo de Tuplas
- **NIP de 4 dígitos** (con repetición):  
  $10^4 = 10{,}000$ opciones.
- **Sin repetición**:  
  $10 \times 9 \times 8 \times 7$.
![[EjemploNips.png]]
### 2. Circuitos Lógicos
- Para 2 entradas $(P, Q)$:  
  $2^4 = 16$ tablas de verdad posibles (cada salida es 0 o 1).

### 3. Permutaciones Parciales
- Elegir presidente, tesorero y secretario entre 4 personas:  
  - Sin restricciones: $4 \times 3 \times 2 = 24$.
  - Con restricciones (ejemplo de Ann y Cyd/Dan): Usar árbol de decisiones.
![[PermutaciónParcial.png]]
---

## Advertencias
- **Independencia**: Solo aplica si las opciones por paso no dependen de elecciones previas.  
  Si hay dependencia, usar **árboles** (como en elección de funcionarios).
- **No conmutatividad**:  
  $A \times B \neq B \times A$ (a menos que $A = B$).

---

## Ejemplo Integrado
**Problema**: ¿Cuántas cadenas de 3 bits existen?  
**Solución**:  
Cada bit tiene 2 opciones ($0$ o $1$). Por la regla del producto:
$$
2 \times 2 \times 2 = 8 \text{ cadenas}
$$
**Lista**: `000`, `001`, `010`, `011`, `100`, `101`, `110`, `111`.

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (cap 9)