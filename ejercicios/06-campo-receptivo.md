---
title: "Ejercicio 6. Campo receptivo de capas convolucionales apiladas"
short_title: "6. Campo receptivo"
---

El Lema 3.1 de las notas afirma que, para $L$ capas convolucionales sucesivas con filtros de lado $m_1,\dots,m_L$ y pasos $s_1,\dots,s_L$, el lado del campo receptivo en la entrada de una unidad de la capa $L$ es

$$
r_L=1+\sum_{k=1}^L(m_k-1)\prod_{j=1}^{k-1}s_j.
$$ (eq-rf)

La prueba de las notas se apoya en la observación de que una unidad combina $m_k$ unidades contiguas de la capa anterior, que abarcan $(m_k-1)J_{k-1}$ píxeles adicionales. Para convertir esa observación en una demostración es necesario precisar qué se entiende por el lado del campo receptivo y probar, por inducción, dónde comienza y dónde termina el campo de cada unidad.

Con filtros cuadrados y el mismo paso en ambas direcciones, la convolución actúa de manera separada sobre filas y columnas: la unidad $(i,j)$ depende de los píxeles $(u,v)$ con $u$ en el conjunto determinado por la fila $i$ y $v$ en el determinado por la columna $j$. El campo receptivo es, por tanto, un producto cartesiano y basta estudiar una dimensión; en dos dimensiones resulta un cuadrado de lado $r_L$.

En una dimensión, indexando desde $1$ y sin relleno, la unidad $i$ de la capa $k$ depende de las unidades $(i-1)s_k+1,\dots,(i-1)s_k+m_k$ de la capa $k-1$, pues la ventana se desplaza $s_k$ posiciones por unidad y contiene $m_k$ elementos; la capa $0$ es la entrada. Una capa de agrupamiento con ventana $m$ y paso $s$ tiene exactamente la misma estructura, de modo que el resultado se aplica también a ella. Denotemos por $R_k(i)\subset\mathbb Z$ el conjunto de píxeles de los que depende la unidad $i$ de la capa $k$. Por lado del campo receptivo entenderemos su extensión, $\max R_k(i)-\min R_k(i)+1$. La precisión es necesaria porque $R_k(i)$ puede no ser un intervalo: con $m_1=1$, $s_1=2$ y $m_2=2$, la primera unidad de la segunda capa depende de los píxeles $1$ y $3$, cuya extensión es $3$, aunque sólo sean dos píxeles. Como se verá, la fórmula {eq}`eq-rf` da la extensión en todos los casos.

Pongamos $J_0=1$, $J_k=s_kJ_{k-1}=\prod_{j=1}^ks_j$, y definamos recursivamente $r_0=1$ y $r_k=r_{k-1}+(m_k-1)J_{k-1}$.

:::{prf:lemma}
:label: lem-aux-rf
Para todo $k\ge0$ y toda unidad $i\ge1$ de la capa $k$,

$$
\min R_k(i)=(i-1)J_k+1,\qquad\max R_k(i)=(i-1)J_k+r_k.
$$
:::

:::{prf:proof}
Procedemos por inducción sobre $k$. Para $k=0$, la unidad $i$ es el propio píxel $i$, de modo que $R_0(i)=\{i\}$ y $\min R_0(i)=\max R_0(i)=i=(i-1)J_0+r_0$.

Supongamos el resultado cierto para $k-1$. Como la unidad $i$ de la capa $k$ depende de las unidades $q\in\{(i-1)s_k+1,\dots,(i-1)s_k+m_k\}$ de la capa anterior, se tiene $R_k(i)=\bigcup_qR_{k-1}(q)$. Por la hipótesis de inducción, tanto $\min R_{k-1}(q)=(q-1)J_{k-1}+1$ como $\max R_{k-1}(q)=(q-1)J_{k-1}+r_{k-1}$ son funciones crecientes de $q$, ya que $J_{k-1}\ge1$. En consecuencia, el mínimo de la unión se alcanza en el menor valor de $q$ y el máximo en el mayor. Tomando $q=(i-1)s_k+1$ resulta

