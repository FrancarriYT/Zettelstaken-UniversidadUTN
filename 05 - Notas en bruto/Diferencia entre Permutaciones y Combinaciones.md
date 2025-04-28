---
date: 2025-04-12T21:28
Status: 
tags: []
---
**Etiquetas**: [[Teoría de Conjuntos]]

# Diferencia entre Permutaciones y Combinaciones


## Definiciones 
- **Permutación**:  
  Ordenamiento de elementos **donde el orden importa**.  
  Fórmula:  
  $$ P(n, r) = \frac{n!}{(n - r)!} $$

- **Combinación**:  
  Selección de elementos **donde el orden no importa**.  
  Fórmula:  
  $$ \binom{n}{r} = \frac{n!}{r!(n - r)!} $$

## ¿Cuándo Usar Cada Una?

| **Usar Permutaciones**                              | **Usar Combinaciones**                |
| --------------------------------------------------- | ------------------------------------- |
| - Arreglos (ej: códigos, contraseñas).              | - Grupos (ej: equipos, comités).      |
| - Asignar roles específicos (ej: presidente, vice). | - Selecciones sin roles definidos.    |
| - Competencias con posiciones (ej: podio).          | - Conjuntos de elementos indistintos. |

## Ejercicios Resueltos

### 1. **Sin Restricciones**
**Ejemplo 1** (Permutación):  
*¿De cuántas formas se pueden ordenar 4 libros en un estante?*  
**Solución**:  
Orden total → Permutación de 4 elementos.  
$$ P(4, 4) = 4! = 24 \text{ formas}. $$

**Ejemplo 2** (Combinación):  
*¿Cuántos equipos de 3 personas se forman con 5 amigos?*  
**Solución**:  
El orden no importa → Combinación.  
$$ \binom{5}{3} = 10 \text{ equipos}. $$

### 2. **Con Restricciones**
**Ejemplo 3** (Permutación con roles):  
*Un grupo de 7 personas debe elegir presidente, vice y secretario. ¿Cuántas opciones hay?*  
**Solución**:  
Roles específicos → Permutación.  
$$ P(7, 3) = 7 \times 6 \times 5 = 210 \text{ opciones}. $$

**Ejemplo 4** (Combinación con exclusión):  
*De 10 estudiantes, 3 no pueden trabajar juntos. ¿Cuántos equipos de 4 se forman sin ellos?*  
**Solución**:  
Excluir 3 → Elegir 4 de 7.  
$$ \binom{7}{4} = 35 \text{ equipos}. $$


### 3. **Contextos Mixtos**
**Ejemplo 5** (Permutación parcial):  
*¿Cuántas contraseñas de 5 dígitos con los números 1-9 tienen el "3" en la segunda posición?*  
**Solución**:  
Posición fija → Permutación parcial.  
$$ 1 \times 8 \times 7 \times 6 \times 5 = 1{,}680 \text{ contraseñas}. $$

**Ejemplo 6** (Combinación con repetición):  
*En una pizza, puedes elegir 4 ingredientes de 8 disponibles (se permite repetir). ¿Cuántas combinaciones?*  
**Solución**:  
Repetición permitida → Combinación con repetición.  
$$ \binom{8 + 4 - 1}{4} = \binom{11}{4} = 330 \text{ combinaciones}. $$


## Errores Comunes
- **Permutar cuando no hay orden**:  
  Ej: Usar $P(n, r)$ para equipos sin roles.   
- **Combinar cuando el orden importa**:  
  Ej: Usar $\binom{n}{r}$ para códigos numéricos. 

**Forma fácil de acordarse:  
*¿El problema habla de "arreglar", "ordenar" o "posiciones"? → Permutación.  
¿Habla de "elegir", "grupos" o "sin orden"? → Combinación.*

---
#### Vease también o relacionado

#### Referencias