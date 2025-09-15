---
date: 2025-09-15T20:17
Status: 
tags: []
---
**Etiquetas**: [[# Representación Numérica y Codificación]]

# Suma y Resta en Punto Flotante

## Ejemplo Suma:
Sumaremos  $110001 + 10101.1010100$ en punto flotante

### Paso 1: Convertir ambos números a punto flotante
Observación: en el caso del 2do número cuando lo normalizamos queda con un exponente distinto al 1ro. Como el 1ro no puede expresarse en menor exponente, movemos el 2do un lugar más para transformarlo en $2^6$ para tener el mismo exponente y poder operar
$$110001 = 0.110001 \times 2^6$$
$$10101.1010100 = 0.101011010100 \times 2^5 = 0.0101011010100 \times 2^6$$
### Paso 2: Realizar la suma de binarios común
$$\begin{array}{r}  0.1100010000000 \quad\times 2^6\\ +  0.0101011010100 \quad\times 2^6  \\\hline {1.0100111101100} \quad \times 2^6 \\\end{array}$$
### Paso 3: Normalizar el resultado
$$1.0100111101100 \times 2^6 = 0.10100111101100 \times 2^7$$
 

N.A: Para realizar la resta debemos realizar lo mismo visto anteriormente (complemento a 2)




---
#### Vease también o relacionado

#### Referencias