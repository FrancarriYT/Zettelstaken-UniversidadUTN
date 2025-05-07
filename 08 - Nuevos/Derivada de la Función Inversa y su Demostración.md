---
date: 2025-05-07T17:10
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivada de la Función Inversa y su Demostración


## Teorema  
Si $f$ es biyectiva y derivable en $a$ con $f'(a) \neq 0$, entonces:  
$$\boxed{(f^{-1})'(f(a)) = \frac{1}{f'(a)}}$$  

### Demostración:  
1. **Relación entre $f$ y $f^{-1}$**:  
   $$
   f^{-1}(f(x)) = x \quad \text{(por definición de inversa)}
   $$  

2. **Derivar ambos lados (Regla de la Cadena)**:  
   $$
   \frac{d}{dx} \left[ f^{-1}(f(x)) \right] = \frac{d}{dx} [x] \quad \Rightarrow \quad (f^{-1})'(f(x)) \cdot \textcolor{red}{f'(x)} = 1
   $$  

3. **Despejar $(f^{-1})'$**:  
   $$
   (f^{-1})'(f(a)) = \frac{1}{\textcolor{red}{f'(a)}}
   $$  
### Ejemplo: $f(x) = e^x$ y $f^{-1}(x) = \ln(x)$
1. **Definir las funciones y sus dominios**:  
   - $\textcolor{blue}{f(x) = e^x}$, con $\text{Dom}(f) = \mathbb{R}$ e $\text{Im}(f) = (0, +\infty)$.  
   - $\textcolor{blue}{f^{-1}(x) = \ln(x)}$, con $\text{Dom}(f^{-1}) = (0, +\infty)$ e $\text{Im}(f^{-1}) = \mathbb{R}$.  

2. **Calcular la derivada de $f(x)$**:  
   - Por definición de derivada de la exponencial:  
     $$
     \textcolor{red}{f'(x) = e^x}
     $$  
   - Evaluar en $x = 1$ (punto arbitrario elegido):  
     $$
     \textcolor{red}{f'(1) = e^1 = e}
     $$  

3. **Calcular la derivada de $f^{-1}(x)$**:  
   - Aplicar fórmula de derivada para $\ln(x)$:  
     $$
     \textcolor{green}{(f^{-1})'(x) = \frac{1}{x}}
     $$  
   - Evaluar en $x = f(1) = e$ (punto correspondiente en la inversa):  
     $$
     \textcolor{green}{(f^{-1})'(e) = \frac{1}{e}}
     $$  

4. **Verificar el teorema $(f^{-1})'(f(a)) = \frac{1}{f'(a)}$**:  
   - Sustituir $a = 1$ en el teorema:  
     $$
     (f^{-1})'(\textcolor{purple}{f(1)}) = \frac{1}{f'(1)} \quad \Rightarrow \quad (f^{-1})'(\textcolor{purple}{e}) = \frac{1}{\textcolor{red}{e}}
     $$  
   - Comparar con el resultado obtenido en el paso 3:  
     $$
     \textcolor{green}{\frac{1}{e}} = \frac{1}{\textcolor{red}{e}} \quad \checkmark \quad \text{(Si coincide)}
     $$  
![[EjemploFunciónInversaDerivada.png]]

**Nota clave**:  
- La condición $f'(a) \neq 0$ evita divisiones entre cero en el teorema.
#### Vease también o relacionado

#### Referencias