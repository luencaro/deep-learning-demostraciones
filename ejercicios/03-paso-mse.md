---
title: "Ejercicio 3: Tamaño de paso para el error cuadrático medio"
short_title: "3. Paso máximo en MSE"
---

> Fuente del enunciado: Sección 2.1 (gradiente descendente), recuadro *Ejercicio*: *"para el caso de la función de coste del error cuadrático medio, la longitud de paso está dada por $0<\mu<2/\lambda_{\max}$, donde $\lambda_{\max}$ es el máximo eigenvalor de la matriz de covarianza $\Sigma_x=\mathbb E[\boldsymbol x\boldsymbol x^T]$, donde $J(\boldsymbol\theta)=E[(y-\boldsymbol\theta^T\boldsymbol x)^2]$ (ver Sección 5.3 [Theodoridis, 2020])."*

## Planteamiento

Sean $\boldsymbol x\in\mathbb R^l$ un vector aleatorio y $y\in\mathbb R$ una variable aleatoria, ambos con segundo momento finito. Se definen

$$
\Sigma_x = \mathbb E[\boldsymbol x\boldsymbol x^T]\in\mathbb R^{l\times l},
\qquad
\boldsymbol p = \mathbb E[\boldsymbol x\,y]\in\mathbb R^{l},
\qquad
J(\boldsymbol\theta) = \mathbb E\bigl[(y-\boldsymbol\theta^T\boldsymbol x)^2\bigr],
$$

y se considera la iteración de gradiente descendente con paso constante.

:::{admonition} Detalle implícito 1: la matriz de covarianza
:class: tip
En rigor, $\Sigma_x=\mathbb E[\boldsymbol x\boldsymbol x^T]$ es la matriz de autocorrelación, es decir, el segundo momento. Coincide con la covarianza $\mathbb E[(\boldsymbol x-\mathbb E\boldsymbol x)(\boldsymbol x-\mathbb E\boldsymbol x)^T]$ solo si $\mathbb E[\boldsymbol x]=\boldsymbol 0$, que es la hipótesis habitual de datos centrados en Theodoridis. La demostración usa únicamente $\Sigma_x=\mathbb E[\boldsymbol x\boldsymbol x^T]$, así que no requiere esa hipótesis.
:::

:::{admonition} Detalle implícito 2: el factor 2 y la convención de Theodoridis
:class: important
Al derivar $J$ tal como está escrito se obtiene $\nabla J(\boldsymbol\theta) = 2(\Sigma_x\boldsymbol\theta-\boldsymbol p)$, como se verá en el Paso 2. Por lo tanto, hay dos maneras de escribir la iteración:

$$
\text{(A)}\quad \boldsymbol\theta^{(i)} = \boldsymbol\theta^{(i-1)} - \mu\,\nabla J(\boldsymbol\theta^{(i-1)}) = \boldsymbol\theta^{(i-1)} + 2\mu\,(\boldsymbol p - \Sigma_x\boldsymbol\theta^{(i-1)}),
$$

$$
\text{(B)}\quad \boldsymbol\theta^{(i)} = \boldsymbol\theta^{(i-1)} + \mu\,(\boldsymbol p - \Sigma_x\boldsymbol\theta^{(i-1)}).
$$

Theodoridis (Sec. 5.3) usa la forma (B), que absorbe el $2$ en $\mu$ y equivale a minimizar $\tfrac12 J$. La cota $0<\mu<2/\lambda_{\max}$ es la de la forma (B), mientras que con la forma (A) la misma demostración da $0<\mu<1/\lambda_{\max}$. No hay contradicción, porque (A) con paso $\mu$ es (B) con paso $2\mu$. Demostramos el resultado para (B) y al final lo traducimos a (A).
:::

:::{prf:theorem} Convergencia del gradiente descendente para el MSE
:label: thm-paso-mse
Supóngase que $\Sigma_x$ es definida positiva, con eigenvalores $0<\lambda_{\min}=\lambda_1\le\dots\le\lambda_l=\lambda_{\max}$, y sea $\boldsymbol\theta_*$ el minimizador de $J$. Para la iteración (B), $\boldsymbol\theta^{(i)}\to\boldsymbol\theta_*$ para toda condición inicial $\boldsymbol\theta^{(0)}$ si y solo si

$$
0<\mu<\frac{2}{\lambda_{\max}} .
$$

