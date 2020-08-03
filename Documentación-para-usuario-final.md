# Introducción
En esta sección se presentan los resultados obtenidos a partir de los análisis estadísticos y las herramientas  utilizadas para el correcto y acorde proceso del Análisis Exploratorio de Datos. Este apartado está dedicado al conocimiento general de los datos analizados, por tanto, sus detalles serán presentados de una forma sencilla y lo más legible posible.

## Explicación de los resultados obtenidos en base a las preguntas planteadas
Las preguntas planteadas se presentan a continuación y los resultados obtenidos se presentan mediante gráficas, facilitando la interpretación de los mismos y reflejando el uso correcto de las herramientas utilizadas.

* ¿Cuál es la frecuencia de hombres y mujeres existentes en las distintas categorías de ramas de actividad?
¿Cómo se obtuvo?

Se parte de la lectura los datos y analizar las columnas con las que vamos a trabajar, en este caso, la rama actividad fue la seleccionada y después relacionada con loslos valores del género, hombre y mujer respectivamente. Los datos se cuentan mediante las funcionen que brindan las herramientas utilizadas y se ordenan para poder representar la gráfica. Es importante resaltar las diferencias de valores en cuanto a numero de trabajadores en las distintas ramas de actividad y deducir varias conclusiones. 
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v1.jpeg)
* ¿Cuál es la actividad a la que se dedican las personas que son de etnia "Indígena"?

Analizamos las columnas con las que vamos a trabajar, seleccionamos solo las filas cuyo valor es Indígena, los agrupamos por la rama de actividad y los contamos. Para visualizar mejor lo ordenamos de manera descendente. Se investigo esto ya que la raza Indígena es muy criticada. Se considero importante hablar de ella.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v2.jpeg)
* ¿Cuál es la media de edad en cada área?

Para esta pregunta identificamos las columnas, sacamos la mediana de la edad y como nos daba un decimal la redondeamos. Para la presentación la ordenamos por la media de la edad. Debemos tener en cuenta que para entrar a un trabajo estable en su gran mayoría te piden años de experiencia por eso calcularemos una medie de edad para cada rama.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v3.jpeg)
* ¿Cuál es el cambio de sueldo según los años en la rama A. Agricultura, ganadería caza y silvicultura y pesca?

Enfocándonos en la columna rama actividad y descartando las que no sean A. Agricultura, ganadería caza, silvicultura y pesca. los agrupamos por el año y dividimos por genero para tener dos gráficas. Ordenamos por el año para una mejor apreciación. Los ingresos son muy importantes y es necesario ver como se ah ido cambiando con el paso de los años
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v4.jpeg)
* ¿Cuántas personas que trabajan en la rama de Actividades profesionales, científicas y técnicas poseen una instrucción Superior Universitario?

Es interesante conocer el nivel de educación que se tiene por las distintas ramas de trabajo, sobre todo si se trata de por lo menos un título universitario al momento de buscar un trabajo por ejemplo; para poder responder a esta cuestión, nos debemos enfocar en 2 condiciones, seleccionar solo la rama que deseamos conocer y el  título  de nuestro interés. Lo relevante de  esta consulta es  que está enfocada a una rama científica, por tanto, es de esperarse que exista una gran cantidad de profesionales con esta condición.
Y como era de esperarse, la gráfica muestra una gran cantidad de profesionales con ese título
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v5.jpeg)
* ¿Qué cantidad y qué porcentaje ocupan las personas profesionales científicos e intelectuales dentro de la rama de Actividades profesionales, científicas y técnicas?

Últimamente se ha visto un incremento notorio dentro de las ocupaciones apegadas a la ciencia, llegando así a ocupar el mayor porcentade de rama de trabajo en demanda. Para poder obtener estos porcentajes, nos debemos enfocar en las columnas deseas al  igual que el punto anterior para así realizar un conteo total de los que cumplen esa condición, luego, se cuenta el valor total de las personas que trabajan en  dicha rama para así hacer una división  entre ambas y  una multiplicación por 100 para obtener el resultado esperado.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v6.jpeg)
* ¿Cuántas personas pertenecientes a la rama de Actividades profesionales, científicas y técnicas tienen un Post-grado, son solteros y sueldo superior al rango establecido?

