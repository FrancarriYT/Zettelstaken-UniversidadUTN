---
date: 2025-09-17T18:14
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Bits de Paridad

![[Bits de Paridad.png|600]]
Es el método más simple. Se añade un **bit adicional** a la palabra de datos para forzar que el número total de 1s sea par (paridad par) o impar (paridad impar). Esto asegura que $D_m \geq 2$.

### Ejemplo: BCD Natural con Paridad
| Decimal | BCD (Dato) | BCD c/ Paridad Par | BCD c/ Paridad Impar |
|:-------:|:----------:|:------------------:|:--------------------:|
| 0       | 0000       | `0000 0`           | `0000 1`             |
| 1       | 0001       | `0001 1`           | `0001 0`             |
| 2       | 0010       | `0010 1`           | `0010 0`             |
| 3       | 0011       | `0011 0`           | `0011 1`             |
| 4       | 0100       | `0100 1`           | `0100 0`             |
| 5       | 0101       | `0101 0`           | `0101 1`             |
| 6       | 0110       | `0110 0`           | `0110 1`             |
| 7       | 0111       | `0111 1`           | `0111 0`             |
| 8       | 1000       | `1000 1`           | `1000 0`             |
| 9       | 1001       | `1001 0`           | `1001 1`             |

> Ventajas y Desventajas del método
> Las ventajas de este método es la simpleza y sencillez de su uso. Sus desventajas son que detecta un número impar de errores. Osea que si dos bits cambian, la paridad se mantiene y el error pasa desapercibido.


---
#### Vease también o relacionado

#### Referencias