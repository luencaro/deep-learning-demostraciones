---
title: "Ejercicio 7. Beneficio de la profundidad"
short_title: "7. Beneficio de la profundidad"
---

Sea $m(x)=2\operatorname{ReLU}(x)-4\operatorname{ReLU}(x-\tfrac12)$. Como $\operatorname{ReLU}(z)=\max\{z,0\}$, para $x\le0$ ambos términos se anulan y $m(x)=0$; para $0\le x\le\tfrac12$ sólo el primero es no nulo y $m(x)=2x$; y para $x\ge\tfrac12$ ambos coinciden con su argumento y $m(x)=2x-4(x-\tfrac12)=2-2x$. Las expresiones coinciden en los puntos de unión, con $m(0)=0$ y $m(\tfrac12)=1$, y además $m(1)=0$. Sobre $[0,1]$, $m$ es la función tienda: crece linealmente de $0$ a $1$ en $[0,\tfrac12]$ y decrece linealmente de $1$ a $0$ en $[\tfrac12,1]$. En particular, por continuidad, $m([0,1])=[0,1]$, de modo que las composiciones $m^{\circ k}$ están definidas sobre $[0,1]$ y toman valores en ese intervalo.

Para que el enunciado sea preciso hay que fijar dos nociones. Diremos que una función continua $f:[0,1]\to\mathbb R$ tiene $N$ tramos lineales si existen $0=x_0<x_1<\dots<x_N=1$ tales que $f$ es afín en cada $[x_{j-1},x_j]$ y las pendientes de tramos consecutivos son distintas. Esta última exigencia impide contar un mismo segmento como dos tramos, y hace que el número de tramos esté bien definido: los puntos $x_1,\dots,x_{N-1}$ son exactamente los puntos interiores en ningún entorno de los cuales $f$ es afín, y los llamaremos puntos de quiebre. Por otra parte, una red ReLU con entrada y salida escalares y $k$ capas ocultas de anchos $n_1,\dots,n_k$ es una función de la forma

$$
h^{(1)}=\operatorname{ReLU}(W^{(1)}x+b^{(1)}),\qquad h^{(r)}=\operatorname{ReLU}(W^{(r)}h^{(r-1)}+b^{(r)}),\qquad f(x)=c^\top h^{(k)}+d,
$$

donde la ReLU actúa componente a componente, $W^{(r)}\in\mathbb R^{n_r\times n_{r-1}}$ con $n_0=1$, $b^{(r)}\in\mathbb R^{n_r}$, $c\in\mathbb R^{n_k}$ y $d\in\mathbb R$.

:::{prf:theorem}
:label: thm-profundidad
Para todo $k\ge1$ se cumplen las siguientes afirmaciones. La función $m^{\circ k}$ es calculada exactamente sobre $[0,1]$ por una red ReLU con $k$ capas ocultas de ancho $2$. La función $m^{\circ k}$ tiene $2^k$ tramos lineales en $[0,1]$. Toda red ReLU con una sola capa oculta que coincida con $m^{\circ k}$ en $[0,1]$ tiene al menos $2^k-1$ neuronas.
:::

:::{prf:proof}
Comenzamos por la construcción de la red profunda. Para cualquier $y\in\mathbb R$, la capa oculta de ancho dos $(h_1,h_2)=(\operatorname{ReLU}(y),\operatorname{ReLU}(y-\tfrac12))$, seguida de la combinación $2h_1-4h_2$, produce $m(y)$; esto es simplemente la definición de $m$. Para encadenar $k$ copias no se necesitan capas adicionales, porque la combinación de salida de una copia es afín y la preactivación de la siguiente también lo es, y la composición de dos aplicaciones afines es afín. Se fusionan así en la matriz $W^{(r)}=\binom11(2\ \ {-4})$. Concretamente, la red con

$$
W^{(1)}=\begin{pmatrix}1\\1\end{pmatrix},\qquad W^{(r)}=\begin{pmatrix}2&-4\\2&-4\end{pmatrix}\ (2\le r\le k),\qquad b^{(r)}=\begin{pmatrix}0\\-\tfrac12\end{pmatrix},\qquad c=\begin{pmatrix}2\\-4\end{pmatrix},\qquad d=0,
$$

cumple que $h^{(r)}=\bigl(\operatorname{ReLU}(y_{r-1}),\operatorname{ReLU}(y_{r-1}-\tfrac12)\bigr)$ con $y_{r-1}=m^{\circ(r-1)}(x)$. Para $r=1$ esto es inmediato, y si vale para $r-1$, entonces $W^{(r)}h^{(r-1)}+b^{(r)}=(y',\,y'-\tfrac12)^\top$ con $y'=2h^{(r-1)}_1-4h^{(r-1)}_2=m(y_{r-2})=y_{r-1}$. La salida es $c^\top h^{(k)}=m(y_{k-1})=m^{\circ k}(x)$, y la red tiene $2k$ neuronas. El argumento no usa en ningún momento que $x\in[0,1]$: la red calcula $m^{\circ k}$ en toda la recta. La restricción al intervalo unidad sólo es necesaria para las otras dos afirmaciones, que dependen de que $m$ tenga forma de tienda en cada etapa.

