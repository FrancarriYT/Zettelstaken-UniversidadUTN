# Ejercicio Algebra de Boole 2

- (B,∨ ,∧ , ’, 0 , 1 ) = (D6 mcm(x,y), mcd(x,y), 6/x , 1, 6}, siendo D6 = {1, 2, 3, 6}, x ∨ y = mcm(x,y), x ∧ y = mcd(x,y), x´= 6/x, x ,y ∈ D6.

    - mcm : mínimo común múltiplo
    
    - mcd :  máximo común divisor


$$D_6 = \{1, 2, 3, 6\}$$ 
- mcm
![[EjercicioAlgebradeBoole2-1.jpeg|500]]

- mcd
![[EjercicioAlgebradeBoole2-2.jpeg|500]]

- $a´$ = 6/$a$ 
![[EjercicioAlgebradeBoole2-3.jpeg|200]]

Podemos observar que los elementos identidad son: 

$$ 0: 1$$
$$ 1: 6$$
Hacemos pruebas:

- mcm(1,1) = 1
    
- mcm(2,1) = 2
    
- mcm(3,1) = 3
    
- mcm(6,1) = 6
    

✅ Entonces **1 es el neutro de ∨** → es el **"0" booleano**

Probamos con 6:

- mcd(1,6) = 1
    
- mcd(2,6) = 2
    
- mcd(3,6) = 3
    
- mcd(6,6) = 6
    

✅ Entonces **6 es el neutro de ∧** → es el **"1" booleano**


- Veamos si es un algebra de boole: 

- **Clausura**: ✅
    Tanto el mcm como el mcd entre elementos de $D6⊂ \mathbb{N}$  siguen en D6
    
- **Conmutatividad**: ✅
    $\color{red} a \lor b = b \lor a, \quad a \land b = b \land a$  
    mcm y mcd son conmutativas: $mcm(x,y)=mcm(y,x)$ y lo mismo con mcd
    
- **Asociatividad**: ✅
    $\color{red}a \lor (b \lor c) = (a \lor b) \lor c, \quad a \land (b \land c) = (a \land b) \land c$
    Estas operaciones son asociativas también en ℕ
    
- **Distributividad**: ✅
    $\color{red}a \lor (b \land c) = (a \lor b) \land (a \lor c), \quad a \land (b \lor c) = (a \land b) \lor (a \land c)$
    mcd distribuye sobre mcm, y viceversa, **cuando los elementos son divisores de un número fijo** (como 6)
    
- **Elementos neutros**: ✅
    $\color{red}\text{Hay } 0 \text{ tal que } a \lor 0 = a, \quad \text{y } 1 \text{ tal que } a \land 1 = a$ 
    - Neutro de ∨1 porque $mcm(x,1)=x$
    - Neutro de ∧ 6 porque $mcd(x,6)=x$
    
- **Complementos**: ✅
    $\color{red}a \lor a' = 1, \quad a \land a' = 0$ 
    Probamos que $x \lor x' = 6 = 1, \quad x \land x' = 1 = 0$ 

- ### Es un algebra de boole ✅
