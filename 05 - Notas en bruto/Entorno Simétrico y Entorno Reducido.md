---
date: 2025-03-19T14:19
Status: 
tags: []
---
**Etiquetas**: [[Relaciones y Funciones]]

# Entorno Simétrico 
Sea $a \in \mathbb{R}$ un punto central y $h > 0$ su radio. Se define el **entorno simétrico** como:

$$
E(a; h) = \{ x \in \mathbb{R} \mid |x - a| < h \} = (a - h, a + h)
$$

### Características Clave:
1. **Centro**: Punto medio $a$ del intervalo
2. **Radio**: Distancia $h$ desde el centro a los extremos
3. **Representación Geométrica**:
   ![[EntornoSimetrico(grafico).jpg]]

### Propiedades:
- **Fórmulas de conversión**:
  - Para un intervalo $(x_1, x_2)$:
    $$
    a = \frac{x_1 + x_2}{2}, \quad h = \frac{|x_1 - x_2|}{2}
    $$

### Ejemplo Resuelto:
**Dado** $E(2; 4)$:
- Extremos: 
  $$x_1 = 2 + 4 = 6, \quad x_2 = 2 - 4 = -2$$
- Intervalo: 
  $$I = (-2, 6)$$
- Notación alternativa: 
  $$E = \{x \mid |x - 2| < 4\}$$

## Entorno Reducido 
Un entorno que excluye su propio centro:

$$
E^*(a; h) = E(a; h) \setminus \{a\} = \{x \in \mathbb{R} \mid 0 < |x - a| < h\}
$$

### Representación Gráfica:
![[EntornoReducido(grafico).jpg]]

### Ejemplo Resuelto:
**Dado** $E^*(-2; 0.5)$:
- Extremos: 
  $$x_1 = -2 + 0.5 = -1.5, \quad x_2 = -2 - 0.5 = -2.5$$
- Intervalo: 
  $$I = (-2.5, -2) \cup (-2, -1.5)$$
- Notación alternativa: 
  $$E^* = \{x \mid 0 < |x + 2| < 0.5\}$$



### Comparación Visual
| Concepto         | Notación    | Incluye el centro | Representación Matemática |
| ---------------- | ----------- | ----------------- | ------------------------- |
| Entorno estándar | $E(a; h)$   | Sí                | $x - a< h$                |
| Entorno reducido | $E^*(a; h)$ | No                | $0 <x - a< h$             |



---
#### Vease también o relacionado

#### Referencias