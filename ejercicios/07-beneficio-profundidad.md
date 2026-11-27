---
title: "Ejercicio 7: Beneficio de la profundidad"
short_title: "7. Beneficio de la profundidad"
---

> Fuente del enunciado: Capítulo 3, *Theorem 3.4 (Beneficio de la profundidad)*.

:::{prf:theorem} Beneficio de la profundidad
:label: thm-profundidad
Sea $m(x)=2\operatorname{ReLU}(x)-4\operatorname{ReLU}(x-\tfrac12)$, que sobre $[0,1]$ es la función tienda, es decir, $m(x)=2x$ si $x\le\tfrac12$ y $m(x)=2-2x$ si $x\ge\tfrac12$. Para todo $k\ge1$ se cumple lo siguiente. En primer lugar, la composición $m^{\circ k}$, de $k$ factores, es calculada exactamente sobre $[0,1]$ por una red ReLU con $k$ capas ocultas de ancho $2$. En segundo lugar, $m^{\circ k}$ tiene $2^k$ tramos lineales. En tercer lugar, toda red ReLU de una sola capa oculta que coincida con $m^{\circ k}$ en $[0,1]$ necesita al menos $2^k-1$ neuronas.
:::

## Definiciones y hechos preliminares

:::{admonition} Detalle implícito 1: qué es un tramo lineal
:class: important
Una función continua $f:[0,1]\to\mathbb R$ tiene $N$ tramos lineales si existen $0=x_0<x_1<\dots<x_N=1$ tales que $f$ es afín en cada $[x_{j-1},x_j]$ y las pendientes de tramos consecutivos son distintas. Los puntos $x_1,\dots,x_{N-1}$ se llaman puntos de quiebre, y son exactamente los puntos interiores donde $f$ no es afín en ningún entorno. Exigir pendientes distintas evita contar un mismo segmento como dos tramos, de modo que el número de tramos está bien definido y es igual al número de quiebres más uno.
:::

:::{admonition} Detalle implícito 2: qué es una red ReLU
:class: tip
Una red ReLU con capas ocultas de anchos $n_1,\dots,n_k$ y entrada y salida escalares es

$$
h^{(1)}=\operatorname{ReLU}(W^{(1)}x+b^{(1)}),\quad h^{(r)}=\operatorname{ReLU}(W^{(r)}h^{(r-1)}+b^{(r)})\ (r=2,\dots,k),\quad f(x)=c^\top h^{(k)}+d,
$$

con $\operatorname{ReLU}$ aplicada componente a componente, $W^{(r)}\in\mathbb R^{n_r\times n_{r-1}}$ (con $n_0=1$), $b^{(r)}\in\mathbb R^{n_r}$, $c\in\mathbb R^{n_k}$ y $d\in\mathbb R$. La entrada a cada neurona es una función afín de las salidas de la capa anterior.
:::

Como $\operatorname{ReLU}(z)=\max\{z,0\}$, la función $m$ se expresa por ramas, para todo $x\in\mathbb R$, como

$$
m(x)=\begin{cases}
0, & x\le 0 \quad(\text{ambas ReLU valen } 0),\\
2x, & 0\le x\le\tfrac12 \quad(\operatorname{ReLU}(x)=x,\ \operatorname{ReLU}(x-\tfrac12)=0),\\
2x-4(x-\tfrac12)=2-2x, & x\ge\tfrac12 \quad(\text{ambas ReLU son la identidad}).
\end{cases}
$$

Las ramas coinciden en los puntos de unión, pues $m(0)=0$ y $m(\tfrac12)=1$, y además $m(1)=0$. Sobre $[0,1]$ esta es la función tienda del enunciado. En $[0,\tfrac12]$, $m$ es afín creciente de $0$ a $1$, y en $[\tfrac12,1]$ es afín decreciente de $1$ a $0$. Por continuidad y el teorema del valor intermedio, $m([0,1])=[0,1]$; en particular $m([0,1])\subseteq[0,1]$, así que $m^{\circ k}$ está bien definida sobre $[0,1]$ y toma valores en $[0,1]$ para todo $k$.