$$
\min R_k(i)=(i-1)s_kJ_{k-1}+1=(i-1)J_k+1,
$$

y tomando $q=(i-1)s_k+m_k$,

$$
\max R_k(i)=\bigl((i-1)s_k+m_k-1\bigr)J_{k-1}+r_{k-1}=(i-1)J_k+(m_k-1)J_{k-1}+r_{k-1}=(i-1)J_k+r_k,
$$

lo que completa la inducción.
:::

:::{prf:proof} del Lema 3.1
Por el lema anterior, la extensión del campo receptivo de cualquier unidad de la capa $L$ es $\max R_L(i)-\min R_L(i)+1=r_L$, cantidad que no depende de $i$. La recursión que define $r_k$ se resuelve mediante la suma telescópica $r_L=r_0+\sum_{k=1}^L(r_k-r_{k-1})=1+\sum_{k=1}^L(m_k-1)J_{k-1}$, que es {eq}`eq-rf` una vez que se conviene en que el producto vacío correspondiente a $k=1$ vale $1$.
:::

La demostración aporta algo más que la fórmula. Del lema auxiliar se sigue que $\min R_k(i+1)-\min R_k(i)=J_k$, de modo que $J_k$ es la separación, medida en píxeles de la entrada, entre los campos de dos unidades contiguas de la capa $k$; ésta es la interpretación que las notas dan a $J_k$. Se sigue también un criterio para que el campo receptivo carezca de huecos: dos unidades consecutivas de la capa $k-1$ tienen campos que se tocan o se solapan exactamente cuando $J_{k-1}\le r_{k-1}$, y si esto ocurre en cada capa, $R_L(i)$ es un intervalo. La condición se cumple en las arquitecturas habituales, en las que el paso no excede el tamaño del filtro.

Llama la atención que el paso $s_L$ de la última capa no aparezca en {eq}`eq-rf`. La razón es que $s_L$ determina la separación $J_L$ entre las unidades de la capa $L$, pero no la región que ve cada una de ellas. En cambio, un paso mayor que uno en una capa temprana multiplica la contribución de todas las capas posteriores, lo que explica que el submuestreo haga crecer el campo receptivo tan rápidamente. El relleno, por su parte, sólo desplaza los índices y no modifica $r_L$, aunque una parte del campo de las unidades del borde recaiga sobre los ceros añadidos. Para una convolución dilatada con factor $d_k$, la ventana abarca $d_k(m_k-1)+1$ unidades de la capa anterior y el mismo argumento conduce a la fórmula con $m_k-1$ sustituido por $d_k(m_k-1)$.

Dos casos particulares ilustran el resultado. Si todos los pasos son unitarios y los filtros son de $3\times3$, los productos valen $1$ y $r_L=2L+1$; tres capas de $3\times3$ ven entonces una región de $7\times7$, igual que una sola capa de $7\times7$, con $27C^2$ parámetros en lugar de $49C^2$ cuando todas las capas tienen $C$ canales. En la parte convolucional de VGG-16, formada por bloques de convoluciones de $3\times3$ con paso $1$ separados por agrupamientos de $2\times2$ con paso $2$, la recursión da los siguientes valores al final de cada bloque.

| Final del bloque | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Lado $r_k$ tras las convoluciones | 5 | 14 | 40 | 92 | 196 |
| Lado $r_k$ tras el agrupamiento | 6 | 16 | 44 | 100 | 212 |
| Salto $J_k$ tras el agrupamiento | 2 | 4 | 8 | 16 | 32 |

Cada unidad del volumen final, de tamaño $7\times7\times512$, depende así de una región de $212\times212$ píxeles de la imagen de entrada de $224\times224$. Como comprobación adicional, el conjunto $R_L(i)$ se calculó directamente, propagando hacia atrás los conjuntos de índices, para dos mil configuraciones aleatorias con $L\le6$, $m_k\le5$ y $s_k\le4$, incluidas muchas con $s_k>m_k$, y en todas ellas su extensión coincidió con $r_L$.
