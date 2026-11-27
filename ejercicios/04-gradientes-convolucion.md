---
title: "Ejercicio 4. Gradientes de una capa convolucional"
short_title: "4. Gradientes de la convolución"
---

Consideremos una capa convolucional con entrada $I\in\mathbb R^{l\times l}$, filtro $h\in\mathbb R^{m\times m}$, sesgo $b\in\mathbb R$, paso unitario y sin relleno, cuya salida $O\in\mathbb R^{k\times k}$, con $k=l-m+1$, está dada por

$$
O(i,j)=\sum_{t=1}^m\sum_{r=1}^m h(t,r)\,I(i+t-1,\,j+r-1)+b.
$$ (eq-conv)

Observemos que en {eq}`eq-conv` el índice de la entrada es $i+t-1$ y no $i-t+1$; el filtro no se invierte, de modo que la operación es, en sentido estricto, una correlación cruzada. Ésta es la convención de las bibliotecas de aprendizaje profundo, y la distinción tendrá importancia al interpretar el gradiente respecto de la entrada, que resultará ser una operación con el filtro invertido.

Para que tenga sentido hablar de $\partial\mathcal L/\partial O(i,j)$ es necesario precisar cómo depende la pérdida de la capa. Supondremos que existe una función $F:\mathbb R^{k\times k}\to\mathbb R$ de clase $C^1$, que representa las capas posteriores y la pérdida, tal que $\mathcal L=F(O)$, y que $h$, $I$ y $b$ no intervienen en ninguna otra parte de la red. Si existieran otros caminos, por ejemplo una conexión residual que lleve $I$ a capas posteriores o un término de regularización $\lambda\|h\|^2$, sus contribuciones se sumarían a las fórmulas que siguen, en virtud de la regla de la cadena en varias variables. Pondremos $\delta(i,j)=\partial F/\partial O(i,j)$ para $(i,j)\in\{1,\dots,k\}^2$ y $\delta(i,j)=0$ para cualquier otro par de enteros.

:::{prf:proposition}
:label: prop-grad-conv
Con las hipótesis anteriores,

$$
\frac{\partial\mathcal L}{\partial h(t,r)}=\sum_{i,j=1}^k\delta(i,j)\,I(i+t-1,\,j+r-1),\qquad
\frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{t,r=1}^m h(t,r)\,\delta(u-t+1,\,v-r+1),\qquad
\frac{\partial\mathcal L}{\partial b}=\sum_{i,j=1}^k\delta(i,j).
$$
:::

:::{prf:proof}
Escribamos $\Omega_I=\{1,\dots,l\}^2$, $\Omega_h=\{1,\dots,m\}^2$ y $\Omega_O=\{1,\dots,k\}^2$. En primer lugar, {eq}`eq-conv` está bien definida: si $(i,j)\in\Omega_O$ y $(t,r)\in\Omega_h$, entonces $1\le i+t-1\le k+m-1=l$, y lo mismo vale para $j+r-1$, de modo que cada término utiliza un píxel existente. Las $m^2+l^2+1$ cantidades $h(t,r)$, $I(u,v)$ y $b$ son variables independientes, y cada $O(i,j)$ es un polinomio en ellas.

Sea $\pi$ una cualquiera de estas variables. Como $F$ es de clase $C^1$ y cada $O(i,j)$ es diferenciable, la regla de la cadena da

$$
\frac{\partial\mathcal L}{\partial\pi}=\sum_{(i,j)\in\Omega_O}\frac{\partial F}{\partial O(i,j)}\,\frac{\partial O(i,j)}{\partial\pi}=\sum_{(i,j)\in\Omega_O}\delta(i,j)\,\frac{\partial O(i,j)}{\partial\pi}.
$$ (eq-cadena)

La suma recorre todas las salidas porque una misma variable puede influir en muchas de ellas, como ocurre con los pesos compartidos del filtro; las salidas que no dependen de $\pi$ contribuyen con una derivada nula. Todo se reduce, entonces, a derivar {eq}`eq-conv`.

Fijemos $(t,r)\in\Omega_h$. Para no confundir los índices fijos con los de la suma, escribamos {eq}`eq-conv` con índices mudos $t',r'$. Como $\partial h(t',r')/\partial h(t,r)$ vale $1$ si $(t',r')=(t,r)$ y $0$ en otro caso, y la entrada no depende del filtro, sólo sobrevive un término de la doble suma:

$$
\frac{\partial O(i,j)}{\partial h(t,r)}=I(i+t-1,\,j+r-1).
$$

Sustituyendo en {eq}`eq-cadena` se obtiene la primera fórmula.

Fijemos ahora $(u,v)\in\Omega_I$. En este caso el filtro es constante y

$$
\frac{\partial O(i,j)}{\partial I(u,v)}=\sum_{(t',r')\in\Omega_h}h(t',r')\,\mathbf 1\{i+t'-1=u,\ j+r'-1=v\}.
$$

La condición del indicador equivale a $t'=u-i+1$ y $r'=v-j+1$; para cada $(i,j)$ hay a lo sumo un par que la satisface, y existe si y sólo si $(u-i+1,v-j+1)\in\Omega_h$. Por lo tanto $\partial O(i,j)/\partial I(u,v)$ es igual a $h(u-i+1,v-j+1)$ cuando este par pertenece a $\Omega_h$, y es nula en caso contrario. Llevando esto a {eq}`eq-cadena`,

