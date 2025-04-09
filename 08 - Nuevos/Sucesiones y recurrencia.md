---
date: 2025-04-09T16:32
Status: 
tags: []
---
**Etiquetas**: [[Lógica y Estructuras Discretas]]

# Sucesiones y recurrencia

## Definición 1: Una sucesión de números reales es una función $$f : \mathbb{N}_0 \to R, f (n) = a_n$$y se escribe $\{a_n\}_n\in \mathbb{N}_0$ . En algunos casos es usual utilizar el conjunto de los números naturales $\mathbb{N}$ en lugar del conjunto de los enteros no negativos $\mathbb{N}_0$ , sin que este cambio modifique el concepto de sucesión.

#### Ejemplo 1: Sea la sucesión $a_n = \frac{n}{n+1}$ para $n \in \mathbb{N}$ Desarrollamos los primeros términos $$a_1 = \frac{1}{1+1}= \frac{1}{2} \quad a_2 = \frac{2}{2+1}=\frac{2}{3} \quad a3 =\frac{3}{3+1}=\frac{3}{4} 3 4$$
## Definición 2: Una sucesión de números reales $\{a_n\}_{n\in \mathbb{N}}$ es recurrente si existe una ecuación que exprese el término general $a_n$ de la sucesión en función de uno o más de sus términos anteriores: $a_1;a_2;:::;a_{n-1}$ , para todos los $n\ge\mathbb{N}_0$ donde $\mathbb{N}_0\in\mathbb{N}$. A esta ecuación se la llama ==relación de recurrencia== o ==ecuación en diferencias==

#### Ejemplo 2: Sea la relación de recurrencia $a_{n+1} + a_n$ , para $n\ge0$ . Es decir, si desarrollamos los primeros términos vemos que $$ para\quad n = 0\quad a_2=a_1+a_0 $$
#### $$ para\quad n = 1\quad a_3=a_2+a_1 $$
#### $$para\quad n = 2\quad a_4=a_3+a_2 $$
### Definición 3: Si los términos de una sucesión $\{a_n\}_{n \in \mathbb{N}_0}$  satisfacen una relación de recurrencia, entonces la sucesión se denomina ==solución== de la relación de recurrencia.

#### Ejemplo 3: Sea la progresión geométrica $(0.1)$ $4,12,36,108...$ cuya razón común es $3$. Si $\{a_n\}_{n \in \mathbb{N}_0}$ representa a la sucesión de la progresión $(0.1)$, es decir $$a_0=4\quad a_1=12\quad a_2=36 ...$$ Para obtener los infinitos términos de la sucesión debemos representar en forma general la relación $$\frac{a_n}{a_{n-1}}=3\quad n\ge1$$ $$a_n=3a_{n-1}\quad n\ge1$$ Pero esta relación de recurrencia no es única, ya que con la sucesión $5,15,45,135...$ también se satisface. Para que tenga una ==ÚNICA SOLUCIÓN== debemos indicar uno de los términos de la sucesión, por ejemplo $a_0=4$ a lo cual se lo llama ==condición inicial==. Por lo cual a partir de $$a_0=4$$ $$a_n=3a_{n-1}\quad n\ge1$$ 
---
#### Vease también o relacionado

#### Referencias