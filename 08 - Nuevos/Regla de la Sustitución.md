---
date: 2025-06-21T15:51
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Regla de la Sustitución

## Fundamentación Matemática
La regla de sustitución es el **análogo inverso de la regla de la cadena**:
$$
\boxed{
\int f(g(x)) \cdot \textcolor{red}{g'(x)}  dx = \int f(u)  du \quad \text{donde} \quad \textcolor{blue}{u = g(x)}
}
$$

La sustitución transforma integrales complejas en formas elementales.
"Deshace" la regla de la cadena: $\frac{d}{dx}[F(g(x))] = f(g(x)) \cdot g'(x)$
## Algoritmo de Sustitución
1. **Identificar $u$**: 
   - Función interna $\textcolor{blue}{u = g(x)}$
   - Su derivada $\textcolor{red}{du = g'(x)dx}$ debe estar presente (o ajustable)
   
2. **Reescribir**:
   - Sustituir $\textcolor{blue}{u}$ y $\textcolor{red}{du}$ en la integral
   - Eliminar toda variable $x$

3. **Integrar**:
   - Resolver $\int f(u)  du$
   
4. **Re-sustituir**:
   - Volver a $\textcolor{blue}{u = g(x)}$

## Ejemplos Paradigmáticos

### Ejemplo 1: Sustitución directa
$$
\int x^3 \cos(\textcolor{blue}{x^4 + 2})  dx
$$
- Paso 1: $u = \textcolor{blue}{x^4 + 2}$ $\Rightarrow$ $du = \textcolor{red}{4x^3 dx}$ $\Rightarrow$ $\textcolor{red}{x^3 dx = \frac{1}{4}du}$
- Paso 2: $\int \cos(u) \cdot \textcolor{red}{\frac{1}{4} du}$
- Paso 3: $\textcolor{green}{\frac{1}{4} \sin u + C}$
- Paso 4: $\textcolor{green}{\frac{1}{4} \sin(x^4 + 2) + C}$

### Ejemplo 2: Sustitución con raíz
$$
\int \sqrt{\textcolor{blue}{2x + 1}}  dx
$$
- Opción 1: $u = \textcolor{blue}{2x + 1}$ $\Rightarrow$ $du = \textcolor{red}{2 dx}$ $\Rightarrow$ $\textcolor{red}{dx = \frac{1}{2}du}$
  - $\int \sqrt{u} \cdot \textcolor{red}{\frac{1}{2} du} = \textcolor{green}{\frac{1}{3}(2x+1)^{3/2} + C}$
  
- Opción 2: $u = \sqrt{\textcolor{blue}{2x + 1}}$ $\Rightarrow$ $du = \textcolor{red}{\frac{1}{\sqrt{2x+1}} dx}$ $\Rightarrow$ $\textcolor{red}{dx = u  du}$
  - $\int u \cdot u  du = \textcolor{green}{\frac{1}{3}(2x+1)^{3/2} + C}$

### Ejemplo 3: Integral trigonométrica
$$
\int \tan x  dx = \int \frac{\textcolor{red}{\sin x}}{\textcolor{blue}{\cos x}}  dx
$$
- $u = \textcolor{blue}{\cos x}$ $\Rightarrow$ $du = \textcolor{red}{-\sin x  dx}$
- $\int -\frac{du}{u} = \textcolor{green}{-\ln|\cos x| + C = \ln|\sec x| + C}$

## Sustitución en Integrales Definidas
**Cambiar límites evita re-sustitución**:
$$
\boxed{
\int_{a}^{b} f(g(x))g'(x)  dx = \int_{\textcolor{purple}{g(a)}}^{\textcolor{purple}{g(b)}} f(u)  du
}$$

### Ejemplo: Integral definida
$$
\int_{0}^{4} \sqrt{\textcolor{blue}{2x + 1}}  dx
$$
- $u = \textcolor{blue}{2x + 1}$ $\Rightarrow$ $du = \textcolor{red}{2 dx}$
- Límites: 
  - $x=0$ $\to$ $\textcolor{purple}{u=1}$
  - $x=4$ $\to$ $\textcolor{purple}{u=9}$
- $\int_{\textcolor{purple}{1}}^{\textcolor{purple}{9}} \sqrt{u} \cdot \textcolor{red}{\frac{1}{2}} du = \textcolor{green}{\frac{26}{3}}$

## Estrategias Avanzadas
1. **Ajuste de constantes**:
   $\int e^{\textcolor{blue}{5x}}  dx = \frac{1}{5}\int e^u \cdot \textcolor{red}{5}  dx = \textcolor{green}{\frac{1}{5}e^{5x} + C}$

2. **Sustituciones múltiples**:
   $\int x^5 \sqrt{\textcolor{blue}{1 - x^2}}  dx$
   - $u = \textcolor{blue}{1 - x^2}$ $\Rightarrow$ $x^2 = 1 - u$
   - $du = \textcolor{red}{-2x dx}$ $\Rightarrow$ $x^4 = (1 - u)^2$
   - $\int (1-u)^2 \sqrt{u} \cdot \textcolor{red}{(-\frac{1}{2})} du$

3. **Reconocimiento de patrones**:
   $\int \frac{\textcolor{red}{g'(x)}}{\textcolor{blue}{g(x)}}  dx = \ln|g(x)| + C$

No todas las sustituciones son obvias.
Ejemplo: $\int \frac{1}{x\ln x}  dx$ requiere $u=\ln x$ $\Rightarrow du=\frac{1}{x}dx$ $\Rightarrow$ $\int \frac{du}{u} = \ln|\ln x| + C$

## Demostración Rigurosa
Sea $F$ antiderivada de $f$, entonces:
$$
\frac{d}{dx}[F(g(x))] = \underbrace{f(g(x))}_{\text{f(u)}} \cdot \underbrace{g'(x)}_{\text{du/dx}}
$$
Integrando ambos lados:
$$
F(g(x)) + C = \int f(g(x))g'(x)  dx
$$
Pero $F(u) = \int f(u)  du$, luego:
$$
\int f(g(x))g'(x)  dx = \int f(u)  du
$$

---
#### Vease también o relacionado

#### Referencias