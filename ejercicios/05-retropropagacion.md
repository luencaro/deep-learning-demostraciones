---
title: "Ejercicio 5. Retropropagación"
short_title: "5. Retropropagación"
---

Consideremos una red formada por $L$ capas, $a_0=x$ y $a_k=f_k(a_{k-1};\theta_k)\in\mathbb R^{n_k}$ para $k=1,\dots,L$, seguida de una pérdida escalar $\mathcal L(\theta)=\ell(a_L)$. Supondremos que cada $f_k$ y $\ell$ son de clase $C^1$. Los parámetros $\theta_k$ pueden ser matrices; en tal caso los identificamos con vectores de $\mathbb R^{p_k}$ mediante el apilamiento de sus columnas, de modo que $\partial f_k/\partial\theta_k$ es una matriz de tamaño $n_k\times p_k$. Para una función escalar $g$ denotamos por $Dg$ su derivada, que es un vector fila, y por $\nabla g=Dg^\top$ su gradiente, que es un vector columna; para una función vectorial, $Df$ es su matriz jacobiana. Con esta convención la regla de la cadena se escribe sin transpuestas, $D(g\circ f)(z)=Dg(f(z))\,Df(z)$, y la transposición aparece sólo al pasar de derivadas a gradientes.

Hay que precisar también qué significa el gradiente de $\mathcal L$ respecto de una activación intermedia, ya que $\mathcal L$ es una función de los parámetros y no de $a_k$. Fijados $x$ y $\theta_1,\dots,\theta_L$, definimos recursivamente las funciones

$$
F_L=\ell,\qquad F_{k-1}(z)=F_k\bigl(f_k(z;\theta_k)\bigr),\quad k=L,\dots,1.
$$

Así, $F_k(z)$ es la pérdida que se obtendría si la activación de la capa $k$ fuese $z$ y las capas posteriores no se modificaran. Desarrollando la definición se ve que $F_k(a_k)=\ell(a_L)=\mathcal L$ para todo $k$, y cada $F_k$ es de clase $C^1$ por ser composición de funciones de clase $C^1$. Escribimos $\nabla_{a_k}\mathcal L=\nabla F_k(a_k)$.

:::{prf:theorem}
:label: thm-backprop
Sean $J_k=\dfrac{\partial f_k}{\partial a_{k-1}}(a_{k-1};\theta_k)$, de tamaño $n_k\times n_{k-1}$, y definamos hacia atrás $\delta_L=\nabla\ell(a_L)$ y $\delta_{k-1}=J_k^\top\delta_k$. Entonces $\nabla_{a_k}\mathcal L=\delta_k$ para $k=L,\dots,0$, y

$$
\nabla_{\theta_k}\mathcal L=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k,\qquad k=1,\dots,L.
$$

Además, si existe una constante $c$ tal que calcular $\nabla\ell(a_L)$ cuesta a lo sumo $c$ veces evaluar $\ell$, y calcular cada uno de los productos $J_k^\top\delta_k$ y $(\partial f_k/\partial\theta_k)^\top\delta_k$ cuesta a lo sumo $c$ veces evaluar $f_k$, entonces el gradiente completo se obtiene con un costo no mayor que $1+2c$ veces el del paso hacia adelante, sin formar explícitamente los jacobianos.
:::

Antes de la demostración conviene comprobar que las dimensiones son coherentes, lo que ya indica que las transpuestas están en el lugar correcto: $J_k^\top\delta_k$ tiene tamaño $(n_{k-1}\times n_k)(n_k\times1)=n_{k-1}\times1$, el de $\delta_{k-1}$, y $(\partial f_k/\partial\theta_k)^\top\delta_k$ tiene tamaño $p_k\times1$, el de $\theta_k$. Observemos también que la primera afirmación incluye el caso $k=0$, en el que $\delta_0=\nabla_x\mathcal L$ es el gradiente respecto de la entrada, mientras que la segunda sólo tiene sentido para $k\ge1$, pues no hay parámetros $\theta_0$. La hipótesis sobre el costo de $\nabla\ell$, que las notas no mencionan, es necesaria porque el paso hacia atrás comienza precisamente con ese cálculo; se cumple para las pérdidas habituales, por ejemplo para $\ell(a)=\|a-y\|^2$, cuyo gradiente $2(a-y)$ cuesta lo mismo que la pérdida.