Además, la convergencia es geométrica: $\|\boldsymbol\theta^{(i)}-\boldsymbol\theta_*\| \le \rho(\mu)^i\,\|\boldsymbol\theta^{(0)}-\boldsymbol\theta_*\|$ con $\rho(\mu) = \max_k|1-\mu\lambda_k|<1$.
:::

::::{prf:proof}
Veamos primero que $\Sigma_x$ es simétrica y semidefinida positiva. Como $(\boldsymbol x\boldsymbol x^T)^T=\boldsymbol x\boldsymbol x^T$, $\Sigma_x$ es simétrica, y para todo $\boldsymbol v\in\mathbb R^l$,

$$
\boldsymbol v^T\Sigma_x\boldsymbol v = \mathbb E[\boldsymbol v^T\boldsymbol x\,\boldsymbol x^T\boldsymbol v] = \mathbb E[(\boldsymbol v^T\boldsymbol x)^2]\ \ge 0 .
$$

:::{admonition} Detalle implícito: lo que esto garantiza
:class: tip
Por el teorema espectral, una matriz real simétrica tiene eigenvalores reales y una base ortonormal de eigenvectores, de modo que $\Sigma_x = Q\Lambda Q^T$ con $Q^TQ=QQ^T=I$ y $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_l)$. La desigualdad anterior aplicada a un eigenvector unitario $\boldsymbol q_k$ da $\lambda_k=\boldsymbol q_k^T\Sigma_x\boldsymbol q_k\ge 0$. La hipótesis de que $\Sigma_x$ sea definida positiva, es decir $\lambda_{\min}>0$, se usa para que el minimizador sea único, y el caso $\lambda_{\min}=0$ se discute al final. Sin el teorema espectral no tendría sentido hablar del máximo eigenvalor como un número real.
:::

Calculemos ahora la forma cuadrática de $J$ y su gradiente. Como $\boldsymbol\theta$ es determinista, sale de la esperanza; por linealidad de $\mathbb E$ y usando que $\boldsymbol\theta^T\boldsymbol x = \boldsymbol x^T\boldsymbol\theta$ es un escalar,

$$
J(\boldsymbol\theta) = \mathbb E[y^2] - 2\,\boldsymbol\theta^T\mathbb E[\boldsymbol x y] + \boldsymbol\theta^T\mathbb E[\boldsymbol x\boldsymbol x^T]\boldsymbol\theta
= \sigma_y^2 - 2\,\boldsymbol\theta^T\boldsymbol p + \boldsymbol\theta^T\Sigma_x\boldsymbol\theta ,
$$

con $\sigma_y^2:=\mathbb E[y^2]$. Como $\nabla_{\boldsymbol\theta}(\boldsymbol\theta^T\boldsymbol p)=\boldsymbol p$ y $\nabla_{\boldsymbol\theta}(\boldsymbol\theta^TA\boldsymbol\theta)=(A+A^T)\boldsymbol\theta=2A\boldsymbol\theta$ para $A$ simétrica, se sigue que

$$
\nabla J(\boldsymbol\theta) = 2\,(\Sigma_x\boldsymbol\theta - \boldsymbol p), \qquad \nabla^2 J(\boldsymbol\theta) = 2\,\Sigma_x .
$$

Dado que la Hessiana $2\Sigma_x$ es definida positiva, $J$ es estrictamente convexa y su único minimizador es el punto crítico, que satisface las ecuaciones normales

$$
\Sigma_x\boldsymbol\theta_* = \boldsymbol p \quad\Longleftrightarrow\quad \boldsymbol\theta_* = \Sigma_x^{-1}\boldsymbol p ,
$$

donde $\Sigma_x$ es invertible porque todos sus eigenvalores son positivos.

Para obtener la recursión del error, sea $\boldsymbol c^{(i)} := \boldsymbol\theta^{(i)}-\boldsymbol\theta_*$. Al restar $\boldsymbol\theta_*$ en ambos lados de (B) y sustituir $\boldsymbol p = \Sigma_x\boldsymbol\theta_*$, resulta

$$
\boldsymbol c^{(i)} = \boldsymbol c^{(i-1)} + \mu\,(\Sigma_x\boldsymbol\theta_* - \Sigma_x\boldsymbol\theta^{(i-1)}) = (I-\mu\Sigma_x)\,\boldsymbol c^{(i-1)}
\quad\Longrightarrow\quad
\boldsymbol c^{(i)} = (I-\mu\Sigma_x)^i\,\boldsymbol c^{(0)} .
$$

