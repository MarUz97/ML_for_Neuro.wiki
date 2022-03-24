Uno de los primeros pasos a la hora de elaborar un análisis de aprendizaje no supervisado es considerar, dentro de nuestros datos, cuantos grupos, preliminarmente, tenemos; es decir, de dividirse de alguna manera, de poder considerar que nuestros datos tienen, dentro de de su naturaleza, una medida de agrupación interna, ¿Cuántos grupos vamos a encontrar? ¿Cuál es la medida de precisión del modelo en referente a dichos grupos?

Existen numerosas formas de responder a esta pregunta: mediante el cálculo de la suma de las distancias cuadradas dentro de cada *cluster* (*Sum of Squared within*, SSW) y fuera de los mismos (*Sum of Squared between*, SSB); mediante índices como el de Calinksi-Harabasz (CH) o el de Davies-Bouldin (DB), etc. En nuestro caso, nos centraremos en dos medidas muy utilizadas y referenciadas dentro de la literatura: el método de *elbow plot*, que utiliza la SSW como medida de lo compacto que son los grupos determinados; y el coeficiente de *Silhouette*, un indicador de la cohesión y la separación entre grupos que permite reconocer la información explicada por los diferentes números de grupos. 

## *Elbow Plot*

Convencionalmente, esta métrica ha sido utilizada como medida de la optimización de un modelo de agrupación concreto. Este heurístico es usado, pues, para determinar el número óptimo de grupos que se pueden formar dentro de un *dataset* determinado mediante la representación de la varianza explicada por cada número de grupos (tras iterar un modelo en diversos números de grupos determinados). Muy relacionado con los métodos de reducción de las dimensiones en un *dataset* (como el PCA), este método utiliza el *codo* representado para reconocer cuál es la cantidad de grupos que más información aporta al computo general. A partir de dicho punto, la cantidad de información que nos aportan los nuevos grupos, los grupos extra, es tan pequeña que es insignificante, y por lo tanto no tiene sentido seguir separando los grupos entre sí. 

La intuición detrás de este análisis es que, aunque podamos pensar que a mayor cantidad de grupos, más información podemos tener (hasta que tengamos N grupos, donde N es el número de datos individuales que tenemos en el *dataset*), si continuáramos reduciendo nuestros *clusters* para obtener más grupos, el modelo estaría *"over-fitteado"*, es decir, no sería generalizable y estaría sesgado a dicho *dataset*. 

En el siguiente ejemplo, podemos ver un *elbow plot* generado a partir de la inercia interna (la cantidad de varianza explicada por cada modelo) de veinte modelos de K-Means:

