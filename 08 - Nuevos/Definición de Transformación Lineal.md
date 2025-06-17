---
date: 2025-06-08T20:35
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Definición de Transformación Lineal

## Definición Formal
Una transformación lineal $T: V \to W$ entre espacios vectoriales $V$ y $W$ sobre un campo $\mathbb{K}$ satisface:
1. **Aditividad**:  
   $\color{pink}{T(\mathbf{u} + \mathbf{v}) = T(\mathbf{u}) + T(\mathbf{v})}\quad \forall \mathbf{u},\mathbf{v} \in V$
2. **Homogeneidad**:  
   $\color{red}{T(c\mathbf{u}) = cT(\mathbf{u})}\quad \forall c \in \mathbb{K}, \mathbf{u} \in V$

*Notación*: Cuando $V = W$, $T$ se denomina **operador lineal**.
## Propiedades
1. **Preservación de Combinaciones Lineales**:  
   $\boxed{T(c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k) = c_1T(\mathbf{v}_1) + \cdots + c_kT(\mathbf{v}_k)}$

2. **Núcleo e Imagen**:  
   - $\ker(T) = \{\mathbf{v} \in V \mid T(\mathbf{v}) = \mathbf{0}\}$ (subespacio de $V$)
   - $\operatorname{Im}(T) = \{T(\mathbf{v}) \mid \mathbf{v} \in V\}$ (subespacio de $W$)

3. **Teorema de la Dimensión**:  
   $\boxed{\dim V = \dim \ker(T) + \dim \operatorname{Im}(T)}$

## Ejemplos de TLs

### 1. Transformación Matricial
Para $A \in M_{m \times n}(\mathbb{R})$, la función $T_A: \mathbb{R}^n \to \mathbb{R}^m$ definida por:
$$
\color{green}{T_A(\mathbf{x}) = A\mathbf{x}}
$$
es lineal. *Ejemplo*: Rotaciones en $\mathbb{R}^2$.

### 2. Transformación Cero
$$
\color{purple}{T(\mathbf{v}) = \mathbf{0}\quad \forall \mathbf{v} \in V}
$$

### 3. Operador Identidad
$$
\color{orange}{I(\mathbf{v}) = \mathbf{v}\quad \forall \mathbf{v} \in V}
$$

### 4. Dilatación/Contracción
Para $k \in \mathbb{R}$:
$$
\color{pink}{T(\mathbf{v}) = k\mathbf{v}}
$$
- $k>1$: Dilatación  
- $0<k<1$: Contracción

![[TLEjemplo.png]]

### 5. Proyección Ortogonal
Sea $W \subseteq V$ subespacio con base ortonormal $\{\mathbf{w}_1, \dots, \mathbf{w}_k\}$:
$$
\color{teal}{T(\mathbf{v}) = \sum_{i=1}^k \langle \mathbf{v}, \mathbf{w}_i \rangle \mathbf{w}_i}
$$
![[TL_Ej2.png]]
*Ejemplo*: Proyección en el plano $xy$ en $\mathbb{R}^n$:
$$
T(x,y,z) = (x,y,0)
$$
![[TL_EJ3.png]]
### 6. Transformación de Coordenadas
Para base $S = \{\mathbf{v}_1, \dots, \mathbf{v}_n\}$ de $V$:
$$
\color{brown}{T(\mathbf{v}) = [\mathbf{v}]_S}
$$
donde $[\mathbf{v}]_S$ es el vector de coordenadas de $\mathbf{v}$ respecto a $S$.

### 7. Operadores en Espacios de Funciones
- **Derivación**:  
  $\color{navy}{D(f) = f'}$ en $C^1(\mathbb{R}) \to C(\mathbb{R})$
- **Integración**:  
  $\color{magenta}{J(f) = \int_0^x f(t)dt}$ en $C(\mathbb{R}) \to C^1(\mathbb{R})$


## No Ejemplos
### Determinante
La función $\det: M_n(\mathbb{R}) \to \mathbb{R}$ **no** es lineal porque:
1. $\det(A+B) \neq \det(A) + \det(B)$
2. $\det(cA) = c^n \det(A) \neq c\det(A)$ (para $n>1$)

---
#### Vease también o relacionado

#### Referencias
- [[Howard Anton. Álgebra Lineal. 5ª Edición]]