:::{admonition} Detalle implícito: por qué el MSE es el caso fácil
:class: tip
Como $J$ es cuadrática, su gradiente es afín en $\boldsymbol\theta$ y la recursión del error es lineal y exacta, no una aproximación de Taylor. Para funciones de costo no cuadráticas, como la red del Ejercicio 1, esta recursión solo vale aproximadamente cerca del mínimo, con $\Sigma_x$ reemplazada por la mitad de la Hessiana.
:::

Desacoplemos ahora el sistema por coordenadas. Sea $\boldsymbol v^{(i)} := Q^T\boldsymbol c^{(i)}$ el vector de coordenadas del error en la base de eigenvectores. Usando $I = QQ^T$ y $\Sigma_x = Q\Lambda Q^T$,

$$
\boldsymbol v^{(i)} = Q^T(I-\mu Q\Lambda Q^T)\,Q\,\boldsymbol v^{(i-1)} = (Q^TQ - \mu\,Q^TQ\,\Lambda\,Q^TQ)\,\boldsymbol v^{(i-1)} = (I-\mu\Lambda)\,\boldsymbol v^{(i-1)} .
$$

Como $I-\mu\Lambda$ es diagonal, cada coordenada evoluciona por separado:

$$
v^{(i)}_k = (1-\mu\lambda_k)^i\,v^{(0)}_k,\qquad k=1,\dots,l .
$$

Además, $\|\boldsymbol c^{(i)}\| = \|Q\boldsymbol v^{(i)}\| = \|\boldsymbol v^{(i)}\|$ porque $Q$ es ortogonal y preserva normas, así que $\boldsymbol c^{(i)}\to\boldsymbol 0$ si y solo si $\boldsymbol v^{(i)}\to\boldsymbol 0$.

Establezcamos la condición necesaria y suficiente. Cada $v_k^{(i)}$ es una sucesión geométrica de razón $1-\mu\lambda_k$, que tiende a $0$ para todo valor inicial si y solo si $|1-\mu\lambda_k|<1$. Entonces, para todo $\boldsymbol c^{(0)}$,

$$
\boldsymbol c^{(i)}\to\boldsymbol 0
\iff |1-\mu\lambda_k|<1\ \ \forall k
\iff 0<\mu\lambda_k<2\ \ \forall k
\iff 0<\mu<\frac{2}{\lambda_k}\ \ \forall k
\iff 0<\mu<\frac{2}{\lambda_{\max}} .
$$

:::{admonition} Detalle implícito: cada equivalencia
:class: tip
La primera equivalencia se debe a que $|1-\mu\lambda_k|<1 \iff -1<1-\mu\lambda_k<1 \iff 0<\mu\lambda_k<2$. Al dividir entre $\lambda_k$ no cambia el sentido de las desigualdades porque $\lambda_k>0$. La condición más restrictiva de la familia $\mu<2/\lambda_k$ es la del mayor $\lambda_k$, porque $2/\lambda_k$ es decreciente en $\lambda_k$, y por eso basta $\mu<2/\lambda_{\max}$. En cuanto a la necesidad, supongamos que $\mu\ge 2/\lambda_{\max}$ y tomemos $\boldsymbol\theta^{(0)}=\boldsymbol\theta_*+\boldsymbol q_l$, con $\boldsymbol q_l$ el eigenvector de $\lambda_{\max}$. Entonces $v_l^{(i)}=(1-\mu\lambda_{\max})^i$ con $|1-\mu\lambda_{\max}|\ge 1$, que no tiende a cero: oscila con amplitud constante si $\mu=2/\lambda_{\max}$ y diverge si $\mu>2/\lambda_{\max}$. Si $\mu\le 0$, entonces $1-\mu\lambda_k\ge 1$ y tampoco hay convergencia. Esto muestra que la cota es exacta y no solo suficiente.
:::

Por último, la velocidad es geométrica. Con $\rho(\mu)=\max_k|1-\mu\lambda_k|$,

$$
\|\boldsymbol c^{(i)}\|^2 = \sum_k (1-\mu\lambda_k)^{2i}\,(v_k^{(0)})^2 \le \rho(\mu)^{2i}\,\|\boldsymbol c^{(0)}\|^2 ,
$$

