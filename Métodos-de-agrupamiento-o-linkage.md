Una vez tenemos las distancias entre grupos, el modelo comienza a iterar sobre ellos, uniéndolos en función de dichas distancias y evaluándo los *clusters* formados hasta que todos los puntos se encuentran enlazados entre sí. Los diferentes clusters formados, sin embargo, se desarrollan en torno a unas directrices, dependiendo del método de *linkage* o agrupación escogido. Existen numerosas maneras, pero comentaré las más comunes:

![Métodos](https://user-images.githubusercontent.com/89985268/159907103-b487d40e-3779-4543-97d8-b0d2106b5084.png)

### Método *Single*

También llamado algoritmo del punto más cercano, los grupos se van formando teniendo en cuenta la distancia mínima entre grupos: se van seleccionando los grupos en función de la distancia mínima entre cualquiera de los puntos de un grupo con cualquiera de los puntos del otro grupo. Así, los clusters que se forman son los más cohesionados posible en función de un parámetro, de manera sencilla. Es el sistema más simple, y, por lo tanto, no tiene en consideración otras medidas, pero suele ser útil de manera preliminar. Como desventaja, este método puede producir clusters muy alargados y solapados, por la importancia que le da a la cohesión de los puntos. Es útil en *datasets* pequeños o muy compactos. 

### Método *Complete*

También llamado algoritmo del punto más lejano (o algoritmo de Voor Hees), va agrupando los puntos en función de la mayor distancia posible entre un punto dentro de un grupo y cualquiera de los otros puntos del otro grupo. Aunque es menos susceptible a ruidos y a errores de agrupación que el método *Single* (ya que recoge toda la información posible, incluída la de los *outliers*), tiende a agrupar los datos de manera masiva, formando *clusters* grandes y muy generales; los grupos con poca distancia entre sí suelen ser agrupados juntos, con lo que pierde información por la generalización. Es un buen método para agrupar *datasets* muy dispersos. 

### Método *Average*

También llamado algoritmo UPGMA (*Unweighted Pair Group Method with Aritmetic Mean*), utiliza la distancia entre todos los puntos de un grupo, de manera completa (sin darle un peso concreto a ninguno de los puntos), y todos los puntos del siguiente grupo para, mediante una media aritmética, calcular la similitud entre grupos. Es una medida intermedia de las dos anteriores, que permite el manejo de outliers sin producir grandes grupos que impliquen una pérdida de información. Al ser un método intermedio de los dos anteriores, ni permite el manejo de *datasets* muy dispersos ni muy compactos, con lo que suele ser un buen método generalizable, pero no para situaciones concretos. 

### Método *Weighted*

También llamado algoritmo WPGMA (*Weighted Pair Group Method with Aritmetic Mean*), a diferencia del método *average*, este método aplica un peso a cada una de las uniones en función de la distancia entre los grupos: a mayor similitud entre grupos, más "potente" es su unión, y, por lo tanto, mayor es el peso aportado de dicha unión a las subsiguientes agrupaciones. Así, con este método, los grupos más similares tienden a agruparse de manera más sólida que los menos similares. Es un método más "pegajoso", porque con cada iteración, los grupos muy juntos van a quedarse siempre juntos; el error que se pueda cometer en las primeras iteraciones se va a mantener en el tiempo, pero permite mantener los grupos que, con seguridad, se encuentran fuertemente relacionados. 

### Método *Centroid* y *Median*

Para este algoritmo, los grupos se forman en función de la distancia de los posibles centroides de cada agrupación. Así, a medida que cada iteración va formando grupos, las comparaciones se van formando en relación a dicho centroide, que va cambiando conforme el grupo va cambiando. Es una distancia parecida a la UPGMA, pero con un punto intermedio en el espacio, no un punto intermedio matemático (como puede ser la media aritmética o la ponderada). Por lo tanto, este método depende del *dataset* utilizado: agrupaciones muy dispersas van a sufrir una deriva asociada al centroide; mientras que agrupaciones muy compactas no se van a ver tan afectadas por la formación de dicho centroide. Alternativamente, encontramos el **método *Median***, que utiliza la mediana de los puntos, no el centroide, acentuando el impacto negativo que puede provocar en agrupaciones muy dispersas. 

### Método *Ward*

Quizá el más sofisticado de todos estos métodos, utiliza el algoritmo de varianza mínima de Ward para calcular la similitud entre grupos, creando grupos compactos y uniformes. En este caso, calcula la distancia entre cada punto de un *cluster* y la media aritmética de dicho *cluster*. A partir de esta medida, calcula la diferencia cuadrática de dichos valores, los combina, y utiliza dicha combinación para calcular la similitud entre *clusters*. Es, por lo tanto, el algoritmo más exigente computacionalmente, al tener dos sub-algoritmos encapsulados: distancia interna de los grupos y distancia externa entre grupos. Permite medir la varianza entre grupos, y, por lo tanto, la similitud entre los mismos de manera directa (no como los demás algoritmos, que miden la distancia entre grupos como una medida indirecta de la similitud). Como desventajas, a parte del enorme coste computacional que, muchas veces, no merece la pena, encontramos que trabaja relativamente mal con grupos no lineales, que no se agrupan de manera globular. 

***

**Recomendación**: los métodos *centroid*, *median* y *Ward* no funcionan con ninguna distancia que no sea euclídea, por utilizar medidas espaciales dentro del algoritmo. El resto si permite cambiar de medida de distancia. El método *Ward* es el más completo, pero hay que tener en cuenta la carga computacional. Para todo lo demás, considerar utilizar los métodos *single* (por ser el más sencillo computacionalmente y el que de manera directa más información te puede dar.  Suele ser útil para explorar los datos de manera preliminar) y *average* (permite evitar el efecto de *outliers* sin tener que depender de métodos tan generalistas como el *complete*). 
   
                                                                                        Marcos U. 