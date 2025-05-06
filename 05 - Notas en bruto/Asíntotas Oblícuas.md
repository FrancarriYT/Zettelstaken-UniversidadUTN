---
date: 2025-05-03T18:16
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Asíntotas Oblícuas
![[AsíntotasOblícuasDef.png]]
## Definición  
Una recta $y = mx + b$ (donde $m \neq 0$) es **asíntota oblicua** de una función $f(x)$ si:  
$$
\lim_{x \to \pm\infty} [f(x) - (mx + b)] = 0
$$  
Esto significa que la gráfica de $f$ se aproxima a la recta oblicua cuando $x$ tiende a $+\infty$ o $-\infty$. 
![[AsíntotasOblícuasDef-1.png]]
## ¿Cuándo existen?  
Se pueden encontrar **solo en funciones racionales** donde:  
- **El grado del numerador ($P(x)$) es exactamente 1 mayor que el grado del denominador ($Q(x)$)**.  

**Método para hallarlas**:  
1. **Dividir los polinomios** (numerador entre denominador).  
2. El **cociente** de la división será la parte lineal ($mx + b$) de la asíntota.  
3. **Verificación**: Comprobar que $\lim_{x \to \pm\infty} [f(x) - (mx + b)] = 0$.  
![[AsíntotasOblícuasMétodoDeHallarlas.png]]
## Ejemplos  

### Ejemplo 1: Función racional  
Sea $f(x) = \frac{x^2 + 3x + 2}{x - 1}$.  

1. **División de polinomios**:  
   - Dividir $x^2 + 3x + 2$ entre $x - 1$:  
     - Cociente: $x + 4$  
     - Residuo: $6$ → $f(x) = x + 4 + \frac{6}{x - 1}$.  

2. **Asíntota oblicua**: $y = x + 4$.  

3. **Verificación**:  
   $$
   \lim_{x \to \pm\infty} \left[\frac{x^2 + 3x + 2}{x - 1} - (x + 4)\right] = \lim_{x \to \pm\infty} \frac{6}{x - 1} = 0
   $$  ![[AsíntotasOblícuasEjemplo.png]]

### Ejemplo 2: Función no racional  
Sea $f(x) = x + \arctan(x)$.  

1. **Comportamiento en infinito**:  
   - $\lim_{x \to \infty} \arctan(x) = \frac{\pi}{2}$ → $f(x) \approx x + \frac{\pi}{2}$.  
   - $\lim_{x \to -\infty} \arctan(x) = -\frac{\pi}{2}$ → $f(x) \approx x - \frac{\pi}{2}$.  

2. **Asíntotas oblicuas**:  
   - Por derecha: $y = x + \frac{\pi}{2}$.  
   - Por izquierda: $y = x - \frac{\pi}{2}$.  

3. **Verificación**:  
   $$
   \lim_{x \to \infty} [f(x) - x] = \frac{\pi}{2}, \quad \lim_{x \to -\infty} [f(x) - x] = -\frac{\pi}{2}
   $$
![[AsíntotasOblícuasEj2.png]]

## Casos donde **no** existen  
1. **Grado del numerador ≤ Grado del denominador**:  
   - Ejemplo: $f(x) = \frac{2x}{x^2 + 1}$ → Tiene asíntota horizontal ($y = 0$), no oblicua.  

2. **Grado del numerador > Grado del denominador + 1**:  
   - Ejemplo: $f(x) = \frac{x^3}{x^2 + 1} = x - \frac{x}{x^2 + 1}$ → Comportamiento parabólico, **no es recta**.  

### Resumen 
| Función             | Condición                        | Asíntota Oblicua            | Gráfico                              |
| ------------------- | -------------------------------- | --------------------------- | ------------------------------------ |
| $\frac{x^2 + 1}{x}$ | Grado(P) = Grado(Q) + 1          | $y = x$                     | ![[AsíntotasOblícuasCuadro1.png]]    |
| $x + e^{-x}$        | Dominada por término lineal en ∞ | $y = x$ (solo en $+\infty$) | ![[AsíntotasOblícuasCuadro2.png]] |


#### Vease también o relacionado
- [[Asíntotas Horizontales]]
- [[Límites Infinitos al Infinito]]
#### Referencias