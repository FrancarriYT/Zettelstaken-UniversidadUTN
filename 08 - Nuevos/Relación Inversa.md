---
date: 2025-05-09T19:58
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Relación Inversa

Sea $R$ una relación de $A$ a $B$. La **relación inversa** $R^{-1}$ de $B$ a $A$ se define como:
$$
R^{-1} = \{(y, x) \in B \times A \mid (x, y) \in R\}
$$
**Operacionalmente**:
$$
(y, x) \in R^{-1} {\iff} (x, y) \in R
$$

### Propiedades Clave
1. **Reflexividad**: Si $R$ es reflexiva, $R^{-1}$ también lo es.
2. **Simetría**: $(R^{-1})^{-1} = R$
3. **Composición**: $(S \circ R)^{-1} = R^{-1} \circ S^{-1}$
### Ejemplo 8.1.4 (Relación "Divide")
- **Conjuntos**:  
  $A = \{2, 3, 4\}$, $B = \{2, 6, 8\}$
- **Relación original $R$**:  
  $$
  \{(2,2), (2,6), (2,8), (3,6), (4,8)\}
  $$
- **Relación inversa $R^{-1}$**:  
  $$
  \{(2,2), (6,2), (8,2), (6,3), (8,4)\}
  $$
- **Interpretación**:  
  Si $R$ es "$x$ divide a $y$", entonces $\color{blue}{R^{-1}}$ es "$y$ es múltiplo de $x$".


![[RelaciónInversaEjemploDiagVenn.png]]
![[RelaciónInversaEj1Venn2.png]]
### Ejemplo 8.1.5 (Relación Infinita)
- **Relación $R$ en $\mathbb{R}$**:
  $$
  R = \{(x, y) \mid y = 2|x|\}
  $$
- **Inversa $R^{-1}$**:
  $$
  R^{-1} = \{(y, x) \mid y = 2|x|\}
  $$
- **¿Función?**:  
  $\color{red}{R^{-1}}$ no es función porque, por ejemplo, $(4,2)$ y $(4,-2)$ pertenecen a $R^{-1}$.


![[RelaciónInversaEj2InversaInfinita.png]]

---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.1)