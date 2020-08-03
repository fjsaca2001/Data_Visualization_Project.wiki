# Introducción
Proyecto de Programación Avanzada de la carrera de Ciencias de la Computación de la Universidad Técnica Particular de Loja que presenta el uso de un análisis exploratorio de datos y visualización de datos con la finalidad de tratar un [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) generado mediante una encuesta referente al empleo del Ecuador. El objetivo del proyecto es analizar a través de distintas tecnologías tales como Scala y Apache Spark (DataFrame) las columnas presentadas en el [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) y posteriormente visualizarlas con herramientas como [Apache Zeppelin](https://zeppelin.apache.org/), [Apache Spark](https://spark.apache.org/) o [DataBricks](https://databricks.com/). Los lenguajes de programación a usar son [Java 8](https://www.java.com/es/download/faq/java8.xml) y [Scala 2.11](https://www.scala-lang.org/).

Los resultados esperados se relacionan con la obtención de diversas gráficas que manifiesten los análisis realizados y brinden información relevante que permitan una fácil comprensión y calidad de los datos expuestos.

# Descripción detallada
## 1. Creación del esquema
Como podemos visualizar nuestras columnas, podemos crear una estructura propia para nuestro _DataFrame_, para lo cual se usa una librería propia de _Apache-Spark_, la cual nos permitirá colocar el tipo de dato más conveniente para cada columna.
```scala
import org.apache.spark.sql.types._
```
Una vez importada la librería, podemos usar la funcion `StructType` para poder armar nuestra estructura y `Array` para crear un arreglo de `StructField`, donde podremos colocar el nombre de nuestra columna, el tipo de dato y un valor **_True_** o **_False_** que nos servirá para saber si la columna puede tener valores nulos. Ahora procedemos a crear nuestro esquema, nos quedará de la siguiente manera: 
```scala
val dataSchema = StructType(
    Array(
        StructField("id", DecimalType(26, 0), true),
        StructField("anio", IntegerType, true),
        StructField("mes", IntegerType, true),
        StructField("provincia", IntegerType, true),
        StructField("canton", IntegerType, true),
        StructField("area", StringType, true),
        StructField("genero", StringType, true),
        StructField("edad", IntegerType, true),
        StructField("estado", StringType, true),
        StructField("instruccion", StringType, true),
        StructField("etnia", StringType, true),
        StructField("ingreso", IntegerType, true),
        StructField("condicion", StringType, true),
        StructField("sectorizacion", StringType, true),
        StructField("ocupacion", StringType, true),
        StructField("rama", StringType, true),
        StructField("factor", DoubleType, true)
    ));
```
Pero si se desconoce el tipo de dato de cada columna, también existe la posibilidad de inferir el esquema al momento de leer el archivo con la siguiente sentencia: 
```scala
.option("inferSchema", "true")
```
## 2. Cargar DataFrame
Para realizar el análisis respectivo (EDA) al [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) se parte con la carga de un [DataFrame](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data), para ello se utiliza un elemento de spark, que es en sí un objeto, a través de una variable.

```scala 
val data = spark 
```

Se utiliza un método llamado `.read` que, valga la redundancia, leerá un archivo .csv que se le enviará posteriormente.
```scala 
.read 
```


Luego, llamamos a la funcion `.schema` al que se le enviarán la estructura ya creada en el punto anterior :
```scala 
.schema(dataSchema)
```

La segunda opción le indicará y/o afirmará a la variable que el archivo posee un encabezado o una fila de cabecera:

```scala
.option("header", "true")
```
La tercera opción indicará a la variable que las columnas presentes en el archivo están delimitadas por medio de un carácter específico (para nuestro caso es un delimitador de tabulación "\t"):
```scala
.option("delimiter", "\t")
```
Para finalizar la carga, se procede a enviar la dirección de la ubicación del archivo, sea absoluta o relativa, mediante el uso de la siguiente sentencia:
```scala
//Se debe tener en cuenta que la dirección cambia según el S.O. que uses
.csv("Dirección/Documento.csv")
```
### 2.1 Lectura del DataFrame principal
Al tener claro cada función que nos ofrece _Spark_ procedemos a crear la sentencia de código que nos ayudará a leer nuestro _DataFrame_ principal: 

```scala
 val data = spark
    .read
    .schema(dataSchema)
    .option("header", "true")
    .option("delimiter", "\t")
    .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv");
```
### 2.2 Lectura del DataFrame de Provincias
Dentro del _DataFrame_ se encuentran ubicados los códigos en las columnas de provincias, en consecuencia, es complicado trabajar con esos valores. Por tanto, se ha obtenido otro documento que cuenta con dos columnas: **codigoProvincia** y **nombreProvincia**. Al apenas constar d dos columnas podemos inferir el esquema para ahorrar código.
```scala
val province = spark
  .read
  .option("InferSchema","true")
  .option("header","true")
  .option("delimiter","\t")
  .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv")
```
### 2.3 Lectura del DataFrame de Cantones
También tenemos el mismo problema del punto anterior, pero ahora aplicado a los cantones, entonces: 
```scala
val canton = spark
  .read
  .option("InferSchema","true")
  .option("header","true")
  .option("delimiter","\t")
  .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv")
```
## 3. Unión de los DataFrames
Al tener los DataFrames separados, llega el momento de unirlos para poder trabajar mejor con los datos y obtener respuestas más eficientes.
 
Para poder unir nuestros documentos, _apache_ nos brinda funciones que nos ayudan y simplifican el trabajo. Se hace uso de la función _".join"_ que nos permite unir columnas, esta función recibe tres parámetros: el DataFrame a unir, la condición con la que se unirá y el tipo de unión a realizar.
```scala
val innerProvince = data.join(province, data("provincia") === province("codigoProvincia"), "inner")
```
Como podemos observar, vamos a unir los nombres de las provincias al nuevo DataFrame _"innerProvince"_, teniendo en cuenta que esto se hará con el código de cada provincia para evitar la inconsistencia de datos.

También se mencionó que teníamos cantones y se aplicará el mismo código, con la diferencia que nuestro DataFrame principal será _"innerProvince"_ y se almacenará en _"innerCanton"_.
```scala
val innerCanton = innerProvince.join(canton, innerProvince("canton") === canton("codigoCanton"), "inner")
```

Ahora tenemos un DataFrame con los nombres de provincias y cantones, pero tenemos dos columnas que ya no usaremos, por tanto lo correcto es eliminarlas para tener un DataFrame limpio. Se usa una función llamada `.drop`, la cual recibirá como parámetros las columnas que deseamos eliminar y se almacenará en una nueva variable llamada _"finalData"_.
```scala
val finalData = innerCanton.drop("provincia", "canton")
```
## 4. Análisis de los Datos
Como ya hemos obtenido un DataFrame ordenado y con datos que son útiles, ahora podemos realizar consultas y determinar resultados. Para eso tenemos una serie de funciones que nos permitirán realizar el proceso de análisis más adecuado según el planteamiento que se proponga.

Si tienes conocimientos en SQL, te sera muy familiar ya que no se diferencian mucho las consultas SQL con las que realizaremos aquí.
Para llevar un mejor orden con todo el trabajo realizado, hemos pleanteado diversas preguntas que hemos considerado relevantes para aplicar un EDA y trabajar en sus respectivas visualizaciones.

**Análisis 1**
```scala
finalData.where($"rama" === "16 - P. Enseñanza" && $"etnia" === "1 - Indígena").groupBy("etnia").count().show()
```
Como se puede observar, primero se llama a todos los datos, en nuestro caso, la variable que los almacena es _"finalData"_, luego se aplica un método llamado `.where()`, al que le enviaremos una operación ya sea de comparación, igualdad, etc. En nuestro caso vamos a comparar si la columna "rama" es "P. Enseñanza". También podemos agregar varias operaciones mediante los operadores _AND_ que en _spark_ es `&&` y agregamos la nueva condición. También tenemos la función `.groupBy()`, que nos permite agrupar varios  datos que se relacionan (en este caso por la "etnia"), ya que existen personas con la misma etnia y para que realizar función, debe estar de la mano de un `.count()`, el cual permite contar cuántos registros tenemos por grupo y finalmente procedemos a presentar el resultado con la función `.show`. Que en su defecto sólo mostrará 20 valores, pero que se puede modificar según la cantidad de datos que se desee visualizar.

**Análisis 2**
```scala
finalData.where($"genero" === "2 - Mujer" && $"rama" === "06 - F. Construcción").count()
```
En este análisis, aplicamos las mismas funciones pero con diferentes columna. Cabe recalcar que la función `.count()` puede funcionar de forma individual, al contrario de la función `.groupBy()` que necesita de `.count()` para llevarse a cabo.

**Análisis 3**

Ahora podemos encontrar una nueva función `.select()`, que se usa para proyectar columnas. Aquí podemos determinar que columnas queremos presentar. Después de haber aplicado el método `.where`, lo guardamos en una variable para poder usar una nueva función que irá dentro del `.select()` y es la media que en _spark_ se establece como `mean()`. Este método calculará la media de los valores que le enviemos.

```scala
val mediaEdadNE = finalData.select("edad").where($"rama" === "22 - No especificado")
mediaEdadNE.select(mean("edad")).show()
```

**Análisis 4**

Poco a poco vamos avanzando el análisis y aparecen nuevas funciones, también podemos encontrar valores mínimos y máximos como observamos en el siguiente ejemplo, que al obtener como resultado de una consulta un conjunto de datos, podemos aplicarles dos funciones `min()` y `max()`. Pero el resultado de la cabecera se verá no tendrá una correcta visualización, por eso es que también podemos colocar alias a las cabeceras a través de la funcion `.as ("")`. Se debe tener cuidado porque esta sólo funciona en el `.select()`.


```scala
val sueldo = finalData.select("ingreso").where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca")
sueldo.select(min("ingreso") as ("Sueldo mínimo"), max("ingreso") as ("Sueldo máximo")).show()
```

**Análisis 5**

Para este análisis, se pretende obtener la instrucción de las personas que corresponden a una rama específica. Para ser más precisos, la instrucción universitaria de la rama de Actividades profesionales, científicas y técnicas, para lo cual es necesario y, de cierta forma más comprensible, crear una variable llamada "higher" a la que se le enviará _"finalData"_ y mediante el uso de la función `.select()`, se escoge las columnas a trabajar, en este caso, "rama" e "intruccion", luego, se usa la función `.where()`para especificar la condición que la "rama" pertenezca al valor mencionado anteriormente, al igual que la "instrucción".

Una vez obtenido, a la variable se le asigna la función `.groupBy()` para agruparlo en función de la rama, un `.count()` necesario para el correcto funcionamiento de la función anterior y finalmente el método `.show()` con un valor booleando "false" para visualizar el valor completo de la "rama".

```scala
val higher = finalData.select("rama", "instruccion")
    .where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas" && $"instruccion" === "09 - Superior Universitario")
higher.groupBy("rama").count().show(false)
``` 

**Análisis 6**

```scala
val group = finalData.where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas" && $"ocupacion" === "02 - Profesionales científicos e intelectuales")
printf("Cantidad: %d\n", group.count())
val total = (group.count() / finalData.where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas").count().toDouble) * 100
printf("El porcentaje es de %.2f %%\n", total)
```
En este análisis nos encontramos con el cálculo de un porcentaje del número de personas que tienen una ocupación específica con respecto a una rama específica. Para ello, se crea una variable a la que se le enviará nuestro DataFrame y mediante el uso de la función `.where()` se especifica la condición que se desea obtener. Una vez obtenida, se imprime el valor de dicha condición con fines prácticos mediante el método `printf`, dentro del cual se colocará un mensaje y se le enviará, después de una coma(,) , nombre de la variable y la función `count()` que devolverá el valor total de personas que cumplen la condición.

Luego, se crea otra variable que almacenará el porcentaje del valor obtenido con respecto al valor total de la rama específica. Para obtenerlo, se divide el número de personas obtenido con la sentencia anterior para la condición inicial, para lo cual se utiliza nuestro DataFrame y con la función `.where()` se establece la condición y se usa el método `.count()` para obtener el valor total de la rama específica.

Posteriormente, se utiliza la función `.toDouble` para transformar el valor a decimal, se lo multiplica por 100 y mediante otra sentencia con el uso de `printf`, se imprime el resultado colocando el enunciado, utilizando "%.2f" para almacenar el valor obtenido y enviándolo después de una coma ",".

**Análisis 7**

Para este análisis se pretende obtener un número de personas que poseen ciertas carecterísticas que se podrían definir como "exito profesional", por tanto, se establecen condiciones en las que cabe recalcar que el valor de su salario es mayor que el de un rango establecido. Entonces, lo correcto para poder utilizar dicha condición con un valor de referencia, es obtener los valores en los que se encuentran los rangos de la columna "ingreso" y así conocer la media, el valor mínimo, máximo, etc.

* Como primer paso, se debe verificar si no existen valores nulos en los datos, por tanto se hace uso del DataFrame y de la función `.select()` oara obtener la columna "ingreso" y mediante el uso de `.groupBy()`, `.count()` y una función que nos permite ordenar los datos llamada `.sort()`, que recibe la columna por la que queremos ordenar y el tipo de ordenamiento, luego se presenta los datos mediante el uso de `.show()`. Una vez que obtenemos los valores nulos y no nulos, debemos trabajar con los que no son nulos, por tanto se crea una nueva variable llamada "notNull" que recibirá nuestro DataFrame y a través de un `.select()` y un `.where()` que  recibirá la condición de que la columna  ingreso no contenganulos mediante la sentencia `.isNotNull`. 

```scala
// Verificar si existen valores nulos en los datos
finalData.select("ingreso").groupBy("ingreso").count().sort($"count".desc).show(5)
// Seleccionar los datos que no poseen valores nulos
val notNull = finalData.select("ingreso").where($"ingreso".isNotNull)
```

El segundo paso obtener, mediante cuartiles, los valores aproximados en los que se encuentra el ingreso al que deseamos tener como referencia. para ello utilizamos las funciones `.stat`, `.approxQuantile` y generamos las variables respectivas para almacenar los datos dentro de los rangos establecidos. Cabe mencionar que el método utilizado es el de Tukey o Boxplots.

Después de lo mencionado, se generan los `.summary()` necesarios para conocer los rangos del ingreso dentro de nuestro DataFrame, y mediante una variable y el uso de un `.where()`, establecemos la condición para tomar el dato de referencia deseado.

```scala
finalData.select("ingreso").summary().show()
val quartile = notNull.stat.approxQuantile("ingreso", Array(0.25, 0.75), 0.0)
val q1 = quartile(0)
val q3 = quartile(1)
val iqr = q3 - q1
val lowerIQR = q1 - 1.5 * iqr
val higherIQR = q3 + 1.5 * iq
val lowerValue = notNull.where($"ingreso" < lowerIQR)
lowerValue.summary().show()
val higherValue = notNull.where($"ingreso" > higherIQR)
higherValue.summary().show()
val dataIQR = notNull.where($"ingreso" > lowerIQR && $"ingreso" < higherIQR)
dataIQR.select("ingreso").summary().show()
```

Como tercer paso es hacer uso del valor de referencia obtenido. Mediante una variable que almacenará los valores de nuestro DataFrame y que, con un `.filter`, filtrará valga la reduncia, los valores de nuestra condición deseada. Finalmente, se utiliza el `.where()` para colocar los datos de referencia y mediante `groupBy()`, lo agruparemos por la "rama", hacemos uso necesario del ` .count()` y con un `.show()` visualizamos los resultados

```scala
val success = finalData.filter($"rama" === "13 - M. Actividades profesionales, científicas y técnicas" && $"instruccion" === "10 - Post-grado")
success.where($"ingreso" > 1214 && $"estado"=== "6 - Soltero(a)").groupBy("rama").count().show(false)
```

**Análisis 8**

También podemos el valor de una "rama" específica dentro de cada una de las provincias que nos brinda nuestro DataFrame y así conocer donde hay mayor o menos cantidad de profesionales que ocupan dicha condición.

Para ello creamos una variable que recibirá a nuestro DataFrame y con el uso del `.select()`, obtendremos las columnas deseadas para trabajar, el `.where()` nos permitirá establecer la condición. Luego, a la variable le aplicamos el método `.groupBy()` para así agruparlo por el nombre de la provincia, utilizamos `.count()` para obtener la cantidad de personas por cada provincia y con el uso de `.sort()` y "desc", ordenamos los datos de forma descendiente y `.show()` nos permitirá obtener los valores, este método recibirá el valor de 24 porque se pretende obtener la cantidad de personas que cumplen la condición dentro de las 24 provincias del país.

```scala
val quantity = finalData.select("rama", "nombreProvincia").where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas")
quantity.groupBy("nombreProvincia").count().sort(desc("count")).show(24)
```
**Análisis 9**

De igual manera, podemos conocer un valor específico.

Se llama a la variable _"finalData"_, en donde se encuentra toda la información para la consulta, luego se usa un `.where()` que trabaja como un condicional en el que verificamos que la "rama" sea igual a la columna de "agricultura, ganadería, caza y silvicultura" y a la vez con el `&&` verificamos que la "provincia" sea igual a "Loja", cuando cumple esta relación, se usa el `.groupBy()` que agrupará los datos de acuerdo a la Provincia, luego llamamos al `count()` que nos devuelve los datos de nuestra consulta y finalmente el `.show()` para presentar la consulta. También puede recibir parámetros (en este caso un Booleano), que permitirá ver todo el contenido de la fila.

```scala
finalData.where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca" && $"nombreProvincia" === "Loja")
         .groupBy("nombreProvincia").count().show(false)

```

**Análisis 10**

Se usa el `val` para crear una nueva variable _"minEdad"_, la que contiene la data _"finalData"_, en donde se encuentra toda la información para la consulta, después con el uso de `.select()`, seleccionamos la columna a trabajar ("edad"), luego se usa el `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a la columna de "información y comunicación", finalmente hacemos llamado a la variable creada anteriormente en la que nuevamente se llama a la columna edad pero aplicando la función `min()` para presentar el valor mínimo y mediante el uso de `.show()` mostramos la consulta.


```scala
val minEdad = finalData.select("edad").where($"rama" === "10 - J. Información y comunicación")
minEdad.select(min("edad")).show()
```

**Análisis 11**

Primero llamamos a la data _"finalData"_ en donde se encuentra toda la información para la consulta, luego con el `.select()`, seleccionamos la columna "género" en la que usamos un `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a "transporte y almacenamiento" y a la vez con el `&&` verificamos que el "género" sea igual a "mujer", finalmente usamos el `.count()` que nos devuelve los datos de nuestra consulta.

```scala
finalData.select("genero").where($"rama" === "08 - H. Transporte y almacenamiento" && $"genero" === "2 - Mujer" ).count()
```

**Análisis 12**

Primero llamamos a la data _"finalData_" en donde se encuentra toda la información para la consulta, luego con el `.select()`, seleccionamos la columna a trabajar que es "anio", luego aplicamos el `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a "actividades financieras y de seguros" y a la vez con el `&&` verificamos que el "anio" sea igual a "2015", una vez echas las comparaciones se usa el `.count()` que nos devolverá los datos de la consulta realizada.

```scala
finalData.select("anio").where($"rama" === "11 - K. Actividades financieras y de seguros" && $"anio" === "2015").count()
```
## 5. Análisis detallado y visualización 
Una vez que ya sabemos como hacer consultas podemos proceder a realizar gráficas y ocupar nuevas funciones.

**Visualización 1**

En el siguiente ejemplo se está usando _"Apache-Zeppelin"_ ya que es fácil de graficar solo debemos agregar `z.show("consulta")`. Pero también podemos ver que existe una nueva función que es `.pivot()` la cual nos permite dividir los valores de la columna para tener una mejor legibilidad.

```scala
z.show(finalData.groupBy("rama").pivot("genero").count().orderBy("rama"))
```
**Visualización 2**

Así podemos graficar nuestras consultas en diferentes graficos, otro ejemplo también tenemos: 
```scala
val actividad = finalData.where($"etnia" === "1 - Indígena").groupBy("rama").count.orderBy($"count".desc)
z.show(actividad.select($"rama" as ("Actividad"), $"count" as ("Total")));
```

**Visualización 3**

Existen un sin numero de funciones para análisis de datos en el siguiente ejemplo veremos otras. Como podemos observar tenemos `.agg()` que nos permite agregar columnas o realizar operaciones, en este caso esta sacando la media con el `.mean()` al sacar la media y como es una edad solo puede ser entero es por eso que se aplica la función `.round()` que redondeara nuestro numero para posterior aplicarle un `.cast()` que es como hacer un traspaso de tipo.
```scala
val meanEdad = finalData.groupBy("rama").agg(round(mean("edad")).cast(IntegerType)).orderBy("CAST(round(avg(edad), 0) AS INT)")
z.show(meanEdad.select($"rama" as ("Actividad"), $"CAST(round(avg(edad), 0) AS INT)" as ("Edad Media")));
```

**Visualización 4**

Podemos mezclar las funciones según nuestra conveniencia teniendo en cuenta la aplicación de las mismas. Otro ejemplo: 

```scala
z.show(data.where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca")
    .groupBy("anio").pivot("genero").agg(round(avg("ingreso")).cast(IntegerType)).orderBy("anio"));
```

**Visualización 5**

Para ampliar y obtener de mejor foma los datos deseados, se genera una nueva variable que permitirá obtener más valores de la variable seleccionada y mediante un `.pivot` que permite presentar los resultados de forma más comprensible, se encapsulará todo mediante la sentencia `z.show()` y así podremos obtener una visualización más precisa de nuestro planteamiento.

```scala
val higher2 = finalData.select("rama", "instruccion").where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas")
z.show(higher2.groupBy("rama").pivot("instruccion").count().orderBy("rama"))
```

**Visualización 6**

Una de las mejores maneras de representar el porcentaje es mediante los diagramas de pastel y con el uso de `.pivot` y `z.show()` resulta sencillo obtener una gráfica que nos permita representarlo. Para ellos y ampliando nuevamente el análisis planteado, se crea una nueva variable y con el envío del DataFrame y el uso del `.where()` ampliamos la condición  para así, con el uso de dicha variable enviarlo al `z.show()`, usar un `.groupBy()`, un  `.count()` y un `.orderBy()` respectivo.

```scala
val group2 = data.select("rama", "ocupacion").where($"rama" === "13 - M. Actividades profesionales, científicas y técnicas")
z.show(group2.groupBy("rama").pivot("ocupacion").count().orderBy("rama"))
```

**Visualización 7**

Gracias al uso de los datos referenciados, este análisis es sumamente sencillo de establecer, basta con encapsular toda la sentencia establecida anteriormente en  `z.show()` y con las funciones de `.groupBy()`, `count()` y `orderBy()` y  así se obtendrá una gráfica que puede ser modifica  en función  del tipo que más  sea eficiente para visualizar.

```scala
val success2 = finalData.select("rama", "instruccion", "estado")
    .where($"instruccion" === "10 - Post-grado" && $"ingreso" > 1214 && $"estado" === "6 - Soltero(a)").sort(desc("rama"))
z.show(success2.groupBy("rama", "estado").pivot("instruccion").count().orderBy("rama"))
```

**Visualización 8**

Al igual que en el punto anterior, sólo  se necesita el uso de `z.show()` para visualizar la gráfica deseada, enviándole la variable obtenida en el análisis, haciendo uso  de ` groupBy()` y recibiendo este  el nombre de la provincia, el  uso de `.pivot` para ordenar por "rama", el uso necesario de `.count()` y `orderBy()` para conseguir que los valores se obtengan ordenandos en función del nombre de la provincia.

```scala
z.show(quantity.groupBy("nombreProvincia").pivot("rama").count().orderBy("nombreProvincia"))
```
**Visualización 9**

Con el `val` se crea la variable "maxIngreso" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "anio" y con el `.pivot()` separamos los valores de la columna "estado", después usamos la función `.max()` que presenta el valor máximo y hacemos llamado a la columna "ingreso" para luego ordenar de nuevo con el `.orderBy()` según "anio", finalmente con la función `z.show()` hacemos llamado a la variable "maxIngreso" y nos presentara la gráfica de la consulta.
```scala
val maxIngreso = finalData.groupBy("anio").pivot("estado").max("ingreso").orderBy("anio")
z.show(maxIngreso)
```

**Visualización 10**

Con el `val` se crea la variable "maxGenero" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "anio"  y con el `.pivot()` relacionamos la columna "género", luego usamos la función `.max` que presenta el valor máximo según la columna "ingreso" para luego ordenar otra vez según "anio", finalmente con la función `z.show()` hacemos llamado a la variable "maxGenero" y nos presentara la gráfica de la consulta
```scala
val maxGenero = finalData.groupBy("anio").pivot("genero").max("ingreso").orderBy("anio")
z.show(maxGenero)
```

**Visualización 11**

Con el `val` se crea la variable "etnias" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego con la función `.select`, seleccionamos la columnas "etnia" e "ingreso" a las que gracias al `.groupBy()` se las agrupara según la columna "etnia" para luego aplicar un `.avg()` que sirve para calcular el promedio de la columna "ingreso" y se usa el `.sort()` para ordenar la columna "ingreso", pero aplicando la función `desc`, para que se presente en orden descendente finalmente con la función `z.show()` hacemos llamado a la variable "etnias" y nos presentara la gráfica de la consulta
```scala
val etnias = finalData.select($"etnia", $"ingreso").groupBy("etnia").avg("ingreso").sort(desc("avg(ingreso)"))
z.show(etnias)
```

**Visualización 12**

Con el `val` se crea la variable "etnias" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "rama"  y con el `.pivot()` relacionamos la columna "género", luego usamos la función `.max` que presenta el valor máximo según la columna "ingreso" para luego ordenar los datos según la columna "rama", finalmente con la función `z.show()` hacemos llamado a la variable "ingresoRama" y nos presentara la gráfica de la consulta.
```scala
val ingresoRama = finalData.groupBy("rama").pivot("genero").max("ingreso").orderBy("rama")
z.show(ingresoRama)
```
## 6. Trabajando con MySQL
También podemos trabajar con MySQL y realizar una serie de consultas. Para ello primero debemos crear una vista temporal para poder acceder a sus columnas.
```mysql
finalData.createOrReplaceTempView("MySQLTable")
```
Ahora con la ayuda de `spark.sql()` podemos realizar las consultas tal como se realizan si solo estuviéramos con MySQL
### Promedio de edad de toda la encuesta
Como estamos usando MySQL tenemos funciones propias del lenguaje que nos servirán, tales como `select()` que sirve para proyectar solo ciertas columnas, `AVG()`que sirve para calcular el promedio y el `from` que tenemos que indicarle la tabla de la que vamos a realizar la consulta. Con la ayuda del `.show()` podemos presentar los resultados.
```mysql
spark.sql("""
    SELECT AVG(ms.edad)
    FROM MySQLTable ms
    """).show()
```
### Consulta que devuelve el número de hombres y mujeres casados a los 18 años
Para esta consulta usaremos `COUNT()` que permitirá contar todas las filas según lo que vayamos a agrupar `group By()`, además, vamos a descartar algunas opciones lo cual se hace con la ayuda de un `WHERE()` y se procede a presentar. 
```mysql
spark.sql("""
    SELECT count(*), ms.genero
    FROM MySQLTable ms
    WHERE ms.estado = '1 - Casado(a)' AND ms.edad = 18
    GROUP BY ms.genero
    """).show()
```

### Consulta que devuelve el número de hombres y mujeres que tienen un Post-grado dentro de cada provincia
En esta columna hemos agregado una nueva función que es `order By()` que nos permite ordenar los valores.
```mysql
spark.sql("""
    SELECT COUNT(*), ms.genero, ms.nombreProvincia
    FROM MySQLTable ms
    WHERE instruccion = '10 - Post-grado'
    GROUP BY ms.genero, ms.nombreProvincia
    ORDER BY ms.nombreProvincia 
    """).show(48, false)
```
### Consulta que devuelve el número de hombres y mujeres que tienen un Post-grado dentro de cada provincia
Al igual que la consulta anterior se han aplicado las mismas funciones pero con diferentes objetivos.
```mysql
spark.sql("""
    SELECT COUNT(*), ms.genero, ms.nombreProvincia
    FROM MySQLTable ms
    WHERE instruccion = '10 - Post-grado'
    GROUP BY ms.genero, ms.nombreProvincia
    ORDER BY ms.nombreProvincia 
    """).show(48, false)
```
### Consulta que devuelve el número total de desempleados por cada provincia
Para esta consulta usamos una función `LIKE "%Desempleo%"` la cual nos dice: todas las columnas que tengan en algún lado la palabra Desempleo, Donde `%` significa: cualquier carácter antes o después, según se lo aplique. 
```mysql
spark.sql("""
    SELECT ms.nombreProvincia, COUNT(*)
    FROM MySQLTable ms
    WHERE ms.condicion LIKE '%Desempleo%'
    GROUP BY ms.nombreProvincia
    ORDER BY 2 DESC
    """).show(24, false)
```
