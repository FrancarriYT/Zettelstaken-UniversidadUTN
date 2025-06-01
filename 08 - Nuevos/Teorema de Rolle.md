---
date: 2025-06-01T13:39
Status: 
tags: []
---
**Etiquetas**: [[Aplicaciones del Cálculo Diferencial]]

# Teorema de Rolle

##  **Enunciado**
Sea $f$ una función que cumple:
1. **Continua** en $[a, b]$  
2. **Derivable** en $(a, b)$  
3. **$f(a) = f(b)$**  

Entonces, **existe** $c \in (a, b)$ tal que:  
$$ \boxed{f'(c) = 0} $$

##  Interpretación Geométrica
![[TeoremaDeRolle.png]]
*Existe al menos un punto $(c, f(c))$ donde la tangente es horizontal.*

##  **Demostración**
### **Caso I**: $f(x) = k$ (constante)  
- $f'(x) = 0$ para todo $x \in (a, b)$.  

### **Caso II**: $f(x) > f(a)$ para algún $x \in (a, b)$  
1. Por **Weierstrass**, $f$ tiene máximo en $[a, b]$.  
2. Como $f(a) = f(b)$, el máximo está en $c \in (a, b)$.  
3. Por **Fermat**, $f'(c) = 0$.  

### **Caso III**: $f(x) < f(a)$ para algún $x \in (a, b)$  
- Análogo al Caso II, pero con mínimo.  


##  **Ejemplos**
### **Ejemplo 1 (Movimiento Físico)**  
Si un objeto está en la misma posición en tiempos $t = a$ y $t = b$, existe $c \in (a, b)$ donde la velocidad es cero:  
$$ \boxed{f'(c) = 0} $$

### **Ejemplo 2 (Raíces Únicas)**  
Demostrar que $x^3 + x + 1 = 0$ tiene **una única raíz real**:  
1. **Existencia**: $f(0) = 1$, $f(-1) = -1$ → Por **TVM**, hay raíz en $(-1, 0)$.  
2. **Unicidad**: Supón dos raíces $a, b$. Por **Rolle**, existiría $c$ con $f'(c) = 0$. Pero $f'(x) = 3x^2 + 1 \geq 1$. $\color{red}¡Contradicción! ※$ 

![[TeoremadeRolleEjemplo.png]]
##  **Relación con Otros Teoremas**
- **Teorema del Valor Medio**: Generalización de Rolle (sin exigir $f(a) = f(b)$).  
- **Teorema de Fermat**: Base para la demostración en puntos críticos.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.2)