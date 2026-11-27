---
title: Demostraciones y ejercicios de bonificación
subtitle: Deep Learning, Multilayer Perceptron y Convolutional Neural Networks
---

Este libro contiene la solución de los ejercicios de bonificación propuestos en los capítulos 2 (Multilayer Perceptron) y 3 (Convolutional Neural Networks) del curso de Deep Learning, según las notas del Dr. Lihki Rubio.

Varias de las demostraciones ya aparecen en las notas del curso. Aquí se reescriben completas y se añaden los detalles implícitos, es decir, los pasos algebraicos omitidos, las hipótesis que se usan sin declararlas, las comprobaciones de dimensiones, los casos límite y las verificaciones numéricas. Para identificarlos con facilidad, cada detalle añadido va en un recuadro como el siguiente.

:::{admonition} Detalle implícito
:class: tip
Aquí va un paso, una hipótesis o una justificación que la demostración original da por sentada.
:::

Los recuadros de advertencia señalan erratas o convenciones del texto original que conviene aclarar.

## Contenido

El primer ejercicio es el [cálculo de cinco iteraciones de gradiente descendente](ejercicios/01-gradiente-descendente.ipynb) de la Sección 2.7, que incluye la tabla de las iteraciones, una gráfica y las respuestas a las tres preguntas planteadas. El segundo es la [derivada de la sigmoide logística](ejercicios/02-derivada-sigmoide.md) de la Sección 2.9, es decir, la identidad $f'(z)=af(z)(1-f(z))$. El tercero es el [tamaño de paso para el error cuadrático medio](ejercicios/03-paso-mse.md) de la Sección 2.1, donde se demuestra que $0<\mu<2/\lambda_{\max}$.

Los cuatro ejercicios restantes corresponden al capítulo 3. El cuarto trata de los [gradientes de una capa convolucional](ejercicios/04-gradientes-convolucion.md) (Proposition 3.1), con demostración y verificación numérica. El quinto demuestra la [retropropagación](ejercicios/05-retropropagacion.md) (Theorem 3.3) y analiza su costo mediante ejemplos. El sexto establece por inducción el [campo receptivo](ejercicios/06-campo-receptivo.md) (Lemma 3.1). El séptimo estudia el [beneficio de la profundidad](ejercicios/07-beneficio-profundidad.md) (Theorem 3.4) y refina la cota del enunciado.

## Hallazgos principales

En el Ejercicio 1, la Fig. 2.18 de las notas muestra el gradiente $\partial L/\partial\hat y$ como $-0.919$. Sin embargo, con $L=(y-\hat y)^2$ el valor correcto es $-2(y-\hat y)=-1.357$, pues el $-0.919$ corresponde a $-2(y-\hat y)^2$. Las iteraciones se calculan con el valor correcto y se verifica el diagnóstico.

En el Ejercicio 3, la cota $0<\mu<2/\lambda_{\max}$ corresponde a la convención de Theodoridis, que absorbe en $\mu$ el factor $2$ del gradiente. Con el gradiente literal de $J$ la cota es $0<\mu<1/\lambda_{\max}$.

En el Ejercicio 7, la cota inferior $2^k-1$ del teorema es correcta pero no es óptima, ya que el número mínimo exacto de neuronas en una sola capa oculta es $2^k$.

## Referencias

Rubio, L. *Deep Learning* (notas del curso), capítulos 2 y 3.

Theodoridis, S. (2020). *Machine Learning: A Bayesian and Optimization Perspective* (2.ª ed.). Academic Press. Sección 5.3.

Simonyan, K. y Zisserman, A. (2014). *Very Deep Convolutional Networks for Large-Scale Image Recognition*. arXiv:1409.1556.
