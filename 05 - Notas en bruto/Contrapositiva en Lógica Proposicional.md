---
date: 2025-04-02T17:30
Status: 
tags: []
---
**Etiquetas**: [[Lógica Proposicional]]

# Contrapositiva en Lógica Proposicional
La **contrapositiva** de una implicación p → q es la proposición ¬q → ¬p.

**Propiedad:**  
La contrapositiva es **lógicamente equivalente** a la proposición original:
$$p → q ≡ ¬q → ¬p$$
## Ejemplo

### Ejemplo 1 (Lenguaje natural)
- **Original:**  
  "Si llueve, entonces la calle se moja"  
  `p → q`

- **Contrapositiva:**  
  "Si la calle no se moja, entonces no llueve"  
  `¬q → ¬p`

### Ejemplo 2 (Matemáticas)
- **Original:**  
  "Si x > 10, entonces x > 5"  
  `p → q`

- **Contrapositiva:**  
  "Si x ≤ 5, entonces x ≤ 10"  
  `¬q → ¬p`

## Caso Bicondicional

Para `p ↔ q`, la contrapositiva es `¬q ↔ ¬p`.

**Ejemplo:**
- Original:  
  "Un número es par si y sólo si es divisible por 2"

- Contrapositiva:  
  "Un número no es divisible por 2 si y sólo si no es par"

## Aplicaciones Prácticas

### En demostraciones
**Teorema:**  
"Si n² es par, entonces n es par"

**Prueba usando contrapositiva:**  
1. Contrapositiva: "Si n no es par, entonces n² no es par"
2. Si n es impar: n = 2k + 1
3. n² = 4k² + 4k + 1 (impar)
4. QED

## Tabla Comparativa

| Tipo          | Estructura      | Equivalencia |
|---------------|----------------|--------------|
| Original      | p → q          | -            |
| Recíproca     | q → p          | No equivalente |
| Contrapositiva| ¬q → ¬p        | Equivalente  |

---
#### Vease también o relacionado
- [[Implicaciones Asociadas]]
- [[Métodos de demostración]]
#### Referencias
- [[Richard Johnsonbaugh. Matemáticas Discretas 6ta Edición]] (Cap 1)