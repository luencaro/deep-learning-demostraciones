---
title: "Ejercicio 6: Campo receptivo de capas convolucionales apiladas"
short_title: "6. Campo receptivo"
---

> Fuente del enunciado: Capítulo 3, *Lemma 3.1 (Campo receptivo)*.

:::{prf:lemma} Campo receptivo
:label: lem-campo-receptivo
Consideremos $L$ capas convolucionales sucesivas con filtros de lado $m_1,\dots,m_L$ y *strides* $s_1,\dots,s_L$. El lado del campo receptivo (en la entrada) de una unidad de la capa $L$ es

$$
r_L = 1+\sum_{k=1}^{L}(m_k-1)\prod_{j=1}^{k-1}s_j .
$$
:::

La prueba del texto consta de tres líneas, según las cuales una unidad combina $m_k$ unidades contiguas que abarcan $(m_k-1)J_{k-1}$ píxeles adicionales. A continuación se hace rigurosa, precisando qué es el lado del campo receptivo y probando por inducción dónde empieza y dónde termina el campo de cada unidad.

## Precisando el enunciado

:::{admonition} Detalle implícito 1: reducción a una dimensión
:class: tip
Con filtros cuadrados $m_k\times m_k$ y el mismo stride en ambas direcciones, la convolución actúa por separado en filas y columnas. En efecto, la unidad $(i,j)$ depende de los píxeles $(u,v)$ con $u$ en el conjunto que determina la fila $i$ y $v$ en el que determina la columna $j$. El campo receptivo es entonces un producto cartesiano y basta estudiar una dimensión, pues el campo bidimensional es un cuadrado de lado $r_L$.
:::

:::{admonition} Detalle implícito 2: qué hace exactamente una capa
:class: tip
Indexando desde $1$ y sin padding, la unidad $i$ de la capa $k$ calcula una función de las unidades

$$
(i-1)s_k+1,\ (i-1)s_k+2,\ \dots,\ (i-1)s_k+m_k
$$

de la capa $k-1$. Es decir, la ventana empieza en $(i-1)s_k+1$, porque se desplaza $s_k$ por unidad, y tiene $m_k$ elementos. La capa $0$ es la entrada, formada por los píxeles. Una capa de *pooling* con ventana $m$ y stride $s$ tiene la misma estructura, de modo que el lema se aplica también a ellas.
:::

:::{admonition} Detalle implícito 3: el lado es la extensión y no el número de píxeles
:class: important
Sea $R_k(i)\subset\mathbb Z$ el conjunto de píxeles de entrada de los que depende la unidad $i$ de la capa $k$. El lado del campo receptivo es su extensión $\max R_k(i)-\min R_k(i)+1$. Si algún stride supera al tamaño del filtro, $R_k(i)$ puede tener huecos. Por ejemplo, con $m_1=1$, $s_1=2$ y $m_2=2$, la unidad $1$ de la capa $2$ ve los píxeles $\{1,3\}$, cuya extensión es $3 = 1+0\cdot1+1\cdot2 = r_2$, aunque solo son $2$ píxeles. La fórmula da la extensión. El campo es un intervalo sin huecos cuando $J_{k-1}\le r_{k-1}$ en cada capa, es decir, cuando los campos de unidades vecinas se tocan o se solapan, lo que se cumple en las arquitecturas habituales, donde $s_k\le m_k$.
:::

## Demostración

Definimos el salto (*jump*) acumulado y la recursión del campo:

$$
J_0=1,\quad J_k=\prod_{j=1}^{k}s_j=s_k\,J_{k-1};\qquad r_0=1,\quad r_k=r_{k-1}+(m_k-1)\,J_{k-1}.
$$

:::{prf:lemma} Afirmación auxiliar
:label: lem-aux-rf
Para todo $k\ge 0$ y toda unidad $i\ge1$ de la capa $k$,

$$
\min R_k(i)=(i-1)J_k+1,\qquad \max R_k(i)=(i-1)J_k+r_k .
$$
:::

::::{prf:proof}
Procedemos por inducción en $k$. Para el caso base $k=0$, la unidad $i$ de la capa $0$ es el píxel $i$, así que $R_0(i)=\{i\}$ y $\min=\max=i=(i-1)\cdot1+1=(i-1)J_0+r_0$.

Para el paso inductivo, supongamos la afirmación cierta para $k-1$. Por el Detalle implícito 2, la unidad $i$ de la capa $k$ depende de las unidades $q\in Q:=\{(i-1)s_k+1,\dots,(i-1)s_k+m_k\}$ de la capa $k-1$, y por lo tanto

$$
R_k(i)=\bigcup_{q\in Q}R_{k-1}(q).
$$

:::{admonition} Detalle implícito: por qué el mínimo y el máximo se alcanzan en los extremos de la ventana
:class: tip
Por hipótesis de inducción, $\min R_{k-1}(q)=(q-1)J_{k-1}+1$ y $\max R_{k-1}(q)=(q-1)J_{k-1}+r_{k-1}$ son crecientes en $q$, pues $J_{k-1}\ge1>0$. Por lo tanto, el mínimo de la unión es el mínimo del primer conjunto, que corresponde al $q$ más pequeño, y el máximo de la unión es el máximo del último, que corresponde al $q$ más grande.
:::

