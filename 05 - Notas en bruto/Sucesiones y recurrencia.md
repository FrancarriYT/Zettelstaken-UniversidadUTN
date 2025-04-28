---
date: 2025-04-09T16:32
Status: 
tags: []
---
**Etiquetas**: [[Demostraciones, Inducciones y Recurrencias]]

# Sucesiones y recurrencia

### Definición 1: Una sucesión de números reales es una función $$f : \mathbb{N}_0 \to R, f (n) = a_n$$y se escribe $\{a_n\}_n\in \mathbb{N}_0$ . En algunos casos es usual utilizar el conjunto de los números naturales $\mathbb{N}$ en lugar del conjunto de los enteros no negativos $\mathbb{N}_0$ , sin que este cambio modifique el concepto de sucesión.

#### Ejemplo 1: Sea la sucesión $a_n = \frac{n}{n+1}$ para $n \in \mathbb{N}$ Desarrollamos los primeros términos $$a_1 = \frac{1}{1+1}= \frac{1}{2} \quad a_2 = \frac{2}{2+1}=\frac{2}{3} \quad a3 =\frac{3}{3+1}=\frac{3}{4} 3 4$$
### Definición 2: Una sucesión de números reales $\{a_n\}_{n\in \mathbb{N}}$ es recurrente si existe una ecuación que exprese el término general $a_n$ de la sucesión en función de uno o más de sus términos anteriores: $a_1;a_2;:::;a_{n-1}$ , para todos los $n\ge\mathbb{N}_0$ donde $\mathbb{N}_0\in\mathbb{N}$. A esta ecuación se la llama ==relación de recurrencia== o ==ecuación en diferencias==

#### Ejemplo 2: Sea la relación de recurrencia $a_{n+1} + a_n$ , para $n\ge0$ . Es decir, si desarrollamos los primeros términos vemos que 
#### $$ para\quad n = 0\quad a_2=a_1+a_0 $$ $$ para\quad n = 1\quad a_3=a_2+a_1 $$ $$para\quad n = 2\quad a_4=a_3+a_2 $$
### Definición 3: Si los términos de una sucesión $\{a_n\}_{n \in \mathbb{N}_0}$  satisfacen una relación de recurrencia, entonces la sucesión se denomina ==solución== de la relación de recurrencia.

#### Ejemplo 3: Sea la progresión geométrica $(0.1)$ $4,12,36,108...$ cuya razón común es $3$. Si $\{a_n\}_{n \in \mathbb{N}_0}$ representa a la sucesión de la progresión $(0.1)$, es decir $$a_0=4\quad a_1=12\quad a_2=36 ...$$ Para obtener los infinitos términos de la sucesión debemos representar en forma general la relación $$\frac{a_n}{a_{n-1}}=3\quad n\ge1$$ $$a_n=3a_{n-1}\quad n\ge1$$ Pero esta relación de recurrencia no es única, ya que con la sucesión $5,15,45,135...$ también se satisface. Para que tenga una ==ÚNICA SOLUCIÓN== debemos indicar uno de los términos de la sucesión, por ejemplo $a_0=4$ a lo cual se lo llama ==condición inicial==. Por lo cual a partir de $$a_0=4$$ $$a_n=3a_{n-1}\quad n\ge1$$  $$a_0 = 4$$ $$a_1 = 3a_0 = 3 \cdot 4$$
$$a_2 = 3a_1 = 3 \cdot (3 \cdot 4) = 3^2 \cdot 4$$
$$a_3 = 3a_2 = 3 \cdot (3^2 \cdot 4) = 3^3 \cdot 4$$
 Generalizando, tenemos la solución general de la relación de recurrencia:
 $$a_n = 3^n \cdot 4,\quad n \geq 0$$
