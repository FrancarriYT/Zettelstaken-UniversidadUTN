---
date: 2025-03-25T22:32
Status: 
tags: []
---
**Etiquetas**: [[Límites y Continuidad]]

# Tipos de Discontinuidades

## Clasificación de Discontinuidades

| Tipo                     | Características                                                  | Ejemplo Visual                              | Comportamiento del Límite                        |
| ------------------------ | ---------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| **Removible O Evitable** | $\lim_{x\to a} f(x)$ existe pero $f(a)$ no existe o es diferente | ![Hueco](discontinuidadRemovibleLímite.png) | $\lim_{x\to a} f(x) = L \neq f(a)$               |
| **De Salto**             | Límites laterales existen pero son diferentes                    | ![Salto](ContinuidadLateralLímite.png)      | $\lim_{x\to a^-} f(x) \neq \lim_{x\to a^+} f(x)$ |
| **Infinita O Esencial**  | Al menos un límite lateral es infinito                           | ![Asíntota](DiscontinuidadInfinita.png)     | $\lim_{x\to a} f(x) = \pm\infty$                 |
## Ejemplos Clave

1. **Discontinuidad Removible**:
   $$f(x) = \frac{x^2-1}{x-1}$$
   - No definida en $x=1$
   - $\lim_{x\to 1} f(x) = 2$
   - *Solución*: Redefinir $f(1)=3$ (Por ejemplo).
![[EjemploLímiteRemovible.png]]
2. **Discontinuidad de Salto**:
   $$f(x) = \lfloor x \rfloor$$
   - En enteros: $\lim_{x\to n^-} = n-1$, $\lim_{x\to n^+} = n$
![Salto](ContinuidadLateralLímite.png)
3. **Discontinuidad Infinita**:
   $$f(x) = \frac{1}{x}$$
   - $\lim_{x\to 0^+} = +\infty$, $\lim_{x\to 0^-} = -\infty$
![[DiscontinuidadInfinitaEjemplo.png]]
## ¿Cómo Identificarlas?

1. Calcular $f(a)$
2. Hallar $\lim_{x\to a} f(x)$
3. Comparar resultados:
   - Si coinciden: Continua
   - Si difieren: Clasificar según tabla
---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (2.5)