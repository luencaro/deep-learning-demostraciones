---
title: "Ejercicio 2: Derivada de la sigmoide logística"
short_title: "2. Derivada de la sigmoide"
---

> Fuente del enunciado: Sección 2.9 (*Cálculo de $\delta^r_{nj}$*): *"Para el caso de la función sigmoidea logística se demuestra fácilmente que es igual a (verifíquelo) $f'(z) = a f(z)(1-f(z))$."*

La sigmoide logística con parámetro de pendiente $a>0$ es (Sección 2.2 del texto)

$$
f(z) = \frac{1}{1+\exp(-az)}, \qquad z\in\mathbb R .
$$ (eq-sigmoide)

:::{prf:proposition} Derivada de la sigmoide logística
:label: prop-sigmoide
Para todo $z\in\mathbb R$, $f$ es derivable y

$$
f'(z) = a\,f(z)\,\bigl(1-f(z)\bigr).
$$
:::

::::{prf:proof}
Comencemos por la buena definición y la derivabilidad.

:::{admonition} Detalle implícito: por qué se puede derivar
:class: tip
Como $\exp(-az)>0$ para todo $z$, el denominador $1+\exp(-az)>1$ nunca se anula, de modo que $f$ está definida en todo $\mathbb R$ y además $0<f(z)<1$. Por otra parte, $f$ es la composición de $z\mapsto -az$, que es lineal, de $\exp$, que es derivable, y de $u\mapsto 1/(1+u)$, que es derivable en $u>-1$ y aquí $u=\exp(-az)>0$. Por la regla de la cadena se sigue que $f$ es derivable en todo $\mathbb R$; de hecho es $C^\infty$.
:::

Escribamos $f(z) = g(u(z))$ con $g(u) = (1+u)^{-1}$ y $u(z) = e^{-az}$. Entonces

$$
g'(u) = -(1+u)^{-2}, \qquad u'(z) = -a\,e^{-az},
$$

donde $u'(z)$ se obtiene, otra vez por la regla de la cadena, como $\exp'(-az)\cdot\frac{d}{dz}(-az) = e^{-az}\cdot(-a)$. Por lo tanto,

$$
f'(z) = g'(u(z))\,u'(z) = -\frac{1}{(1+e^{-az})^2}\cdot\bigl(-a\,e^{-az}\bigr) = \frac{a\,e^{-az}}{(1+e^{-az})^2}.
$$ (eq-fprima-1)

Los dos signos negativos se cancelan, y por eso $f'(z)>0$ y $f$ es estrictamente creciente. A continuación reescribimos {eq}`eq-fprima-1` como producto de dos fracciones con el mismo denominador:

$$
f'(z) = a\cdot \underbrace{\frac{1}{1+e^{-az}}}_{=\,f(z)} \cdot \frac{e^{-az}}{1+e^{-az}} .
$$

Falta identificar el segundo factor con $1-f(z)$, paso que el texto deja al lector. En efecto,

$$
\frac{e^{-az}}{1+e^{-az}}
= \frac{(1+e^{-az}) - 1}{1+e^{-az}}
= 1 - \frac{1}{1+e^{-az}}
= 1 - f(z).
$$

:::{admonition} Detalle implícito: el truco de sumar y restar 1
:class: tip
Se suma y resta $1$ en el numerador para que aparezca el denominador completo. De manera equivalente, $1-f(z) = \dfrac{1+e^{-az}-1}{1+e^{-az}}$, que es la misma igualdad leída al revés.
:::

Sustituyendo esta identidad en la expresión anterior de $f'(z)$ concluimos que

$$
f'(z) = a\,f(z)\,\bigl(1-f(z)\bigr).
$$

::::

## Verificación alternativa por derivación implícita

Como comprobación independiente, de {eq}`eq-sigmoide` se tiene $f(z)\,\bigl(1+e^{-az}\bigr) = 1$ para todo $z$. Derivando ambos lados con la regla del producto resulta

$$
f'(z)\bigl(1+e^{-az}\bigr) + f(z)\bigl(-a\,e^{-az}\bigr) = 0
\quad\Longrightarrow\quad
f'(z) = a\,f(z)\,\frac{e^{-az}}{1+e^{-az}} = a\,f(z)\,(1-f(z)),
$$

donde se usó de nuevo la identidad anterior. Además, al despejar de $f(1+e^{-az})=1$ se obtiene $e^{-az} = \dfrac{1-f(z)}{f(z)}$. Esta identidad se usa en el [Ejercicio 1](01-gradiente-descendente.ipynb) para ver que la expresión $p_7^2 e^{-p_5}$ del texto coincide con $p_7(1-p_7)$.

## Consecuencias que el texto usa sin decirlo

:::{admonition} Detalle implícito 1: la derivada se calcula con valores del paso hacia adelante
:class: tip
En retropropagación, $f(z^{r-1}_{nj}) = y^{r-1}_{nj}$ ya se calculó en el paso hacia adelante. Por lo tanto, la fórmula permite obtener

$$
f'(z^{r-1}_{nj}) = a\,y^{r-1}_{nj}\bigl(1-y^{r-1}_{nj}\bigr)
$$

con una multiplicación y una resta, sin volver a evaluar exponenciales. Esta es la razón práctica por la que se prefiere esta forma en la Ec. (2.10), $\delta^{r-1}_{nj} = e^{r-1}_{nj} f'(z^{r-1}_{nj})$.
:::

:::{admonition} Detalle implícito 2: la derivada está acotada por $a/4$
:class: tip
Como $0<f(z)<1$ y, para $s\in(0,1)$, $s(1-s) = \tfrac14 - (s-\tfrac12)^2 \le \tfrac14$ con igualdad solo en $s=\tfrac12$, se tiene

$$
0 < f'(z) \le \frac a4, \qquad \text{con igualdad si y solo si } f(z)=\tfrac12 \iff z=0 .
$$

Además, $f'(z)\to 0$ cuando $|z|\to\infty$, fenómeno conocido como saturación. Por la Ec. (2.10), cada capa sigmoide multiplica el gradiente por un factor menor o igual que $a/4$, de modo que con $a=1$ y tras $L$ capas el factor de las derivadas de activación es a lo sumo $4^{-L}$. Este es el origen del desvanecimiento del gradiente mencionado en la Sección 2.4, y explica por qué en el Ejercicio 1 los pesos $\omega_1,\omega_2$ se mueven tan poco.
:::

:::{admonition} Detalle implícito 3: simetría
:class: tip
Se tiene $f(-z) = \dfrac{1}{1+e^{az}} = \dfrac{e^{-az}}{e^{-az}+1} = 1-f(z)$. Por lo tanto $f'(-z) = a f(-z)(1-f(-z)) = a(1-f(z))f(z) = f'(z)$, es decir, la derivada es una función par, simétrica alrededor de $z=0$.
:::

## Comprobación numérica con los datos del Ejercicio 1

Con $a=1$ y $p_5=-0.33$ se tiene $f(p_5)=0.418241$, de modo que $f'(p_5)=0.418241\cdot(1-0.418241)=0.243315$, que es exactamente el factor $0.243$ que aparece en la Fig. 2.18. Del mismo modo, $f(p_6)=f(-0.59)=0.356635$ y $f'(p_6)=0.229446\approx 0.229$.
