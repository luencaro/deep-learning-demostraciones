---
title: "Ejercicio 2. Derivada de la sigmoide logística"
short_title: "2. Derivada de la sigmoide"
---

En la Sección 2.9 de las notas, al calcular los términos $\delta^{r-1}_{nj}=e^{r-1}_{nj}f'(z^{r-1}_{nj})$, se afirma que para la sigmoide logística se verifica fácilmente la identidad $f'(z)=af(z)(1-f(z))$. En este ejercicio se demuestra esa identidad y se extraen las consecuencias que el texto utiliza sin mencionarlas.

Recordemos que la sigmoide logística con parámetro de pendiente $a>0$ es la función

$$
f(z)=\frac{1}{1+\exp(-az)},\qquad z\in\mathbb R.
$$ (eq-sigmoide)

Como $\exp(-az)>0$ para todo $z$, el denominador es mayor que $1$ y nunca se anula, de modo que $f$ está definida en toda la recta y toma valores en el intervalo abierto $(0,1)$. Además $f$ es la composición de la función lineal $z\mapsto -az$, de la exponencial y de la función $u\mapsto(1+u)^{-1}$, que es derivable en $u>-1$; puesto que $\exp(-az)>0$, la regla de la cadena se aplica en cada punto y $f$ es derivable (de hecho, de clase $C^\infty$) en $\mathbb R$.

:::{prf:proposition}
:label: prop-sigmoide
Para todo $z\in\mathbb R$ se cumple $f'(z)=a\,f(z)\bigl(1-f(z)\bigr)$.
:::

:::{prf:proof}
Escribamos $f=g\circ u$ con $g(u)=(1+u)^{-1}$ y $u(z)=e^{-az}$. Se tiene $g'(u)=-(1+u)^{-2}$ y, aplicando de nuevo la regla de la cadena, $u'(z)=e^{-az}\cdot\frac{d}{dz}(-az)=-a\,e^{-az}$. Por lo tanto

$$
f'(z)=g'(u(z))\,u'(z)=-\frac{1}{(1+e^{-az})^2}\bigl(-a\,e^{-az}\bigr)=\frac{a\,e^{-az}}{(1+e^{-az})^2}.
$$ (eq-fprima)

Los dos signos negativos se cancelan, lo que muestra de paso que $f'>0$ y que $f$ es estrictamente creciente. Separando el cuadrado del denominador en dos factores, la expresión {eq}`eq-fprima` se escribe como

$$
f'(z)=a\cdot\frac{1}{1+e^{-az}}\cdot\frac{e^{-az}}{1+e^{-az}}=a\,f(z)\,\frac{e^{-az}}{1+e^{-az}}.
$$

Resta identificar el último cociente. Sumando y restando $1$ en el numerador obtenemos

$$
\frac{e^{-az}}{1+e^{-az}}=\frac{(1+e^{-az})-1}{1+e^{-az}}=1-\frac{1}{1+e^{-az}}=1-f(z),
$$

y al sustituir en la expresión anterior se llega a $f'(z)=a\,f(z)\bigl(1-f(z)\bigr)$.
:::

El resultado admite una verificación independiente que no requiere manipular el cociente. De {eq}`eq-sigmoide` se tiene la identidad $f(z)\bigl(1+e^{-az}\bigr)=1$ para todo $z$. Derivándola con la regla del producto resulta $f'(z)\bigl(1+e^{-az}\bigr)-a\,e^{-az}f(z)=0$, de donde $f'(z)=a\,f(z)\,e^{-az}/(1+e^{-az})$, que coincide con la expresión obtenida en la demostración. La misma identidad, despejada, da $e^{-az}=(1-f(z))/f(z)$. Esta relación es la que explica que en el ejemplo de la Sección 2.7 la derivada $\partial p_7/\partial p_5$ aparezca escrita como $p_7^2e^{-p_5}$: con $a=1$ se tiene $p_7^2e^{-p_5}=p_7^2(1-p_7)/p_7=p_7(1-p_7)$, que es la forma de la proposición.

La utilidad de la identidad en el algoritmo de retropropagación es que expresa la derivada en términos del valor de la propia función. Como $f(z^{r-1}_{nj})=y^{r-1}_{nj}$ ya fue calculado en el paso hacia adelante, el factor $f'(z^{r-1}_{nj})=a\,y^{r-1}_{nj}(1-y^{r-1}_{nj})$ que entra en la ecuación (2.10) se obtiene con una resta y dos productos, sin volver a evaluar exponenciales.

La proposición permite también acotar la derivada. Para $s\in(0,1)$ se tiene $s(1-s)=\tfrac14-(s-\tfrac12)^2\le\tfrac14$, con igualdad si y sólo si $s=\tfrac12$. Como $f(z)\in(0,1)$ y $f(z)=\tfrac12$ únicamente en $z=0$, se sigue que

$$
0<f'(z)\le\frac a4,
$$

con igualdad sólo en el origen, y que $f'(z)\to0$ cuando $|z|\to\infty$. En consecuencia, cada capa sigmoide multiplica la señal de error retropropagada por un factor no mayor que $a/4$, de modo que con $a=1$ el producto de las derivadas de activación a lo largo de $L$ capas no excede $4^{-L}$. Ésta es la causa del desvanecimiento del gradiente mencionado en la Sección 2.4, y explica que en el ejercicio anterior los pesos de la primera capa apenas se modifiquen. Notemos por último que $f(-z)=e^{-az}/(e^{-az}+1)=1-f(z)$, de donde $f'(-z)=a(1-f(z))f(z)=f'(z)$; la derivada es una función par.

Con los datos de la red de la Sección 2.7 ($a=1$) se comprueba numéricamente la proposición: $f(-0.33)=0.418241$ y $f'(-0.33)=0.418241\cdot0.581759=0.243315$, mientras que $f(-0.59)=0.356635$ y $f'(-0.59)=0.229446$, que son los factores $0.243$ y $0.229$ de la Figura 2.18.
