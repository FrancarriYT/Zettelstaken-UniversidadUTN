---
date: 2025-04-28T18:03
Status: 
tags:
---
**Etiquetas**: [[Matrices]]

# Método de lo Absurdo

$$p \to q$$ Partir de suponer que se cumple el antecedente y que NO se cumple el consecuente, llegar a un ABSURDO

- Demostración: 
Sea A de orden nxn matriz inversible, supongamos que la inversa de A NO es única. Es decir sean B y C inversas de A, B distinta de C. Entonces: 

$$ A.B=B.A=I$$
$$A.C=C.A=I$$
Son inversas de A

(A.B) = Ɪ 
C.(A.B) = C.Ɪ →  Premultiplico por C 
(C.A).B = C → Por asociativa del producto y por ser Ɪ elem. neutro 
Ɪ.B = C → Por ser C inversible de A
B=C → Por ser Ɪ elem. neutro 

$$B\neq C \wedge B=C$$$$ABSURDO$$
Por lo tanto, la inversa de A es unica.

