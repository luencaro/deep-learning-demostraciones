---
title: "Ejercicio 5: Retropropagación (regla de la cadena en modo inverso)"
short_title: "5. Retropropagación"
---

> Fuente del enunciado: Capítulo 3, *Theorem 3.3 (Retropropagación (regla de la cadena en modo inverso))*.

:::{prf:theorem} Retropropagación
:label: thm-backprop
Sea $\mathcal L(\theta)=\ell(a_L)$ con $a_0=x$ y $a_k=f_k(a_{k-1};\theta_k)\in\mathbb R^{n_k}$, donde cada $f_k$ es de clase $C^1$ y $\ell:\mathbb R^{n_L}\to\mathbb R$ es $C^1$. Definamos hacia atrás

$$
\delta_L=\nabla\ell(a_L),\qquad \delta_{k-1}=J_k^\top\delta_k,\qquad J_k=\frac{\partial f_k}{\partial a_{k-1}}(a_{k-1};\theta_k).
$$

Entonces, para todo $k$,

$$
\nabla_{a_k}\mathcal L=\delta_k,\qquad \nabla_{\theta_k}\mathcal L=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k .
$$

Además, si evaluar cada producto $J_k^\top\delta_k$ y $(\partial f_k/\partial\theta_k)^\top\delta_k$ cuesta una constante por el costo de evaluar $f_k$, el gradiente completo se obtiene con un único pase hacia atrás cuyo costo es una constante por el costo del pase hacia adelante, sin formar nunca los jacobianos.
:::

## Convenciones y detalles que el enunciado no escribe

:::{admonition} Detalle implícito 1: dimensiones de todos los objetos
:class: tip
Cada $\theta_k$ se identifica con un vector de $\mathbb R^{p_k}$; si es una matriz $W_k$, se aplana con $\operatorname{vec}$. Entonces $a_k$ y $\delta_k$ son de tamaño $n_k\times 1$, el jacobiano $J_k=\partial f_k/\partial a_{k-1}$ es de tamaño $n_k\times n_{k-1}$ y $\partial f_k/\partial\theta_k$ es de tamaño $n_k\times p_k$. En consecuencia, $J_k^\top\delta_k$ es un producto $(n_{k-1}\times n_k)(n_k\times 1)$ de tamaño $n_{k-1}\times 1$, el mismo que el de $\delta_{k-1}$, y $(\partial f_k/\partial\theta_k)^\top\delta_k$ es de tamaño $p_k\times 1$, el mismo que el de $\theta_k$. Las dimensiones cierran, lo cual ya es una comprobación de que las transpuestas están en el lugar correcto.
:::

:::{admonition} Detalle implícito 2: el rango de $k$
:class: tip
La identidad $\nabla_{a_k}\mathcal L=\delta_k$ vale para $k=L,L-1,\dots,0$. En particular, $\delta_0=\nabla_x\mathcal L$ es el gradiente respecto de la entrada, útil para mapas de saliencia o ejemplos adversarios. La identidad para $\theta_k$ vale para $k=1,\dots,L$, pues no existe $\theta_0$.
:::

:::{admonition} Detalle implícito 3: la notación $\nabla_{a_k}\mathcal L$ necesita una definición
:class: important
En principio $\mathcal L$ es función de $\theta$ y de $x$, no de $a_k$. Para que $\nabla_{a_k}\mathcal L$ tenga sentido se define la función cola: fijados $x$ y $\theta_1,\dots,\theta_L$,

$$
F_L(z)=\ell(z),\qquad F_{k-1}(z)=F_k\bigl(f_k(z;\theta_k)\bigr),\quad k=L,\dots,1,
$$

es decir, $F_k(z)$ es la pérdida que se obtendría si la activación de la capa $k$ fuera $z$ y las capas posteriores no cambiaran. Se define $\nabla_{a_k}\mathcal L := \nabla F_k(a_k)$. Al desenrollar la definición, $F_k(a_k)=\ell(f_L(\cdots f_{k+1}(a_k)\cdots))=\ell(a_L)=\mathcal L$ para todo $k$, de modo que $F_k$ es la pérdida vista desde la capa $k$. Cada $F_k$ es $C^1$ por ser composición de funciones $C^1$.
:::

