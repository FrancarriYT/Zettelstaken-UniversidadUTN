---
date: 2025-04-12T21:06
Status: 
tags: []
---
**Etiquetas**: [[Teoría de Conjuntos]]

# Principio de la Diferencia de Conjuntos
## Definición Formal
Si $A$ es un conjunto finito y $B \subseteq A$, entonces:
$$
N(A - B) = N(A) - N(B)
$$
![[PrincipioDeLaDiferenciaDeConjuntos.png]]
## Aplicaciones

### Ejemplo 1: NIPs con símbolos repetidos (EPP 9.3.3)
- **Problema**: Contar NIPs con al menos un símbolo repetido.  
- **Solución**:  
  - **Total de NIPs**: $36^4 = 1{,}679{,}616$ (con repetición).  
  - **NIPs sin repetición**: $36 \times 35 \times 34 \times 33 = 1{,}413{,}720$.  
  - **NIPs con repetición**:  
    $$
    1{,}679{,}616 - 1{,}413{,}720 = 265{,}896.
    $$

### Ejemplo 2: Probabilidad del complemento
- **Fórmula**:  
  $$
  P(A^c) = 1 - P(A)
  $$
- **Aplicación**: Probabilidad de que un NIP tenga repetición:  
  $$
  1 - \frac{1{,}413{,}720}{1{,}679{,}616} \approx 15.8\%.
  $$

### Ejemplo 3: Identificadores Python (EPP 9.3.4)
- **Problema**: Contar identificadores de longitud ≤ 8, excluyendo palabras reservadas.  
- **Solución**:  
- En el lenguaje de programación Python, los identificadores deben empezar con uno de los 53 símbolos: ya sea una de las 52 letras del alfabeto romano minúsculas o mayúsculas o un carácter subrayado ( _ ).
  - **Total de identificadores**:  
    $$
    53 + 53 \times 63 + 53 \times 63^2 + \dots + 53 \times 63^7
    $$
  - **Restar palabras reservadas**: $31$ (ya contabilizadas en los subconjuntos).
  - Ahora están reservados 31 de estos identificadores potenciales, por la regla de la diferencia, el número real de identificadores Python con menos de ocho caracteres es
$212 133 167 002 880 - 31 = 212 133 167 002 849.$
![[PrincipioDeLaRestaDeConjuntosEjemplos.png]]

#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (9)