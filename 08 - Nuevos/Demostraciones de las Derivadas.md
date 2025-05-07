---
date: 2025-05-07T17:05
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Demostraciones de las Derivadas

## 1. Derivada de la Función Identidad  
**Teorema**:  
Si $f(x) = x$, entonces:  
$$\boxed{f'(x) = 1}$$  

### Demostración:  
Por definición de derivada:  
$$
f'(a) = \textcolor{blue}{\lim_{x \to a}} \frac{\textcolor{green}{f(x)} - \textcolor{green}{f(a)}}{x - a} = \textcolor{blue}{\lim_{x \to a}} \frac{\textcolor{green}{x - a}}{x - a} = \textcolor{blue}{\lim_{x \to a}} 1 = 1
$$  
## 2. Derivada de la Suma de Funciones  
**Teorema**:  
Si $f$ y $g$ son derivables en $x = a$, entonces:  
$$\boxed{(f + g)'(a) = f'(a) + g'(a)}$$  

### Demostración (Por Definición de Derivada):  
1. **Definición de derivada para $(f + g)$**:  
   Por la definición formal de derivada:  
   $$
   (f + g)'(a) = \textcolor{blue}{\lim_{x \to a}} \frac{(f + g)(x) - (f + g)(a)}{x - a}
   $$  

2. **Expandir la suma (propiedad lineal)**:  
   $$
   = \textcolor{blue}{\lim_{x \to a}} \frac{\textcolor{green}{f(x) - f(a)} + \textcolor{green}{g(x) - g(a)}}{x - a}
   $$  

3. **Separar límites (propiedad aditiva de límites)**:  
   $$
   = \underbrace{\textcolor{blue}{\lim_{x \to a}} \left[ \frac{f(x) - f(a)}{x - a} \right]}_{\text{Def. de } f'(a)} + \underbrace{\textcolor{blue}{\lim_{x \to a}} \left[ \frac{g(x) - g(a)}{x - a} \right]}_{\text{Def. de } g'(a)} = \textcolor{red}{f'(a)} + \textcolor{red}{g'(a)}
   $$  

**Justificación Rigurosa**:  
- La derivabilidad de $f$ y $g$ garantiza que ambos límites existen.  
- La linealidad del límite ($\lim [A + B] = \lim A + \lim B$) se aplica **por definición de derivada**.
## 3. Derivada del Producto de Funciones  
**Teorema**:  
Si $f$ y $g$ son derivables en $x = a$, entonces:  
$$\boxed{(f \cdot g)'(a) = f'(a) \cdot g(a) + f(a) \cdot g'(a)}$$  

### Demostración (Por Definición de Derivada):  
1. **Definición de derivada para $(f \cdot g)$**:  
   Por la definición formal:  
   $$
   (f \cdot g)'(a) = \textcolor{blue}{\lim_{x \to a}} \frac{f(x)g(x) - f(a)g(a)}{x - a}
   $$  

2. **Truco algebraico (sumar/restar $f(a)g(x)$)**:  
   Para descomponer el límite, sumamos y restamos $\textcolor{orange}{f(a)g(x)}$:  
   $$
   = \textcolor{blue}{\lim_{x \to a}} \frac{f(x)g(x) - \textcolor{orange}{f(a)g(x)} + \textcolor{orange}{f(a)g(x)} - f(a)g(a)}{x - a}
   $$  

3. **Factorizar términos comunes**:  
   Separamos en dos fracciones:  
   $$
   = \textcolor{blue}{\lim_{x \to a}} \left[ \frac{\textcolor{green}{f(x) - f(a)}}{x - a} \cdot g(x) + f(a) \cdot \frac{\textcolor{green}{g(x) - g(a)}}{x - a} \right]
   $$  

4. **Aplicar propiedades de límites y definición de derivada**:  
   - **Primer término**: $\textcolor{red}{f'(a)} \cdot \textcolor{blue}{\lim_{x \to a} g(x)}$  
     *(La derivabilidad de $f$ implica $f'(a)$ existe, y $g$ es continua por ser derivable)*.  
   - **Segundo término**: $f(a) \cdot \textcolor{red}{g'(a)}$  
     *(La derivabilidad de $g$ garantiza $g'(a)$ existe)*.  

   Resultado final:  
   $$
   = \textcolor{red}{f'(a)} \cdot g(a) + f(a) \cdot \textcolor{red}{g'(a)}
   $$  

**Justificación Rigurosa**:  
- **Continuidad de $g$**: Si $g$ es derivable en $a$, es continua allí → $\lim_{x \to a} g(x) = g(a)$.  
- **Existencia de límites**: La derivabilidad de $f$ y $g$ asegura que $f'(a)$ y $g'(a)$ existen.

---
#### Vease también o relacionado

#### Referencias