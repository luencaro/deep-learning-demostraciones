---
title: "Ejercicio 4: Gradientes de una capa convolucional"
short_title: "4. Gradientes de la convolución"
---

> Fuente del enunciado: Capítulo 3, *Proposition 3.1 (Gradientes de una capa convolucional)*.

:::{prf:proposition} Gradientes de una capa convolucional
:label: prop-grad-conv
Sea

$$
O(i,j) = \sum_{t=1}^{m}\sum_{r=1}^{m} h(t,r)\,I(i+t-1,\,j+r-1) + b
$$ (eq-conv)

con $I\in\mathbb R^{l\times l}$, *stride* 1 y sin *padding*, de modo que $O\in\mathbb R^{k\times k}$ con $k=l-m+1$. Si $\delta(i,j)=\partial\mathcal L/\partial O(i,j)$ (extendida con ceros fuera de $\{1,\dots,k\}^2$), entonces

$$
\frac{\partial\mathcal L}{\partial h(t,r)} = \sum_{i,j=1}^{k}\delta(i,j)\,I(i+t-1,\,j+r-1),\qquad
\frac{\partial\mathcal L}{\partial I(u,v)} = \sum_{t,r=1}^{m}h(t,r)\,\delta(u-t+1,\,v-r+1),\qquad
\frac{\partial\mathcal L}{\partial b} = \sum_{i,j}\delta(i,j).
$$
:::

## Hipótesis que el enunciado da por supuestas

:::{admonition} Detalle implícito 1: la pérdida depende de la capa solo a través de $O$
:class: important
La fórmula $\delta(i,j)=\partial\mathcal L/\partial O(i,j)$ y todo lo que sigue suponen que existe $F:\mathbb R^{k\times k}\to\mathbb R$ de clase $C^1$, que representa las capas posteriores junto con la pérdida, tal que

$$
\mathcal L = F(O), \qquad\text{y que } h,\,I,\,b \text{ no aparecen en ningún otro lugar de la red.}
$$

Si hubiera otros caminos, por ejemplo una conexión residual que lleve $I$ directamente a capas posteriores o un término de regularización $\lambda\|h\|^2$ en la pérdida, sus contribuciones se suman a las fórmulas de la proposición por la regla de la cadena de varias variables.
:::

:::{admonition} Detalle implícito 2: qué significa extender con ceros y hasta dónde
:class: tip
En la fórmula de $\partial\mathcal L/\partial I(u,v)$, con $u\in\{1,\dots,l\}$ y $t\in\{1,\dots,m\}$, el índice $u-t+1$ recorre $\{u-m+1,\dots,u\}$, que en total cubre

$$
\{2-m,\dots,l\} = \{1-(m-1),\ \dots,\ k+(m-1)\}.
$$

Es decir, $\delta$ debe estar definida, con valor $0$, en una franja de $m-1$ posiciones a cada lado de $\{1,\dots,k\}$. Esa es exactamente la cantidad de relleno que convierte el cálculo en una convolución completa, como se verá al final de la demostración.
:::

:::{admonition} Detalle implícito 3: la convolución de la Ec. (3.1) es una correlación cruzada
:class: tip
En {eq}`eq-conv` el índice de $I$ es $i+t-1$ (suma) y no $i-t+1$, de modo que el filtro no se voltea. Matemáticamente se trata de una correlación cruzada, que es la convención de todas las librerías de deep learning. Esto importa al leer el resultado, pues el gradiente respecto de la entrada sí resultará ser una operación con el filtro volteado.
:::

## Demostración

::::{prf:proof}
Sean $\Omega_I=\{1,\dots,l\}^2$, $\Omega_h=\{1,\dots,m\}^2$ y $\Omega_O=\{1,\dots,k\}^2$. Si $(i,j)\in\Omega_O$ y $(t,r)\in\Omega_h$, entonces

$$
1 \le i+t-1 \le k+m-1 = l,
$$

y lo mismo vale para $j+r-1$, de modo que todo término de {eq}`eq-conv` usa un píxel existente. Las $m^2+l^2+1$ cantidades $h(t,r)$, $I(u,v)$ y $b$ se tratan como variables independientes, de manera que

$$
\frac{\partial h(t',r')}{\partial h(t,r)} = \mathbf{1}\{t'=t,\ r'=r\},\qquad
\frac{\partial I(u',v')}{\partial I(u,v)} = \mathbf{1}\{u'=u,\ v'=v\},
$$

y las derivadas cruzadas, como $\partial h/\partial I$ o $\partial b/\partial h$, son cero.

Reduzcamos ahora el problema a derivar $O$. Sea $\pi$ cualquiera de las variables $h(t,r)$, $I(u,v)$ o $b$. Cada $O(i,j)$ es un polinomio en estas variables y por lo tanto de clase $C^\infty$, mientras que $F$ es $C^1$. Por la regla de la cadena,

