**Etiquetas**: [[

# Diferencial de una Función
### Concepto básico
Se utiliza la notación de diferenciales en las aproximaciones lineales. 
### Definición vaga (solo usar para comprensión)
Sea $f$ una función derivable con $y=f(x)$ , se dice que la diferencial $dx$ es una variable independiente ( $dx$ $\in$ $\mathbb{R}$ ). Utilizada para definir a $dy$ mediante la ecuación$$dy=f'(x)dx$$
Lo cual deja a $dy$ como variable dependiente de $x$ y $dx$. Ahora veámoslo gráficamente.

En este gráfico se muestra el significado geométrico de diferenciales. Donde $P(x, f(x))$ y $Q(x + \Delta x, f(x+\Delta x))$ puntos de la gráfica de $f$ y $dx =\Delta x$

![[Diferencial de una Función-1.png]]
$$ \Delta y = f(x+\Delta x) - f(x)$$
La recta tangente PR es $f’(x)$, entonces la distancia dirigida de $S$ a $R$ es $f’(x) dx=dy$ 
por lo que $dy$ representa el el cambio de linealización (se levanta o se cae), mientras que $\Delta y$ representa cuanto se levanta o cae la curva $y=f(x)$ a medida que $x$ cambia en $dx$ cantidades

## Ejemplos:

1) Compare los valores de $\Delta y$ y $dy$ si $y = f(x) = x^3 + x^2 - 2x +1$ y $x$ cambia a) de 2 a 2.05 y b) de 2 a 2.01
Solución:
a)$$f(2)=2^3+2^2-2(2)+1=9$$
$$f(2,05)=(2,05)^3+(2,05)^2-2(2,05)+1=9,717625$$
$$\Delta y= f(2,05)-f(2)=0,717625$$
que en general es $$dy=f'(x)dx=(3x^2+2x-2)dx$$
Cuando $x=2$ y $dx=\Delta x=0,05$ , esto se transforma en$$dy=[3(2)^2+ 2(2) - 2]0,05=0,7$$
b)$$f(2,01)=(2,01)^3+(2,01)^2-2(2,01)+1=9,140701$$
$$\Delta y= f(2,01) - f(2) = 0,140701$$
Cuando $dx$ = $\Delta x =0,01$ $$dy=[3(2)^2+2(2)-2]0,01=0,14$$
### 👀Observar que la aproximación $\Delta y \approx dy$ mejora a medida que $\Delta x$ se hace más pequeña. También es más fácil calcular $dy$ que $\Delta y$ , lo cual es especialmente útil en casos donde $\Delta y$ es imposible de calcular



---
#### Vease también o relacionado

#### Referencias
[[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.10)