:::{prf:proof}
Probamos por inducción descendente sobre $k$ que $\nabla F_k(a_k)=\delta_k$. Para $k=L$ es la definición, pues $F_L=\ell$. Supongamos la igualdad cierta para $k$ y escribamos $g_k(z)=f_k(z;\theta_k)$ con $\theta_k$ fijo, de modo que $F_{k-1}=F_k\circ g_k$. Por la regla de la cadena, en el punto $a_{k-1}$,

$$
DF_{k-1}(a_{k-1})=DF_k\bigl(g_k(a_{k-1})\bigr)\,Dg_k(a_{k-1})=DF_k(a_k)\,J_k,
$$

donde se ha usado que $g_k(a_{k-1})=a_k$ por la definición del paso hacia adelante. Esta es la razón por la cual el paso hacia atrás necesita las activaciones almacenadas: los jacobianos se evalúan en los valores calculados hacia adelante. Transponiendo y aplicando la hipótesis de inducción,

$$
\nabla F_{k-1}(a_{k-1})=J_k^\top\,\nabla F_k(a_k)=J_k^\top\delta_k=\delta_{k-1},
$$

lo que completa la inducción y prueba que $\nabla_{a_k}\mathcal L=\delta_k$ para $k=L,\dots,0$.

Sea ahora $k\ge1$. La activación $a_{k-1}$ depende de $x$ y de $\theta_1,\dots,\theta_{k-1}$, pero no de $\theta_k$, y $\theta_k$ no interviene en ninguna otra capa. En consecuencia, como función de $\theta_k$ con los demás parámetros fijos, la pérdida es $G_k(\theta)=F_k\bigl(f_k(a_{k-1};\theta)\bigr)$, con $a_{k-1}$ constante. La regla de la cadena da $DG_k(\theta_k)=DF_k(a_k)\,\dfrac{\partial f_k}{\partial\theta_k}(a_{k-1};\theta_k)$, y al transponer y usar lo ya probado se obtiene

$$
\nabla_{\theta_k}\mathcal L=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\nabla F_k(a_k)=\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k.
$$

Resta estimar el costo. Sean $C_k$ el costo de evaluar $f_k$ y $C_\ell$ el de evaluar $\ell$, de modo que el paso hacia adelante cuesta $C_{\mathrm{adel}}=\sum_{k=1}^LC_k+C_\ell$. El paso hacia atrás calcula $\delta_L$ y, para $k=L,\dots,1$, los dos productos de la capa $k$ a partir de la activación almacenada $a_{k-1}$ y del vector $\delta_k$ recién obtenido. Por hipótesis su costo está acotado por

$$
cC_\ell+\sum_{k=1}^L2cC_k\le2c\,C_{\mathrm{adel}},
$$

