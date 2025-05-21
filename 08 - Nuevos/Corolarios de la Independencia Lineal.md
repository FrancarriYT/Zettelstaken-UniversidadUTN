---
date: 2025-05-21T20:22
Status: 
tags: []
---
**Etiquetas**: [[Espacios Vectoriales]]

# Corolarios de la Independencia Lineal

### 🔸 **Teorema 1: Conjunto Unitario No Nulo**
**Enunciado**:  
Todo conjunto $S = \{\mathbf{v}\}$ con $\mathbf{v} \neq \mathbf{0}$ es **linealmente independiente**.

**Demostración**:  
Sea $c_1\mathbf{v} = \mathbf{0}$. Como $\mathbf{v} \neq \mathbf{0}$, la única solución es $c_1 = 0$.  
$\therefore S$ es LI.

**Ejemplo**:  
$\boxed{\{\begin{pmatrix} 1 \\ -3 \end{pmatrix}\}}$ es LI.

### 🔸 **Teorema 2: Inclusión del Vector Nulo**
**Enunciado**:  
Si $S = \{\mathbf{v}_1, \dots, \mathbf{v}_k, \mathbf{0}\}$, entonces $S$ es **linealmente dependiente**.

**Demostración**:  
La combinación lineal:  
$$
0\mathbf{v}_1 + \dots + 0\mathbf{v}_k + 1\vec{0} = \vec{0}
$$  
tiene coeficientes no todos nulos.  
$\therefore S$ es LD.

**Ejemplo**:  
$\boxed{\{\begin{pmatrix} 2 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 0 \end{pmatrix}\}}$ es LD.

### 🔸 **Teorema 3: Caracterización de Dependencia**
**Enunciado**:  
Un conjunto de vectores $S = \{\mathbf{v}_1, \mathbf{v}_2, ..., \mathbf{v}_k\}$ es linealmente dependiente (LD) si y solo si al menos uno de sus vectores puede escribirse como combinación lineal de los demás.

**Demostración**:  

1. **Parte 1 (⇒): Si S es LD, entonces un vector es combinación de los otros**  
   - Por definición, si S es LD existe una combinación lineal:  
     $$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_k\mathbf{v}_k = \mathbf{0}$$  
     donde al menos un coeficiente $c_j \neq 0$.  
   - Podemos despejar $\mathbf{v}_j$:  
     $$c_j\mathbf{v}_j = -c_1\mathbf{v}_1 - \cdots - c_{j-1}\mathbf{v}_{j-1} - c_{j+1}\mathbf{v}_{j+1} - \cdots - c_k\mathbf{v}_k$$  
     $$\mathbf{v}_j = \left(-\frac{c_1}{c_j}\right)\mathbf{v}_1 + \cdots + \left(-\frac{c_{j-1}}{c_j}\right)\mathbf{v}_{j-1} + \left(-\frac{c_{j+1}}{c_j}\right)\mathbf{v}_{j+1} + \cdots + \left(-\frac{c_k}{c_j}\right)\mathbf{v}_k$$  
   - Esto muestra que $\mathbf{v}_j$ es combinación lineal de los demás vectores.

2. **Parte 2 (⇐): Si un vector es combinación de los otros, entonces S es LD**  
   - Supongamos que $\mathbf{v}_1 = a_2\mathbf{v}_2 + a_3\mathbf{v}_3 + \cdots + a_k\mathbf{v}_k$  
   - Podemos reescribir como:  
     $$(-1)\mathbf{v}_1 + a_2\mathbf{v}_2 + a_3\mathbf{v}_3 + \cdots + a_k\mathbf{v}_k = \mathbf{0}$$  
   - Esta es una combinación lineal no trivial (pues el coeficiente de $\mathbf{v}_1$ es -1 ≠ 0), por lo que S es LD.

**Ejemplo**:  
Consideremos los vectores en $\mathbb{R}^2$:  
$$\mathbf{v}_1 = \begin{pmatrix}1\\2\end{pmatrix}, \mathbf{v}_2 = \begin{pmatrix}3\\6\end{pmatrix}$$  
Observamos que $\mathbf{v}_2 = 3\mathbf{v}_1$ (es combinación lineal de $\mathbf{v}_1$).  
Por tanto, el conjunto $\{\mathbf{v}_1, \mathbf{v}_2\}$ es linealmente dependiente.
**Corolario**:  
Para dos vectores, son LD si y solo si son paralelos (uno es múltiplo escalar del otro) :p.
### 🔸 **Teorema 4: Matriz Cuadrada y Determinante**
**Enunciado**:  
Para $A = [\mathbf{v}_1 \vert \dots \vert \mathbf{v}_n] \in \mathbb{R}^{n \times n}$:  
$$\{\mathbf{v}_1, \dots, \mathbf{v}_n\} \text{ es LI} \iff \det(A) \neq 0.$$

**Demostración**:  
- $\det(A) \neq 0 \iff A\mathbf{x} = \mathbf{0}$ tiene solución única $\mathbf{x} = \mathbf{0}$ $\iff$ los vectores son LI.

**Ejemplo**:  
Para $\mathbf{v}_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}, \mathbf{v}_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$:  
$\det \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = 1 \neq 0 \Rightarrow$ LI.

### 🔸 **Teorema 5: Coplanaridad en $\mathbb{R}^3$**
**Enunciado**:  
$\mathbf{u}, \mathbf{v}, \mathbf{w} \in \mathbb{R}^3$ son LD $\iff$ son coplanares $\iff \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 0$.

**Demostración**:  
- $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 0$ indica que el volumen del paralelipépido es cero (vectores en el mismo plano).

**Ejemplo**:  
$\mathbf{u} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \mathbf{v} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \mathbf{w} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}$:  
$\mathbf{v} \times \mathbf{w} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} \Rightarrow \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 0 \Rightarrow$ LD.
![[Paralelipépido.png]]

---
#### Vease también o relacionado

#### Referencias