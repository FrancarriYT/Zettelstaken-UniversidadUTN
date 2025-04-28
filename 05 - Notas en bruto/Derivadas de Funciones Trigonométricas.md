---
date: 2025-04-17T18:56
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivadas de Funciones Trigonométricas

### a) **Función Seno**
$$
\frac{d}{dx} (\sin x) = \cos x
$$
![[DerivadaDelSeno.png]]
**Demostración:**  
Usando la definición de derivada y los límites:
$$
\lim_{h \to 0} \frac{\sin h}{h} = 1 \quad \text{y} \quad \lim_{h \to 0} \frac{\cos h - 1}{h} = 0
$$

### b) **Función Coseno**
$$
\frac{d}{dx} (\cos x) = -\sin x
$$
![[DerivadaDelCoseno.png]]
### c) **Función Tangente**
$$
\frac{d}{dx} (\tan x) = \sec^2 x
$$
*(Se obtiene aplicando la regla del cociente a $\tan x = \frac{\sin x}{\cos x}$)*.
![[DerivadaDeLaTangente.png]]
## 2. Patrones de Derivación

### Derivadas sucesivas del seno y coseno:
- **Ciclo cada 4 derivadas**:
  - $\sin x \to \cos x \to -\sin x \to -\cos x \to \sin x$ (y se repite).
- **Ejemplo (Stewart, Ej. 4):**  
  La 27ª derivada de $\cos x$:
  - $f^{(24)}(x) = \cos x$ (múltiplo de 4).
  - Derivando 3 veces más: $f^{(27)}(x) = \sin x$.

## 3. Aplicaciones Prácticas

### a) **Regla del Producto con Trigonométricas**
**Ejemplo (Stewart, Ej. 1):**  
Derivar $y = x^2 \sin x$:
$$
y' = 2x \sin x + x^2 \cos x
$$
![[DerivadaTrigonométricaEjemplo.png]]
### b) **Tangentes Horizontales**
**Ejemplo (Stewart, Ej. 2):**  
Para $f(x) = \frac{\sec x}{1 + \tan x}$, hallar donde $f'(x) = 0$:
- Solución: $\tan x = 1 \Rightarrow x = \frac{\pi}{4} + n\pi$ ($n \in \mathbb{Z}$).
![[DerivadasTrigonométricasEj2.png]]

## 4. Límites Trigonométricos Relacionados

### a) **Límite Clave**:
$$
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$

### b) **Aplicación**:
**Ejemplo (Stewart, Ej. 5):**  
Calcular $\lim_{x \to 0} \frac{\sin 7x}{4x}$:
$$
\frac{7}{4} \lim_{x \to 0} \frac{\sin 7x}{7x} = \frac{7}{4} \cdot 1 = \frac{7}{4}
$$

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (3.0)