Para contar los tramos de $m^{\circ k}$ no basta con saber cuántos tiene $m^{\circ(k-1)}$; es preciso conocer qué valores toma en cada tramo y en qué sentido los recorre. Por eso probamos un resultado más fuerte. Sea $I^k_j=\bigl[\tfrac{j-1}{2^k},\tfrac j{2^k}\bigr]$ para $j=1,\dots,2^k$. Afirmamos que, para $x\in I^k_j$,

$$
m^{\circ k}(x)=\begin{cases}2^kx-(j-1)&\text{si }j\text{ es impar},\\ j-2^kx&\text{si }j\text{ es par}.\end{cases}
$$ (eq-sierra)

En particular, $m^{\circ k}$ aplica cada $I^k_j$ biyectivamente sobre $[0,1]$, de forma creciente con pendiente $2^k$ si $j$ es impar y decreciente con pendiente $-2^k$ si $j$ es par. Para $k=1$ la fórmula se reduce a $m(x)=2x$ en $[0,\tfrac12]$ y $m(x)=2-2x$ en $[\tfrac12,1]$. Supongamos {eq}`eq-sierra` cierta para $k$ y sea $\varphi$ la restricción de $m^{\circ k}$ a $I^k_j$, de modo que $m^{\circ(k+1)}=m\circ\varphi$ en ese intervalo. Como $\varphi$ es afín y biyectiva de $I^k_j$ sobre $[0,1]$, lleva el punto medio $\tfrac{2j-1}{2^{k+1}}$ de $I^k_j$ al punto medio $\tfrac12$ de $[0,1]$, que es justamente donde cambia la expresión de $m$. Así, cada una de las mitades $I^{k+1}_{2j-1}$ e $I^{k+1}_{2j}$ de $I^k_j$ se transforma en $[0,\tfrac12]$ o en $[\tfrac12,1]$, y en cada mitad $m\circ\varphi$ es composición de dos funciones afines. Si $j$ es impar, $\varphi(x)=2^kx-(j-1)$ es creciente; en la mitad izquierda $\varphi(x)\in[0,\tfrac12]$ y $m^{\circ(k+1)}(x)=2\varphi(x)=2^{k+1}x-\bigl((2j-1)-1\bigr)$, mientras que en la derecha $\varphi(x)\in[\tfrac12,1]$ y $m^{\circ(k+1)}(x)=2-2\varphi(x)=2j-2^{k+1}x$. Si $j$ es par, $\varphi(x)=j-2^kx$ es decreciente; en la mitad izquierda $\varphi(x)\in[\tfrac12,1]$ y $m^{\circ(k+1)}(x)=2-2\varphi(x)=2^{k+1}x-\bigl((2j-1)-1\bigr)$, mientras que en la derecha $\varphi(x)\in[0,\tfrac12]$ y $m^{\circ(k+1)}(x)=2\varphi(x)=2j-2^{k+1}x$. En los cuatro casos se obtiene {eq}`eq-sierra` para $k+1$, con el índice impar $2j-1$ en la mitad izquierda y el par $2j$ en la derecha. En los extremos compartidos por dos intervalos ambas expresiones toman el mismo valor, $0$ o $1$, de modo que no hay ambigüedad. Por inducción, {eq}`eq-sierra` vale para todo $k$. Se sigue que $m^{\circ k}$ es afín en cada uno de los $2^k$ intervalos $I^k_j$ y que las pendientes de intervalos consecutivos, $2^k$ y $-2^k$, son distintas. Por lo tanto $m^{\circ k}$ tiene exactamente $2^k$ tramos lineales, con puntos de quiebre $j/2^k$ para $j=1,\dots,2^k-1$, y en cada uno de ellos la pendiente salta en $\pm2^{k+1}$.

