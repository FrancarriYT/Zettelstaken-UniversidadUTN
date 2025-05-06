---
date: 2025-05-05T22:37
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivadas de las Funciones Arco (Trigonométricas Inversas)

**Fórmulas clave** (todas usando $|u|<1$ donde aplica):

1. **Arcoseno**:
   $$\frac{d}{dx} \arcsin(u) = \frac{u'}{\sqrt{1-u^2}}$$
   *Ejemplo*: Si $f(x) = \arcsin(3x)$ → $f'(x) = \frac{3}{\sqrt{1-9x^2}}$
![[DerivadaArcoSeno.png]]
2. **Arcoseno (alternativa con $+u^2$)**:
   $$\frac{d}{dx} \arcsin(u) = \frac{u'}{\sqrt{1+u^2}}$$

3. **Arcocoseno**:
   $$\frac{d}{dx} \arccos(u) = -\frac{u'}{\sqrt{1-u^2}}$$
![[DerivadasDelArcoCOs.png]]
4. **Arcotangente**:
   $$\frac{d}{dx} \arctan(u) = \frac{u'}{1+u^2}$$
   *Ejemplo*: $\frac{d}{dx} \arctan(e^x) = \frac{e^x}{1+e^{2x}}$
![[DerivadaArcoTangente.png]]
5. **Arcocotangente**:
   $$\frac{d}{dx} \text{arccot}(u) = -\frac{u'}{1+u^2}$$
![[DerivadaDeArcoCot.png]]
6. **Arcosecante**:
   $$\frac{d}{dx} \text{arcsec}(u) = \frac{u'}{|u|\sqrt{u^2-1}} \quad (|u|>1)$$
![[DerivadaArcoSecante.png]]
7. **Arcocosecante**:
   $$\frac{d}{dx} \text{arccsc}(u) = -\frac{u'}{|u|\sqrt{u^2-1}} \quad (|u|>1)$$
![[DerivadaDelArcoCosecante.png]]
### Demostración Sencilla (Arcotangente)

**Paso 1: Definición implícita**  
Partimos de la función:  
$$
y = \arctan(x) \quad \Rightarrow \quad x = \tan(y)
$$

**Paso 2: Derivación implícita**  
Derivamos ambos lados respecto a $x$:  
$$
\frac{d}{dx}(x) = \frac{d}{dx}(\tan(y)) \quad \Rightarrow \quad 1 = \sec^2(y) \cdot \frac{dy}{dx}
$$

**Paso 3: Despejar $\frac{dy}{dx}$**  (y’)
$$
\frac{dy}{dx} = \frac{1}{\sec^2(y)}
$$

**Paso 4: Convertir $\sec^2(y)$ a términos de $x$**  
Usamos la **identidad trigonométrica**:  
$$
\sec^2(y) = 1 + \tan^2(y)
$$  
*(Demostración de la identidad: Partiendo de $\sin^2(y) + \cos^2(y) = 1$, dividimos ambos lados entre $\cos^2(y)$:  
$$
\frac{\sin^2(y)}{\cos^2(y)} + 1 = \frac{1}{\cos^2(y)} \quad \Rightarrow \quad \tan^2(y) + 1 = \sec^2(y)
)
$$

Como habíamos definido que $x = \tan(y)$, sustituimos:  
$$
\frac{dy}{dx} = \frac{1}{1 + x^2}
$$

## Explicación gráfica!

Imagina un triángulo rectángulo donde:  
- Ángulo: $y$  
- Lado opuesto: $x$  
- Lado adyacente: $1$  
- Hipotenusa: $\sqrt{1 + x^2}$ (por Pitágoras).  
![[DerivadaDeArcTan.png]]
Entonces:  
$$
\tan(y) = \frac{\text{opuesto}}{\text{adyacente}} = x \quad \text{y} \quad \sec(y) = \frac{\text{hipotenusa}}{\text{adyacente}} = \sqrt{1 + x^2}
$$  
Por lo tanto:  
$$
\sec^2(y) = 1 + x^2
$$
**Regla nemotécnica**:  
- Las derivadas de $\arcsin$, $\arccos$ y $\arctan$ son las inversas de las derivadas de sus funciones trigonométricas correspondientes, pero con signos ajustados. (dificilongo)


---
#### Vease también o relacionado

#### Referencias