## Demostración

::::{prf:proof}
### Parte (1): construcción explícita de la red

Comencemos observando que una capa calcula $m$. Para cualquier $y\in\mathbb R$, la capa oculta de ancho 2,

$$
h_1=\operatorname{ReLU}(y),\qquad h_2=\operatorname{ReLU}(y-\tfrac12),
$$

seguida de la combinación $2h_1-4h_2$, produce $m(y)$, pues es literalmente la definición de $m$. En la notación del Detalle implícito 2, $W=\begin{pmatrix}1\\1\end{pmatrix}$, $b=\begin{pmatrix}0\\-\tfrac12\end{pmatrix}$ y la salida es $c=\begin{pmatrix}2\\-4\end{pmatrix}$.

Para apilar $k$ capas sin capas adicionales, definimos la red

$$
W^{(1)}=\begin{pmatrix}1\\1\end{pmatrix},\qquad
W^{(r)}=\begin{pmatrix}1\\1\end{pmatrix}\begin{pmatrix}2&-4\end{pmatrix}=\begin{pmatrix}2&-4\\2&-4\end{pmatrix}\ (r\ge2),\qquad
b^{(r)}=\begin{pmatrix}0\\-\tfrac12\end{pmatrix},\qquad c=\begin{pmatrix}2\\-4\end{pmatrix},\ d=0 .
$$

:::{admonition} Detalle implícito: por qué no hace falta una capa para formar $y_{r-1}$
:class: tip
La combinación de salida $y_{r-1}=2h^{(r-1)}_1-4h^{(r-1)}_2$ es afín, y la preactivación de la capa $r$ también es afín en $y_{r-1}$. La composición de dos aplicaciones afines es afín, así que ambas se fusionan en una sola, a saber $W^{(r)}h^{(r-1)}+b^{(r)} = \binom11\bigl(2h_1^{(r-1)}-4h_2^{(r-1)}\bigr)+b^{(r)}$. Esto es lo que da la matriz $W^{(r)}$ de arriba.
:::

Veamos que la red calcula $m^{\circ k}$. Afirmamos que, para todo $r=1,\dots,k$, se tiene $h^{(r)}=\bigl(\operatorname{ReLU}(y_{r-1}),\ \operatorname{ReLU}(y_{r-1}-\tfrac12)\bigr)$ con $y_{r-1}=m^{\circ(r-1)}(x)$ y $m^{\circ0}=\mathrm{id}$. Para $r=1$ es inmediato. Si vale para $r-1$, entonces $W^{(r)}h^{(r-1)}+b^{(r)}=\binom{y'}{y'-1/2}$ con $y'=2h^{(r-1)}_1-4h^{(r-1)}_2=m(y_{r-2})=m^{\circ(r-1)}(x)=y_{r-1}$, por lo observado antes. Finalmente, la salida es $c^\top h^{(k)}=m(y_{k-1})=m^{\circ k}(x)$. La red tiene $k$ capas ocultas de ancho $2$, es decir, $2k$ neuronas en total.

:::{admonition} Detalle implícito: la red es exacta en todo $\mathbb R$
:class: tip
El argumento anterior no usa en ningún momento que $x\in[0,1]$, de modo que la red calcula $m^{\circ k}$ en todo $\mathbb R$, con $m$ definida por la fórmula con ReLU. La restricción a $[0,1]$ se necesita en las partes (2) y (3), para que $m$ tenga forma de tienda en cada etapa, gracias a $m([0,1])\subseteq[0,1]$, y para contar los tramos. Fuera de $[0,1]$, $m^{\circ k}$ no es una sierra; por ejemplo, $m(x)=0$ para $x<0$.
:::

### Parte (2): estructura exacta de $m^{\circ k}$

