---
date: 2025-05-23T15:10
Status: 
tags: []
---
**Etiquetas**:  

# Extremos Relativos y Absolutos: Teoría y Aplicaciones

## 1. Definiciones 

### **Extremos Absolutos**
Sea $f$ definida en un dominio $D$:
- **Máximo absoluto** en $c$:  
  $$\color{blue}{f(c) \geq f(x) \quad \forall x \in D}$$
- **Mínimo absoluto** en $d$:  
  $$\color{green}{f(d) \leq f(x) \quad \forall x \in D}$$

![[Extremos Relativos y Absolutos ejemplo 1.png|400]]

###  **Extremos Relativos/Locales**
- **Máximo local** en $c$:  
  $$\color{yellow}{f(c) \geq f(x) \text{ para } x \text{ cerca de } c}$$
- **Mínimo local** en $d$:  
  $$\color{orange}{f(d) \leq f(x) \text{ para } x \text{ cerca de } d}$$

![[extremos máximo y mínimo.png|400]]

## 2. Teoremas

###  **Teorema del Valor Extremo (Weierstrass)**
Si $f$ es continua en $[a,b]$, entonces:
$$\boxed{\exists c,d \in [a,b] \text{ tales que } f(c) = \max_{[a,b]} f \text{ y } f(d) = \min_{[a,b]} f}$$
![[teorema-de-weierstrass.png|400]]
![[teoremavalorextremo.png]]
**Ejemplo**:  
Para $f(x) = \log_3(x-4)$ en $[5,10]$:
- Continua pues $D_f = (4, +\infty)$
- Acotada: $f(5) \approx 0$, $f(10) \approx 1.77$

###  **Teorema de Fermat (Puntos Críticos)**
Si $f$ tiene extremo local en $c$ y $f'(c)$ existe, entonces:
$$\boxed{f'(c) = 0}$$
![[TeoremaDeFermat.png]]
**Demostración** (caso máximo local):
1. Para $h > 0$: $\frac{f(c+h)-f(c)}{h} \leq 0 \implies f'(c) \leq 0$
2. Para $h < 0$: $\frac{f(c+h)-f(c)}{h} \geq 0 \implies f'(c) \geq 0$
3. Conclusión: $\boxed{f'(c) = 0}$ porque es la única posibilidad de la inecuación

## 3. Método del Intervalo Cerrado

###  **Procedimiento en 3 Pasos**
Para encontrar extremos absolutos de $f$ continua en $[a,b]$:

1. **Hallar puntos críticos** en $(a,b)$ (donde $f'(c)=0$ o $f'(c)$ no existe)
2. **Evaluar $f$ en**:
   - Puntos críticos
   - Extremos $a$ y $b$
3. **Comparar valores**:
   - El mayor es el máximo absoluto
   - El menor es el mínimo absoluto

**Ejemplo**:  
Para $f(x) = x^3 - 3x^2 + 1$ en $[-1,4]$:
1. Puntos críticos: $f'(x)=3x^2-6x=0 \implies x=0,2$ (Derivamos antes)
2. Evaluaciones:
   - $f(-1)=-3$, $f(0)=1$, $f(2)=-3$, $f(4)=17$
3. Resultados:
   - Máximo absoluto: $\boxed{17}$ (en $x=4$)
   - Mínimo absoluto: $\boxed{-3}$ (en $x=-1$ y $x=2$)
![[EjemploAnalisisCompleto.png|400]]

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]  