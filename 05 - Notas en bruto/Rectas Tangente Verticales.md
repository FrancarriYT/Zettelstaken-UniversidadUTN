---
date: 2025-04-17T18:35
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Rectas Tangente Verticales

Una función continua $y = f(x)$ tiene una **tangente vertical** en $x = x_0$ si:
$$
\lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h} = +\infty \quad \text{o} \quad -\infty
$$

## 1. Criterio Práctico
Para detectar tangentes verticales:
1. **Verificar continuidad** en $x_0$.
2. **Calcular el límite** del cociente incremental:
   - Si el límite es $\pm\infty$ **por ambos lados** → Tangente vertical.
   - Si los límites laterales difieren ($+\infty$ por un lado, $-\infty$ por otro) → **No hay tangente vertical**.
## 2. Ejemplos Clave

### a) **Con tangente vertical** ($y = x^{1/3}$ en $x=0$)
- **Cálculo:**
  $$
  \lim_{h \to 0} \frac{h^{1/3} - 0}{h} = \lim_{h \to 0} \frac{1}{h^{2/3}} = +\infty
  $$
- **Interpretación:** La curva tiene una recta tangente vertical en el origen (eje $y$).
![[TangenteVerticalEjemplo.png]]
### b) **Sin tangente vertical** ($y = x^{2/3}$ en $x=0$)
- **Límites laterales:**
  - Por la derecha: $\lim_{h \to 0^+} \frac{1}{h^{1/3}} = +\infty$
  - Por la izquierda: $\lim_{h \to 0^-} \frac{1}{h^{1/3}} = -\infty$
- **Conclusión:** No hay tangente vertical (los límites no coinciden).
![[NOTangenteVerticalEjemplo.png]]
## 3. Casos Especiales

### a) **Funciones con oscilaciones** ($f(x) = (x^2 \sin(1/x))/x)$ en $x=0$)
- **Análisis:**  
  El límite $\lim_{h \to 0} \frac{h^2 \sin(1/h)}{h} = \lim_{h \to 0} h \sin(1/h) = 0$ (acotado).  
  **Resultado:** No hay tangente vertical (la derivada existe y es $0$).
![[EjemplosDeNoTangentesVerticales.png]]
### b) **Funciones escalón** ($U(x) = \begin{cases} 0 & x < 0 \\ 1 & x \geq 0 \end{cases}$ en $x=0$)
- **Discontinuidad** en $x=0$ → **Descalificada** para tangente vertical.
## 4. Procedimiento para Identificarlas

1. **Paso 1:** Confirmar que $f$ es continua en $x_0$.
2. **Paso 2:** Calcular:
   $$
   \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}
   $$
3. **Paso 3:** Interpretar:
   - Si el límite es $\pm\infty$ → Tangente vertical.
   - Si no existe o es finito → No hay tangente vertical.

---
#### Vease también o relacionado

#### Referencias
- [[Thomas, G. B. Cálculo, una variable. 12ª Ed]] (3.0)