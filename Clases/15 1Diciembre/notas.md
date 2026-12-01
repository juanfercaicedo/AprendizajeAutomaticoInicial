# Clase 14
## Perceptrón multicapa
- Las neuronas hacen una combinación lineal de las entradas y le añaden un bias
- Como se incluyen bias y varias neuronas en una o varias capas
  - Capa oculta
- El número de parámetros que estamos apredniendo = (nentradas + 1)nsalidas
- Mientras más capas tenga el modelo, mejor resolverá la tarea
## Hiperparámetros
- Cúantas capas ocultas
- Cuántas neuronas
- Función de activación
- Tasa de aprendizaje
- Tamaño del lote
- Épica
- Para buscar el número de hiperparámetros y sus valores consiste en prueba y error.
## Materiales de clase
- [Clase 14](https://andres-merino.github.io/AprendizajeAutomaticoInicial-05-N0105/2-Clases/Clase14.pdf)
- [Juego de neuronas](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.12695&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)
- [Notebook revisado en clase - Perceptrón](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/14-1-Perceptron-Multicapa-Regresion.ipynb)
- [2-Perceptrón Multicapa](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/14-2-Perceptron-Multicapa-Clasificacion.ipynb)
- [3-Perceptrón Multicapa Multiclase](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/14-3-Perceptron-Multicapa-Multiclase.ipynb)
  - `to_categorical` -> One hot encoding