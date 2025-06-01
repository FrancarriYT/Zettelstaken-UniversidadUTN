---
date: 2025-06-01T18:45
Status: 
tags: []
---
**Etiquetas**: [[Aplicaciones del Cálculo Diferencial]]

# Teorema del Valor Medio

## **Enunciado**
Sea $f$ una función que cumple:  
1. **Continua** en $[a, b]$  
2. **Derivable** en $(a, b)$  

Entonces, **existe** $c \in (a, b)$ tal que:  
$$ \boxed{f'(c) = \frac{f(b) - f(a)}{b - a}} $$  
**Interpretación**: *Existe un punto donde la tangente es paralela a la recta secante que une $(a, f(a))$ y $(b, f(b))$.*

![[TeoremadelValorMedio.png]]
*(Visualización: La recta azul es la secante AB; las rojas son tangentes paralelas en $c_1$ y $c_2$.)*
##  **Demostración**
1. **Construimos la función auxiliar**:  
   $$ h(x) = f(x) - \left( f(a) + \frac{f(b) - f(a)}{b - a}(x - a) \right) $$  
   *(Restamos $f(x)$ y la recta secante AB)*  

2. **Verificamos hipótesis de Rolle**:  
   - $h(a) = h(b) = 0$  
   - $h$ es continua en $[a, b]$ y derivable en $(a, b)$.  

3. **Aplicamos Rolle**: Existe $c \in (a, b)$ con $h'(c) = 0$.  
   $$ \Rightarrow h'(c) = f'(c) - \frac{f(b) - f(a)}{b - a} = 0 $$  
   $$ \Rightarrow \boxed{f'(c) = \frac{f(b) - f(a)}{b - a}} \quad \blacksquare $$

![[TeoremaDelValorMedioDemostracion.png]]
##  **Ejemplos**
### **Ejemplo 1 (Stewart)**  
Para $f(x) = x^3 - x$ en $[0, 2]$:  
1. Calculamos:  
   $$ \frac{f(2) - f(0)}{2 - 0} = \frac{6 - 0}{2} = 3 $$  
2. Buscamos $c \in (0, 2)$ tal que $f'(c) = 3$:  
   $$ f'(x) = 3x^2 - 1 \Rightarrow 3c^2 - 1 = 3 \Rightarrow c = \sqrt{\frac{4}{3}} $$  
![[TeoremadelValorMedioEj.png]]
*($c \approx 1.154$ donde la tangente es paralela a AB).*

### **Ejemplo 2 (Acotación de Funciones)**  
Si $f(0) = -3$ y $f'(x) \leq 5$ $\forall x$, ¿cuál es el máximo valor posible de $f(2)$?  
**Solución**:  
$$ f(2) = f(0) + f'(c)(2 - 0) \leq -3 + 5 \cdot 2 = 7 $$  
*(El valor máximo posible es $7$)*.

##  **Relación con Otros Teoremas**
###  **Teorema de Rolle**  
Caso particular cuando $f(a) = f(b)$.  
###  **Teorema del Valor Medio Generalizado (Cauchy)**  
Para $f$ y $g$ continuas en $[a, b]$ y derivables en $(a, b)$:  
$$ \frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)} $$ 
---
#### Vease también o relacionado
- [[Teorema de Rolle]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.2)