y el costo total, sumando el paso hacia adelante, no excede $(1+2c)\,C_{\mathrm{adel}}$. Esta constante no depende del número de capas, de sus anchos ni del número de parámetros. Finalmente, ninguno de los cálculos requiere formar las matrices $J_k$, pues cada producto se evalúa mediante una fórmula propia de la capa; para una activación aplicada componente a componente, $a_k=\sigma(a_{k-1})$, el jacobiano es $\operatorname{diag}(\sigma'(a_{k-1}))$ y el producto se reduce a $J_k^\top\delta_k=\sigma'(a_{k-1})\odot\delta_k$, con un costo proporcional a $n_k$ y no a $n_k^2$.
:::

Para una capa afín, $a_k=W_ka_{k-1}+b_k$, el teorema reproduce las fórmulas conocidas. En coordenadas, $(a_k)_q=\sum_sW_{qs}(a_{k-1})_s+(b_k)_q$, de donde $\partial(a_k)_q/\partial(a_{k-1})_s=W_{qs}$, mientras que $\partial(a_k)_q/\partial W_{ij}$ vale $(a_{k-1})_j$ si $q=i$ y se anula en otro caso, y $\partial(a_k)_q/\partial(b_k)_i$ vale $1$ si $q=i$ y $0$ en otro caso. Se sigue que $J_k=W_k$, que $\partial\mathcal L/\partial W_{ij}=\sum_q(\delta_k)_q\,\partial(a_k)_q/\partial W_{ij}=(\delta_k)_i(a_{k-1})_j$ y que $\partial\mathcal L/\partial(b_k)_i=(\delta_k)_i$. En forma matricial,

$$
\delta_{k-1}=W_k^\top\delta_k,\qquad\nabla_{W_k}\mathcal L=\delta_k\,a_{k-1}^\top,\qquad\nabla_{b_k}\mathcal L=\delta_k.
$$

El gradiente respecto de $W_k$ es un producto exterior. El jacobiano correspondiente, de tamaño $n_k\times n_kn_{k-1}$ y casi enteramente nulo, nunca se construye.

La red de la Sección 2.7, tratada en el primer ejercicio, es un caso particular con tres capas: $a_1=W_1x$ con $W_1=\begin{pmatrix}\omega_1&\omega_2\\\omega_3&\omega_4\end{pmatrix}$, $a_2=\sigma(a_1)$ y $a_3=\hat y=(\omega_5\ \omega_6)\,a_2$, con pérdida $\ell(\hat y)=(y-\hat y)^2$. El teorema da $\delta_3=-2(y-\hat y)$, $\nabla_{(\omega_5,\omega_6)}\mathcal L=\delta_3\,(p_7,p_8)$, $\delta_2=(\omega_5,\omega_6)^\top\delta_3$, $\delta_1=\sigma'(a_1)\odot\delta_2=\delta_3\bigl(\omega_5p_7(1-p_7),\ \omega_6p_8(1-p_8)\bigr)^\top$ y $\nabla_{W_1}\mathcal L=\delta_1\,x^\top$, que son las seis derivadas que allí se obtienen recorriendo el grafo computacional camino por camino.

La demostración explica también por qué la regla de la cadena se aplica en este orden. La derivada total es el producto $D\mathcal L=D\ell(a_L)\,J_L\,J_{L-1}\cdots J_1$, y aunque el producto de matrices es asociativo, el costo de evaluarlo depende del orden. Como $D\ell(a_L)$ es un vector fila, al multiplicar de izquierda a derecha cada paso es el producto de un vector fila por una matriz, y un único recorrido proporciona el gradiente respecto de todas las variables; la recursión $\delta_{k-1}=J_k^\top\delta_k$ no es otra cosa que la transpuesta de ese recorrido. Multiplicar en el orden contrario, que es el modo directo de diferenciación, exige propagar matrices o realizar un recorrido por cada variable, lo que resulta prohibitivo cuando la red tiene millones de parámetros y la salida es escalar. El precio del modo inverso es la memoria necesaria para conservar $a_0,\dots,a_{L-1}$, que puede reducirse recalculando parte de las activaciones a cambio de más tiempo de cómputo.

La hipótesis de regularidad merece un comentario, pues la función ReLU no es derivable en el origen y una red con ReLU no es, en sentido estricto, de clase $C^1$. Sin embargo, en todo punto en que ninguna preactivación se anula, cada ReLU coincide en un entorno con una función lineal, la red es de clase $C^1$ en ese entorno y el teorema se aplica sin cambios. El conjunto excepcional tiene medida nula, y en él las bibliotecas adoptan la convención $\operatorname{ReLU}'(0)=0$.

Por último, el teorema supone que cada parámetro interviene en una sola capa. Si un mismo vector $\theta$ se utiliza en las capas de un conjunto $S$, como ocurre en las redes recurrentes, la pérdida es $\Phi(\theta)=\mathcal L(\theta,\dots,\theta)$, composición de la aplicación diagonal $\theta\mapsto(\theta,\dots,\theta)$, cuyo jacobiano es una pila de matrices identidad, con $\mathcal L$. La regla de la cadena da entonces

$$
\nabla_\theta\Phi=\sum_{k\in S}\Bigl(\frac{\partial f_k}{\partial\theta_k}\Bigr)^{\!\top}\delta_k,
$$

es decir, los gradientes de cada uso se suman. En esto se basa la retropropagación a través del tiempo, y es también el mecanismo que produce la suma sobre las $k^2$ posiciones en el gradiente del filtro de la Proposición 3.1.
