---
date: 2025-05-10T18:27
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Diagrama de Hasse
## Definición Formal
Un diagrama de Hasse es una representación gráfica simplificada de un conjunto parcialmente ordenado (A, ≼) que cumple:

1. **Eliminación de bucles y lazos**: Se omiten los bucles en cada nodo (propiedad reflexiva: a ≼ a)
2. **Reducción transitiva**: Se suprimen las aristas que pueden deducirse por transitividad (si a ≼ b y b ≼ c, se elimina a ≼ c)
3. **Orientación implícita**: Las relaciones se dibujan como segmentos sin flechas, donde la dirección ascendente representa el orden
Ejemplo antes de Hasse:
![[DiagramadeHasseEj1.png]]
Ejemplo después de Hasse:
![[DiagramadeHasseEj2.png]]

## Propiedades Estructurales

#### Elementos Característicos
- **Minimales**: Nodos sin segmentos entrantes (no existen elementos menores)
- **Maximales**: Nodos sin segmentos salientes (no existen elementos mayores)
- **Cadenas**: Secuencias totalmente ordenadas conectadas por segmentos
- **Anticadenas**: Conjuntos de nodos sin conexiones entre ellos (elementos incomparables)

### Teorema de Unicidad
Para todo conjunto finito parcialmente ordenado, existe un único diagrama de Hasse salvo isomorfismo de grafos, que preserva:
1. Las relaciones de orden no transitivas
2. La jerarquía entre elementos
3. Las propiedades de minimalidad/maximalidad

## Construcción Algorítmica

1. **Grafo inicial**: Dibujar todos los elementos y relaciones de cobertura (a ≼ b si no existe c tal que a ≼ c ≼ b)
2. **Disposición vertical**: Organizar los elementos en niveles según su posición en el orden
3. **Simplificación**:
   - Eliminar todas las autoreferencias
   - Remover conexiones redundantes
   - Omitir indicadores de dirección

Antes:
![[DiagramadeHasseConstrucción1.png]]
Después: 
![[DiagramadeHasseConstrucción2.png]]
## Ejemplo Clásico: Divisibilidad

Para A = {1,2,3,4,6,12} con relación "divide":
- Niveles:
  - Nivel 0: 1 (mínimo)
  - Nivel 1: 2, 3 (primos)
  - Nivel 2: 4, 6 (múltiplos inmediatos)
  - Nivel 3: 12 (máximo)
- Conexiones esenciales:
  - 2 → 4, 2 → 6
  - 3 → 6
  - 4 → 12, 6 → 12

## Propiedades Detectables

1. **Dimensión de Orden**: Número mínimo de órdenes totales cuya intersección reproduce el orden parcial
2. **Altura**: Longitud de la cadena más larga (número de niveles - 1)
3. **Ancho**: Tamaño de la anticadena más grande

## Limitaciones y Consideraciones

1. **Conjuntos infinitos**: Solo aplicable a órdenes finitos o con buenas bases
2. **Complejidad visual**: Órdenes con muchas relaciones pueden volverse ilegibles
3. **Interpretación contextual**: La dirección del orden debe especificarse convencionalmente (generalmente hacia arriba)
![[Interpretación Geométrica- Logica.png]]
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.5)