---
date: 2025-05-05T22:52
Status: 
tags: []
---
**Etiquetas**: [[Derivadas y Diferenciales]]

# Derivada de las Funciones Hiperbólicas

## Funciones Básicas y sus Derivadas
![[FuncionesHiperbólicas.png]]
1. **Seno hiperbólico**:
   $$\sinh(x) = \frac{e^x - e^{-x}}{2}$$
   $$\boxed{\frac{d}{dx}\sinh(x) = \cosh(x)}$$

2. **Coseno hiperbólico**:
   $$\cosh(x) = \frac{e^x + e^{-x}}{2}$$
   $$\boxed{\frac{d}{dx}\cosh(x) = \sinh(x)}$$

3. **Tangente hiperbólica**:
   $$\tanh(x) = \frac{\sinh(x)}{\cosh(x)}$$
   $$\boxed{\frac{d}{dx}\tanh(x) = \text{sech}^2(x)}$$

## Funciones Hiperbólicas Inversas y sus Derivadas

1. **Argumento seno hiperbólico**:
   $$\text{arsinh}(x) = \ln(x + \sqrt{x^2 + 1})$$
   $$\boxed{\frac{d}{dx}\text{arsinh}(x) = \frac{1}{\sqrt{x^2 + 1}}}$$

2. **Argumento coseno hiperbólico**:
   $$\text{arcosh}(x) = \ln(x + \sqrt{x^2 - 1}) \quad (x \geq 1)$$
   $$\boxed{\frac{d}{dx}\text{arcosh}(x) = \frac{1}{\sqrt{x^2 - 1}}}$$

3. **Argumento tangente hiperbólica**:
   $$\text{artanh}(x) = \frac{1}{2}\ln\left(\frac{1 + x}{1 - x}\right) \quad (|x| < 1)$$
$$\boxed{\frac{d}{dx}\text{artanh}(x) = \frac{1}{1 - x^2}}$$


## Demostración de la Derivada de sinh(x)

Por definición:
$$\sinh(x) = \frac{e^x - e^{-x}}{2}$$

Derivando:
$$\frac{d}{dx}\sinh(x) = \frac{e^x - (-e^{-x})}{2} = \frac{e^x + e^{-x}}{2} = \cosh(x)$$

## Relaciones Útiles (De las identidas Trigonométricas ya vistas)

$$\cosh^2(x) - \sinh^2(x) = 1$$
$$1 - \tanh^2(x) = \text{sech}^2(x)$$

## Ejemplo Práctico

**Derivar**: $f(x) = \sinh(3x^2)$

**Solución**:
$$f'(x) = \cosh(3x^2) \cdot 6x = 6x\cosh(3x^2)$$

---
#### Vease también o relacionado

#### Referencias