:::{admonition} Detalle implícito 4: derivada y gradiente
:class: tip
Para $g:\mathbb R^n\to\mathbb R$, $Dg(z)$ es una fila de tamaño $1\times n$ y $\nabla g(z)=Dg(z)^\top$ es una columna. Para $f:\mathbb R^n\to\mathbb R^m$, $Df(z)$ es el jacobiano de tamaño $m\times n$. Con esta convención la regla de la cadena se escribe sin transpuestas, $D(g\circ f)(z)=Dg(f(z))\,Df(z)$, y la única transpuesta aparece al final, al pasar de $D$ a $\nabla$ mediante $(AB)^\top=B^\top A^\top$.
:::

## Demostración

::::{prf:proof}
Procedemos por inducción descendente. Probaremos, para $k=L,L-1,\dots,0$, la afirmación

$$
P(k):\qquad \nabla F_k(a_k)=\delta_k .
$$

Como $\delta_L$ está dado explícitamente y $\delta_{k-1}$ se construye a partir de $\delta_k$, lo natural es verificar $P(L)$ y probar que $P(k)$ implica $P(k-1)$.

Para el caso base $k=L$, por definición $F_L=\ell$, de modo que $\nabla F_L(a_L)=\nabla\ell(a_L)=\delta_L$.

Para el paso inductivo, supongamos que $P(k)$ es cierta y sea $g_k(z):=f_k(z;\theta_k)$ con $\theta_k$ fijo, de modo que $F_{k-1}=F_k\circ g_k$. Como $g_k$ y $F_k$ son $C^1$, la regla de la cadena en el punto $z=a_{k-1}$ da

$$
DF_{k-1}(a_{k-1}) = DF_k\bigl(g_k(a_{k-1})\bigr)\,Dg_k(a_{k-1}) = DF_k(a_k)\,J_k \qquad (1\times n_k)(n_k\times n_{k-1}).
$$

:::{admonition} Detalle implícito: el punto de evaluación
:class: tip
$DF_k$ se evalúa en $g_k(a_{k-1})$, que es exactamente $a_k$ por la definición del pase hacia adelante. Por eso el pase hacia atrás necesita los $a_k$ guardados, ya que los jacobianos se evalúan en los valores calculados hacia adelante y no en valores arbitrarios.
:::

Transponiendo y usando $(AB)^\top=B^\top A^\top$ se sigue que

$$
\nabla F_{k-1}(a_{k-1}) = \bigl(DF_k(a_k)\,J_k\bigr)^\top = J_k^\top\,DF_k(a_k)^\top = J_k^\top\,\nabla F_k(a_k) \overset{P(k)}{=} J_k^\top\delta_k = \delta_{k-1}.
$$

Esto es $P(k-1)$. Por inducción descendente, $P(k)$ vale para todo $k\in\{L,\dots,0\}$, es decir, $\nabla_{a_k}\mathcal L=\delta_k$.

Pasemos ahora al gradiente respecto de los parámetros, con $k\ge 1$.

:::{admonition} Detalle implícito: independencia de los parámetros
:class: important
$a_{k-1}$ depende de $x,\theta_1,\dots,\theta_{k-1}$ pero no de $\theta_k$, y $\theta_k$ no se usa en ninguna otra capa. Por eso, al derivar respecto de $\theta_k$, $a_{k-1}$ se trata como constante y $\mathcal L$, como función de $\theta_k$, es

$$
G_k(\theta) := F_k\bigl(f_k(a_{k-1};\theta)\bigr),\qquad \mathcal L=G_k(\theta_k).
$$

Si un mismo parámetro se usara en varias capas, como ocurre con los pesos compartidos de las redes recurrentes del capítulo de series de tiempo, habría que sumar las contribuciones, como se explica en la extensión del final.
:::

Por la regla de la cadena, $DG_k(\theta_k)=DF_k(a_k)\,\dfrac{\partial f_k}{\partial\theta_k}(a_{k-1};\theta_k)$, con tamaños $(1\times n_k)(n_k\times p_k)$. Al transponer como antes y usar $P(k)$ resulta

