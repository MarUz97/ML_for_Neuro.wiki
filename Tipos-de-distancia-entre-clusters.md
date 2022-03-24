Después de pre-procesar los datos y de correlacionarlos entre sí, llega la hora de agruparlos en *clusters*. A la hora de producir el *linkage* o enlace entre elementos para ir conglomerándolos, tenemos que tener en cuenta la distancia entre ellos. Esta distancia puede ser medida de diferentes formas. Existen un número elevado de distancias que se pueden utilizar, pero nombraré las más comunes:

### Distancia euclídea

La distancia ordinaria o distancia entre dos agrupaciones en un espacio euclídeo, esta medida de la distancia es la que más comúnmente se utiliza y la que la mayoría de los métodos de *linkage* utilizan. Es la medida estándar. 

### Distancia de Manhattan

También llamada distancia de ciudad, esta medida sustituye a la euclídea considerando la distancia entre dos puntos como la suma de las diferencias absolutas entre sus coordenadas; la distancia entre dos puntos es el camino más corto entre sus coordenadas sin ser una línea recta lo que los una. Recibe su nombre por tener un funcionamiento parecido a comprender la distancia entre dos puntos del distrito de Manhattan, donde dicha distancia no va a ser una línea recta sino la diferencia entre sus coordenadas pasando por el menor número de calles posible. Es una medida de mayor relevancia en agrupaciones no lineales. 

### Distancia de Minkowski

Esta distancia, una generalización surgida de ambas métricas anteriores, mide la distancia entre dos puntos dentro de un espacio vectorial normalizado. Es, pues, una generalización para todo tipo de agrupaciones. 

### Distancia de Chebychev

Esta distancia, o métrica máxima, es la distancia entre dos puntos, definida en un espacio vectorial, como la mayor diferencia entre cualquiera de sus dimensiones coordenadas. Simplificado, es la distancia mínima entre un punto y cualquiera de los puntos, dentro de las dimensiones coordenada, del otro punto. Es algo así como la distancia entre un punto y la proyección del otro. Es una métrica inyectiva, sujeta a una norma uniforme. 

***

**Recomendación**: utilizar siempre la distancia euclídea, porque la mayoría de los métodos de enlazado utilizan esta distancia. Si se quisiera utilizar otras, sería reconociendo que solamente se podrán utilizar una mínima parte de los métodos de *linkage*. 

                                                                                            Marcos U. 