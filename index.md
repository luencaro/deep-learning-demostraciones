---
title: Demostraciones y ejercicios de bonificación
subtitle: Deep Learning. Perceptrón multicapa y redes convolucionales
---

Este texto reúne las soluciones de los ejercicios de bonificación propuestos en los capítulos 2 (*Multilayer Perceptron*) y 3 (*Convolutional Neural Networks*) de las notas del curso de Deep Learning del Dr. Lihki Rubio. Varios de los resultados ya aparecen demostrados en las notas. Aquí las pruebas se reescriben completas, con el propósito de hacer explícitos los pasos que allí quedan implícitos: las hipótesis de regularidad que justifican cada uso de la regla de la cadena, las manipulaciones algebraicas omitidas, la coherencia de las dimensiones, el tratamiento de los índices en los bordes y los casos límite de cada enunciado. Cuando ha sido posible, los resultados se contrastan además con un cálculo numérico.

El primer capítulo trata el perceptrón multicapa. Comienza con [cinco iteraciones de gradiente descendente](ejercicios/01-gradiente-descendente.ipynb) sobre la red de ejemplo de la Sección 2.7, sigue con la [derivada de la sigmoide logística](ejercicios/02-derivada-sigmoide.md) que interviene en el cálculo de los $\delta^r_{nj}$ de la Sección 2.9, y termina con la [condición sobre el tamaño de paso](ejercicios/03-paso-mse.md) que garantiza la convergencia del gradiente descendente para el error cuadrático medio. El segundo capítulo trata las redes convolucionales y contiene las demostraciones de la [Proposición 3.1](ejercicios/04-gradientes-convolucion.md) sobre los gradientes de una capa convolucional, del [Teorema 3.3](ejercicios/05-retropropagacion.md) de retropropagación, del [Lema 3.1](ejercicios/06-campo-receptivo.md) sobre el campo receptivo y del [Teorema 3.4](ejercicios/07-beneficio-profundidad.md) sobre el beneficio de la profundidad.

En el camino aparecen tres observaciones que vale la pena señalar desde el principio. En el ejemplo de la Sección 2.7, la derivada $\partial L/\partial\hat y$ que se propaga en la Figura 2.18 vale $-0.919$, cuando con la pérdida $L=(y-\hat y)^2$ su valor es $-2(y-\hat y)=-1.357$; las iteraciones del primer ejercicio se calculan con el valor correcto. En el tercer ejercicio, la cota $0<\mu<2/\lambda_{\max}$ corresponde a la convención de Theodoridis, en la que el factor $2$ del gradiente se absorbe en $\mu$; con el gradiente literal de $J$ la condición es $0<\mu<1/\lambda_{\max}$. Finalmente, la cota inferior de $2^k-1$ neuronas del Teorema 3.4 es correcta pero no óptima, y en el último ejercicio se prueba que el número mínimo exacto es $2^k$.

## Referencias

Rubio, L. *Deep Learning*. Notas del curso, capítulos 2 y 3.

Simonyan, K. y Zisserman, A. (2014). Very deep convolutional networks for large-scale image recognition. arXiv:1409.1556.

Theodoridis, S. (2020). *Machine Learning: A Bayesian and Optimization Perspective*, 2.ª ed. Academic Press.