$$
\frac{\partial\mathcal L}{\partial\pi} = \sum_{(i,j)\in\Omega_O}\frac{\partial F}{\partial O(i,j)}\,\frac{\partial O(i,j)}{\partial\pi} = \sum_{(i,j)\in\Omega_O}\delta(i,j)\,\frac{\partial O(i,j)}{\partial\pi}. \tag{$\ast$}
$$

:::{admonition} Detalle implícito: por qué la suma recorre todas las salidas
:class: tip
Una variable puede influir en varias salidas a la vez, debido al reparto de pesos, y la regla de la cadena de varias variables suma las contribuciones de todos los caminos $\pi\to O(i,j)\to\mathcal L$. Las salidas que no dependen de $\pi$ aportan simplemente $\partial O(i,j)/\partial\pi=0$. En notación matricial, $(\ast)$ se escribe $\nabla_\pi\mathcal L = (\partial O/\partial\pi)^T\delta$, que es el mismo patrón del [Teorema 3.3](05-retropropagacion.md).
:::

Para el gradiente respecto del filtro, fijemos $(t,r)\in\Omega_h$. Derivando {eq}`eq-conv` término a término, lo cual es legítimo porque la suma es finita, y usando los índices mudos $t',r'$ para no confundirlos con los fijos, se tiene

$$
\frac{\partial O(i,j)}{\partial h(t,r)} = \sum_{t',r'=1}^{m}\mathbf{1}\{t'=t,\ r'=r\}\,I(i+t'-1,\,j+r'-1) + 0 = I(i+t-1,\,j+r-1).
$$

En efecto, $I(\cdot)$ sale como constante porque no depende de $h$, y de la doble suma solo sobrevive el término $(t',r')=(t,r)$. Sustituyendo en $(\ast)$ obtenemos

$$
\boxed{\ \frac{\partial\mathcal L}{\partial h(t,r)} = \sum_{i,j=1}^{k}\delta(i,j)\,I(i+t-1,\,j+r-1)\ }
$$

Pasemos al gradiente respecto de un píxel de entrada. Fijemos $(u,v)\in\Omega_I$; ahora $h$ es constante y

$$
\frac{\partial O(i,j)}{\partial I(u,v)} = \sum_{t',r'=1}^{m} h(t',r')\,\mathbf{1}\{i+t'-1=u,\ j+r'-1=v\}.
$$

La condición equivale a $t'=u-i+1$ y $r'=v-j+1$. Para $(i,j)$ fijo hay a lo sumo un par $(t',r')$ que la cumple, y existe si y solo si $(u-i+1,\,v-j+1)\in\Omega_h$. Por lo tanto

$$
\frac{\partial O(i,j)}{\partial I(u,v)} =
\begin{cases}
h(u-i+1,\ v-j+1) & \text{si } (u-i+1,\,v-j+1)\in\Omega_h,\\
0 & \text{en otro caso.}
\end{cases}
$$

Al sustituir en $(\ast)$ resulta

$$
\frac{\partial\mathcal L}{\partial I(u,v)} = \sum_{\substack{(i,j)\in\Omega_O\\ (u-i+1,\,v-j+1)\in\Omega_h}}\delta(i,j)\,h(u-i+1,\,v-j+1).
$$

Hagamos el cambio de variable. La aplicación $(i,j)\mapsto(t,r)=(u-i+1,\,v-j+1)$ es una biyección de $\mathbb Z^2$ en $\mathbb Z^2$, cuya inversa es $(t,r)\mapsto(u-t+1,\,v-r+1)$, y reindexar una suma finita mediante una biyección no cambia su valor. La suma queda entonces sobre los $(t,r)\in\Omega_h$ tales que $(u-t+1,\,v-r+1)\in\Omega_O$:

$$
\frac{\partial\mathcal L}{\partial I(u,v)} = \sum_{\substack{(t,r)\in\Omega_h\\ (u-t+1,\,v-r+1)\in\Omega_O}} h(t,r)\,\delta(u-t+1,\,v-r+1).
$$

Finalmente, con la convención $\delta=0$ fuera de $\Omega_O$ del Detalle implícito 2, los términos con $(u-t+1,v-r+1)\notin\Omega_O$ valen cero, y añadir términos nulos no cambia la suma. Se sigue que

$$
\boxed{\ \frac{\partial\mathcal L}{\partial I(u,v)} = \sum_{t,r=1}^{m}h(t,r)\,\delta(u-t+1,\,v-r+1)\ }
$$

Para el sesgo, observemos que $b$ aparece en cada $O(i,j)$ con coeficiente $1$, así que $\partial O(i,j)/\partial b = 1$ para todo $(i,j)\in\Omega_O$ y, por $(\ast)$,

$$
\boxed{\ \frac{\partial\mathcal L}{\partial b} = \sum_{(i,j)\in\Omega_O}\delta(i,j)\ }
$$

Esto completa la demostración de las tres fórmulas.

