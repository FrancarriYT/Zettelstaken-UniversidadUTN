---
date: 2025-06-13T16:24
Status: 
tags: []
---
**Etiquetas**: [[

# Álgebra de Boole

    Un álgebra booleana es un conjunto con dos operaciones binarias ∨ y ∧, una        operación unaria ‘ y dos elementos distintos 0 y 1 

➢Las operaciones ∨, ∧ y ' son llamadas unión (o suma booleana), intersección (o producto booleano) y complemento respectivamente

➢También se dice que 0 es el elemento cero booleano y 1 es el elemento unidad boolena o respectivamente

➢Teorema: Si B es un álgebra de boole finita, entonces $\color{green}|B| = 2^n$ (n natural)
    Observación: Para que un conjunto finito B sea un álgebra de boole es condición necesaria que tenga $2^n$ (n natural) elementos  (condición necesaria pero **NO SUFICIENTE**)

## $\color{red}Leyes:$ 

para cualesquier a, b, c : 

- ### ==Leyes asociativas 
$$\begin{align*}
a \lor (b \lor c) &= (a \lor b) \lor c \\
a \land (b \land c) &= (a \land b) \land c
\end{align*}$$ 
- ### ==Leyes conmutativas
$$\begin{align*}
a \lor b &= b \lor a \\
a \land b &= b \land a
\end{align*}$$ 
- ### ==Leyes distributivas
 $$ \begin{align*}
a \lor (b \land c) &= (a \lor b) \land (a \lor c) \\
a \land (b \lor c) &= (a \land b) \lor (a \land c)
\end{align*} $$ 
- ### ==Leyes de identidad 
$$ \begin{align*}
a \lor 0 &= a \\
a \land 1 &= a
\end{align*} $$
 
- ### ==Leyes de complementos
$$ \begin{align*}
a \lor a' &= 1 \\
a \land a' &= 0
\end{align*}$$

- [[Ejercicio Algebra de Boole 1]] 
- [[Ejercicio Algebra de Boole 2]] 
- Ejemplo Básico: https://www.youtube.com/watch?v=705J1NBy1Dw
## $\color{yellow}Propiedades:$ 

Sea B un álgebra booleana, entonces para cualesquiera a, b ∈ B se cumple:

### • ==Leyes de idempotencia:== $a ∨ a = a \quad \text{y} \quad a ∧ a = a$ 


### • ==Leyes de acotación:== $a ∨ 1 = 1 \quad \text{y} \quad  a ∧ 0 = 0$ 


### • ==Leyes de absorción:== $a ∨ (a ∧ b) = a \quad \text{y} \quad a ∧ (a ∨ b) = a$


### • ==Unicidad del complemento:== 
### Si a ∨ x = 1  y  a ∧ x = 0, entonces x = a'

### • ==Involución:== $a ∈ B, (a' )' = a$


### • ==Leyes de De Morgan:== $(a ∨ b)' = a' ∧ b' \quad \text{y} \quad (a ∧ b)' = a' ∨ b'$ 

- [[Ejercicios-leyes y propiedades]] 

# Orden en Álgebras de Boole


 ➢En toda Álgebra de Boole  ( B , ∨ , ∧ , ’, 0 , 1 )es posible definir un $\color{green}orden$ $\color{green}parcial$ $\color{green}≼$, es decir una relación binaria que cumpla las propiedades reflexiva, anticimetrica y transitiva.
   Se define la relación como:
## $$\color{green}a \preceq b \iff a \land b = a $$
    $\textbf{Reflexiva:} \quad \forall a \in A: \ aRa$
    
    $\textbf{Antisimétrica:} \quad \forall a, b \in A: \ aRb \land bRa \Rightarrow a=b$
    
    $\textbf{Transitiva:} \quad \forall a, b, c \in A: \ aRb \land bRc \Rightarrow aRc$


## $\color{red}Demostración$

- $Reflexiva$
    $\forall a \in B: \ a \preceq a \quad \text{ya que por idempotencia } a \land a = a$

- $Anticimetrica$
    ![[ordenalgebradeboole1.jpeg]]

- $Transitiva$ 
    ![[ordenalgebradeboole2.jpeg]]

# Átomos en un Álgebras de Boole

**Definición**:  
Sea (B,∨ ,∧ , ’, 0 , 1 ) un **álgebra de Boole**.  
Un elemento $a∈B$  se dice que es un **átomo de B** si:

- $0≺a,y$                                                    $\color{red}(x \prec y \quad \text{si} \quad x \preceq y \quad \text{pero} \quad x \neq y)$ 
- $\text{No existe } x \in B \text{ tal que } 0 \prec x \prec a$ 

![[atomosalgebradeboole.jpeg]]


---
#### Vease también o relacionado


#### Referencias