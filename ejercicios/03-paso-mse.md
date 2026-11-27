---
title: "Ejercicio 3. Tamaño de paso para el error cuadrático medio"
short_title: "3. Paso máximo en MSE"
---

En la Sección 2.1 se propone demostrar que, para la función de costo del error cuadrático medio $J(\boldsymbol\theta)=\mathbb E[(y-\boldsymbol\theta^T\boldsymbol x)^2]$, el gradiente descendente converge cuando el paso satisface $0<\mu<2/\lambda_{\max}$, donde $\lambda_{\max}$ es el mayor valor propio de $\Sigma_x=\mathbb E[\boldsymbol x\boldsymbol x^T]$. Antes de enunciar el resultado conviene precisar dos aspectos del planteamiento.

Sean $\boldsymbol x\in\mathbb R^l$ un vector aleatorio e $y$ una variable aleatoria real, ambos con segundo momento finito, y pongamos $\boldsymbol p=\mathbb E[\boldsymbol x\,y]$. La matriz $\Sigma_x=\mathbb E[\boldsymbol x\boldsymbol x^T]$ que el enunciado llama de covarianza es, en rigor, la matriz de autocorrelación; coincide con la covarianza cuando $\mathbb E[\boldsymbol x]=\boldsymbol 0$, que es la hipótesis usual en Theodoridis, pero el argumento que sigue utiliza únicamente su definición como segundo momento.

El segundo aspecto es una cuestión de normalización. Como se verá enseguida, $\nabla J(\boldsymbol\theta)=2(\Sigma_x\boldsymbol\theta-\boldsymbol p)$, de modo que el paso de gradiente descendente con tamaño $\mu$ es $\boldsymbol\theta^{(i)}=\boldsymbol\theta^{(i-1)}+2\mu(\boldsymbol p-\Sigma_x\boldsymbol\theta^{(i-1)})$. En la Sección 5.3 de Theodoridis la iteración se escribe en cambio como

$$
\boldsymbol\theta^{(i)}=\boldsymbol\theta^{(i-1)}+\mu\bigl(\boldsymbol p-\Sigma_x\boldsymbol\theta^{(i-1)}\bigr),
$$ (eq-iteracion)

lo que equivale a absorber el factor $2$ en $\mu$, o a minimizar $\tfrac12J$ en lugar de $J$. La cota $2/\lambda_{\max}$ del enunciado corresponde a la forma {eq}`eq-iteracion`, que es la que estudiaremos; al final se traduce el resultado a la iteración con el gradiente literal.

:::{prf:theorem}
:label: thm-paso-mse
Supongamos que $\Sigma_x$ es definida positiva, con valores propios $0<\lambda_{\min}=\lambda_1\le\dots\le\lambda_l=\lambda_{\max}$, y sea $\boldsymbol\theta_*$ el minimizador de $J$. La sucesión definida por {eq}`eq-iteracion` converge a $\boldsymbol\theta_*$ para todo punto inicial $\boldsymbol\theta^{(0)}$ si y sólo si $0<\mu<2/\lambda_{\max}$. En tal caso la convergencia es geométrica, con $\|\boldsymbol\theta^{(i)}-\boldsymbol\theta_*\|\le\rho(\mu)^i\,\|\boldsymbol\theta^{(0)}-\boldsymbol\theta_*\|$ y $\rho(\mu)=\max_k|1-\mu\lambda_k|<1$.
:::

:::{prf:proof}
Comenzamos por las propiedades de $\Sigma_x$ que dan sentido al enunciado. Como $(\boldsymbol x\boldsymbol x^T)^T=\boldsymbol x\boldsymbol x^T$, la matriz $\Sigma_x$ es simétrica, y para todo $\boldsymbol v\in\mathbb R^l$ se tiene $\boldsymbol v^T\Sigma_x\boldsymbol v=\mathbb E[(\boldsymbol v^T\boldsymbol x)^2]\ge0$, de modo que es semidefinida positiva. Por el teorema espectral existe una matriz ortogonal $Q$ (es decir, $Q^TQ=QQ^T=I$) tal que $\Sigma_x=Q\Lambda Q^T$ con $\Lambda=\operatorname{diag}(\lambda_1,\dots,\lambda_l)$; los valores propios son reales, lo que permite hablar de $\lambda_{\max}$, y no negativos, pues $\lambda_k=\boldsymbol q_k^T\Sigma_x\boldsymbol q_k\ge0$ para cada vector propio unitario $\boldsymbol q_k$. La hipótesis de que $\Sigma_x$ sea definida positiva añade que todos son estrictamente positivos.

