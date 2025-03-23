---
date: 2025-03-19T21:26
Status: 
tags: []
---
**Etiquetas**: [[Análisis Matemático I]]

# Indeterminaciones

Al calcular límites, a veces nos encontramos con expresiones que no tienen un valor definido de manera inmediata. Estas se conocen como **indeterminaciones** y requieren técnicas especiales para resolverlas. A continuación, se describen las principales indeterminaciones y cómo abordarlas.
## Tipos de Indeterminaciones

1. **$\frac{0}{0}$**:  
   - **Descripción**: Ocurre cuando tanto el numerador como el denominador tienden a 0.  
   - **Técnicas de resolución**:  
     - **Factorización**: Simplificar la expresión factorizando numerador y denominador.  
     - **Racionalización**: Multiplicar por el conjugado si hay raíces.  
     - **Regla de L'Hôpital**: Derivar numerador y denominador si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to 2} \frac{x^2 - 4}{x - 2} = \lim_{x \to 2} \frac{(x - 2)(x + 2)}{x - 2} = \lim_{x \to 2} (x + 2) = 4
   $$
RECORDAR: SIEMPRE Y CUANDO X ≠ 2
2. **$\frac{\infty}{\infty}$**:  
   - **Descripción**: Ocurre cuando tanto el numerador como el denominador tienden a infinito.  
   - **Técnicas de resolución**:  
     - **División por la mayor potencia**: Dividir numerador y denominador por la mayor potencia de $x$.  
     - **Regla de L'Hôpital**: Derivar numerador y denominador si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to \infty} \frac{3x^2 + 2x + 1}{2x^2 + 5} = \lim_{x \to \infty} \frac{3 + \frac{2}{x} + \frac{1}{x^2}}{2 + \frac{5}{x^2}} = \frac{3}{2}
   $$

3. **$\infty - \infty$**:  
   - **Descripción**: Ocurre cuando dos términos tienden a infinito, pero su diferencia no está definida.  
   - **Técnicas de resolución**:  
     - **Factor común**: Extraer un factor común para simplificar.  
     - **Racionalización**: Multiplicar por el conjugado si hay raíces.  

   **Ejemplo**:  
   $$
   \lim_{x \to \infty} \left( \sqrt{x^2 + x} - x \right) = \lim_{x \to \infty} \frac{(\sqrt{x^2 + x} - x)(\sqrt{x^2 + x} + x)}{\sqrt{x^2 + x} + x} = \lim_{x \to \infty} \frac{x}{\sqrt{x^2 + x} + x} = \frac{1}{2}
   $$

4. **$0 \cdot \infty$**:  
   - **Descripción**: Ocurre cuando un término tiende a 0 y otro a infinito.  
   - **Técnicas de resolución**:  
     - **Reescribir como cociente**: Convertir la expresión en una fracción para aplicar otras técnicas.  
     - **Regla de L'Hôpital**: Derivar si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to 0^+} x \cdot \ln(x) = \lim_{x \to 0^+} \frac{\ln(x)}{\frac{1}{x}} = \lim_{x \to 0^+} \frac{\frac{1}{x}}{-\frac{1}{x^2}} = \lim_{x \to 0^+} (-x) = 0
   $$
## Otras Indeterminaciones

5. **$1^\infty$**:  
   - **Descripción**: Ocurre cuando una expresión tiende a 1 elevado a infinito.  
   - **Técnicas de resolución**:  
     - **Uso de logaritmos**: Aplicar logaritmos para simplificar.  
     - **Regla de L'Hôpital**: Derivar si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x = e
   $$

6. **$\infty^0$**:  
   - **Descripción**: Ocurre cuando una expresión tiende a infinito elevado a 0.  
   - **Técnicas de resolución**:  
     - **Uso de logaritmos**: Aplicar logaritmos para simplificar.  
     - **Regla de L'Hôpital**: Derivar si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to \infty} x^{\frac{1}{x}} = 1
   $$

7. **$0^0$**:  
   - **Descripción**: Ocurre cuando una expresión tiende a 0 elevado a 0.  
   - **Técnicas de resolución**:  
     - **Uso de logaritmos**: Aplicar logaritmos para simplificar.  
     - **Regla de L'Hôpital**: Derivar si es aplicable.  

   **Ejemplo**:  
   $$
   \lim_{x \to 0^+} x^x = 1
   $$
## Técnicas

| Indeterminación         | Técnicas Comunes                          |
| ----------------------- | ----------------------------------------- |
| $\frac{0}{0}$           | Factorización, racionalización, L'Hôpital |
| $\frac{\infty}{\infty}$ | División por mayor potencia, L'Hôpital    |
| $\infty - \infty$       | Factor común, racionalización             |
| $0 \cdot \infty$        | Reescribir como cociente, L'Hôpital       |
| $1^\infty$              | Logaritmos, L'Hôpital                     |
| $\infty^0$              | Logaritmos, L'Hôpital                     |
| $0^0$                   | Logaritmos, L'Hôpital                     |

---
#### Vease también o relacionado

#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]]