---
date: 2025-06-19T14:49
Status: 
tags: []
---
**Etiquetas**: [[Transformaciones Lineales]]

# Transformaciones Geométricas

1) Reflexión con respecto al eje x:
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x, -y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, 0)$
$T((0,1)) = (0, -1)$

→ A = $\begin{bmatrix} 1 & 0 \\ 0 & -1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & 0 \\ 0 & -1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Reflexion con respecto al eje x (TL).png]]


2) Reflexión con respecto al eje y:
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (-x, y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (-1, 0)$
$T((0,1)) = (0, 1)$

→ A = $\begin{bmatrix} -1 & 0 \\ 0 & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} -1 & 0 \\ 0 & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Reflexion con respecto al eje y (TL).png]]


3) Reflexión con respecto al origen de coordenadas:
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (-x, -y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (-1, 0)$
$T((0,1)) = (0, -1)$

→ A = $\begin{bmatrix} -1 & 0 \\ 0 & -1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} -1 & 0 \\ 0 & -1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Reflexion con respecto al origen de coord (TL).png]]


4) Reflexión con respecto a la recta identidad:
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (y, x)$$

- Matriz asociada estándar:
  
$T((1,0)) = (0, 1)$
$T((0,1)) = (1, 0)$

→ A = $\begin{bmatrix} 0 & 1 \\ 1 & 0 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 0 & 1 \\ 1 & 0 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Reflexion con respecto a la recta identidad (TL).png]]


5) Proyección sobre el eje x:
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x, 0)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, 0)$
$T((0,1)) = (0, 0)$

→ A = $\begin{bmatrix} 1 & 0 \\ 0 & 0 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & 0 \\ 0 & 0 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Proyeccion sobre el eje x (TL).png]]


6) Proyección sobre el eje y:

$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (0, y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (0, 0)$
$T((0,1)) = (0, 1)$

→ A = $\begin{bmatrix} 0 & 0 \\ 0 & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 0 & 0 \\ 0 & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Proyeccion sobre el eje y (TL).png]]


7) Dilatación o contracción en la dirección del eje x:

$\color{pink}k > 1, \text{ dilatación}$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (kx, y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (k, 0)$
$T((0,1)) = (0, 1)$

→ A = $\begin{bmatrix} k & 0 \\ 0 & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} k & 0 \\ 0 & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Caso de dilatacion en x (TL).png]]


$\color{pink} 0 < k < 1, \text{ contraccion}$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (kx, y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (k, 0)$
$T((0,1)) = (0, 1)$

→ A = $\begin{bmatrix} k & 0 \\ 0 & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} k & 0 \\ 0 & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Caso de contraccion en x (TL).png]]


8) Dilatación o contracción en la dirección del eje y:

$\color{pink}k > 1, \text{ dilatación}$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x, ky)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, 0)$
$T((0,1)) = (0, k)$

→ A = $\begin{bmatrix} 1 & 0 \\ 0 & k \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & 0 \\ 0 & k \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[caso de dilatacion en y (TL).png]]


$\color{pink} 0 < k < 1, \text{ contraccion}$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x, ky)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, 0)$
$T((0,1)) = (0, k)$

→ A = $\begin{bmatrix} 1 & 0 \\ 0 & k \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & 0 \\ 0 & k \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[caso de contraccion en y (TL).png]]


9) Corte o cizalladura horizontal: Dado $k$ ≠ $0$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x + ky, y)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, 0)$
$T((0,1)) = (k, 1)$

→ A = $\begin{bmatrix} 1 & k \\ 0 & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & k \\ 0 & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Corte o cizalladura horizontal (TL).png]]


10) Corte o cizalladura vertical: Dado $k$ ≠ $0$
$$T:R^2 → R^2 \text{ dada por }T((x,y)) = (x , y + kx)$$

- Matriz asociada estándar:
  
$T((1,0)) = (1, k)$
$T((0,1)) = (0, 1)$

→ A = $\begin{bmatrix} 1 & 0 \\ k & 1 \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} 1 & 0 \\ k & 1 \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Corte o cizalladura vertical (TL).png]]


11) Rotación de ángulo $θ$ en sentido positivo
$$T:R^2 → R^2 \text{ dada por } (x. cosθ - y. senθ, x. senθ + y. cosθ)$$

- Matriz asociada estándar:
  
$T((1,0)) = (cosθ, senθ)$
$T((0,1)) = (-senθ, cosθ)$

→ A = $\begin{bmatrix} cosθ & -senθ \\ senθ & cosθ \\ \end{bmatrix}$

- Forma Matricial:
  
$T((x,y)) = \begin{bmatrix} cosθ & -senθ \\ senθ & cosθ \\ \end{bmatrix} . \begin{bmatrix} x \\ y \\ \end{bmatrix}$

![[Rotación de ángulo en sentido positivo (TL) 1.png]]






---
#### Vease también o relacionado

#### Referencias