$$
\nabla_{\theta_k}\mathcal L = \Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\nabla F_k(a_k) = \Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k .
$$

Esto prueba la primera parte del teorema.

Para el costo, sea $C_k$ el costo de evaluar $f_k$ y $C_\ell$ el de evaluar $\ell$. El pase hacia adelante evalúa cada capa una vez, por lo que

$$
C_{\text{adel}} = \sum_{k=1}^{L}C_k + C_\ell .
$$

Por hipótesis existe una constante $c$ tal que $J_k^\top\delta_k$ y $(\partial f_k/\partial\theta_k)^\top\delta_k$ cuestan cada uno a lo sumo $c\,C_k$.

:::{admonition} Detalle implícito: la hipótesis también debe cubrir a $\nabla\ell$
:class: tip
El enunciado solo habla de los productos por capa, pero el pase hacia atrás empieza calculando $\delta_L=\nabla\ell(a_L)$. Hace falta suponer además que esto cuesta a lo sumo $c\,C_\ell$, lo cual es cierto para las pérdidas usuales: para $\ell(a)=\|a-y\|^2$, $\nabla\ell(a)=2(a-y)$ cuesta lo mismo que $\ell$.
:::

El pase hacia atrás calcula $\delta_L$ y, para $k=L,\dots,1$, los dos productos de la capa $k$, usando los $a_{k-1}$ almacenados y el $\delta_k$ recién calculado. Por lo tanto,

$$
C_{\text{atrás}} \le c\,C_\ell + \sum_{k=1}^{L}\bigl(c\,C_k+c\,C_k\bigr) \le 2c\Bigl(\sum_{k=1}^{L}C_k+C_\ell\Bigr) = 2c\,C_{\text{adel}} .
$$

Así, el gradiente completo cuesta $C_{\text{adel}}+C_{\text{atrás}}\le(1+2c)\,C_{\text{adel}}$, que es una constante, independiente de $L$, de los $n_k$ y del número de parámetros, por el costo del pase hacia adelante.

