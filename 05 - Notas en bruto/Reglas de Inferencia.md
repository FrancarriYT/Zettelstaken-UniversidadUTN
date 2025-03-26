---
date: 2025-03-19T22:07
Status: 
tags: []
---
**Etiquetas**: [[Lógica y Estructuras Discretas]] [[02 - Areas/etiquetas/Lógica]]  


# Reglas de Inferencia - Argumentos Válidos

Las reglas de Inferencia son formas de razonamiento válidas y garantizan que dado un conjunto de premisas (hipótesis) verdaderas, la conclusión obtenida de ellas también lo es.

$$
\begin{array}{ccc}
H_1 & H_1 \land H_2 \land \ldots \land H_n \Rightarrow C \\
H_2 & & \\
\vdots & & \text{o bien} \\
H_n & H_1 \land H_2 \land \ldots \land H_n \Rightarrow C & \text{es una \textbf{TAUTOLOGÍA}} \\
C & & \\
\end{array}
$$

Ejemplos:

$$
\begin{array}{|c|c|}
\hline
\text{Modus Ponens} & \text{Silogismo Hipotético} \\
\hline
p \rightarrow q & p \rightarrow q \\
p & q \rightarrow r \\
\hline
q & p \rightarrow r \\
\hline
\end{array}
$$

$$
(p \rightarrow q) \land p \Rightarrow q \quad (p \rightarrow q) \land (q \rightarrow r) \Rightarrow (p \rightarrow r)
$$


---
#### Vease también o relacionado
[[Cuantificadores Lógicos y proposiciones generales]]
#### Referencias
[[1 Lógica UTN 2024.pdf]]