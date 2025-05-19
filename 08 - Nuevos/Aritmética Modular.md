---
date: 2025-05-16T20:13
Status: 
tags: []
---
**Etiquetas**: [[

# Aritmética Modular

## Definición:
Sean $a,b \in \mathbb{Z}^+$. Se dice que $a$ es congruente a $b$ módulo $n$, simbólicamente:$$a \equiv b \quad \text{mod n si y sólo si}\quad n|(a-b)$$
Lo cual es una relación de equivalencia para un $$[a]= \{x \in \mathbb{Z}/x \equiv a (\text{mod n}) \}$$ 
donde la partición **Conjunto de Enteros Módulo n** se denota $$\mathbb{Z}_{n} = \{ [0], [1], \ldots, [n-1] \}$$ **Teorema teniendo** a $a,b,c \in \mathbb{Z}$ , y $a  \equiv b$ ($mod$ $n$), entonces :
i. $a+c \equiv b+c$ ($mod$ $n$)
ii. $a.c \equiv b.c$ ($mod$ $n$)
## Definición:
Sean $[a]$ y $[b]$ elementos de $\mathbb{Z}_n$, se define una suma y un producto en $\mathbb{Z}_n$ como: $$[a] + [b] = [a+b] \quad \text{y} \quad [a] . [b]= [a.b]$$
nota: Esto se cumple cualesquiera sean $[a]$ y $[b]$. Además, la suma y el producto en $\mathbb{Z}_n$ son Op.Binarias asociativas

**Teorema**: $(\mathbb{Z}_n , +)$ es un grupo abeliano de orden $n$
**Demostración:** Sean $[a]$,$[b]$ y $[c]$ elementos cualesquiera de $\mathbb{Z}_n$
i. Asociativa$$([a]+[b])+[c]=[a+b]+[c]=[(a+b)+c]=[a+(b+c)]=[a]+([b]+[c])$$
ii. elemento neutro es $[0]$:$$[a]+[0]=[a+0]=[a]=[0+a]=[0]+[a]$$
iii. Existe inverso para cada elemento de $\mathbb{Z}_n$ $$[a]+[n-a]=[a+(n-a)]=[n]=[0]$$
iv. Conmutativa
$$[a]+[b]=[a+b]=[b+a]=[b]+[a]$$
**En conclusión**: $(\mathbb{Z}_n, +)$ es un grupo abeliano denominado como Grupo Aditivo de los Enteros Módulo n

---
#### Véase también o relacionado

#### Referencias