![imagen](https://user-images.githubusercontent.com/89985268/159252513-bb24ce96-4f5d-4421-8f4c-f8f2d868f439.png)

Como se puede observar, la cantidad de información explicada va decreciendo conforme aumentamos la cantidad de grupos. Cuando la cantidad de grupos alcanza el valor de 4, hay un cambio brusco en la caída del valor de la inercia interna de los grupos. Es en ese *codo* donde podemos decir que, si continuamos dividiendo nuestros *clusters*, no obtendremos más información que actualmente, y que, por lo tanto, 4 grupos son la cantidad de grupos óptima para este *dataset*. 

## Coeficiente de *Silhouette*

Esta métrica representa una medida intermedia de la cohesión y la separación entre grupos, validando los grupos por su consistencia, tanto interna como externa (dentro de la agrupación como entre agrupaciones). Es una medida de cuánto se parecen los grupos entre sí, tanto entre los elementos dentro del grupo (cuánto de similares son los puntos dentro de la agrupación; la cohesión del grupo) como entre los grupos *per se* (cuánto de diferentes son los grupos entre sí; la distancia entre grupos). 

Pese a que es una medida de la eficacia de las agrupaciones, de cuanto de óptimos son los grupos a medida que reduces su tamaño, es flexible a la hora de ser utilizada: puedes bajar en el valor de dicho coeficiente para, a costa de perder cierta generalización y universalidad, ganar más información relativa a tu problema *biológico* o específico. Además, esta métrica, comúnmente utilizada, es una de las más generales que podemos encontrar, pues evalua las dos características más importantes entre grupos: la cohesión del grupo y la distancia entre grupos. 

El siguiente ejemplo utiliza el mismo *dataset* que el anterior (de hecho, voy a utilizar el mismo *dataset* para todos los ejemplos).

![sillhouette_ejemplo](https://user-images.githubusercontent.com/89985268/159885951-add7f531-8a25-4d01-97da-74fb3f014c66.png)

Como vemos, el valor máximo de *Silhouette* se encuentra en dos grupos. En el caso de que utilizaramos *dataset* más variados, con menos cohesión entre los datos y con más distancia entre ellos, el valor de *Silhouette* aumentaría y tendríamos más grupos como valor óptimo. 

## Otras métricas:
### Coeficiente de *Calinski-Harabasz*

Mientras que el coeficiente de Silhouette mide tanto la distancia como la cohesión entre grupos, este coeficiente se centra de manera más concreta en la cohesión dentro del grupo, midiendo el ratio entre la dispersión intragrupal y la dispersión entre grupos; de este modo, evalua cuanto de parecidos son los puntos que se encuentran dentro del mismo grupo entre sí en comparación con los puntos del resto de grupos (independientemente de la distancia que los separe). Es también llamado *criterio del ratio de varianza* por ser una buena medida de la relación entre la varianza de un número concreto de grupos y el siguiente número de grupos. 

Este coeficiente es mucho más recomendable cuando el *dataset* que se utiliza está acotado a unos límites muy definidos y acotados. Los *datasets* con poca dispersión suelen tender a tener grupos solapados entre sí, con lo que medir la distancia entre grupo suele penalizar el evaluar. Sin embargo, el coeficiente de *Calinski-Harabasz*, al no tener en consideración la distancia entre grupos, no se ve perjudicado. 

![CH_ejemplo](https://user-images.githubusercontent.com/89985268/159887641-be5dfce2-f294-4396-ac75-749bcea30b7f.png)

Al igual que ocurría con el coeficiente de *Silhouette*, el número óptimo de grupos que obtenemos es dos. En este caso, sin embargo, la diferencia del evaluador entre dos y tres grupos es mayor que en *Silhouette*; probablemente, en este caso, el valor de la cohesión intragrupal explique mejor la formación de los clusters que la distancia entre grupos. 

### Coeficiente de *Davies-Bouldin*

Este coeficiente se utiliza con *datasets* muy dispersos, donde la cohesión intragrupal es baja, pero las distancias entre grupos explica el por qué los *clusters* se forman. Esto es así porque evalua el número de grupos por la distancia entre los diferentes puntos de un *cluster* con su centroide y con los centroides del resto de grupos. Así, dicho ratio evalua que los grupos que se forman están lo suficientemente lejos o cerca como para formar, o no, parte del mismo grupo. De la manera en la que el ratio está definida, a mayor valor de este coeficiente, menor calidad del grupo; es decir, cuanto más alto este grupo, más distancia hay entre los grupos generados y más dispersión hay entre los datos, y por lo tanto, menos calidad en la información explicada con los grupos formados. En este coeficiente en particular, y a diferencia del resto, buscamos el menor valor posible. 

![DB_ejemplo](https://user-images.githubusercontent.com/89985268/159889724-1dfa9297-a127-4872-bd90-8c76643f67a1.png)

Como dijimos antes, probablemente este *dataset* este muy acotado o tenga poca dispersión entre puntos. Es por esto que la cantidad de grupos que este coeficiente considera óptimo es mayor que con los otros coeficientes. Para este coeficiente, necesitamos aumentar la cantidad de grupos para poder explicar, en la mayor medida, el modo en que el *dataset* se distribuye. 

***

A diferencia de otras técnicas de Aprendizaje Supervisado, en este caso, la métrica que utilicemos va a depender del *dataset* que manejemos. Así, para *datasets* muy dispersos una métrica será más óptima que otra; mientras que para *datasets* más acotados, menos dispersos, encontraremos en una métrica en concreto la más adecuada. En general, la medida de la varianza explicada y representada en un *elbow plot* suele ser una manera relativamente fiable de comprender el número óptimo de grupos. Sin embargo, utilizar las características internas y externas de los datos para formar el número adecuado de grupos también puede ser útil. Pero ninguna métrica es mejor que las demás, simplemente explican cosas diferentes. 

                                                                                                                                         Marcos U. 