Probaremos por inducción una afirmación más fuerte, que da fórmulas explícitas en cada tramo. Sea $I^k_j=\bigl[\tfrac{j-1}{2^k},\tfrac{j}{2^k}\bigr]$ para $j=1,\dots,2^k$. La afirmación $Q(k)$ dice que, para $x\in I^k_j$,

$$
m^{\circ k}(x)=\begin{cases}2^kx-(j-1), & j \text{ impar},\\ j-2^kx, & j\text{ par}.\end{cases}
$$

En particular, $m^{\circ k}$ aplica cada $I^k_j$ biyectivamente sobre $[0,1]$, creciendo de $0$ a $1$ con pendiente $+2^k$ si $j$ es impar y decreciendo de $1$ a $0$ con pendiente $-2^k$ si $j$ es par.

:::{admonition} Detalle implícito: por qué hay que probar algo más fuerte
:class: tip
Saber solo que $m^{\circ k}$ tiene $2^k$ tramos no permite deducir cuántos tiene $m^{\circ(k+1)}=m\circ m^{\circ k}$. Hace falta saber qué valores toma $m^{\circ k}$ en cada tramo, para saber en qué rama de $m$ cae, y en qué sentido los recorre. Las fórmulas explícitas contienen toda esa información.
:::

Para el caso base $k=1$, en $I^1_1=[0,\tfrac12]$ se tiene $m(x)=2x=2^1x-0$, que es lo afirmado para $j=1$ impar, y en $I^1_2=[\tfrac12,1]$ se tiene $m(x)=2-2x=j-2^1x$ con $j=2$.

Para el paso inductivo, supongamos $Q(k)$. Cada $I^k_j$ se parte en su mitad izquierda $I^{k+1}_{2j-1}$ y su mitad derecha $I^{k+1}_{2j}$, pues el punto medio de $I^k_j$ es $\tfrac{2j-1}{2^{k+1}}$. Sea $\varphi=m^{\circ k}|_{I^k_j}$ y recordemos que $m^{\circ(k+1)}=m\circ\varphi$ en $I^k_j$.

Si $j$ es impar, $\varphi(x)=2^kx-(j-1)$ es creciente. En la mitad izquierda, $x\in\bigl[\tfrac{j-1}{2^k},\tfrac{2j-1}{2^{k+1}}\bigr]$, se tiene $\varphi(x)\in[0,\tfrac12]$ y rige la rama $m(z)=2z$, de modo que $m^{\circ(k+1)}(x)=2^{k+1}x-2(j-1)=2^{k+1}x-\bigl((2j-1)-1\bigr)$, que es la fórmula del índice impar $2j-1$. En la mitad derecha, $\varphi(x)\in[\tfrac12,1]$ y rige la rama $m(z)=2-2z$, con lo cual $m^{\circ(k+1)}(x)=2-2^{k+1}x+2(j-1)=2j-2^{k+1}x$, que es la fórmula del índice par $2j$.

Si $j$ es par, $\varphi(x)=j-2^kx$ es decreciente. En la mitad izquierda, $\varphi(x)\in[\tfrac12,1]$, pues va de $1$ a $\tfrac12$, y rige la rama $m(z)=2-2z$, de donde $m^{\circ(k+1)}(x)=2-2j+2^{k+1}x=2^{k+1}x-\bigl((2j-1)-1\bigr)$, de nuevo la fórmula del índice impar $2j-1$. En la mitad derecha, $\varphi(x)\in[0,\tfrac12]$ y rige la rama $m(z)=2z$, de donde $m^{\circ(k+1)}(x)=2j-2^{k+1}x$, la fórmula del índice par $2j$.