Como $\boldsymbol\theta$ es determinista, la linealidad de la esperanza y la igualdad $\boldsymbol\theta^T\boldsymbol x=\boldsymbol x^T\boldsymbol\theta$ dan

$$
J(\boldsymbol\theta)=\mathbb E[y^2]-2\,\boldsymbol\theta^T\boldsymbol p+\boldsymbol\theta^T\Sigma_x\boldsymbol\theta.
$$

Puesto que $\nabla(\boldsymbol\theta^T\boldsymbol p)=\boldsymbol p$ y $\nabla(\boldsymbol\theta^TA\boldsymbol\theta)=(A+A^T)\boldsymbol\theta=2A\boldsymbol\theta$ para $A$ simétrica, se obtiene $\nabla J(\boldsymbol\theta)=2(\Sigma_x\boldsymbol\theta-\boldsymbol p)$ y $\nabla^2J=2\Sigma_x$. La Hessiana es definida positiva, luego $J$ es estrictamente convexa y su único minimizador es el único punto crítico, caracterizado por las ecuaciones normales $\Sigma_x\boldsymbol\theta_*=\boldsymbol p$. Como los valores propios de $\Sigma_x$ son positivos, $\Sigma_x$ es invertible y $\boldsymbol\theta_*=\Sigma_x^{-1}\boldsymbol p$.

Sea ahora $\boldsymbol c^{(i)}=\boldsymbol\theta^{(i)}-\boldsymbol\theta_*$ el error en la iteración $i$. Restando $\boldsymbol\theta_*$ en ambos miembros de {eq}`eq-iteracion` y sustituyendo $\boldsymbol p=\Sigma_x\boldsymbol\theta_*$ resulta

$$
\boldsymbol c^{(i)}=\boldsymbol c^{(i-1)}+\mu\,\Sigma_x\bigl(\boldsymbol\theta_*-\boldsymbol\theta^{(i-1)}\bigr)=(I-\mu\Sigma_x)\,\boldsymbol c^{(i-1)},
\qquad\text{y por inducción}\qquad
\boldsymbol c^{(i)}=(I-\mu\Sigma_x)^i\,\boldsymbol c^{(0)}.
$$

Conviene subrayar que esta recursión es exacta y no una aproximación de primer orden: como $J$ es cuadrática, su gradiente es una función afín de $\boldsymbol\theta$. Para costos no cuadráticos, como el de la red del primer ejercicio, una relación de esta forma sólo vale aproximadamente cerca de un mínimo, con la mitad de la Hessiana en el lugar de $\Sigma_x$.

Para desacoplar la recursión expresamos el error en la base de vectores propios, $\boldsymbol v^{(i)}=Q^T\boldsymbol c^{(i)}$. Usando $Q^TQ=I$ se tiene $Q^T(I-\mu Q\Lambda Q^T)Q=I-\mu\Lambda$, y por lo tanto $\boldsymbol v^{(i)}=(I-\mu\Lambda)\boldsymbol v^{(i-1)}$. Al ser diagonal la matriz $I-\mu\Lambda$, cada coordenada evoluciona de manera independiente:

$$
v^{(i)}_k=(1-\mu\lambda_k)^i\,v^{(0)}_k,\qquad k=1,\dots,l.
$$

Además, como $Q$ es ortogonal preserva la norma euclidiana, de modo que $\|\boldsymbol c^{(i)}\|=\|\boldsymbol v^{(i)}\|$ y la convergencia de $\boldsymbol\theta^{(i)}$ a $\boldsymbol\theta_*$ equivale a la de $\boldsymbol v^{(i)}$ a cero.

Cada coordenada es una sucesión geométrica de razón $1-\mu\lambda_k$, que tiende a cero para todo valor inicial si y sólo si $|1-\mu\lambda_k|<1$, esto es, $0<\mu\lambda_k<2$. Como $\lambda_k>0$, la condición equivale a $0<\mu<2/\lambda_k$, y como $2/\lambda_k$ decrece con $\lambda_k$, la más restrictiva de estas condiciones es la asociada a $\lambda_{\max}$. Así, si $0<\mu<2/\lambda_{\max}$, todas las razones tienen módulo menor que uno y $\boldsymbol c^{(i)}\to\boldsymbol0$ para cualquier $\boldsymbol c^{(0)}$. Recíprocamente, si $\mu\ge2/\lambda_{\max}$, tomando $\boldsymbol\theta^{(0)}=\boldsymbol\theta_*+\boldsymbol q_l$ se obtiene $v^{(i)}_l=(1-\mu\lambda_{\max})^i$ con $|1-\mu\lambda_{\max}|\ge1$, sucesión que no tiende a cero; oscila con amplitud constante si $\mu=2/\lambda_{\max}$ y diverge si la desigualdad es estricta. Si $\mu\le0$, todas las razones son mayores o iguales que $1$ y tampoco hay convergencia. La condición es, pues, necesaria y suficiente.

