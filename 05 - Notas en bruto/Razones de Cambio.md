---
date: 2025-03-26T19:31
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Razones de Cambio
![[RazonesDeCambio.png]]
## 1. Razón de Cambio Promedio
Dada una función $y = f(x)$, la **razón de cambio promedio** de $y$ respecto a $x$ en el intervalo $[x_1, x_2]$ es:

$$
\frac{\Delta y}{\Delta x} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}
$$

**Interpretación**: Pendiente de la recta secante que une los puntos $(x_1, f(x_1))$ y $(x_2, f(x_2))$.

---

## 2. Razón de Cambio Instantánea
![[RazonDeCambioInstantanea.png]]
La **razón de cambio instantánea** de $y$ respecto a $x$ en $x = a$ es la derivada de $f$ en $a$:

$$
f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h} = \lim_{x \to a} \frac{f(x) - f(a)}{x - a}
$$

**Interpretaciones clave**:
- **Geométrica**: Pendiente de la recta tangente a la curva en $x = a$.
- **Física**: Velocidad instantánea (si $y$ es posición y $x$ es tiempo).
- **Económica**: Costo marginal (si $y$ es costo y $x$ es cantidad producida).

---

## 3. Unidades
Las unidades de la razón de cambio son:
$$
\frac{\text{Unidades de } y}{\text{Unidades de } x}
$$
*Ejemplo*: Si $C(x)$ es costo en dólares y $x$ es producción en yardas, $C'(x)$ se mide en **dólares/yarda**.

---

## Ejemplo (Stewart, Ejemplo 6)
**Contexto**: $C(x) =$ costo (en dólares) de producir $x$ yardas de tejido.

**Preguntas**:
1. **Significado de $C'(x)$**:  
   - *Respuesta*: Razón de cambio del costo respecto a la producción (costo marginal).  
   - *Unidades*: Dólares por yarda.

2. **Interpretación de $C'(1000) = 9$**:  
   - El costo aumenta aproximadamente \$9 por cada yarda adicional al producir 1000 yardas.

3. **Comparación**:  
   - $C'(50) > C'(500)$ (economías de escala iniciales).  
   - $C'(5000) > C'(500)$ (ineficiencias a gran escala).

---

## Ejemplo con Tabla de Valores (Stewart, Ejemplo 7)
**Contexto**: $D(t) =$ deuda nacional (en miles de millones de dólares) en el año $t$.

**Cálculo de $D'(1990)$**:
1. **Razones de cambio promedio**:
   - $\frac{D(1995) - D(1990)}{1995 - 1990} = \frac{4974.0 - 3233.3}{5} \approx 348.14$  
   - $\frac{D(1985) - D(1990)}{1985 - 1990} = \frac{1945.9 - 3233.3}{-5} \approx 257.48$

2. **Estimación**:  
   $D'(1990) \approx \text{Promedio} \approx 303$ mil millones/año.

---
#### Vease también o relacionado
- [[Derivada de una Función]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.7)