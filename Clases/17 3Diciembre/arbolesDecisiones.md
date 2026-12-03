# Clase 16
## Árboles de decisiones
- Época, cuántos veces recorro mis datos y cuántas veces actualizo mi mínimo.
- **Entropía**: Mide el orden
- **Entropía en el contexto de árboles de decisión:** Es una métrica que mide el grado de desorden, incertidumbre o impureza de un conjunto de datos. Su propósito principal es ayudar al algoritmo a decidir qué pregunta (atributo) hacer en cada nodo para separar las clases de la forma más limpia posible.
    - Qué tan mezclados están los datos
    - Entropia = 0, pureza total
    - Entropía = 1, máximo desorden 
    - Valores intermedios (entre 0 y 1): Indican diferentes grados de mezcla entre las clases.
- **Ganancia de la información con entropía:** La ganancia de Información mide cuánta entropía logra eliminar una pregunta o atributo al dividir un conjunto de datos.
  - Entropía Normal - Entropía ponderada
    - Debemos escoger aquella que tenga más información.
- A la entropía de los grupos se debe hacer un promedio ponderado
- Árboles de decisión que no tenga entradas degeneradas, va a tener un ajuste perfecto(acc = 1), lo que significa que un árbol siempre va a tender a estar sobreajustado
  - Va a tener ajuste completo si yo le llevo al extremo, es decir le entreno completamente
  - Un árbol va a tender mucho a no ser un buen modelo
    - Si un árbol nos da problema, lo tenemos que podar(criterio de parada del árbol)
  - Lo que pue arruinar un árbol de decisión es cuándo los datos son contradictorios
    - Datos degenerados, con las mismas entradas tengo diferentes salidas
## Índice de Gini
-  Mide qué tan mezcladas están las clases dentro de un nodo para decidir cómo dividir los datos en árboles de decisión  y bosques aleatorios
## Material de clase
- [Clase 16](https://andres-merino.github.io/AprendizajeAutomaticoInicial-05-N0105/2-Clases/Clase16.pdf)
- [Conversación entropía](https://gemini.google.com/share/d/1BcaBrsgtSkhJitBqkmeRSFP_nMTuTS7h?usp=sharing)
- [Notebook revisado en clase](https://colab.research.google.com/github/andres-merino/AprendizajeAutomaticoInicial-05-N0105/blob/main/2-Notebooks/16-Arboles-Decision.ipynb)
-  Cómo funciona regresión dentro de un árbol de decisión?