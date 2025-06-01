---
date: 2025-06-01T18:59
Status: 
tags: []
---
**Etiquetas**: [[Aplicaciones del Cálculo Diferencial]]

# Corolarios del Teorema del Valor Medio

##  **Corolario 1: Funciones con Derivada Cero**
Si $f'(x) = 0$ para todo $x \in (a,b)$, entonces:
$$ \boxed{f(x) = k \quad \text{(constante)} \quad \forall x \in (a,b)} $$

**Demostración**:
1. Sean $x_1, x_2 \in (a,b)$ con $x_1 < x_2$
2. Por TVM, existe $c \in (x_1,x_2)$ tal que:
$$ f(x_2) - f(x_1) = f'(c)(x_2 - x_1) = 0 $$
3. ∴ $f(x_1) = f(x_2)$ para cualquier par de puntos.

##  **Corolario 2: Funciones con Misma Derivada**
Si $f'(x) = g'(x)$ para todo $x \in (a,b)$, entonces:
$$ \boxed{f(x) = g(x) + C \quad \text{para alguna constante } C} $$

**Aplicación**:
- Demostrar identidades como:
$$ \tan^{-1}x + \cot^{-1}x = \frac{π}{2} $$

##  **Corolario 3: Criterio de Monotonía**
Sea $f$ continua en $[a,b]$ y derivable en $(a,b)$:

| Condición              | Conclusión             |
| ---------------------- | ---------------------- |
| $f'(x) > 0$ ∀x ∈ (a,b) | $f$ es **creciente**   |
| $f'(x) < 0$ ∀x ∈ (a,b) | $f$ es **decreciente** |
##  **Corolario 4: Desigualdades Clásicas**
**Ejemplo**: Probar que para $x > -1$:
$$ \boxed{\ln(1+x) \leq x} $$

**Demostración**:
1. Definir $f(x) = \ln(1+x) - x$
2. Calcular derivada:
$$ f'(x) = \frac{1}{1+x} - 1 = \frac{-x}{1+x} $$
3. Analizar signo:
   - Si $x > 0$ ⇒ $f'(x) < 0$ ⇒ $f$ decrece
   - En $x=0$ ⇒ $f(0)=0$
4. Conclusión: $f(x) \leq 0$ para $x \geq 0$
---
#### Vease también o relacionado
- [[Teorema del Valor Medio]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.2)