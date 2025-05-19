---
date: 2025-05-12T19:00
Status: 
tags: []
---
**Etiquetas**: [[

# Propiedades de Estructuras Algebraicas

## Si $(G,*)$ es un grupo y $a,b,c$ son elementos cualesquiera de $G$ entonces:
 1. $(a^{-1})^{-1}=a$ 
2. $(a*b)^{-1}=b^{-1}*a^{-1}$
3. . $a*b=a*c$   implica que $b=c$
4. $b*a=c*a$ implica que $b=c$
5. La ecuación $a*x=b$ tiene solución única en $G$
## Demostración de 2, 3 y 5 (por ver)
2. $$
\begin{gather*}
    1.\quad\forall a \exists \, a^{-1}: \quad a * a^{-1} = a^{-1} * a = e , \\
    2.\quad\forall b \exists \, b^{-1}:\quad b * b^{-1} = b^{-1} * b = e. \\
     3.\quad(a*b)*(b^{-1}*a^{-1}) \quad | \quad (b^{-1}*a^{-1})*(a*b) \\
     4.\quad a*(b*b^{-1})*a^{-1} \quad | \quad b^{-1}*(a^{-1}*a)b^{-1} \\
     5.\quad a*(e)*a^{-1} \quad | \quad b^{-1}*(e)*b \\
     6.\quad a*a^{-1} \quad | \quad b*b^{-1} \\
     7.\quad e \quad | \quad e
\end{gather*}$$
3. absurdo $$ \begin{gather*}
	1.\quad \forall a \exists \, a^{-1}: \quad a * a^{-1} = a^{-1} * a = e \quad \text{Existencia de inv. al ser grupo} \\
	2.\quad b \neq c \quad \text{Negamos el consecuente}\\
	3.\quad a*b=a*c \quad \text{Aseguramos el antecedente}\\
	4.\quad a^{-1}*a*b=a^{-1}*a*c \quad \text{Op. con inv}\\
	5.\quad e*b=e*c \quad \text{def. inv.}\\
	6.\quad b=c \\
	C: b=c \land b\neq c \quad !!!
	\end{gather*}$$5.  $$ \begin{gather*} a*x=b \quad | \quad x*a=b \quad\text{hipótesis}\\
	a^{-1} *a*x=a^-1*b \quad | \quad x*a*a^{-1}=b*a^{-1}\quad \text{mult. inv}\\
	e*x=a^{-1}*b \quad | \quad x*e=b*a^{-1}\quad \text{def. inv.}\\
	x=a^{-1}*b \quad | \quad x=b*a^{-1} \quad \text{def neut.}
	\end{gather*}$$
---
#### Vease también o relacionado

#### Referencias