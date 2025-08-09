---
date: 2025-07-16T17:35
Status: 
tags: []
---
**Etiquetas**: [[Representación Numérica y Codificación]]

# Confiabilidad

> Un sistema es **$\textcolor{Green}{\text{confiable}}$** cuando sigue funcionando **bien** a pesar de  
> **$\textcolor{Red}{\text{temperatura}}$, $\textcolor{Orange}{\text{envejecimiento}}$** y **$\textcolor{Purple}{\text{dispersión}}$** de sus componentes.

### Los enemigos de la señal

| Factor | Efecto sobre los componentes |
|---|---|
| **$\textcolor{Red}{\Delta T}$** | Desplaza valores de resistencias, capacitores, etc. |
| **$\textcolor{Orange}{\text{Años}}$** | Desgaste → parámetros fuera de especificación |
| **$\textcolor{Purple}{\text{Dispersión}}$** | Dos “iguales” nunca son idénticos |

### foco vs. foco

| Escenario                     | **Decimal (base 10)**              | **Binario (base 2)**                      |
| ----------------------------- | ---------------------------------- | ----------------------------------------- |
| Niveles a distinguir          | $\textcolor{Red}{10}$ intensidades | $\textcolor{Green}{2}$ estados (ON / OFF) |
| Error por **ruido térmico**   | $\textcolor{Red}{\text{Grande}}$   | $\textcolor{Green}{\text{Mínimo}}$        |
| Sensibilidad a **dispersión** | $\textcolor{Red}{\text{Alta}}$     | $\textcolor{Green}{\text{Baja}}$          |
| Decisión del observador       | “¿Es 6 o 7?”                       | “¿Está encendido?”                        |

> *Nota de Autor:* **Conclusión obvia** y a lo que quiero llegar:  
> Es **mucho más fácil** decidir entre **$\textcolor{Green}{\text{apagado}}$ y $\textcolor{Green}{\text{encendido}}$**  
> que entre **$\textcolor{Red}{\text{diez grados}}$** de brillo.
![[ConfiabilidadBinariaEjemploLuz.png]]

### Conclusión
Cuanto **mayor** la base $b$:

- Más **niveles** → más **probabilidad de equivocación**.
- Más **bits** → más **sensibilidad** a variaciones.

Por eso los **sistemas digitales reales** adoptan **base 2**:

$$
\boxed{
\text{Confiabilidad} \uparrow \quad\text{cuando}\quad b \downarrow
}
$$

---
#### Vease también o relacionado

#### Referencias