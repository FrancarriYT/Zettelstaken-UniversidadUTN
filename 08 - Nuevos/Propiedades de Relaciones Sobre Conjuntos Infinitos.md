---
date: 2025-05-09T20:35
Status: 
tags: []
---
**Etiquetas**: [[Relaciones De Conjuntos]]

# Propiedades de Relaciones Sobre Conjuntos Infinitos

## Estrategia General
Para demostrar propiedades en relaciones infinitas $R \subseteq A \times A$:
1. **Escribir el enunciado formal** usando cuantificadores.
2. **Especializar** para la relación concreta.
3. **Demostrar** usando:
   - Evidencia inmediata (para casos triviales)
   - Método general (para casos no triviales)

### Ejemplo Clave: Relación de Igualdad ($=$) en $\mathbb{R}$
**Definición**: 
$$R = \{(x,y) \in \mathbb{R}^2 \mid x = y\}$$

**Propiedades**:
1. **Reflexividad**:
   - Enunciado: $\forall x \in \mathbb{R}, x = x$
   - Demostración: Por definición de igualdad.

2. **Simetría**:
   - Enunciado: $\forall x,y \in \mathbb{R}, (x = y) \implies (y = x)$
   - Demostración: Inmediata por simetría de la igualdad.

3. **Transitividad**:
   - Enunciado: $\forall x,y,z \in \mathbb{R}, (x = y \land y = z) \implies x = z$
   - Demostración: Propiedad transitiva de la igualdad.

## Técnicas de Demostración
### Caso 1: Evidencia Inmediata
**Ejemplo**: "Dividir" en $\mathbb{Z}$  
$$x R y \iff 2 \mid (x - y)$$
- **Simetría**:  
  Si $2 \mid (x-y)$, entonces $2 \mid (y-x)$ porque $y-x = -(x-y)$.  
  *(Basta esta observación algebraica :3)*

### Caso 2: Generalización
**Ejemplo**: Relación "Menor estricto" ($<$) en $\mathbb{R}$
1. **No reflexiva**:  
   $\exists x \in \mathbb{R} (x \nless x)$ (contraejemplo: $x=0$).

2. **No simétrica**:  
   $\exists x,y \in \mathbb{R} (x < y \land y \nless x)$ (contraejemplo: $0 < 1$).

3. **Transitiva**:  
   - Enunciado: $\forall x,y,z \in \mathbb{R}, (x < y \land y < z) \implies x < z$  
   - Demostración:  
     Sea $x < y$ e $y < z$. Por propiedad de los reales, $x < z$. $\blacksquare$

## Estructura de Demostraciones Típicas
| Propiedad   | Estructura de Prueba                          | Ejemplo con $R = \{(x,y) \mid x^2 = y^2\}$ |
|-------------|-----------------------------------------------|---------------------------------------------|
| Reflexiva   | Tomar $x \in A$ arbitrario, mostrar $x R x$   | $x^2 = x^2$ $\Rightarrow$ $x R x$           |
| Simétrica   | Asumir $x R y$, probar $y R x$                | $x^2=y^2$ $\Rightarrow$ $y^2=x^2$           |
| Transitiva  | Asumir $x R y$ y $y R z$, probar $x R z$      | $x^2=y^2$ y $y^2=z^2$ $\Rightarrow$ $x^2=z^2$ |
**Nota**: Para relaciones no triviales (ej: $x R y \iff \sin x = \sin y$), se usan propiedades de funciones trigonométricas. 

### Consejos Prácticos del libro xd
1. **Reflexividad**: Buscar identidades algebraicas ($x - x = 0$, $f(x) = f(x)$).
2. **Simetría**: Verificar si la definición es simétrica en sus variables.
3. **Transitividad**: Usar cadenas de implicaciones (ej: $a \equiv b \pmod{n}$ y $b \equiv c \pmod{n}$ $\Rightarrow$ $a \equiv c \pmod{n}$).
---
#### Vease también o relacionado

#### Referencias
- [[Sussana, S. Matemáticas Discretas – Editorial de la UNGS (EPP)]] (8.2)