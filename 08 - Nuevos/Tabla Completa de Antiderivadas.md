---
date: 2025-06-02T19:35
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Tabla Completa de Antiderivadas

##  **Funciones Elementales**
| Función $f(x)$  | Antiderivada $F(x)$        | Restricciones     |
| --------------- | -------------------------- | ----------------- |
| $k$ (constante) | $kx + C$                   |                   |
| $x^n$           | $\dfrac{x^{n+1}}{n+1} + C$ | $n \neq -1$       |
| $\dfrac{1}{x}$  | $\ln \vert x \vert + C$    | $x \neq 0$        |
| $e^x$           | $e^x + C$                  |                   |
| $a^x$           | $\dfrac{a^x}{\ln a} + C$   | $a > 0, a \neq 1$ |

##  **Funciones Trigonométricas**
| Función $f(x)$  | Antiderivada $F(x)$                    |
| --------------- | -------------------------------------- |
| $\sin x$        | $-\cos x + C$                          |
| $\cos x$        | $\sin x + C$                           |
| $\tan x$        | $-\ln \vert \cos x \vert + C$          |
| $\sec x$        | $\ln \vert \sec x + \tan x \vert + C$  |
| $\csc x$        | $-\ln \vert \csc x + \cot x \vert + C$ |
| $\sec^2 x$      | $\tan x + C$                           |
| $\sec x \tan x$ | $\sec x + C$                           |

##  **Trigonométricas Inversas**
| Función $f(x)$        | Antiderivada $F(x)$                     |
|-----------------------|-----------------------------------------|
| $\dfrac{1}{\sqrt{1-x^2}}$ | $\arcsin x + C$                     |
| $\dfrac{1}{1+x^2}$    | $\arctan x + C$                         |
| $\dfrac{1}{x\sqrt{x^2-1}}$ | $\text{arcsec } \vert x \vert + C$  |

##  **Funciones Hiperbólicas**
| Función $f(x)$        | Antiderivada $F(x)$                     |
|-----------------------|-----------------------------------------|
| $\sinh x$             | $\cosh x + C$                           |
| $\cosh x$             | $\sinh x + C$                           |
| $\tanh x$             | $\ln (\cosh x) + C$                     |
| $\text{sech}^2 x$     | $\tanh x + C$                           |
| $\text{sech } x \tanh x$ | $-\text{sech } x + C$                   |

##  **Hiperbólicas Inversas**
| Función $f(x)$            | Antiderivada $F(x)$     | Restricciones |
| ------------------------- | ----------------------- | ------------- |
| $\dfrac{1}{\sqrt{x^2+1}}$ | $\text{arcsinh } x + C$ |               |
| $\dfrac{1}{\sqrt{x^2-1}}$ | $\text{arccosh } x + C$ | $(x>1)$       |
| $\dfrac{1}{1-x^2}$        | $\text{arctanh } x + C$ | $(x<1)$       |

##  **Formas Especiales**
| Función $f(x)$                | Antiderivada $F(x)$                                             | Restricciones |
| ----------------------------- | --------------------------------------------------------------- | ------------- |
| $\dfrac{1}{x^2 + a^2}$        | $\dfrac{1}{a} \arctan \dfrac{x}{a} + C$                         |               |
| $\dfrac{1}{\sqrt{a^2 - x^2}}$ | $\arcsin \dfrac{x}{a} + C$                                      | $(a>0)$       |
| $\dfrac{1}{x^2 - a^2}$        | $\dfrac{1}{2a} \ln \left\vert \dfrac{x-a}{x+a} \right\vert + C$ |               |

> **Leyes de Antiderivación**:
> 1. $\int [f(x) \pm g(x)]  dx = \int f(x)  dx \pm \int g(x)  dx$
> 2. $\int k f(x)  dx = k \int f(x)  dx$ ($k$ constante)

*Nota: Notese que son similares a las reglas de límites :p*

**Notación**: $C$ = constante de integración. Siempre verificar dominio de definición.

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (4.9)


