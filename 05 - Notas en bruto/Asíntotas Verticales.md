---
date: 2025-05-02T16:36
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Asíntotas Verticales
![[AsíntotasVerticalesDef.png]]
Una recta $x = a$ es **asíntota vertical** de $f(x)$ si al menos uno de los siguientes límites es infinito ($+\infty$ o $-\infty$):  
$$
\lim_{x \to a^-} f(x) = \pm\infty \quad \text{o} \quad \lim_{x \to a^+} f(x) = \pm\infty
$$  

**Visualización**:  
- La gráfica de $f(x)$ se acerca infinitamente a la recta vertical $x = a$ sin tocarla, exhibiendo un crecimiento o decrecimiento ilimitado.  

## Casos  

### 1. Funciones Racionales  
Para $f(x) = \frac{P(x)}{Q(x)}$, las asíntotas verticales ocurren en los ceros del denominador $Q(x)$ que no anulan el numerador $P(x)$.  

**Ejemplo (Stewart, Sección 2.2)**:  
- $f(x) = \frac{1}{x^2}$.  
  - $\lim_{x \to 0} \frac{1}{x^2} = +\infty$ → Asíntota vertical en $x = 0$.  

**Método**:  
1. Factorizar numerador y denominador.  
2. Simplificar factores comunes (evitables si hay huecos).  
3. Las raíces restantes del denominador son candidatas a asíntotas verticales.  

### 2. Funciones Logarítmicas  
- $f(x) = \ln(x)$:  
  - $\lim_{x \to 0^+} \ln(x) = -\infty$ → Asíntota vertical en $x = 0$.  

### 3. Funciones Trigonométricas  
- $f(x) = \tan(x)$:  
  - Tiene asíntotas verticales en $x = \frac{\pi}{2} + n\pi$ (donde $\cos(x) = 0$).  

**Ejemplo**:  
- $\lim_{x \to \frac{\pi}{2}^-} \tan(x) = +\infty$.  

## Ejemplo
**Probar que $\lim_{x \to 0} \frac{1}{x^2} = +\infty$**  
1. **Definición precisa**: Para todo $M > 0$, existe $\delta > 0$ tal que si $0 < |x| < \delta$, entonces $\frac{1}{x^2} > M$.  
2. **Solución**:  
   - $\frac{1}{x^2} > M \implies |x| < \frac{1}{\sqrt{M}}$.  
   - Elegir $\delta = \frac{1}{\sqrt{M}}$.  
   - Así, si $0 < |x| < \delta$, se cumple $\frac{1}{x^2} > M$.  
![[AsíntotasVerticales.png]]

### Resumen Visual  
| Función Tipo       | Punto Crítico           | Comportamiento               | Asíntota Vertical |  
|--------------------|-------------------------|------------------------------|--------------------|  
| Racional $\frac{1}{x}$ | $x = 0$          | $\lim_{x \to 0^+} = +\infty$ | $x = 0$        |  
| Logarítmica $\ln(x)$ | $x = 0$          | $\lim_{x \to 0^+} = -\infty$ | $x = 0$        |  
| Tangente $\tan(x)$ | $x = \frac{\pi}{2}$ | $\lim_{x \to \frac{\pi}{2}^-} = +\infty$ | $x = \frac{\pi}{2}$ |  

**Figura**: Gráfico de $\frac{1}{x}$ con asíntota vertical en $x = 0$ y horizontal en $y = 0$.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (cap 2.4)