#### Ejemplo 4: Consideremos la sucesión de Fibonacci:  
$0,\ 1,\ 1,\ 2,\ 3,\ 5,\ 8,\ 13,\ \dots$  
que se representa por medio de la relación de recurrencia:  
$$F_{n+2} = F_{n+1} + F_n,\quad n \geq 0$$
con condiciones iniciales:  
$$F_0 = 0,\quad F_1 = 1$$
### Definición 4. Una relación de recurrencia de la forma
 $$a_n = c_1 a_{n-1} + c_2 a_{n-2} + \cdots + c_k a_{n-k} + g(n)$$se llama relación de recurrencia lineal de grado k con coeficientes constantes, donde $c_1, c_2,\cdots , c_k$ son números reales y $c_k\neq 0$. La relación de recurrencia se llama lineal porque cada $a_i$ se eleva ala potencia $1$ y no hay producto entre términos de la sucesión de la forma $a_i\times a_j$ . Como el término $a_n$ se expresa en término de los anteriores $k$ términos
 $$a_{n-1},a_{n-2},\cdots ,a_{n-k}$$Se dice que la relación de recurrencia es de grado $k$. Es decir, el grado es la diferencia entre los subíndices mayor y menor de los miembros de la sucesión que aparecen en la relación de recurrencia
 $$n-(n-k)=k$$
 Si $g_{(n)}=0$, se dice que la relación de recurrencia es homogénea, en caso contrario se dice no homogénea.
 #### Ejemplo 5. Sea la relación $a_n=2a_{n-1}+3a_{n-2}+4^{n}$ esta es la recurrencia, de grado $2$, con coeficiente constante, no homogénea.
 #### Ejemplo 6. Sea la relación $a_n=a_{n-1}\times a_{n-2}$ esta es de recurrencia, no lineal, de grado $2$, homogénea.
 #### Ejemplo 7. Sea la relación $a_n=-n^{2}a_{n-3}$ esta es de recurrencia, lineal, de grado $3$, con coeficiente no constante, homogénea.
## 1. Solución de las relaciones de recurrencia
#### como resolver relaciones de recurrencias lineales, con coeficientes constantes, de primer y segundo grado. Aunque estos procedimientos pueden generalizarse a grados superiores.

### 1.1 Relación de recurrencia de primer grado. Sea la relación de recurrencia lineal, de grado $1$, de coeficientes constantes, homogénea
$$a_n=c_1a_{n-1},n\geq 1$$
$$a_n-c_1a_{n-1}=0$$
Proponemos una solución de la forma, donde $\lambda \in \mathbb{R}$ cualquiera
$$a_n=\lambda r^{n}, r\neq 0$$
Sustituimos (1.3) en (1.1)
$$\lambda r^{n}-c_1\lambda r^{n-1}=0$$
$$\lambda r^{n-1} (r-c_1)=0$$
como $r\neq 0$, obtenemos la ecuación característica de la relación de recurrencia
### $$r-c_1=0$$
y su raíz característica es:
$$r=c_1$$
La solución general de la relación de recurrencia (1.1) es:
$$a_n=\lambda c_1^{n}$$ Ejemplo 8. Encuentre la solución general de la relación de recurrencia $a_n=2a_{n-1}, n\in \mathbb{N}$ 
$$a_n-2a_{n-1}=0, n\in \mathbb{N}$$
Construimos el polinomio característico de la relación de recurrencia ($r-c_1^{n}$)
$$r-2=0$$
su raíz por ende es
$$r=2$$
entonces la solución general de la relación de recurrencia es:
$$a_n=\lambda 2^{n},\quad ,n\in \mathbb{N}_0 \quad y\quad \lambda \in \mathbb{N}$$
Ejemplo 9 Encuentre la solución general de la relación de recurrencia $a_0=5$ y $a_n=3a_{n-1}, n\in \mathbb{N}$ 
$$a_n-3a_{n-1}=0, n\in \mathbb{N}$$
Construimos el polinomio característico de la relación de recurrencia$$r-3=0$$
raíz:$$r=3$$
y solución general:$$a_n=\lambda 3^{n},\quad ,n\in \mathbb{N}_0\quad y\quad \lambda \in \mathbb{R}$$
Notemos que hasta aquí tenemos infinitas posibilidades de sucesiones $\{ a_n \}$ tantas como valores reales $\lambda$ dijéramos en la expresión. Como el ejercicio incluye la condición inicial
$$a_0=5$$
Debemos hallar la única solución que verifica$$a_0=5,\quad a_n=3a_{n-1}, n\in \mathbb{N}$$
Lo conseguimos sustituyendo en la solución general$$a_0=\lambda 3^{0}$$$$5=\lambda . 1$$$$5=\lambda$$
Por ende, la única solución de la relación de recurrencia es:
$$a_n=5 . 3^{n}, n\geq 0$$
### 1.2 Relación de recurrencia de segundo grado. Sea la relación de recurrencia lineal, de grado $2$, de coeficientes constantes, homogénea
(1.4)$$a_n=c_1a_{n-1}+c_2a_{n-2}, n\geq 2$$
(1.5)$$a_n-c_1a_{n-1}-c_2a_{n-2}=0$$
Proponemos una solución de la forma, donde $\lambda \in \mathbb{R}$ cualquiera,
(1.6)$$a_n=\lambda r^{n}, r\neq 0$$
sustituimos (1.3) en (1.1)$$\lambda r^{n}-c_1\lambda r^{n-1}-c_2\lambda r^{n-2}=0$$$$\lambda r^{n-2}(r^2-c_1r-c_2)=0$$
como $r\neq 0$, obtenemos la ecuación característica de la relación de recurrencia$$r^2-c_1r-c_2=0$$
raíces:$$r=r_1\quad y\quad r=r_2$$
Como la ecuación característica es de segundo orden, se obtienen $3$ formas diferentes para la solución de la relación de recurrencia, dependiendo de la naturaleza de las raíces

