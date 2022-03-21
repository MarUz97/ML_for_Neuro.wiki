Uno de los primeros pasos a la hora de elaborar un análisis de aprendizaje no supervisado es considerar, dentro de nuestros datos, cuantos grupos, preliminarmente, tenemos; es decir, de dividirse de alguna manera, de poder considerar que nuestros datos tienen, dentro de de su naturaleza, una medida de agrupación interna, ¿Cuántos grupos vamos a encontrar? ¿Cuál es la medida de precisión del modelo en referente a dichos grupos?

Existen numerosas formas de responder a esta pregunta: mediante el cálculo de la suma de las distancias cuadradas dentro de cada *cluster* (*Sum of Squared within*, SSW) y fuera de los mismos (*Sum of Squared between*, SSB); mediante índices como el de Calinksi-Harabasz (CH) o el de Davies-Bouldin (DB), etc. En nuestro caso, nos centraremos en dos medidas muy utilizadas y referenciadas dentro de la literatura: el método de *elbow plot*, que utiliza la SSW como medida de lo compacto que son los grupos determinados; y el coeficiente de Silueta, un indicador de la cohesión y la separación entre grupos que permite reconocer la información explicada por los diferentes números de grupos. 

### *Elbow Plot*

Convencionalmente, esta métrica ha sido utilizada como medida de la optimización de un modelo de agrupación concreto. Este heurístico es usado, pues, para determinar el número óptimo de grupos que se pueden formar dentro de un *dataset* determinado mediante la representación de la varianza explicada por cada número de grupos (tras iterar un modelo en diversos números de grupos determinados). Muy relacionado con los métodos de reducción de las dimensiones en un *dataset* (como el PCA), este método utiliza el *codo* generado en algún punto de dicha representación para reconocer cuál es la cantidad de grupos que más información aporta al computo general. A partir de dicho punto, la cantidad de información que nos aportan los nuevos grupos, los grupos extra, es tan pequeña que es insignificante, y por lo tanto no tiene sentido seguir separando los grupos entre sí. 

La intuición detrás de este análisis es que, aunque podamos pensar que a mayor cantidad de grupos, más información podemos tener (hasta que tengamos N grupos, donde N es el número de datos individuales que tenemos en el *dataset*), si continuáramos reduciendo nuestros *clusters* para obtener más grupos, el modelo estaría *"over-fitteado"*, es decir, no sería generalizable y estaría sesgado a dicho *dataset*. 

En el siguiente ejemplo, podemos ver un *elbow plot* generado a partir de la inercia interna (la cantidad de varianza explicada por cada modelo) de veinte modelos de K-Means:

![imagen](https://user-images.githubusercontent.com/89985268/159252513-bb24ce96-4f5d-4421-8f4c-f8f2d868f439.png)

Como se puede observar, la cantidad de información explicada va decreciendo conforme aumentamos la cantidad de grupos. Cuando la cantidad de grupos alcanza el valor de 4, hay un cambio brusco en la caída del valor de la inercia interna de los grupos. Es en ese *codo* donde podemos decir que, si continuamos dividiendo nuestros *clusters*, no obtendremos más información que actualmente, y que, por lo tanto, 4 grupos son la cantidad de grupos óptima para este *dataset*. 


