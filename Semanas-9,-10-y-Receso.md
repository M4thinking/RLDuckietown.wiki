# SEMANA 9

#### ¿Qué hicimos para comenzar el proyecto?
Se fijaron las fechas importantes para entrega de avances, primer prototipo, bitácoras, entrega final y presentación final. Se repasó en el concepto de aprendizaje reforzado visto en anteriores capacitaciones y se aterrizó esta idea a nuestro proyecto de aprendizaje reforzado para la conducción autónoma mediante una serie de videos introductorios.

#### Cambios en el equipo
Se profundizó la comunicación entre integrantes y tutores, llegando a diversos acuerdos en la fechas concretadas, para ello se utilizó Doodle. En el caso de los tutores, se conversó a fondo la función de cada uno siendo Enzo el coordinador y Christopher el tutor en la materia.

![Doodle para gestionar primera reunion](https://i.imgur.com/b8clOPb.png)

#### Qué haremos esta semana
Organizaremos el trabajo próximo con la aplicación **Trello** especificando tareas concretas, fechas concretas y personas concretas,  e instalaremos las librerías necesarias para llevar acabo la implementación de las redes neuronales convolucionales.

#### Trabajos realizados
El 15/11 realizamos nuestra primera capacitación con Cristopher Gomez, en la cual tratamos los temas de redes neuronales convolucionales y cómo implementarlas con las librerías de **TensorFlow** y **Keras** en python. 

# SEMANA 10

#### Previo al código
Aprovechando el tiempo después de las capacitaciones, el miércoles 18 instalamos las librerías necesarias, creamos un repositorio Git e investigamos los comandos para guardar los cuadros del simulador como imágenes. 

#### Momento sin corbata
A través de Doodle, nos pusimos de acuerdo en una fecha disponible para poder avanzar en el proyecto y cumplir con las metas de esta semana. Agendamos una reunión el 22/11 donde perfeccionamos el repositorio de Git, así como el Trello usando la metodología japonesa de organización Kanban. 

#### The real working process
Avanzamos con nuestro primer código, adaptando uno de los vistos en las capacitaciones (mov_duckiebot.py) para poder capturar las imágenes y velocidades necesarias para nuestro modelo de aprendizaje. Así nació recorder.py, un programa con la finalidad de obtener los datos requeridos para el entrenamiento del modelo, el cual una vez terminado parcialmente se subió al git para que todos pudieran acceder a los cambios. 

# SEMANA DE RECESO

#### Previo al código
Tuvimos una larga discusión sobre cómo implementar el traspaso de data a variables que se pudieran leer, y con ayuda de Christopher llegamos a la conclusión de que lo mejor sería implementar arreglos que se llenaran iterativamente y que al finalizar el programa se guardara un archivo de texto con las velocidades. 

#### Momento sin corbata
Nos pusimos de acuerdo en juntarnos en dos fechas claras, el 26/11 y 27/11 para trabajar en el programa y en la wiki con fecha de entrega 2/12. 

#### The real working process
Perfeccionamos el código recorder.py para complementarlo con el nuevo archivo reader.py, capaz de almacenar la información en vectores compatibles con la red neuronal. Se comenzó el arquetipo de la red neuronal en un archivo llamado neural.py trabajando por primera vez con las librerías de Tensorflow y Keras, e implementando las primeras capas densas de convolución. Por último, se actualizó el repositorio en git y se trabajó en la wiki. 







