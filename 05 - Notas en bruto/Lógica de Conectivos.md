2025-03-10 23:15

Status: #Kid 

Tags: [[Lógica y Estructuras Discretas]] [[02 - Areas/etiquetas/Lógica]]

# Lógica de Conectivos

## 🔹 Negación Lógica (¬P)  
| P   | ¬P  |
| --- | --- |
| V   | F   |
| F   | V   |

## 🔹 Conjunción Lógica (P ∧ Q)  
| P  | Q  | P ∧ Q |
|----|----|------|
| V  | V  | V    |
| V  | F  | F    |
| F  | V  | F    |
| F  | F  | F    |

## 🔹 Disyunción Lógica (P ∨ Q)  

**Incluyente (∨):**  

| P   | Q   | P ∨ Q |
| --- | --- | ----- |
| V   | V   | V     |
| V   | F   | V     |
| F   | V   | V     |
| F   | F   | F     |

**Excluyente (⊻):**  

| P   | Q   | P ⊻ Q |
| --- | --- | ----- |
| V   | V   | F     |
| V   | F   | V     |
| F   | V   | V     |
| F   | F   | F     |


## 🔹 Implicación Lógica (P → Q)  
| P  | Q  | P → Q |
|----|----|------|
| V  | V  | V    |
| V  | F  | F    |
| F  | V  | V    |
| F  | F  | V    |
## 🔹Doble Implicación o Bicondicional (↔)

| p   | q   | p ↔ q |
| --- | --- | ----- |
| V   | V   | V     |
| V   | F   | F     |
| F   | V   | F     |
| F   | F   | V     |
Ejemplo: 
"*Solo si estudio, apruebo*" equivale a "*Si estudio, entonces apruebo*" y viceversa. 
## 🔹 Ejemplo Práctico  
Si **T** representa "Apruebo el primer parcial de lógica" y **S** representa "Rindo el recuperatorio del primer parcial de lógica", entonces:  
T → ¬S  

Si apruebo el primer parcial de lógica, entonces no rindo el recuperatorio del primer parcial de lógica.  

### Vease también

- Lógica de árbol de proposiciones (Gráfico): [[Lógica De Proposicioes Atómicas]]
### Referencias  

- [[1 Lógica UTN 2024.pdf]]
- [[Lógica Proposicional]]
- [[Conectivos Lógicos]]