:::{admonition} Detalle implícito: por qué cada mitad cae en una sola rama de $m$
:class: tip
La función $\varphi$ es afín y biyectiva de $I^k_j$ sobre $[0,1]$, de modo que lleva el punto medio de $I^k_j$ al punto medio de $[0,1]$, que es $\tfrac12$, justo el punto donde $m$ cambia de rama. Por eso cada mitad de $I^k_j$ va a parar a $[0,\tfrac12]$ o a $[\tfrac12,1]$, y en cada una la composición de dos funciones afines es afín, con pendientes multiplicadas: $\pm2^k\cdot\pm2=\pm2^{k+1}$. En los puntos compartidos por dos intervalos ambas fórmulas dan el mismo valor, $0$ o $1$, así que no hay ambigüedad.
:::

Esto prueba $Q(k+1)$, y por inducción $Q(k)$ vale para todo $k\ge1$. Por $Q(k)$, $m^{\circ k}$ es afín en cada uno de los $2^k$ intervalos $I^k_j$, y las pendientes de intervalos consecutivos son $+2^k$ y $-2^k$, que son distintas. Por la definición del Detalle implícito 1, $m^{\circ k}$ tiene exactamente $2^k$ tramos lineales, con los $2^k-1$ puntos de quiebre $x=j/2^k$, $j=1,\dots,2^k-1$. En cada quiebre la pendiente salta en $\pm2^{k+1}$, ya sea de $+2^k$ a $-2^k$ o al revés.

### Parte (3): cota inferior para una capa oculta

Una red ReLU de una capa oculta con $N$ neuronas es

$$
f(x)=d+\sum_{i=1}^{N}c_i\operatorname{ReLU}(w_ix+b_i).
$$

Cada neurona aporta a lo sumo un quiebre. En efecto, si $w_i=0$, entonces $c_i\operatorname{ReLU}(b_i)$ es constante, y si $w_i\ne0$, entonces $\operatorname{ReLU}(w_ix+b_i)$ es afín a cada lado de $p_i=-b_i/w_i$, pues vale $0$ de un lado y $w_ix+b_i$ del otro, y $p_i$ es su único posible punto de no linealidad. Sea $P=\{p_i: w_i\ne0\}$, con $|P|\le N$. En cualquier intervalo abierto que no contenga puntos de $P$, cada sumando es afín y una suma finita de funciones afines es afín, de modo que todo quiebre de $f$ está en $P$.

Supongamos ahora que $f=m^{\circ k}$ en $[0,1]$ y sea $x_0=j/2^k$ con $1\le j\le2^k-1$. Como $x_0\in(0,1)$ es interior, existe $\varepsilon>0$ con $(x_0-\varepsilon,x_0+\varepsilon)\subset[0,1]$, donde $f=m^{\circ k}$. Por la parte (2), $m^{\circ k}$ tiene pendientes distintas a ambos lados de $x_0$, así que no es afín en ningún entorno de $x_0$, y por lo tanto $f$ tampoco. Por lo anterior, $x_0\in P$.

:::{admonition} Detalle implícito: por qué importa que los quiebres sean interiores
:class: tip
El argumento necesita un intervalo abierto alrededor de $x_0$ dentro de $[0,1]$, que es donde se sabe que $f=m^{\circ k}$, pues fuera de $[0,1]$ no se sabe nada de $f$. Por eso solo se cuentan los quiebres interiores $j/2^k$ con $1\le j\le 2^k-1$, y no los extremos $0$ y $1$.
:::

Como los $2^k-1$ puntos $j/2^k$ son distintos y todos están en $P$, se sigue que

$$
N\ \ge\ |P|\ \ge\ 2^k-1 .
$$

Por la parte (1), la red profunda usa $2k$ neuronas, mientras que por la parte (3) cualquier red de una capa oculta necesita al menos $2^k-1$. La profundidad logra con $O(k)$ neuronas lo que la anchura solo logra con un número exponencial en $k$.
::::

## Refinamiento: la cota exacta es $2^k$

La parte (3) es correcta, pero no es la mejor posible. Se puede demostrar que ninguna red de una capa oculta con $2^k-1$ neuronas sirve, y que $2^k$ sí bastan.

:::{prf:proposition} Ancho mínimo exacto
:label: prop-ancho-exacto
El menor número de neuronas de una red ReLU de una capa oculta que coincide con $m^{\circ k}$ en $[0,1]$ es exactamente $2^k$.
:::

