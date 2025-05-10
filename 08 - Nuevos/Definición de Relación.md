---
date: 2025-05-09T19:41
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Definición de Relación

Una **relación** $R$ de un conjunto $A$ a un conjunto $B$ es un subconjunto del producto cartesiano $A \times B$. Se denota:  
$$ R \subseteq A \times B $$  
- Si $(x, y) \in R$, se escribe $x R y$ ("*x está relacionado con y*").  

*”Otra forma es llamarla una relación binaria, porque es un subconjunto de un producto cartesiano de dos conjuntos. Al final de esta unidad se establece una relación n-aria como un subconjunto de un producto cartesiano de n conjuntos, donde n es cualquier número entero mayor o igual a dos. Tal relación es la estructura fundamental usada en bases de datos relacionales. Sin embargo, ya que nos concentramos en relaciones binarias en este libro, cuando usamos el término relación por sí mismo, queremos decir una relación binaria.”*
#### Ejemplo 1: Relación "Menor que" en $\mathbb{R}$  
$$ L = \{(x, y) \in \mathbb{R} \times \mathbb{R} \mid x < y\} $$  
**Propiedades:**  
- **No reflexiva**: $\forall x \in \mathbb{R}, x \nless x$  
- **Asimétrica**: Si $x < y$, entonces $y \nless x$  
- **Transitiva**: Si $x < y$ y $y < z$, entonces $x < z$  

**Preguntas típicas:**  
1. ¿$57 \, L \, 53$?  
   - **No**, porque $57 > 53$  
2. ¿$- \sqrt{17} \, L \, -\sqrt{14}$?  
   - **Sí**, ya que $-4.123 < -3.742$  

![[RelacionEjemploXY.png|700]]
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.1)