Consideremos, finalmente, una red con una sola capa oculta de $N$ neuronas, $f(x)=d+\sum_{i=1}^Nc_i\operatorname{ReLU}(w_ix+b_i)$. Si $w_i=0$, el término correspondiente es constante. Si $w_i\ne0$, la función $\operatorname{ReLU}(w_ix+b_i)$ es afín a cada lado del punto $p_i=-b_i/w_i$, pues vale $0$ de un lado y $w_ix+b_i$ del otro, y $p_i$ es su único posible punto de no linealidad. Sea $P=\{p_i:w_i\ne0\}$, que tiene a lo sumo $N$ elementos. En todo intervalo abierto disjunto de $P$, cada sumando es afín y, por tanto, también lo es $f$; luego los puntos de quiebre de $f$ pertenecen a $P$. Supongamos que $f=m^{\circ k}$ en $[0,1]$ y sea $x_0=j/2^k$ con $1\le j\le2^k-1$. Como $x_0$ es interior a $[0,1]$, existe $\varepsilon>0$ tal que $(x_0-\varepsilon,x_0+\varepsilon)\subset[0,1]$, y en ese intervalo $f$ coincide con $m^{\circ k}$, que tiene pendientes distintas a ambos lados de $x_0$. En consecuencia $f$ no es afín en ningún entorno de $x_0$, y $x_0\in P$. Es aquí donde interviene que los puntos de quiebre sean interiores, pues fuera de $[0,1]$ no se dispone de información sobre $f$. Como los $2^k-1$ puntos $j/2^k$ son distintos y pertenecen a $P$, concluimos que $N\ge|P|\ge2^k-1$.
:::

El teorema muestra que la red profunda obtiene con $2k$ neuronas lo que una red de una capa sólo puede obtener con un número de neuronas exponencial en $k$. La cota inferior, sin embargo, puede mejorarse en una unidad.

:::{prf:proposition}
:label: prop-ancho-exacto
El menor número de neuronas de una red ReLU con una capa oculta que coincide con $m^{\circ k}$ en $[0,1]$ es exactamente $2^k$.
:::

:::{prf:proof}
La función

$$
g(x)=2^k\operatorname{ReLU}(x)+\sum_{j=1}^{2^k-1}(-1)^j\,2^{k+1}\operatorname{ReLU}\Bigl(x-\frac j{2^k}\Bigr)
$$

es una red de una capa con $2^k$ neuronas. En $[0,1]$ es continua y afín a trozos, se anula en $0$, tiene pendiente $2^k$ en $I^k_1$ y su pendiente cambia en $(-1)^j2^{k+1}$ en cada punto $j/2^k$, de modo que alterna entre $2^k$ y $-2^k$. Por {eq}`eq-sierra`, $m^{\circ k}$ tiene el mismo valor en el origen y las mismas pendientes en cada intervalo $I^k_j$; dos funciones continuas y afines a trozos con estas propiedades coinciden, y por tanto $g=m^{\circ k}$ en $[0,1]$.

Supongamos ahora que una red de una capa con $N=2^k-1$ neuronas coincide con $m^{\circ k}$ en $[0,1]$. Por la última parte del teorema, $|P|=N$ y $P$ es exactamente el conjunto de puntos de quiebre $\{j/2^k\}$, de modo que cada neurona tiene $w_i\ne0$ y un punto $p_i\in(0,1)$ propio, distinto del de las demás. Si $w_i>0$, la neurona se anula a la izquierda de $p_i$ y tiene pendiente $c_iw_i$ a su derecha; si $w_i<0$, tiene pendiente $c_iw_i$ a la izquierda y se anula a la derecha. En ambos casos el salto de pendiente de la neurona en $p_i$, medido como la pendiente a la derecha menos la pendiente a la izquierda, es $\gamma_i=c_i|w_i|$. Como en $p_i$ sólo cambia de expresión la neurona $i$, el número $\gamma_i$ es el salto de pendiente de $m^{\circ k}$ en $p_i$, que vale $\pm2^{k+1}$. Ahora bien, en el primer tramo $(0,2^{-k})$ todos los puntos $p_i$ quedan a la derecha, por lo que sólo contribuyen las neuronas con $w_i<0$, y la pendiente de $f$ en ese tramo es $\sum_{w_i<0}c_iw_i=-\sum_{w_i<0}\gamma_i$, un múltiplo entero, posiblemente nulo, de $2^{k+1}$. Pero la pendiente de $m^{\circ k}$ en ese tramo es $2^k$, que no es múltiplo de $2^{k+1}$. Esta contradicción prueba que $N\ge2^k$, y junto con la construcción anterior, que el mínimo es $2^k$.
:::

Para $k=1$ la proposición afirma que $m$ requiere exactamente dos neuronas en una capa, lo cual es evidente, ya que una sola neurona produce una función constante a uno de los lados de su punto de quiebre, mientras que $m$ no tiene pendiente nula en ningún tramo de $[0,1]$. La comparación entre ambos tipos de red se vuelve rápidamente drástica: para $k=10$ la red profunda usa $20$ neuronas y la de una capa necesita $1024$, y para $k=20$ las cifras son $40$ y $1\,048\,576$. Como verificación, se evaluaron $m^{\circ k}$ y la red $g$ de la demostración en $20\,001$ puntos de $[-0.5,1.5]$ para $k=1,\dots,7$, y en todos los puntos de $[0,1]$ los valores coincidieron exactamente en aritmética de punto flotante.