$$
\frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{\substack{(i,j)\in\Omega_O\\(u-i+1,\,v-j+1)\in\Omega_h}}\delta(i,j)\,h(u-i+1,\,v-j+1).
$$

La aplicación $(i,j)\mapsto(t,r)=(u-i+1,v-j+1)$ es una biyección de $\mathbb Z^2$ en sí mismo, con inversa $(t,r)\mapsto(u-t+1,v-r+1)$, y reindexar una suma finita mediante una biyección no altera su valor. La suma anterior es, pues, la suma de $h(t,r)\,\delta(u-t+1,v-r+1)$ sobre los $(t,r)\in\Omega_h$ tales que $(u-t+1,v-r+1)\in\Omega_O$. Finalmente, como $\delta$ se anula fuera de $\Omega_O$, los términos excluidos por esta última condición son nulos y pueden añadirse sin cambiar la suma, lo que da la segunda fórmula sumando sobre todo $\Omega_h$.

Por último, $b$ aparece en cada $O(i,j)$ con coeficiente $1$, así que $\partial O(i,j)/\partial b=1$ para todo $(i,j)\in\Omega_O$, y {eq}`eq-cadena` da la tercera fórmula.
:::

En la fórmula del gradiente respecto de la entrada, el índice $u-t+1$ recorre $\{u-m+1,\dots,u\}$ cuando $t$ varía en $\{1,\dots,m\}$, y al variar también $u$ en $\{1,\dots,l\}$ recorre el conjunto $\{2-m,\dots,l\}=\{1-(m-1),\dots,k+(m-1)\}$. La extensión de $\delta$ por ceros debe abarcar, por tanto, exactamente $m-1$ posiciones a cada lado de $\{1,\dots,k\}$, que es el relleno de la llamada convolución completa. Esta observación permite reconocer en las tres fórmulas la misma operación de la capa hacia adelante.

En efecto, el gradiente respecto del filtro es la correlación cruzada válida de $I$, de tamaño $l\times l$, con $\delta$, de tamaño $k\times k$, en el papel de filtro; su tamaño es $l-k+1=m$, el mismo que el de $h$. Para el gradiente respecto de la entrada, sean $\tilde h(t',r')=h(m+1-t',m+1-r')$ el filtro rotado $180^\circ$ y $\delta_{\mathrm{pad}}(a,c)=\delta(a-(m-1),c-(m-1))$ para $a,c\in\{1,\dots,k+2(m-1)\}$. El cambio de variable $t=m+1-t'$, que es una biyección de $\{1,\dots,m\}$ en sí mismo, transforma $u-t+1$ en $(u+t'-1)-(m-1)$, y lo mismo ocurre en la segunda coordenada, de modo que

$$
\frac{\partial\mathcal L}{\partial I(u,v)}=\sum_{t',r'=1}^m\tilde h(t',r')\,\delta_{\mathrm{pad}}(u+t'-1,\,v+r'-1).
$$

Ésta es exactamente la operación {eq}`eq-conv`, sin sesgo, aplicada a la entrada $\delta_{\mathrm{pad}}$ con el filtro $\tilde h$, y su tamaño de salida es $(k+2(m-1))-m+1=l$, el de $I$. En la práctica, esto significa que el paso hacia atrás de una capa convolucional se implementa con la misma rutina que el paso hacia adelante. El gradiente respecto del sesgo, a su vez, es la suma de todo el mapa $\delta$, reflejo de que el sesgo es compartido por todas las posiciones.

Las fórmulas también son coherentes con el número de salidas en que interviene cada variable. Cada peso $h(t,r)$ participa en las $k^2$ salidas, mientras que un píxel $I(u,v)$ participa en tantas salidas como ventanas de tamaño $m\times m$ lo contienen: una sola si está en una esquina y hasta $m^2$ si está alejado del borde. Los ceros de $\delta_{\mathrm{pad}}$ son precisamente los que anulan las ventanas inexistentes. Por ejemplo, con $l=3$ y $m=2$ se tiene $\partial\mathcal L/\partial I(1,1)=h(1,1)\delta(1,1)$, mientras que para el píxel central $\partial\mathcal L/\partial I(2,2)=h(1,1)\delta(2,2)+h(1,2)\delta(2,1)+h(2,1)\delta(1,2)+h(2,2)\delta(1,1)$.

Las tres fórmulas, incluida la versión con $\delta_{\mathrm{pad}}$ y el filtro rotado, se contrastaron con diferencias finitas centradas de paso $\varepsilon=10^{-6}$ para $l=6$, $m=3$, datos aleatorios y la pérdida $\mathcal L=\tfrac12\|O-C\|_F^2$, para la cual $\delta=O-C$. El error absoluto máximo fue del orden de $10^{-8}$ en los tres casos, que es el error propio de la aproximación por diferencias finitas.

El argumento se extiende sin cambios a una entrada con varios canales, $O(i,j)=\sum_c\sum_{t,r}h_c(t,r)\,I_c(i+t-1,j+r-1)+b$, pues la salida sigue siendo una suma de términos de la misma forma. Se obtienen así, canal por canal, $\partial\mathcal L/\partial h_c(t,r)=\sum_{i,j}\delta(i,j)\,I_c(i+t-1,j+r-1)$ y $\partial\mathcal L/\partial I_c(u,v)=\sum_{t,r}h_c(t,r)\,\delta(u-t+1,v-r+1)$.
