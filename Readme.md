ANALISIS DE CASO: HBL EN HOJAS DE CÍTRICOS
Entrenamiento y validación del modelo
Dado que el conjunto de datos disponible es reducido, resulta más apropiado aplicar validación cruzada k-fold en lugar de una única división en entrenamiento (80%) y prueba (20%). La razón es que, con un dataset pequeño, una sola partición puede arrojar estimaciones poco representativas del verdadero rendimiento.
Dataset 
En principio se eliminaría de los datasets, tanto de entrenamiento como el de prueba, la columna que corresponde al número de imagen, ya que la misma no representa una característica relevante para la clasificación de las hojas. Además, correspondería realizar una codificación de etiquetas para la variable “clase”, ya que la misma contiene las categorías “zinc” “magnesio” “sana” y “HBL”.
En pruebas realizadas con imágenes capturadas en condiciones de campo, el desempeño del modelo puede llegar a disminuir. Para mitigar este problema, podría considerarse que el dataset no se limite a imágenes con fondos limpios y uniformes, sino que incluya ejemplos más cercanos a la realidad de uso, en donde se contemple, por ejemplo:
•	Hojas en el árbol (con cielo, ramas, otras hojas o suelo de fondo).
•	Diferentes orientaciones (torcidas, inclinadas, de perfil).
•	Variaciones de iluminación (sombras, reflejos, luz solar directa).
•	Fotografías con cámaras y resoluciones diversas.
En el caso de que no fuera posible obtener nuevas imágenes, ya que el datset “está dado” porque es el único con el cual contamos, se puede aumentar artificialmente el dataset con transformaciones a las imágenes que ya aparecen en el mismo:
•	Variar brillo y contraste para simular diferentes condiciones de luz.
•	Alterar saturación y color para emular cámaras y climas distintos.
•	Incorporar fondos sintéticos (recortando la hoja con segmentación automática y colocándola sobre paisajes naturales).
Al considerar esta opción, conviene de igual manera realizar pruebas del modelo con el dataset aumentado artificialmente para verificar que este aumento no se haga de manera contraproducente (generando mucho ruido) y que vaya a afectar negativamente en la clasificación de las hojas.
Modelo propuesto
Un algoritmo adecuado para este escenario se considera que podría llegar a ser el Random Forest, ya que por un lado se sabe que este algoritmo se adapta bien a datasets pequeños como es el caso del caso presentado. Por otra parte, este dataset cuenta ya con clases previamente balanceadas, el mismo presenta 90 imágenes por clase/categoría en entrenamiento y 40 en validación. Teniendo en cuenta esto, no se requiere aplicar técnicas de sobre/submuestreo como por ejemplo un SMOTE.
Otra de las ventajas que se presenta con este modelo es que el mismo gestiona automáticamente las variables irrelevantes, asignándoles menor peso sin necesidad de eliminarlas manualmente. En este sentido si no se detecta con anterioridad si alguno de los descriptores morfológicos de las hojas fuere dispensable, ya que no presenta fuerte variación en su valor respecto de las 4 categorías, el modelo no se verá afectado por ello. 
En relación a lo anterior se tiene en cuenta que una de las características que presenta el Random Forest es que proporciona una estimación de importancia de variables, lo cual facilita entender qué descriptores son más relevantes en la clasificación.
Respecto a la dimensionalidad, con 9 características se llega a la conclusión de que no es necesario aplicar reducción. Ya que se tiene en cuenta además del hecho de cómo funciona el modelo (dándole importancia a las variables que considera relevante y dándole menor peso a las que no) que al analizar las características pareciera que todas contribuyen de manera significativa al modelo. 
Considerando el dataset así tal cual como fue propuesto para este trabajo, sería en principio necesario considerar también realizar la estandarización de variables. Si bien no hay diferencias notables en los rangos de valores de algunas variables resulta importante para evitar que el modelo le brinde más peso aquellas con valores superiores que a las demás. 
Métricas de evaluación
Para garantizar que la elección del modelo Random Forest y que las decisiones que hasta acá se proponen sean adecuadas se debe de garantizar que se cumpla correctamente con la tarea de clasificación de hojas. En este sentido, es fundamental realizar una evaluación rigurosa del desempeño del modelo. Esta evaluación permite determinar qué tan bien el mismo generaliza a datos no vistos, identificar posibles errores en la clasificación y comprender la contribución de cada variable al resultado final. Se cree pertinente utilizar para esto métricas como exactitud, matriz de confusión y F1-score para obtener una visión completa de la exactitud con la que predice de manera correcta el modelo. Esta evaluación no solo sirve para cuantificar el rendimiento, sino también para verificar que las transformaciones aplicadas al dataset y la selección de variables no generen ruido que afecte negativamente la clasificación de las hojas. 
Para medir el rendimiento del modelo se consideran serían adecuadas las siguientes métricas:
1.	Accuracy (exactitud global): Esta métrica indica el porcentaje de clasificaciones correctas sobre el total. Ejemplo: un valor de 0.97 significa que el 97% de las hojas fueron clasificadas correctamente.
Las siguientes métricas no resultarían tan indispensables debido a que el accuracy es confiable y hasta podría ser suficiente cuando las clases están balanceadas, sin embargo serían otros indicativos de que tan bien realmente está clasificando este modelo que se está considerando.
2.	Matriz de confusión: Muestra en detalle qué clases se clasificaron bien y cuáles se clasificaron erróneamente. Permite identificar errores críticos, por ejemplo, confundir HLB con deficiencia de zinc.
3.	Precisión, Recall y F1-score por clase
o	Precisión: de todas las veces que se predijo “HLB”, cuántas eran realmente HLB.
o	Recall (sensibilidad): de todas las hojas que realmente eran HLB, cuántas fueron detectadas.
o	F1-score: equilibrio entre precisión y recall, útil cuando los errores tienen distinto impacto.
Ultimas Observaciones:
Se podría pensar en aplicar otro modelo de clasificación como por ejemplo un Árbol de Decisión, pero se considera que Random Forest parece ser la elección más adecuada para este problema, ya que mitiga el riesgo de overfitting, que podría acarrear un árbol de decisión, y por ende ofrece un mejor desempeño para este caso. 
También se considera que no es necesario o no parece serlo aplicar PCA a este dataset ya que el mismo no tiene demasiada dimensionalidad y el modelo considerado no lo requiere de manera estricta pues evalúa aquellas variables mas relevantes.

