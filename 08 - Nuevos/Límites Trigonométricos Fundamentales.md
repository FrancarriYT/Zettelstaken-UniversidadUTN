---
date: 2025-03-25T23:11
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Límites Trigonométricos Fundamentales

## Los 3 Límites Clave

1. **Límite Fundamental del Seno**:
   $$\lim_{u \to 0} \frac{\sin u}{u} = 1$$
   
2. **Límite Fundamental del Coseno**:
   $$\lim_{u \to 0} \frac{\cos u - 1}{u} = 0$$

3. **Límite de la Tangente**:
   $$\lim_{u \to 0} \frac{\tan u}{u} = 1$$

## Demostración del Límite del Coseno

Usando identidades trigonométricas:
1. Multiplicamos por el conjugado:
   $$\frac{\cos u - 1}{u} \cdot \frac{\cos u + 1}{\cos u + 1} = \frac{\cos^2 u - 1}{u(\cos u + 1)} = \frac{-\sin^2 u}{u(\cos u + 1)}$$

2. Separamos en límites conocidos:
   $$-\lim_{u \to 0} \left( \frac{\sin u}{u} \cdot \frac{\sin u}{\cos u + 1} \right) = -1 \cdot \left( \frac{0}{2} \right) = 0$$


#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.5)