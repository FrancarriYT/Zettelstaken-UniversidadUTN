---
date: 2025-05-09T20:27
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Propiedades de Relaciones

Sea $R$ una relación sobre un conjunto $A$:

1. **Reflexiva**  
   $\forall x \in A, (x,x) \in R$  
   *Ejemplo*: $R = \{(1,1), (2,2)\}$ en $A = \{1, 2\}$

2. **Simétrica**  
   $\forall x,y \in A, (x,y) \in R \implies (y,x) \in R$  
   *Ejemplo*: $R = \{(1,2), (2,1)\}$

3. **Transitiva**  
   $\forall x,y,z \in A, (x,y) \in R \land (y,z) \in R \implies (x,z) \in R$  
   *Ejemplo*: $R = \{(1,2), (2,3), (1,3)\}$

![[PropiedadesdeRelaciones.png]]

### Ejemplo 8.2.1 (Libro)
**Conjunto**: $A = \{0,1,2,3\}$  
**Relaciones**:
1. **$R$**:
   - *Reflexiva*: Sí (todos los elementos tienen bucles).
   - *Simétrica*: Sí (todas las flechas son bidireccionales).
   - *Transitiva*: No (falta $(1,3)$ a pesar de $(1,0)$ y $(0,3)$).
![[PropiedadesdeRelacionesEJ.png]]
1. **$S$**:
   - *Reflexiva*: No (falta $(1,1)$).
   - *Simétrica*: No (falta $(2,0)$ para $(0,2)$).
   - *Transitiva*: Sí (no hay tríos incompletos).
![[PropiedadesdeRelacionesEJ2.png]]
1. **$T$**:
   - *Reflexiva*: No (no hay bucles).
   - *Simétrica*: No (falta $(1,0)$ para $(0,1)$).
   - *Transitiva*: Sí (por vacuidad, no hay tríos posibles).
![[PropiedadesdeRelacionesEj3.png]]


## Cómo Verificar las Propiedades
| Propiedad   | Método de Verificación                          | Contraejemplo                     |
|-------------|------------------------------------------------|-----------------------------------|
| Reflexiva   | Chequear $(a_i, a_i) \in R$ para todo $a_i$    | Encontrar un $a_i$ sin bucle      |
| Simétrica   | Si $(a_i, a_j) \in R$, chequear $(a_j, a_i)$   | Par $(a,b)$ sin su inverso $(b,a)$|
| Transitiva  | Para cada $(a_i, a_j)$ y $(a_j, a_k)$, chequear $(a_i, a_k)$ | Trío incompleto $(a,b,c)$ |
**Algoritmo** (para conjuntos finitos):
1. **Reflexividad**: Bucle simple sobre $A$.
2. **Simetría**: Bucle anidado sobre $A \times A$.
3. **Transitividad**: Bucle triplemente anidado sobre $A \times A \times A$.

### Casos Especiales
- **Relación vacía**: Siempre transitiva (por vacuidad), no reflexiva ni simétrica (a menos que $A = \emptyset$).
- **Relación universal** ($A \times A$): Reflexiva, simétrica y transitiva.
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.2)