- Si $r_1$ y $r_2$ son raíces reales distintas. La solución general de la relación de recurrencia es$$a_n=\lambda_1 r^{n}+\lambda_2 n r^n,$$
- Si $r_1$ y $r_2$ son raíces reales iguales, $r_1=r_2=r$. La solución general de la relación de recurrencia es$$a_n=\lambda_1 r^n+\lambda_2 nr^n,$$
- Si $r_1$ y $r_2$ son raíces complejas conjugadas, $r_1=a+ib$ y $r_2=a-ib$. La solución general de la relación de recurrencia es $$a_n=p^n(\lambda_1 \cos(n\theta) + \lambda_2 \sin(n\theta)),$$
donde$$p=\sqrt {a^2+b^2}$$
$$tg\theta=\frac {b}{a}$$
donde el ángulo $\theta \in [0,2\pi)$ se debe elegir teniendo en cuenta el cuadrante del plano cartesiano en donde se ubica el punto $(a;b)$
	En todos los casos, $\lambda_1$ y $\lambda_2$ son constantes reales arbitrarias determinadas por las condiciones iniciales
## Teorema 1. (para relaciones de recurrencia no homogéneas)Sea una relación de recurrencia no homogénea lineal con coeficientes constantes de la forma
(1.7)$$a_n=c_1a_{n-1}+c_2a_{n-2}+\cdots +c_ka_{n-k}+g_{(n)}$$
donde $a_n^{(h)}$ es la solución de la relación de recurrencia homogénea asociada$$a_n=c_1a_{n-1}+c_2a_{n-2}+\cdots +c_ka_{n-k}$$
y $a_n^{(p)}$ es una solución particular de (1.7)

1.3 Soluciones particulares. No hay un procedimiento general para determinar la solución particular de una relación de recurrencia. Sin embargo, para ciertas funciones $g_{(n)}$ se conocen las formas de soluciones particulares y éstas se determinan mediante el método de coeficientes indeterminados. La siguiente tabla proporciona ciertas formas de $g_{(n)}$ y las formas de la correspondiente solución particular:

| Forma de $g_{(n)}$     | Forma de $a_n^{(p)}$                     | Ejemplo de $g_{(n)}$ |
| ---------------------- | ---------------------------------------- | -------------------- |
| $c$ constante          | $A$ constante                            | $g_{(n)}=3$          |
| $n$                    | $A_1n+A_0$                               | $g_{(n)}=2n+1$       |
| $n^2$                  | $A_2n^2+A_1n+A_0$                        | $g_{(n)}=n^2-1$      |
| $n^t, t\in \mathbb{N}$ | $A_tn^t+A_{t-1}n^{t-1}+\cdots +A_1n+A_0$ | $g_{(n)}=n^4-n^3+4$  |
| $r^n,r\in \mathbb{R}$  | $Ar^n$                                   | $g_{(n)}=2^n$        |
Cuando $g_{(n)}$ es una combinación lineal de los términos de la primer columna, entonces $a_n^{(p)}$ es una combinación lineal de los términos correspondientes de la segunda columna de la tabla

---
#### Vease también o relacionado

#### Referencias