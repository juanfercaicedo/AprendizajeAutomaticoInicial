# Aprendizaje Supervisado
## Clase 10
- **Overfitting:** Cuando el modelo `memoriza` los datos y da una diferencia muy grande entre las pruebas de entrenamiento y las de prueba
- **Underfitting:** Cuando el modelo no ha sido entrenado lo suficiente, no da buenos resultados ni en entrenamiento ni en prueba

## kNN (k Nearest Neighbors)
- `k` indica cuantos vecinos cercanos vamos a consultar, busca los puntos k más cercanos al nuevo dato
- Es un algoritmo basado en instancias
- Guarda los datos de entrenamiento y decide mirando qué tien más cerca cuando llega un dato nuevo
- Cada dato se representa como un punto en un espacio con sus características
- Cuando llega un punto nuevo sin etiqueta, kNN calcula la distancia desde ese punto hacia los puntos del conjunto de entrenamiento
- Selecciona los k vecinos más cercanos
- Si es *clasificación*, asigna la clase mayoritaria entre esos k vecinos(o pondera por distancia, dándoles más peso a los más cercanos)
- Si es *regresión* suele calcular el promedio(o promedio ponderado) de valores de esos k vecinos  
### Parámetros de procesamiento y preprocesamiento
- No nos sirve tener una k muy pequeña `k = 1` porqué el modelo es muy flexible y sensible al ruido o valores atípicos
  - Tiende a overfitting
- Cuando k es muy grande `k = 100` suaviza la frontera de decisión, pero no siempre mejora la generalización
  - Puede caer en un underfitting

## Clase 11
- Cuando dos grupos son linealmente separables, hay infinitas rectas que los pueden separar
- Para determinar cuál es la mejor recta que los separa, utilizamos:
  - *Vectores de soporte:* Aquellos datos que son los más cercanos al margen
  - Maximizamos o minimizamos la distancia entre los vectores de soporte
- En un hiperplano separador, en 2D es una recta($wx+b=0$), en más dimensiones es un hiperplano que divide el espacio entre clases
- **Margen(m):** es la distancia entre la frontera y los puntos más cercanos a cada clase; maximizar el margen ayuda a qye el modelo generalice mejor ante datos nuevos
## Margen duro vs Margen blanco
- **Margen duro:** Exige que ningún punto invada el margen
  - Solo sirve si los elementos son linealmente separables
- **Margen Blando:** Permite ciertas violaciones mediante *variables de holgura*($\xi_i \ge 0$) para tolerar el ruido o el solapamiento
- Parámetro `c`, controla cuánto se penalizan las violaciones del margen
  - C bajo: tolera las violaciones (puede dar underfitting si es muy bajo)
  - C grande: penaliza fuerte las violaciones del margen, busca ajustar los datos(puede causar overfitting)
## Kernel Trick
- Una función kernel calcula productos internos en un espacio de mayor dimensión para lograr fronteras curvas o no lineales sin calcular explícitamente toda la transformación
  - Linear
  - Poly
  - rbf(radial)
  - sigmoid: devuelve 0 - 1
![kernel](/Images/kernel.png)

## Clase 12
- En redes neuronales tenemos: Una entrada, una función de activación(función lineal o no lineal) y una salida
- *Perceptrón:* Es una nuerona que puede tener varias entradas y tiene como activación la función identidad 
  - $w^Tx+b >= 0$
- A la entrada la pasamos por una función de activación $\sigma$, entonces queda así: $\sigma(f(x))$
- **Función de pérdida o costo:** Mide que tan lejos están las predicciones $\hat{y}$ de los valores reales $y$ usando el error cuadrático medio
  - Función de pérdida: $\displaystyle L(\hat{y}, y) = \frac{1}{N}\sum_{i\leq N}(\hat{y}^{(i)}-y^{(i)})^2$
## Descenso por grandiente
- *Gradiente:* Mide qué tanto y en qué dirección cambia algo a lo largo de una distancia o de un proceso
- El perceptrón empieza con pesos aleatorios($W_i$) y los va ajustando en opuesta a la gradiente
- *Learning Rate(Tasa de aprendizaje):* Controla el tamaño del paso de cada actualización.
  - Si es muy pequeña avanzamos muy lento
  - Si es muy grande avanzamos muy rápido
  - Si es muy grande puede rebotar o divergir
- *Épocas:* Cúantas veces se recorre el conjunto de datos de entrenamiento
- *Bloqueo o lotes(batch_size):* Define cuántas muestras o datos procesa un modelo antes de actualizar sus pesos internos.