que es la forma de serie geométrica mencionada en el texto.
::::

## Traducción a la forma (A) y otras consecuencias

:::{admonition} Detalle implícito: la cota con el gradiente literal
:class: important
La iteración (A) es (B) con paso $2\mu$, de modo que la condición es $0<2\mu<2/\lambda_{\max}$, es decir, $0<\mu<1/\lambda_{\max}$. En general, para un costo cuadrático con Hessiana $H$ la cota es $0<\mu<2/\lambda_{\max}(H)$, y aquí $H=2\Sigma_x$.
:::

:::{admonition} Detalle implícito: paso óptimo y número de condición
:class: tip
La función $\rho(\mu)=\max\{|1-\mu\lambda_{\min}|,\,|1-\mu\lambda_{\max}|\}$ se minimiza cuando ambos términos son iguales, $1-\mu\lambda_{\min} = \mu\lambda_{\max}-1$, es decir,

$$
\mu_{\text{opt}} = \frac{2}{\lambda_{\min}+\lambda_{\max}},\qquad
\rho(\mu_{\text{opt}}) = \frac{\lambda_{\max}-\lambda_{\min}}{\lambda_{\max}+\lambda_{\min}} = \frac{\kappa-1}{\kappa+1},\quad \kappa=\frac{\lambda_{\max}}{\lambda_{\min}} .
$$

Si $\Sigma_x$ está mal condicionada, es decir $\kappa\gg 1$, entonces $\rho\approx 1$ y la convergencia es lenta aun con el mejor paso, pues la dirección de $\lambda_{\max}$ limita el tamaño de paso y la de $\lambda_{\min}$ limita la velocidad. Esto motiva normalizar o estandarizar las entradas antes de entrenar.
:::

:::{admonition} Detalle implícito: el costo también decrece geométricamente
:class: tip
Usando $\boldsymbol p=\Sigma_x\boldsymbol\theta_*$ en la forma cuadrática de $J$ se obtiene $J(\boldsymbol\theta) = J_{\min} + (\boldsymbol\theta-\boldsymbol\theta_*)^T\Sigma_x(\boldsymbol\theta-\boldsymbol\theta_*)$, con $J_{\min}=\sigma_y^2-\boldsymbol p^T\Sigma_x^{-1}\boldsymbol p$. Por lo tanto

$$
J(\boldsymbol\theta^{(i)}) - J_{\min} = \sum_k \lambda_k\,(1-\mu\lambda_k)^{2i}\,(v_k^{(0)})^2 ,
$$

que decrece monótonamente a $0$ exactamente bajo la misma condición $0<\mu<2/\lambda_{\max}$.
:::

:::{admonition} Detalle implícito: si $\Sigma_x$ es solo semidefinida
:class: tip
Si algún $\lambda_k=0$, la coordenada correspondiente cumple $v_k^{(i)}=v_k^{(0)}$ y no se mueve, de modo que el minimizador no es único. Con $0<\mu<2/\lambda_{\max}$, $\boldsymbol\theta^{(i)}$ converge igualmente a un minimizador, a saber la proyección de $\boldsymbol\theta^{(0)}$ sobre el conjunto de soluciones de $\Sigma_x\boldsymbol\theta=\boldsymbol p$, y $J(\boldsymbol\theta^{(i)})\to J_{\min}$.
:::

## Ejemplo numérico

Tomemos $\Sigma_x = \begin{pmatrix}1&0\\0&4\end{pmatrix}$ con la forma (B). Entonces $\lambda_{\max}=4$, así que se necesita $0<\mu<0.5$, y los factores de contracción son $1-\mu$ y $1-4\mu$. Con $\mu=0.10$ valen $0.90$ y $0.60$, y la iteración converge de manera monótona. Con $\mu=0.40=\mu_{\text{opt}}$ valen $0.60$ y $-0.60$, y la convergencia es la más rápida posible, con $\rho=0.6=\tfrac{4-1}{4+1}$. Con $\mu=0.45$ valen $0.55$ y $-0.80$, y la iteración converge oscilando en la segunda coordenada. Con $\mu=0.50$ valen $0.50$ y $-1.00$, de modo que no converge y la oscilación tiene amplitud constante. Finalmente, con $\mu=0.60$ valen $0.40$ y $-1.40$, y la iteración diverge.