Por último, los productos $J_k^\top\delta_k$ se calculan con una fórmula propia de cada capa, sin escribir la matriz $J_k$. Para una activación por componentes $a_k=\sigma(a_{k-1})$, se tiene $J_k=\operatorname{diag}(\sigma'(a_{k-1}))$ y $J_k^\top\delta_k=\sigma'(a_{k-1})\odot\delta_k$, con un costo de $n_k$ y no de $n_k^2$. El caso de la capa afín $a_k=W_ka_{k-1}+b_k$ se desarrolla a continuación.
::::

## Derivación explícita para una capa afín

:::{admonition} Detalle implícito: de dónde salen $W^\top\delta$ y $\delta\,a^\top$
:class: tip
Sea $a_k=W_ka_{k-1}+b_k$, es decir, $(a_k)_q=\sum_s W_{qs}(a_{k-1})_s+(b_k)_q$. Derivando componente a componente,

$$
\frac{\partial (a_k)_q}{\partial (a_{k-1})_s}=W_{qs},\qquad
\frac{\partial (a_k)_q}{\partial W_{ij}}=\mathbf{1}\{q=i\}\,(a_{k-1})_j,\qquad
\frac{\partial (a_k)_q}{\partial (b_k)_i}=\mathbf{1}\{q=i\}.
$$

Por lo tanto $J_k=W_k$ y, al aplicar el teorema componente a componente,

$$
(J_k^\top\delta_k)_s=\sum_q W_{qs}(\delta_k)_q=(W_k^\top\delta_k)_s,\qquad
\frac{\partial\mathcal L}{\partial W_{ij}}=\sum_q(\delta_k)_q\,\mathbf{1}\{q=i\}(a_{k-1})_j=(\delta_k)_i(a_{k-1})_j,\qquad
\frac{\partial\mathcal L}{\partial (b_k)_i}=(\delta_k)_i .
$$

En forma matricial, $\delta_{k-1}=W_k^\top\delta_k$, $\nabla_{W_k}\mathcal L=\delta_k\,a_{k-1}^\top$, que es un producto exterior, y $\nabla_{b_k}\mathcal L=\delta_k$. Formar $J_k=W_k$ no cuesta nada extra aquí, pero el jacobiano respecto de $W_k$ tendría $n_k\times(n_kn_{k-1})$ entradas, en su mayoría ceros, y el producto exterior evita construirlo.
:::

:::{admonition} Detalle implícito: por qué el modo inverso y no el directo
:class: tip
El gradiente total es el producto $D\mathcal L = D\ell(a_L)\,J_L\,J_{L-1}\cdots J_1$. El producto de matrices es asociativo, así que el resultado no depende del orden, pero el costo sí. Si se multiplica de izquierda a derecha, que es el modo inverso, $D\ell(a_L)$ es una fila y cada paso es fila por matriz, de modo que un solo recorrido da el gradiente respecto de todo. Si se multiplica de derecha a izquierda, que es el modo directo, se propagan matrices o, de manera equivalente, se necesita un recorrido por cada variable de entrada o parámetro. Como la pérdida es escalar y hay muchos parámetros, del orden de millones, el modo inverso es el adecuado. Al transponer cada paso fila por matriz se obtiene exactamente la recursión $\delta_{k-1}=J_k^\top\delta_k$ con vectores columna. El precio es la memoria, pues hay que guardar $a_0,\dots,a_{L-1}$ del pase hacia adelante, o recalcularlos, como en el *gradient checkpointing*, a cambio de más tiempo.
:::

:::{admonition} Detalle implícito: la hipótesis $C^1$ y la ReLU
:class: warning
La ReLU no es derivable en $0$, así que una red con ReLU no satisface literalmente la hipótesis $C^1$. Sin embargo, en todo punto donde ninguna preactivación vale exactamente $0$, que forma un conjunto abierto cuyo complemento tiene medida cero, cada ReLU coincide localmente con una función lineal, la red es $C^1$ en un entorno y el teorema se aplica tal cual. En el conjunto excepcional las librerías usan la convención $\operatorname{ReLU}'(0)=0$.
:::

## Conexión con el Ejercicio 1

La red del [Ejercicio 1](01-gradiente-descendente.ipynb) es un caso particular con $L=3$ capas, donde $a_1=W_1x$ con $W_1=\begin{pmatrix}\omega_1&\omega_2\\\omega_3&\omega_4\end{pmatrix}$, $a_2=\sigma(a_1)$, $a_3=\hat y=(\omega_5\ \ \omega_6)\,a_2$ y $\ell(\hat y)=(y-\hat y)^2$. El teorema da

$$
\delta_3=-2(y-\hat y),\qquad
\nabla_{(\omega_5,\omega_6)}\mathcal L=\delta_3\,a_2^\top=\delta_3\,(p_7,\ p_8),\qquad
\delta_2=(\omega_5,\ \omega_6)^\top\delta_3,
$$

$$
\delta_1=\sigma'(a_1)\odot\delta_2=\delta_3\begin{pmatrix}\omega_5\,p_7(1-p_7)\\ \omega_6\,p_8(1-p_8)\end{pmatrix},\qquad
\nabla_{W_1}\mathcal L=\delta_1\,x^\top = \delta_1\,(y_1,\ y_2),
$$

que son exactamente las seis fórmulas obtenidas camino por camino en el grafo computacional.

## Extensión: parámetros compartidos

:::{prf:remark} Pesos compartidos
Si el mismo vector $\theta$ se usa en varias capas, $\theta_k=\theta$ para $k\in S$, se considera la función $\Phi(\theta)=\mathcal L(\theta,\dots,\theta)$, composición de $\theta\mapsto(\theta,\dots,\theta)$, cuyo jacobiano es una pila de identidades, con $\mathcal L$. La regla de la cadena da

$$
\nabla_\theta\Phi=\sum_{k\in S}\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k ,
$$

es decir, se suman los gradientes de cada uso. Esta es la base de la retropropagación a través del tiempo (BPTT) en redes recurrentes y del gradiente del filtro en la [Proposición 3.1](04-gradientes-convolucion.md), donde el mismo $h(t,r)$ se usa en las $k^2$ posiciones.
:::