::::{prf:proof}
Para la suficiencia, consideremos la función

$$
g(x)=2^k\operatorname{ReLU}(x)+\sum_{j=1}^{2^k-1}(-1)^j\,2^{k+1}\operatorname{ReLU}\Bigl(x-\frac{j}{2^k}\Bigr),
$$

que usa $1+(2^k-1)=2^k$ neuronas. En $[0,1]$ es continua y afín a trozos, vale $g(0)=0$, tiene pendiente $2^k$ en $I^k_1$ y en cada $j/2^k$ su pendiente cambia en $(-1)^j2^{k+1}$, es decir, alterna $+2^k\to-2^k\to+2^k\to\cdots$. Por la parte (2), $m^{\circ k}$ tiene el mismo valor en $0$ y las mismas pendientes en cada $I^k_j$. Como dos funciones continuas y afines a trozos con el mismo valor inicial y las mismas pendientes coinciden, se tiene $g=m^{\circ k}$ en $[0,1]$.

Para la necesidad, supongamos por contradicción que $N=2^k-1$. Por la cota de la parte (3), $|P|=N=2^k-1$ y $P$ es exactamente el conjunto de quiebres $\{j/2^k\}$, de modo que cada neurona tiene $w_i\ne0$ y un quiebre propio $p_i\in(0,1)$, distinto de los demás. Cada neurona es de uno de dos tipos. Si $w_i>0$, es activa a la derecha, vale $0$ para $x<p_i$ y tiene pendiente $c_iw_i$ para $x>p_i$. Si $w_i<0$, es activa a la izquierda, tiene pendiente $c_iw_i$ para $x<p_i$ y vale $0$ para $x>p_i$. En ambos casos el salto de pendiente de la neurona en $p_i$, derecha menos izquierda, es $\gamma_i=c_i|w_i|$. Como en $p_i$ solo cambia la neurona $i$, $\gamma_i$ es el salto de pendiente de $f=m^{\circ k}$ en $p_i$, que por la parte (2) vale $\pm2^{k+1}$.

Ahora bien, en el primer tramo $(0,\tfrac1{2^k})$ todos los quiebres están a la derecha, así que solo contribuyen las neuronas activas a la izquierda, y la pendiente de $f$ allí es

$$
\sum_{i:\,w_i<0}c_iw_i=-\sum_{i:\,w_i<0}\gamma_i ,
$$

que es un múltiplo entero de $2^{k+1}$, posiblemente $0$. Pero la pendiente de $m^{\circ k}$ en ese tramo es $2^k$, que no es múltiplo de $2^{k+1}$, lo cual es una contradicción. Luego $N\ge2^k$ y, junto con la suficiencia, el mínimo es $2^k$.
::::

Para $k=1$ esto dice que $m$ necesita exactamente $2$ neuronas en una capa, lo cual es evidente, ya que con una sola neurona $f$ es constante a un lado de su quiebre, pero $m$ no tiene pendiente $0$ en ningún tramo de $[0,1]$.

:::{admonition} Verificación numérica
:class: note
Se evaluaron la composición $m^{\circ k}$, aplicando $k$ veces la fórmula con ReLU, y la red de una capa $g$ de la suficiencia en $20\,001$ puntos de $[-0.5,1.5]$ para $k=1,\dots,7$. En $[0,1]$ la diferencia máxima fue $0$, es decir, exacta en aritmética de punto flotante, en todos los casos.
:::

## Cifras concretas

| $k$ | Red profunda: $k$ capas de ancho 2 | Una capa: cota del teorema $2^k-1$ | Una capa: mínimo exacto $2^k$ |
|---|---|---|---|
| 1 | 2 | 1 | 2 |
| 5 | 10 | 31 | 32 |
| 10 | 20 | 1023 | 1024 |
| 20 | 40 | 1 048 575 | 1 048 576 |
