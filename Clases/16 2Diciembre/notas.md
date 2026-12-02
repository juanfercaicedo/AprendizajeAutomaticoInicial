# Clase 15
## Entrenamiento de redes neuronales
- Una red neuronal es una composición de funciones
    - Usamos función de costo y pérdida
- Composición de funciones: f(g(x))
- Derivar composición de funciones: Regla de la cadena
- La función de pérdida depende del los parámetros, peso, etc. Por ende para reducirla debemos de derivar respecto a los parámetros
- Curva de sobreajuste: 
  - Se utilizan diferentes métodos para reducirlo
  - Regularización L1 o L2: función de pérdida que depende de nuestros parámetors pero añadiremos un valor adicional para que penalice el peso. 
    - L1: Favorece soluciones con pocos pesos distintos de cero
    - L2: Penaliza especialmente pesos grandes
  - Dropout
  - Early Stopping
## Materiales de clase
- [Clase 15](https://andres-merino.github.io/AprendizajeAutomaticoInicial-05-N0105/2-Clases/Clase15.pdf)
- [Notebook revisado en clase](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/15-Entrenamiento-Redes.ipynb)