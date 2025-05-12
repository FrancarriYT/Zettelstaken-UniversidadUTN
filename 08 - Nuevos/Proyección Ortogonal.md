# Aplicación del producto escalar
En muchas aplicaciones se desea “descomponer” un vector u en una adición de dos vectores perpendiculares. Si $u$ y $a$ son vectores no nulos en el espacio bidimensional o tridimensional, entonces siempre es posible escribir u como: 
![[Pasted image 20250511201453.png]]
$$
\vec{u} = \vec{w}_1 + \vec{w}_2 \quad \text{donde } \vec{w}_1 \parallel \vec{a} \text{ y } \vec{w}_2 \perp \vec{a}
$$
- El vector $w_1$ se denomina proyección ortogonal de $u$ sobre a, o algunas veces componente vectorial de u a lo largo de a. Se denota por: $$
w_1 = \operatorname{proy}_{a} u
$$
- El vector $w_2$ se denomina componente vectorial de $u$ ortogonal a $a$. Como se tiene que $w_2=u-w_1$, este vector se puede escribir como: $$w_2 = u-\operatorname{proy}_{a} u$$
# Teorema
Si $u$ y $a$ son vectores en el espacio bidimensional o en el espacio tridimensional y si $a$≠0, entonces:
$$\operatorname{proy}_{a} u=
\frac{u \cdot a}{\| a \|^2} \cdot a
$$
$$u-\operatorname{proy}_{a} u=u-\frac{u \cdot a}{\| a \|^2} \cdot a$$

- Una fórmula para calcular la longitud o norma de la componente vectorial de $u$ a lo largo de $a$ se puede obtener escribiendo:
$$
\left\| \operatorname{proy}_{a} u \right\| = \\
\left\| \frac{u \cdot a}{\|a\|^2} \cdot a \right\| = \\
\frac{|u \cdot a|}{\|a\|^2} \cdot \|a\| = \\
\frac{|u \cdot a|}{\|a\|} = \\
\operatorname{proy}_{a} u
$$
Si Ɵ es el ángulo entre $u$ y $a$, entonces $u.a= ǁuǁ ǁaǁ cos Ɵ$, de modo que también se puede escribir que:
$$
\left\| \operatorname{proy}_{a} u \right\| = \|u\| \cdot |\cos(\theta)|
$$


