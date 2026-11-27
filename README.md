# Demostraciones y ejercicios de bonificación: Deep Learning

Solución de los ejercicios de bonificación de los capítulos *Multilayer Perceptron* y *Convolutional Neural Networks*, escrita como un Jupyter Book (MyST).

**Libro publicado:** https://luencaro.github.io/deep-learning-demostraciones/

Autor: Luis Cabarcas

## Contenido

1. Cinco iteraciones de gradiente descendente (Sec. 2.7)
2. Derivada de la sigmoide logística (Sec. 2.9)
3. Tamaño de paso para el MSE: $0<\mu<2/\lambda_{\max}$
4. Gradientes de una capa convolucional (Proposition 3.1)
5. Retropropagación (Theorem 3.3)
6. Campo receptivo (Lemma 3.1)
7. Beneficio de la profundidad (Theorem 3.4)

## Compilar localmente

```bash
pip install -r requirements.txt
jupyter-book start          # vista previa en http://localhost:3000
jupyter-book build --html   # sitio estático en _build/html
```

El sitio se publica automáticamente en GitHub Pages con cada `push` a `main` (ver `.github/workflows/deploy.yml`).
