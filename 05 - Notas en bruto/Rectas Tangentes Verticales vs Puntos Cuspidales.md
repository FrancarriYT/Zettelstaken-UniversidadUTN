---
date: 2025-04-17T18:47
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Rectas Tangentes Verticales vs Puntos Cuspidales


**Diferencias:**  
Ambos conceptos involucran comportamientos infinitos en la derivada, pero con implicaciones geométricas distintas.

## 1. Punto Cuspidal (Cúspide)
- **Definición:**  
  Ocurre cuando los límites laterales de la derivada tienden a $\pm\infty$ **pero con signos opuestos**.
- **Ejemplo:**  
  $y = x^{2/3}$ en $x=0$:
  - $f'_+(0) = +\infty$ (derecha)
  - $f'_-(0) = -\infty$ (izquierda)
- **Geometría:**  
  Forma una "punta afilada" (como el origen en $y = |x|$).
![[NOTangenteVerticalEjemplo.png]]
## 2. Tangente Vertical
- **Definición:**  
  Ambos límites laterales de la derivada tienden a $+\infty$ **o** $-\infty$ *en el mismo signo*.
- **Ejemplo clásico:**  
  $y = x^{1/3}$ en $x=0$:
  - $f'_+(0) = +\infty$
  - $f'_-(0) = +\infty$
- **Geometría:**  
  La curva se "dispara" infinitamente hacia arriba/abajo en un solo sentido.
![[TangenteVerticalEjemplo.png]]

## Comparación Visual
| **Característica**    | **Tangente Vertical**               | **Punto Cuspidal**                      |
| --------------------- | ----------------------------------- | --------------------------------------- |
| **Límites laterales** | Igual signo ($+\infty$ o $-\infty$) | Signos opuestos ($+\infty$ y $-\infty$) |
| **Forma gráfica**     | Recta vertical infinita             | Punta aguda (como un pico)              |
| **Ejemplo típico**    | $y = \sqrt[3]{x}$                   | $y = \sqrt[3]{x^2}$                     |


**Nota:** Los puntos cuspidales son un subtipo de **puntos no derivables**, mientras que las tangentes verticales son casos especiales de derivadas infinitas.

---
#### Vease también o relacionado

#### Referencias