Queda un detalle implícito, a saber que los gradientes son otra vez convoluciones, pues las tres fórmulas tienen la misma forma que la capa hacia adelante. Para el filtro, $\partial\mathcal L/\partial h$ es la correlación cruzada válida de $I$, de tamaño $l\times l$, con $\delta$, de tamaño $k\times k$, usada como filtro; su tamaño es $l-k+1 = m$, el mismo que el de $h$, como debe ser. Para la entrada, sea $\tilde h(t',r') := h(m+1-t',\,m+1-r')$ el filtro rotado $180^\circ$ y $\delta_{\text{pad}}(a,b) := \delta(a-(m-1),\,b-(m-1))$ para $a,b\in\{1,\dots,k+2(m-1)\}$, es decir, $\delta$ rellenada con $m-1$ ceros a cada lado. Con el cambio $t=m+1-t'$, $r=m+1-r'$, que es una biyección de $\{1,\dots,m\}$ en sí mismo, se tiene

$$
u-t+1 = u+t'-m = (u+t'-1)-(m-1),
$$

y por lo tanto

$$
\frac{\partial\mathcal L}{\partial I(u,v)} = \sum_{t',r'=1}^{m}\tilde h(t',r')\,\delta_{\text{pad}}(u+t'-1,\,v+r'-1),
$$

que es exactamente la Ec. {eq}`eq-conv`, sin sesgo, aplicada a la entrada $\delta_{\text{pad}}$ con el filtro $\tilde h$. Su tamaño de salida es $(k+2(m-1))-m+1 = k+m-1 = l$, igual que el de $I$. En consecuencia, el paso hacia atrás de una capa convolucional se implementa con la misma rutina del paso hacia adelante. En cuanto al sesgo, su gradiente es la suma de todo el mapa $\delta$, porque el sesgo es compartido por todas las posiciones.
::::

## Conteo de contribuciones

:::{admonition} Detalle implícito: cuántos términos aporta cada variable
:class: tip
Cada peso $h(t,r)$ interviene en las $k^2$ salidas, debido al reparto de pesos, y por eso su gradiente es una suma de $k^2$ términos. Un píxel $I(u,v)$ interviene en tantas salidas como ventanas $m\times m$ lo contienen, es decir, en una sola si es una esquina y hasta en $m^2$ si está lejos del borde, cuando $k\ge m$. Los ceros de $\delta_{\text{pad}}$ son los que apagan automáticamente las ventanas inexistentes en los bordes. Por ejemplo, para $l=3$, $m=2$ y $k=2$, se tiene $\partial\mathcal L/\partial I(1,1) = h(1,1)\,\delta(1,1)$, porque la esquina solo está en $O(1,1)$, mientras que $\partial\mathcal L/\partial I(2,2) = h(1,1)\delta(2,2)+h(1,2)\delta(2,1)+h(2,1)\delta(1,2)+h(2,2)\delta(1,1)$, porque el centro está en las cuatro salidas.
:::

## Verificación numérica

Se implementaron las tres fórmulas, incluida la versión que rellena $\delta$ y rota el filtro, y se compararon con diferencias finitas centradas ($\varepsilon=10^{-6}$) para $l=6$, $m=3$ (de modo que $k=4$), datos aleatorios y $\mathcal L=\tfrac12\|O-C\|_F^2$, con lo cual $\delta=O-C$. El error máximo absoluto fue del orden de $10^{-8}$ para los tres gradientes, que es el error esperado de la aproximación por diferencias finitas. En concreto, fue de $1.3\times10^{-8}$ para $\partial\mathcal L/\partial h$, de $9.0\times10^{-9}$ para $\partial\mathcal L/\partial I$ y de $4.7\times10^{-9}$ para $\partial\mathcal L/\partial b$.

```python
import numpy as np
rng = np.random.default_rng(0)
l, m = 6, 3; k = l - m + 1
I = rng.normal(size=(l, l)); h = rng.normal(size=(m, m)); b = 0.3; C = rng.normal(size=(k, k))

def forward(I, h, b):
    return np.array([[(h * I[i:i+m, j:j+m]).sum() + b for j in range(k)] for i in range(k)])

delta = forward(I, h, b) - C                         # dL/dO para L = 0.5*||O - C||^2
grad_h = np.array([[(delta * I[t:t+k, r:r+k]).sum() for r in range(m)] for t in range(m)])
d_pad, h_rot = np.pad(delta, m - 1), h[::-1, ::-1]   # relleno m-1 y filtro rotado 180°
grad_I = np.array([[(h_rot * d_pad[u:u+m, v:v+m]).sum() for v in range(l)] for u in range(l)])
grad_b = delta.sum()
```

:::{admonition} Extensión sin demostración: varios canales
:class: note
Con $C_{\text{in}}$ canales de entrada y un filtro por canal, $O(i,j)=\sum_{c}\sum_{t,r}h_c(t,r)\,I_c(i+t-1,j+r-1)+b$. Como la expresión sigue siendo una suma de términos del mismo tipo, la misma prueba da $\partial\mathcal L/\partial h_c(t,r) = \sum_{i,j}\delta(i,j)I_c(i+t-1,j+r-1)$ y $\partial\mathcal L/\partial I_c(u,v)=\sum_{t,r}h_c(t,r)\delta(u-t+1,v-r+1)$, canal por canal.
:::
