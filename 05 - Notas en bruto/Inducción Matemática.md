---
date: 2025-03-31T01:46
Status: 
tags:
---
**Etiquetas**: [[Demostraciones, Inducciones y Recurrencias]]

# Inducción Matemática

## PRINCIPIO DE INDUCCIÓN MATEMÁTICA: 
### Definición: 
Dada la proposición ∀$_n$: 𝑃(𝑛) en el dominio de los números naturales, la demostración por inducción de que 𝑃(𝑛) es verdadera para todo 𝑛, consiste en: 

### 1️⃣PASO BASE:
Se muestra que $𝑃(1)$ es verdadera. (hay casos donde puede arrancar desde P(2), P(3), etc).
Es fundamental que este presente en el ejercicio, si no lo hacemos, todo esta mal. 
### 2️⃣PASO INDUCTIVO: 
Se muestra que el condicional $𝑃(𝑘)→ 𝑃(𝑘 + 1)$ es verdadero para todo natural 𝑘 (𝑘 fijo pero arbitrario). 

Caso 1: Sumatoria

$P(n): 1 . 3 + 2. 4 + 3 . 5 + ... + n . (n+2) = \frac{n . (n+1). (2n+7)}{6}$    $∀$_n$: 𝑃(𝑛)$

$n = k$

$\color{red}\text{Paso Base ¿P(1)?}$

$P(1): 1 . (1+2) = \frac{1 . (1+1). (2 . 1 +7)}{6}$ 
$P(1) :        1       =   \frac{(2). (9)}{6}$
$P(1) :        3       =      3$
$\color{green}P(1) \text{ es verdadero }$

$\color{red}\text{Paso Inductivo} \text{ ¿P(k)} \rightarrow P(k+1)?$

n = (k+1)$

$P(k): \sum_{i=1}^{k} i . (i + 2) = \frac{k . (k+1). (2 . k +7)}{6}$ $H.I \text{ (Hipotesis Inductiva)}$

¿$P(k+1): \sum_{i=1}^{k+1} i . (i + 2) = \color{yellow}\frac{(k+1) . (k+2). (2k + 9)}{6}$? $\text{TESIS O PD} \text{ (Por Demostrar)}$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \frac{k . (k+1). (2k + 7)}{6} + (k + 1) . (k + 3)$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \frac{k . (k+1). (2k + 7) + 6 (k + 1) . (k + 3)}{6}$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \frac{(k+1) . (2k^2 + 7k + 6k + 18)}{6}$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \frac{(k+1) . (2k^2 + 13k + 18)}{6}$

$k_{1} = -2 , k_{2} = -\frac{9}{2}$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \frac{(k+1) 2 . (k+2) . (k + \frac{9}{2})}{6}$

$\sum_{i=1}^{k+1} i . (i + 2) + (k + 1) . (k + 3) = \color{green}\frac{(k+1) . (k+2) . (2k + 9)}{6}$ ✅

### 3️⃣Luego de completar estos pasos se habrá demostrado que ∀$_𝑛$: $𝑃(𝑛)$ es verdadera en el dominio de los números naturales.









---
#### Vease también o relacionado

#### Referencias