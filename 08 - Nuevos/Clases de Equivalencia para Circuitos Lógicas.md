---
date: 2025-05-10T17:12
Status: 
tags: []
---
**Etiquetas**: [[Ejemplos de Clases de Equivalencia]]

# Clases de Equivalencia para Circuitos Lógicas

## Definición de la Relación
Para circuitos $C_1, C_2 \in S$ (con 2 entradas y 1 salida):
$$
C_1 E C_2 \iff \text{Tablas de verdad de } C_1 \text{ y } C_2 \text{ son idénticas}
$$

### Estructura de las Clases de Equivalencia
1. **Cada clase** $[C]$ contiene **todos los circuitos** con la misma tabla de verdad.
2. **Tablita de verdad :3** (4 combinaciones de entradas):

![[ClasedeEquivalenciaparaCircuitos Lógicas.png]]
## Cálculo del Número de Clases
- **Posibles tablas**: Cada tabla es una cadena binaria de 4 bits (salidas para PQ=11,10,01,00).
- **Total de clases**: $2^4 = 16$ (todas las combinaciones posibles de salidas).

**Ejemplo de dos clases distintas**:
1. Clase del circuito **AND**: $[C_{AND}]$ → Salidas `[1,0,0,0]` para entradas `[11,10,01,00]`
2. Clase del circuito **OR**: $[C_{OR}]$ → Salidas `[1,1,1,0]`
![[ClasesdeEquivalenciaparaCircuitos Lógicas.png]]


- **Número de clases**: 16 (una por cada tabla de verdad posible).
- **Cardinalidad de cada clase**: Infinita (existen infinitos circuitos para una misma tabla).
- **Aplicación**: Optimización de circuitos agrupando equivalentes :).
---
#### Vease también o relacionado
- [[Partición Inducida por una Relación de Equivalencia]]
#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.3)