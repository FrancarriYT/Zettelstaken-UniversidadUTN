---
date: 2025-06-21T14:51
Status: 
tags: []
---
**Etiquetas**: [[Integrales]]

# Integrales Indefinidas

## Definición 
$$
\boxed{
\int f(x)\,dx = F(x) + C \quad \textcolor{red}{\iff} \quad \frac{d}{dx}F(x) = f(x)
}
$$
- **$F(x)$**: Antiderivada de $f(x)$  
- **$C$**: Constante de integración (familia de soluciones)  

### Relación con el Teorema Fundamental
1. **Parte 1**:  
   Si $f$ es continua en $[a,b]$, entonces:  
   $$
   G(x) = \int_a^x f(t)\,dt \quad \text{es antiderivada de } f(x)
   $$

2. **Parte 2**:  
   Si $F$ es antiderivada de $f$:  
   $$
   \int_a^b f(x)\,dx = \textcolor{blue}{F(b) - F(a)}
   $$


$$
\boxed{
\textbf{}\quad \int f(x)\,dx\ \text{es una}\ \color{purple}{\text{función}},\ 
\text{mientras que}\ \int_a^b f(x)\,dx\ \text{es un}\ \color{red}{\text{número}}.
}
$$


## Aplicaciones del Teorema fundamental del Cálculo
$$
\boxed{
\int_a^b F'(x)\,dx = \color{purple}{F(b) - F(a)} \quad \text{(Cambio neto)}
}
$$

### Ejemplos Físicos
1. **Desplazamiento vs Distancia**:  
   - Velocidad: $v(t) = s'(t)$  
   - Desplazamiento: $\int_{t_1}^{t_2} v(t)\,dt = s(t_2) - s(t_1)$  
   - Distancia total: $\int_{t_1}^{t_2} |v(t)|\,dt$

2. **Consumo de Energía**:  
   Potencia $P(t) = E'(t)$ $\Rightarrow$ Energía usada:  
   $$
   \textcolor{green}{E = \int_0^{24} P(t)\,dt}
   $$

### Ejemplo Avanzado
Para $f(x) = x^2 + \cos x$:  
$$
\int f(x)\,dx = \textcolor{red}{\frac{x^3}{3}} + \textcolor{blue}{\sin x} + C
$$

---
#### Vease también o relacionado
- [[Teorema Fundamental del Cálculo]]
#### Referencias
- [[Stewart, James. Cálculo de una variable. Trascendentes tempranas. 7ª Ed]] (7.4)