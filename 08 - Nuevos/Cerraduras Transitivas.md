---
date: 2025-05-09T20:52
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Cerraduras Transitivas
Dada una relación $R$ sobre $A$, su **cerradura transitiva** $R_t$ es la mínima relación transitiva que contiene a $R$.  
*(Agregar los pares necesarios para garantizar transitividad)*


### Ejemplo 8.2.5
**Conjunto**: $A = \{0,1,2,3\}$  
**Relación original**:  
$$
R = \{(0,1), (1,2), (2,3)\}
$$
![[CerradurasTransitivasEj.png]]
**Construcción de $R_t$**:
1. **Incluir $R$**:  
   $\{(0,1), (1,2), (2,3)\} \subseteq R_t$  

2. **Agregar pares por transitividad**:  
   - De $(0,1)$ y $(1,2)$ ⇒ añadir $(0,2)$  
   - De $(0,2)$ y $(2,3)$ ⇒ añadir $(0,3)$  
   - De $(1,2)$ y $(2,3)$ ⇒ añadir $(1,3)$  

**Resultado**:  
$$
R_t = \{(0,1), (0,2), (0,3), (1,2), (1,3), (2,3)\}
$$
![[CerradurasTransitivasEjFinal.png]]

## Propiedades Esenciales
1. **Minimalidad**: $R_t$ es la más pequeña relación transitiva que contiene a $R$.  
2. **Algoritmo**: Para encontrar $R_t$, iterar hasta que no falten pares transitivos.

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.2)