Para obtener este planteamiento, se relacionó las 3 variables necesarias para cumplir la condición y el rango establecido se lo obtuvo partiendo de una fórmula y funcionen que nos brindan las herramientas usadas, para así, una vez obtenido el valor de referencia, hacer un conteo simple de los individuos que cumplen esas condiciones. Aquí se refleja, debido al poco número de personas, lo complicado que puede llegar a ser conseguir un posible "éxito profesional".
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v7.jpeg)
* ¿Cuál es la cantidad de personas que trabajan dentro de la rama Actividades profesionales, científicas y técnicas dentro de cada provincia?

Tan simple y preciso como se plantea, es importante conocer la cantidad de personas que trabajan en cada provincia dentro de esta rama para así conocer los picos más altos y más bajos de esta rama. Para ello basta con seleccionar la rama deseada y relacionarla mediante una agrupación con la provincia, de tal manera que al momento de contar los valores, estos estén  relacionados con cada una de las 24 provincias existentes dentro de nuestros datos.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v8.jpeg)
* ¿Cuál es el ingreso laboral máximo de las personas según su estado civil?
 
Es importante saber la producción en nuestra ciudad en cuanto a la agricultura es por eso que Se lee el archivo que contiene la información con la que se trabajará, se agrupan los datos según el año y según el estado civil de la persona, para después mostrar los máximos ingresos laborales según el estado civil de las personas ordenándolos según cada año y así presentarlos en gráficas.

La importancia de esta consulta es para conocer si en el ingreso laboral existe una igualdad según el género de la persona, para lo que se obtuvo, que las personas de sexo masculino generan más ingresos en los últimos 5 años a excepción del 2016 y conforme avanzan los años, la igualdad se va dando poco a poco.

![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v9.jpeg)
* ¿Cuál es el ingreso laboral máximo de las personas según su género?

Al ser un tema muy interesante para algunas personas que les apasiona esta rama podemos deducir un cierto rango de edad. Se lee el archivo que contiene la información con la que se trabajará, luego agrupamos los datos según el año y según el género de la persona, para que muestre los máximos ingresos laborales que tienen las personas según su género y se los ordena acorde a cada año para así presentarlos en la gráfica.

La importancia de esta consulta es para conocer si en el ingreso laboral existe una igualdad según el género de la persona, para lo que se obtuvo, que las personas de sexo masculino generan más ingresos en los últimos 5 años a excepción del 2016 y conforme avanzan los años, la igualdad se va dando poco a poco.

![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v10.jpeg)
* ¿Cuál es el promedio de ingreso laboral de las personas según su etnia?

Las mujeres han sufrido mucho abuso por parte del sexo opuesto es por eso que determinaremos si eso sigue sucediendo o no. Se lee el archivo que contiene la información con la que se trabajará, luego seleccionamos la columna de etnias e ingresos laborales, al ingreso le sacaremos promedio y se lo ordenará de forma descendente para finalmente presentarlo en una gráfica.

Esta consulta es relevante dado que en nuestro país existen muchas etnias y estas son parte de nuestros orígenes entonces sacamos un promedio de los ingresos laborales de cada una de las etnias, aunque en los resultados se obtuvo que los que generan más ingresos están definidos como "otros" por lo que quedaría en primer lugar las personas de etnia blanca y en último lugar las personas de etnia indígena.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v11.jpeg)
* ¿Cual es el ingreso labora máximo de las personas según su genero en las distintas ramas?

Se lee el archivo que contiene la información con la que se trabajará, se lo agrupa según las distintas ramas de las personas y según su género, después se saca el máximo ingreso laboral y los ordenamos acorde a cada rama, así obtenemos los valores y los graficamos.

Esta consulta es importante porque es más amplia a una realizada anteriormente en la que obtenemos datos de los ingresos laborales de personas según su género pero en cada rama que esta registra, para lo que se obtuvo que en unas lideran el género masculino y en otras el género femenino, lo que debería darse por paridad, para que exista la igualdad de género en el ámbito laboral.
![](https://github.com/fjsaca2001/Data_Visualization_Project/blob/master/images/v12.jpeg)