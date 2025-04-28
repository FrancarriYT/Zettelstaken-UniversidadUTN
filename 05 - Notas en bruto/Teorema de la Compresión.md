---
date: 2025-03-25T20:38
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Teorema de la Compresión

![[TeoremaDeLaCompresiónLímites.png]]
_Figura 7 Stewart 2.3_

Sean $f(x)$, $g(x)$ y $h(x)$ funciones definidas en un intervalo abierto alrededor de $a$ (excepto posiblemente en $a$). Si:

1. $f(x) \leq g(x) \leq h(x)$ para todo $x \neq a$ cerca de $a$
2. $\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L$

Entonces:
$$
\lim_{x \to a} g(x) = L
$$

---

## Explicación Visual

**Gráfico conceptual** (describir en lugar de dibujar):](<Sean $f(x)$, $g(x)$ y $h(x)$ funciones definidas en un intervalo abierto alrededor de $a$ (excepto posiblemente en $a$). Si:

1. $$f(x) \leq g(x) \leq h(x) \quad \forall x \neq a \text{ cerca de } a$$
2. $$\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L$$

Entonces:
$$\boxed{\lim_{x \to a} g(x) = L}$$
## Ejemplos

**Demostrar**:
$$
\lim_{x \to 0} x^2 \sin\left(\frac{1}{x}\right) = 0
$$
![[EjemploTeoremaDeCompresiónStwerat2.3Fig8.png]]
**Paso 1**: Establecer cotas
$$
-1 \leq \sin\left(\frac{1}{x}\right) \leq 1 \Rightarrow -x^2 \leq x^2 \sin\left(\frac{1}{x}\right) \leq x^2
$$

**Paso 2**: Calcular límites extremos
$$
\lim_{x \to 0} (-x^2) = 0 \quad \text{y} \quad \lim_{x \to 0} x^2 = 0
$$

**Conclusión**: Por el teorema de compresión
$$
\lim_{x \to 0} x^2 \sin\left(\frac{1}{x}\right) = 0
$$

---

## Aplicaciones Importantes

1. **Límite fundamental trigonométrico**:
   $$
   \lim_{x \to 0} \frac{\sin x}{x} = 1
   $$

2. **Funciones oscilantes**:
   $$
   \lim_{x \to 0} x \cos\left(\frac{1}{x}\right) = 0
   $$

3. **Sucesiones**:
   Si $a_n \leq b_n \leq c_n$ y $\lim a_n = \lim c_n = L$, entonces $\lim b_n = L$

---

## Casos Especiales

| Caso | Aplicabilidad |
|------|---------------|
| Funciones definidas en $a$ | Sí aplica |
| Límites laterales | Aplica por separado |
| Límites infinitos | No aplica |

---

#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]