Para el mínimo, tomando $q=(i-1)s_k+1$,

$$
\min R_k(i)=\bigl((i-1)s_k\bigr)J_{k-1}+1=(i-1)\,s_kJ_{k-1}+1=(i-1)J_k+1 .
$$

Para el máximo, tomando $q=(i-1)s_k+m_k$,

$$
\max R_k(i)=\bigl((i-1)s_k+m_k-1\bigr)J_{k-1}+r_{k-1}=(i-1)J_k+\underbrace{(m_k-1)J_{k-1}+r_{k-1}}_{=\,r_k}=(i-1)J_k+r_k .
$$

Esto completa la inducción.
::::

Para concluir el lema, observemos que por la afirmación auxiliar el lado del campo receptivo de cualquier unidad de la capa $L$ es

$$
\max R_L(i)-\min R_L(i)+1=r_L ,
$$

independiente de $i$. Desenrollando la recursión mediante la suma telescópica $r_L=r_0+\sum_{k=1}^L(r_k-r_{k-1})$ se obtiene

$$
r_L=1+\sum_{k=1}^{L}(m_k-1)J_{k-1}=1+\sum_{k=1}^{L}(m_k-1)\prod_{j=1}^{k-1}s_j ,
$$

con la convención de que el producto vacío, correspondiente a $k=1$, vale $1$. $\blacksquare$

## Observaciones que se desprenden de la prueba

:::{admonition} Detalle implícito: interpretación de $J_k$
:class: tip
De la afirmación auxiliar se sigue que $\min R_k(i+1)-\min R_k(i)=J_k$, es decir, $J_k$ es la distancia, en píxeles de entrada, entre los campos de dos unidades vecinas de la capa $k$. Esto justifica la frase del texto sobre la separación entre dos unidades contiguas.
:::

:::{admonition} Detalle implícito: el stride de la última capa no aparece
:class: tip
En la fórmula solo intervienen $s_1,\dots,s_{L-1}$. El stride $s_L$ determina cuán separadas están entre sí las unidades de la capa $L$, a saber $J_L$, pero no cuánto ve una de ellas. En cambio, un stride en una capa temprana multiplica la contribución de todas las capas posteriores, y por eso el *downsampling* (pooling, stride 2) hace crecer el campo receptivo tan rápido.
:::

:::{admonition} Detalle implícito: padding y dilatación
:class: tip
El *padding* solo desplaza los índices, al agregar píxeles ficticios en el borde, así que no cambia $r_L$; lo que cambia es que parte del campo de las unidades del borde cae sobre ceros de relleno. Por otra parte, con una convolución dilatada de factor $d_k$, la ventana abarca $d_k(m_k-1)+1$ unidades con huecos, y la misma prueba da la fórmula con $m_k-1$ sustituido por $d_k(m_k-1)$.
:::

## Comprobaciones numéricas

Con stride 1 y filtros $3\times3$ todos los productos valen $1$ y $r_L=1+\sum_{k=1}^L 2=2L+1$. Por lo tanto, tres capas $3\times3$ ven una región $7\times7$, la misma que una sola capa $7\times7$, con $27C^2$ parámetros en lugar de $49C^2$, para $C$ canales de entrada y salida, como señala el texto.

Para la parte convolucional de VGG-16 se aplica la recursión capa por capa, con convoluciones $3\times3$ de stride 1 y *max-pooling* $2\times2$ de stride 2:

| Capa | $m_k$ | $s_k$ | $J_{k-1}$ | $r_k$ |
|---|---|---|---|---|
| conv1_1, conv1_2 | 3, 3 | 1, 1 | 1, 1 | 3, 5 |
| pool1 | 2 | 2 | 1 | 6 |
| conv2_1, conv2_2 | 3, 3 | 1, 1 | 2, 2 | 10, 14 |
| pool2 | 2 | 2 | 2 | 16 |
| conv3_1 … conv3_3 | 3 | 1 | 4 | 24, 32, 40 |
| pool3 | 2 | 2 | 4 | 44 |
| conv4_1 … conv4_3 | 3 | 1 | 8 | 60, 76, 92 |
| pool4 | 2 | 2 | 8 | 100 |
| conv5_1 … conv5_3 | 3 | 1 | 16 | 132, 164, 196 |
| pool5 | 2 | 2 | 16 | 212 |

Así, cada unidad del volumen final $7\times7\times512$ ve una región de $212\times212$ píxeles de la imagen de $224\times224$.

Además, se calculó $R_L(i)$ por fuerza bruta, propagando hacia atrás los conjuntos de índices según el Detalle implícito 2, para 2000 configuraciones aleatorias con $1\le L\le 6$, $1\le m_k\le5$ y $1\le s_k\le 4$. En todos los casos la extensión obtenida coincidió con $r_L$, incluidos los casos con huecos ($s_k>m_k$).

```python
def campo_fuerza_bruta(ms, ss, i=1):
    R = {i}                                    # unidad i de la última capa
    for m, s in reversed(list(zip(ms, ss))):   # bajar capa por capa
        R = {(q - 1) * s + 1 + t for q in R for t in range(m)}
    return max(R) - min(R) + 1

def campo_formula(ms, ss):
    r, J = 1, 1
    for m, s in zip(ms, ss):
        r += (m - 1) * J
        J *= s
    return r
```
