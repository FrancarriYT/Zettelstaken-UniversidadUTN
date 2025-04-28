---
date: 2025-04-01T20:33
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# La Derivada Como Una Función
### 1.1 Derivada en un punto 
Para una función \( f \) y un punto fijo \( x = a \):
$$
f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h} \quad \text{(Definición 1)}
$$

**Interpretación**:  
- Pendiente de la recta tangente a $(f)$ en $(a, f(a))$.  
- Razón de cambio instantáneo en $( x = a )$.

### 1.2 Función Derivada 
Generalizando para todo \( x \) en el dominio donde exista el límite:
$$
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} \quad \text{(Definición 2)}
$$

**Dominio**:  
El conjunto $\{x \ | \ f'(x) \text{ existe}\}$, que puede ser menor que el dominio de $( f )$.

## 2. Teoremas Clave

### 2.1 Teorema 4: Derivabilidad ⇒ Continuidad 
**Enunciado**:  
Si $f es derivable en $x = a$, entonces  $f$ es continua en $a$.

**Demostración**:
$$
\lim_{x \to a} [f(x) - f(a)] = \lim_{x \to a} \left( \frac{f(x)-f(a)}{x-a} \cdot (x-a) \right) = f'(a) \cdot 0 = 0
$$

**Corolario**:  
Si $f$ no es continua en $a$, entonces no es derivable en $a$.

### 2.2 Definición de Derivabilidad 
**Definición 3**:  
- $f$  es **derivable en $a$** si $f'(a)$ existe.  
- $f$ es **derivable en un intervalo abierto** si es derivable en todo punto del intervalo.

## 3. Casos de No Derivabilidad
![[CasosDeNoDerivabilidad.png]]
1. **Puntos angulosos**: Ej. $f(x) = |x|$ en $( x = 0 )$.  
2. **Discontinuidades**: Ej. Salto finito en $( x = a )$.  
3. **Tangentes verticales**: Ej. $f(x) = \sqrt[3]{x}$ en $x = 0$.
![[CasosDeNoDerivabilidad2.png]]
## 4. Notaciones de la Derivada (Stewart, p. 156-157)
| Notación | Ejemplo         | Uso común        |
| -------- | --------------- | ---------------- |
| Leibniz  | $\frac{dy}{dx}$ | Cálculo formal   |
| Lagrange | $f'(x)$         | Análisis general |
| Newton   | $\dot{y}$       | Física (tiempo)  |

## 5. Ejemplos Desarrollados (Stewart)

### 5.1 Ejemplo 1: Gráfica de $( f' )$ a partir de $f$ (Fig. 2)
**Problema**: Dada la gráfica de $f$, trazar $f'$ .

**Solución**:  
- Donde $f$ tiene tangentes horizontales $( A, B, C )$, $f'(x) = 0$ .  
- Entre $A$ y $B$: $f'(x) > 0$ (pendientes positivas).  
- Entre $B$ y $C$: $f'(x) < 0$ .  

**Resultado**: Gráfica de $f'$ cruza el eje $x$ en $A', B', C'$.
![[EjemploFuncionDerivada.png]]


### 5.2 Ejemplo 2: Derivada de $f(x) = x^3 - x$ (Fig. 3)
**Cálculo**:
$$
f'(x) = \lim_{h \to 0} \frac{(x+h)^3 - (x+h) - (x^3 - x)}{h} = 3x^2 - 1
$$
![[Ejemplo2DerivabilidadFuncionn.png]]
**Verificación gráfica**:  
- $f'(x) = 0$ cuando $f$ tiene máximos/mínimos.  
- $f'(x) > 0$ donde $f$ es creciente.

### 5.3 Ejemplo 3: Derivada de $f(x) = \sqrt{x}$ (Fig. 4)
**Proceso**:
$$
f'(x) = \lim_{h \to 0} \frac{\sqrt{x+h} - \sqrt{x}}{h} = \frac{1}{2\sqrt{x}}
$$
![[Ejemplo3DerivabilidadFuncion.png]]
**Dominio de $f'$**:
$(0, \infty)$ (menor que el dominio de $f$, $[0, \infty)$, osea, de la función original $\sqrt{x}$.

### 5.4 Ejemplo 5: \( f(x) = |x| \) no es derivable en \( x = 0 \)
![[EjemploDerivabilidadFuncionValorAbsoluto.png]]
**Análisis**:
- Límites laterales en $x = 0$:  
  $\lim_{h \to 0^+} \frac{|h|}{h} = 1, \lim_{h \to 0^-} \frac{|h|}{h} = -1$.  
- Los límites no coinciden ⇒ $f'(0)$ no existe.

---
#### Vease también o relacionado
- [[Derivada de una Función]]
- [[Razones de Cambio]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.8)