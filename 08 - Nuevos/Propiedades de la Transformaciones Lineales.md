---
date: 2025-06-09T19:31
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Propiedades de la Transformaciones Lineales

Si $T: V \to W$ es transformación lineal, entonces:
1. **Preservación del cero**:  
   $\color{pink}{T(\mathbf{0}_V) = \mathbf{0}_W}$
2. **Imagen del inverso**:  
   $\color{red}{T(-\mathbf{v}) = -T(\mathbf{v}) \quad \forall \mathbf{v} \in V}$
3. **Diferencia de vectores**:  
   $\color{green}{T(\mathbf{v} - \mathbf{w}) = T(\mathbf{v}) - T(\mathbf{w}) \quad \forall \mathbf{v},\mathbf{w} \in V}$

*Demostración*:  
- $T(\mathbf{0}) = T(0 \cdot \mathbf{v}) = 0 \cdot T(\mathbf{v}) = \mathbf{0}$  
- $T(-\mathbf{v}) = T((-1)\mathbf{v}) = (-1)T(\mathbf{v}) = -T(\mathbf{v})$  
- $T(\mathbf{v} - \mathbf{w}) = T(\mathbf{v} + (-1)\mathbf{w}) = T(\mathbf{v}) + (-1)T(\mathbf{w})$

## Conservación de Combinaciones Lineales
Para $\mathbf{v}_1, \dots, \mathbf{v}_k \in V$ y escalares $c_1, \dots, c_k$:  
$$\boxed{\color{purple}{T\left(\sum_{i=1}^k c_i\mathbf{v}_i\right) = \sum_{i=1}^k c_i T(\mathbf{v}_i)}}$$

### Determinación por Bases
Si $S = \{\mathbf{v}_1, \dots, \mathbf{v}_n\}$ es base de $V$, entonces $T$ queda **completamente determinada** por las imágenes $T(\mathbf{v}_i)$.  
Para $\mathbf{v} = \sum c_i \mathbf{v}_i$: (c1v1 + c2v2 + ... + cnvn) 
$$T(\mathbf{v}) = \sum c_i T(\mathbf{v}_i)$$

**Ejemplo**:  
Base $S = \{(1,1,1), (1,1,0), (1,0,0)\}$ de $\mathbb{R}^3$ con:  
- $T(1,1,1) = (1,0)$  
- $T(1,1,0) = (2,-1)$  
- $T(1,0,0) = (4,3)$  

Para $\mathbf{v} = (x,y,z)$:  
1. Resolver: $\begin{cases} x = c_1 + c_2 + c_3 \\ y = c_1 + c_2 \\ z = c_1 \end{cases}$ $\Rightarrow$ $c_1 = z$, $c_2 = y - z$, $c_3 = x - y$  
2. $$T(x,y,z) = z(1,0) + (y-z)(2,-1) + (x-y)(4,3) = \color{orange}{(4x - 2y - z,\ 3x - 4y + z)}$$  
3. $T(2,-3,5) = (9,23)$

## Composición de Transformaciones
Dadas $T_1: U \to V$ y $T_2: V \to W$ lineales, la composición $T_2 \circ T_1: U \to W$ definida por:  
$$\color{teal}{(T_2 \circ T_1)(\mathbf{u}) = T_2(T_1(\mathbf{u}))}$$  
es también lineal.
![[ComposicionDeTLS.png]]
*Demostración*:  
- $(T_2 \circ T_1)(\mathbf{u} + \mathbf{v}) = T_2(T_1(\mathbf{u} + \mathbf{v})) = T_2(T_1(\mathbf{u}) + T_1(\mathbf{v})) = T_2(T_1(\mathbf{u})) + T_2(T_1(\mathbf{v}))$  
- $(T_2 \circ T_1)(c\mathbf{u}) = T_2(T_1(c\mathbf{u})) = T_2(cT_1(\mathbf{u})) = cT_2(T_1(\mathbf{u}))$

**Ejemplo**:  
$T_1: P_1 \to P_2$ con $T_1(p(x)) = xp(x)$  
$T_2: P_2 \to P_2$ con $T_2(p(x)) = p(2x+4)$  
Entonces:  
$$(T_2 \circ T_1)(a + bx) = T_2(x(a + bx)) = T_2(ax + bx^2) = a(2x+4) + b(2x+4)^2$$

### Propiedades Especiales
- **Operador identidad**: Si $I: V \to V$ es $I(\mathbf{v}) = \mathbf{v}$, entonces:  
  $$\boxed{T \circ I = T \quad \text{y} \quad I \circ T = T}$$
- **Asociatividad**:  
  $$(T_3 \circ T_2) \circ T_1 = T_3 \circ (T_2 \circ T_1)$$


## Aplicaciones y No Linealidades
### Transformación no Lineal
$T: \mathbb{R}^2 \to \mathbb{R}^2$ con $T(\mathbf{x}) = \mathbf{x} + \mathbf{x}_0$ ($\mathbf{x}_0 \neq \mathbf{0}$) **no es lineal** porque:  
$$T(\mathbf{0}) = \mathbf{x}_0 \neq \mathbf{0}$$

![[TransformacionesLinealesPropiedades.png]]


---
#### Vease también o relacionado

#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]] (8.1)