Por último, con $\rho(\mu)=\max_k|1-\mu\lambda_k|$ se tiene

$$
\|\boldsymbol c^{(i)}\|^2=\sum_{k=1}^l(1-\mu\lambda_k)^{2i}\bigl(v^{(0)}_k\bigr)^2\le\rho(\mu)^{2i}\,\|\boldsymbol c^{(0)}\|^2,
$$

que es la estimación geométrica del enunciado.
:::

Si se usa el gradiente literal de $J$, la iteración es {eq}`eq-iteracion` con paso $2\mu$, y la condición del teorema se lee $0<2\mu<2/\lambda_{\max}$, es decir, $0<\mu<1/\lambda_{\max}$. En general, para un costo cuadrático con Hessiana $H$ la condición es $0<\mu<2/\lambda_{\max}(H)$, y aquí $H=2\Sigma_x$. No hay, por tanto, contradicción entre ambas formulaciones: difieren sólo en la escala del paso.

La demostración también revela de qué depende la velocidad de convergencia. La razón $\rho(\mu)=\max\{|1-\mu\lambda_{\min}|,|1-\mu\lambda_{\max}|\}$ es mínima cuando ambos términos coinciden, es decir, cuando $1-\mu\lambda_{\min}=\mu\lambda_{\max}-1$. Esto ocurre para $\mu_{\mathrm{opt}}=2/(\lambda_{\min}+\lambda_{\max})$, con

$$
\rho(\mu_{\mathrm{opt}})=\frac{\lambda_{\max}-\lambda_{\min}}{\lambda_{\max}+\lambda_{\min}}=\frac{\kappa-1}{\kappa+1},\qquad\kappa=\frac{\lambda_{\max}}{\lambda_{\min}}.
$$

Cuando $\Sigma_x$ está mal condicionada, $\kappa$ es grande, $\rho$ se aproxima a $1$ y la convergencia es lenta incluso con el mejor paso posible: la dirección de $\lambda_{\max}$ limita el tamaño del paso y la de $\lambda_{\min}$ limita la velocidad. Ésta es una de las razones para estandarizar las entradas antes de entrenar. Por ejemplo, si $\Sigma_x=\operatorname{diag}(1,4)$ la condición es $0<\mu<\tfrac12$, el paso óptimo es $\mu=0.4$ con $\rho=0.6=(4-1)/(4+1)$, y para $\mu=0.5$ la segunda coordenada del error oscila sin decrecer, pues $1-4\mu=-1$.

El valor del costo sigue el mismo comportamiento. Sustituyendo $\boldsymbol p=\Sigma_x\boldsymbol\theta_*$ en la forma cuadrática de $J$ se obtiene $J(\boldsymbol\theta)=J_{\min}+(\boldsymbol\theta-\boldsymbol\theta_*)^T\Sigma_x(\boldsymbol\theta-\boldsymbol\theta_*)$, con $J_{\min}=\mathbb E[y^2]-\boldsymbol p^T\Sigma_x^{-1}\boldsymbol p$, y en las coordenadas $\boldsymbol v$,

$$
J(\boldsymbol\theta^{(i)})-J_{\min}=\sum_{k=1}^l\lambda_k(1-\mu\lambda_k)^{2i}\bigl(v^{(0)}_k\bigr)^2,
$$

cantidad que decrece monótonamente a cero bajo la misma condición sobre $\mu$. Finalmente, si $\Sigma_x$ es sólo semidefinida positiva, las coordenadas asociadas a valores propios nulos permanecen constantes y el minimizador deja de ser único; aun así, cuando $0<\mu<2/\lambda_{\max}$ (con $\lambda_{\max}$ el mayor valor propio, que es positivo salvo en el caso trivial $\Sigma_x=0$), la sucesión converge a uno de los minimizadores y $J(\boldsymbol\theta^{(i)})\to J_{\min}$.
