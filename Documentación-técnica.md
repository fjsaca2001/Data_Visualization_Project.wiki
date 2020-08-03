# Introducción
Proyecto de Programación Avanzada de la carrera de Ciencias de la Computación de la Universidad Técnica Particular de Loja que presenta el uso de un análisis exploratorio de datos y visualización de datos con la finalidad de tratar un [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) generado mediante una encuesta referente al empleo del Ecuador. El objetivo del proyecto es analizar a través de distintas tecnologías tales como Scala y Apache Spark (DataFrame) las columnas presentadas en el [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) y posteriormente visualizarlas con herramientas como [Apache Zeppelin](https://zeppelin.apache.org/), [Apache Spark](https://spark.apache.org/) o [DataBricks](https://databricks.com/). Los lenguajes de programación a usar son [Java 8](https://www.java.com/es/download/faq/java8.xml) y [Scala 2.11](https://www.scala-lang.org/).

Los resultados esperados se relacionan con la obtención de diversas gráficas que manifiesten los análisis realizados y brinden información relevante que permitan una fácil comprensión y calidad de los datos expuestos.

# Descripción detallada
## 1. Creación propia de un esquema
Como podemos visualizar nuestras columnas, podemos crear una estructura propia para nuestro _DataFrame_ para lo cual se usa una librería propia de _Apache-Spark_. La cual nos permitirá colocar el tipo de dato mas conveniente para cada una de nuestras columnas
```scala
import org.apache.spark.sql.types._
```
Una vez importada la librería, podemos usar la funcion `StructType` para poder armar nuestra estructura y `Array` para crear un arreglo de `StructField`, donde podremos colocar el nombre de nuestra columna, el tipo de dato y un valor **_True_** o **_False_** que nos servirá para saber si la columna puede tener valores nulos, Ahora procedemos a crear nuestro esquema, el cual nos quedara de la siguiente manera: 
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
Pero si no sabes el tipo de dato de cada columna también tienes la opción de inferir el esquema, lo cual puedes hacerlo al momento de leer el archivo con la siguiente linea: 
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
### 2.1 Lectura del DataFrame Principal
Al tener claro cada función que nos ofrece _Spark_ procedemos a crear la sentencia de código que nos ayudara a leer nuestro _DataFrame_ principal: 

```scala
 val data = spark
    .read
    .schema(dataSchema)
    .option("header", "true")
    .option("delimiter", "\t")
    .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv");
```
### 2.2 Lectura del DataFrame de Provincias
Como en nuestro _DataFrame_ tenemos códigos en las columnas de provincias es complicado trabajar con esos datos, es por eso que se ah obtenido otro documento el cual cuenta con dos columnas(Código de Provincia Y Nombre de Provincia). Como son solo dos columnas podemos inferir el esquema para ahorrar código.
```scala
val province = spark
  .read
  .option("InferSchema","true")
  .option("header","true")
  .option("delimiter","\t")
  .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv")
```
### 2.3 Lectura del DataFrame de Cantones
También tenemos el mismo problema del punto anterior pero ahora aplicado a los cantones, Entonces: 
```scala
val canton = spark
  .read
  .option("InferSchema","true")
  .option("header","true")
  .option("delimiter","\t")
  .csv("/Users/User/Documents/Datos_ENEMDU_PEA_v2.csv")
```
## 3. Unión de los DataFrames
Como en el punto 2 explicamos que tenemos documentos separados. Llega el momento de unirlos para poder trabajar mejor con los datos y obtener respuestas eficientes.
 
Para poder unir nuestros documentos _apache_ nos brinda funciones que nos ayudaran y simplifican el trabajo. Primero usamos la función _".join"_ que nos permite unir columnas, Esta función recibe tres parámetros. El DataFrame a unir, la condición con la que se unirá y el tipo de unión a realizar.
```scala
val innerProvince = data.join(province, data("provincia") === province("codigoProvincia"), "inner")
```
Como podemos observar en el código anterior vamos a unir los nombres de las provincias al nuevo DataFrame _"innerProvince"_ teniendo en cuenta que esto se hará con el código de cada provincia para evitar la inconsistencia de datos.

Ahora como también se menciono que teníamos cantones se aplicara el mismo código con la diferencia que nuestro principal sera _"innerProvince"_ de las columnas y se almacenara en _"innerCanton"_.
```scala
val innerCanton = innerProvince.join(canton, innerProvince("canton") === canton("codigoCanton"), "inner")
```

Ahora tenemos un DataFrame con los nombres de provincias y cantones, pero tenemos dos columnas que ya no usaremos es por eso que mejor sera borrarlas para que no ocupen espacio. Es por eso que ahora usaremos una función llamada `.drop` la cual recibirá de parámetros las columnas que deseamos eliminar y la almacenaremos en una nueva variable llamada _"finalData"_.
```scala
val finalData = innerCanton.drop("provincia", "canton")
```
## 4. Análisis de los Datos
Como ya hemos obtenido un DataFrame ordenado y con datos que son útiles. Ahora podemos realizar consultas y determinar resultados. Para eso tenemos una serie de funciones que nos ayudaran.

Si tienes conocimientos en SQL este te sera muy familiar ya que no se diferencian mucho las consultas SQL con las que realizaremos aquí.

Para poder partir con la explicación veremos este ejemplo: 
```scala
finalData.where($"rama" === "16 - P. Enseñanza" && $"etnia" === "1 - Indígena").groupBy("etnia").count().show()
```
Como podemos observar el código anterior, primero llamamos a todos los datos en nuestro caso _"finalData"_ posterior usamos un `.where()` al que le enviaremos una operación ya sea de comparación, igualdad, etc. En nuestro caso vamos a comparar si la columna "rama" es "P. Enseñanza". También podemos agregar varias operaciones. Lo cual hacemos con en operador _AND_ que en _spark_ es `&&` y agregamos la nueva condición. Cambien tenemos la función `.groupBy()` que nos permite agrupar varios  datos que se relacionan en este caso por la "etnia" ya que existen personas con la misma etnia y para que esta funciones debe estar de la mano de un `.count()`, el cual permite contar cuantos registros tenemos por grupo y finalmente procedemos a presentar el resultado con la función `.show`.
```scala
finalData.where($"genero" === "2 - Mujer" && $"rama" === "06 - F. Construcción").count()
```
Ahora bien aplicamos las mismas funciones pero con diferentes columnas cabe recalcar que se explico en el anterior que la función `.count()`, si puede ir solo no como el `.groupBy()`.

Ahora podemos encontrar una nueva función `.select()` que se usa para proyectar columnas. Aquí podemos determinar que columnas queremos presentar. Después de haber hecho también el `.where` lo guardamos en una variable para poder usar una nueva función la cual va dentro del `.select()` y es la media que en _spark_ es `mean()`. Calculara la media de los valores que le enviemos. 
```scala
val mediaEdadNE = finalData.select("edad").where($"rama" === "22 - No especificado")
mediaEdadNE.select(mean("edad")).show()
```
Poco a poco vamos avanzando el análisis y aparecen nuevas funciones, También podemos encontrar valores mínimos y máximos como observamos en el siguiente ejemplo, que al obtener un como resultado de una consulta un conjunto de datos podemos aplicarles dos funciones `min()` y `max()`. Pero el resultado de la cabecera se vera feo es por eso que también podemos colocar alias a las cabeceras y esto se hace gracias a la funcion `.as ("")`. Se debe tener cuidado porque esta solo funciona en el `.select()`.
```scala
val sueldo = finalData.select("ingreso").where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca")
sueldo.select(min("ingreso") as ("Sueldo mínimo"), max("ingreso") as ("Sueldo máximo")).show()
```
# Royer Tu Parte Aquí

Se llama a la data _"finalData"_ en donde se encuentra toda la información para la consulta, luego se usa un `.where()` que trabaja como un condicional en el que verificamos que la "rama" sea igual a la columna de "agricultura, ganadería, caza y silvicultura" y a la vez con el `&&` verificamos que la "provincia" sea igual a "Loja", cuando cumple esta relación, se usa el `.groupBy()` que agrupara los datos de acuerdo a la Provincia, luego llamamos al `count()` que nos devuelve los datos de nuestra consulta y finalmente el `.show()` para presentar la consulta, teniendo en cuenta que también puede recibir parámetros en este caso un Booleano que permitirá ver todo el contenido de la fila.

```scala
finalData.where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca" && $"nombreProvincia" === "Loja")
         .groupBy("nombreProvincia").count().show(false)

```
Se usa el `val` para crear una nueva variable _"minEdad"_, la que contiene la data _"finalData"_ en donde se encuentra toda la información para la consulta, después con el `.select()` seleccionamos la columna a trabajar que en este caso es la de "edad", luego se usa el `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a la columna de "información y comunicación", finalmente hacemos llamado a la variable creada anteriormente en la que nuevamente se llama a la columna edad pero aplicando la función `min()` para presentar el valor mínimo y con el `.show()` mostramos la consulta.

```scala
val minEdad = finalData.select("edad").where($"rama" === "10 - J. Información y comunicación")
minEdad.select(min("edad")).show()
```
Primero llamamos a la data _"finalData"_ en donde se encuentra toda la información para la consulta, luego con el `.select()`, seleccionamos la columna "género" en la que usamos un `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a "transporte y almacenamiento" y a la vez con el `&&` verificamos que el "género" sea igual a "mujer", finalmente usamos el `.count()` que nos devuelve los datos de nuestra consulta.
```scala
finalData.select("genero").where($"rama" === "08 - H. Transporte y almacenamiento" && $"genero" === "2 - Mujer" ).count()
```
Primero llamamos a la data _"finalData_" en donde se encuentra toda la información para la consulta, luego con el `.select()`, seleccionamos la columna a trabajar que es "anio", luego aplicamos el `.where()` que trabaja como un condicional en donde se verifica que la "rama" sea igual a "actividades financieras y de seguros" y a la vez con el `&&` verificamos que el "anio" sea igual a "2015", una vez echas las comparaciones se usa el `.count()` que nos devolverá los datos de la consulta realizada.
```scala
finalData.select("anio").where($"rama" === "11 - K. Actividades financieras y de seguros" && $"anio" === "2015").count()
```
## 5. Análisis y Visualización 
Una vez que ya sabemos como hacer consultas podemos proceder a realizar gráficas y ocupar nuevas funciones.
En el siguiente ejemplo se esta usando _"Apache-Zeppelin"_ ya que es fácil de graficar solo debemos agregar `z.show("consulta")`. Pero también podemos ver que existe una nueva función que es `.pivot()` la cual nos permite dividir los valores de la columna para tener una mejor legibilidad 
```scala
z.show(finalData.groupBy("rama").pivot("genero").count().orderBy("rama"))
```
Así podemos graficar nuestras consultas en diferentes graficos, otro ejemplo también tenemos: 
```scala
val actividad = finalData.where($"etnia" === "1 - Indígena").groupBy("rama").count.orderBy($"count".desc)
z.show(actividad.select($"rama" as ("Actividad"), $"count" as ("Total")));
```
Existen un sin numero de funciones para análisis de datos en el siguiente ejemplo veremos otras. Como podemos observar tenemos `.agg()` que nos permite agregar columnas o realizar operaciones, en este caso esta sacando la media con el `.mean()` al sacar la media y como es una edad solo puede ser entero es por eso que se aplica la función `.round()` que redondeara nuestro numero para posterior aplicarle un `.cast()` que es como hacer un traspaso de tipo.
```scala
val meanEdad = finalData.groupBy("rama").agg(round(mean("edad")).cast(IntegerType)).orderBy("CAST(round(avg(edad), 0) AS INT)")
z.show(meanEdad.select($"rama" as ("Actividad"), $"CAST(round(avg(edad), 0) AS INT)" as ("Edad Media")));
```
Podemos mezclar las funciones según nuestra conveniencia teniendo en cuenta la aplicación de las mismas. Otro ejemplo: 
```scala
z.show(data.where($"rama" === "01 - A. Agricultura, ganadería caza y silvicultura y pesca")
    .groupBy("anio").pivot("genero").agg(round(avg("ingreso")).cast(IntegerType)).orderBy("anio"));
```
# Royer Tu Parte Aquí x2

Con el `val` se crea la variable "maxIngreso" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "anio" y con el `.pivot()` separamos los valores de la columna "estado", después usamos la función `.max()` que presenta el valor máximo y hacemos llamado a la columna "ingreso" para luego ordenar de nuevo con el `.orderBy()` según "anio", finalmente con la función `z.show()` hacemos llamado a la variable "maxIngreso" y nos presentara la gráfica de la consulta.
```scala
val maxIngreso = finalData.groupBy("anio").pivot("estado").max("ingreso").orderBy("anio")
z.show(maxIngreso)
```
Con el `val` se crea la variable "maxGenero" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "anio"  y con el `.pivot()` relacionamos la columna "género", luego usamos la función `.max` que presenta el valor máximo según la columna "ingreso" para luego ordenar otra vez según "anio", finalmente con la función `z.show()` hacemos llamado a la variable "maxGenero" y nos presentara la gráfica de la consulta
```scala
val maxGenero = finalData.groupBy("anio").pivot("genero").max("ingreso").orderBy("anio")
z.show(maxGenero)
```
Con el `val` se crea la variable "etnias" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego con la función `.select`, seleccionamos la columnas "etnia" e "ingreso" a las que gracias al `.groupBy()` se las agrupara según la columna "etnia" para luego aplicar un `.avg()` que sirve para calcular el promedio de la columna "ingreso" y se usa el `.sort()` para ordenar la columna "ingreso", pero aplicando la función `desc`, para que se presente en orden descendente finalmente con la función `z.show()` hacemos llamado a la variable "etnias" y nos presentara la gráfica de la consulta
```scala
val etnias = finalData.select($"etnia", $"ingreso").groupBy("etnia").avg("ingreso").sort(desc("avg(ingreso)"))
z.show(etnias)
```
Con el `val` se crea la variable "etnias" que es igual a _"finalData"_ en donde se encuentra toda la información para la consulta, luego agrupamos con el `.gropuBy()` según la columna "rama"  y con el `.pivot()` relacionamos la columna "género", luego usamos la función `.max` que presenta el valor máximo según la columna "ingreso" para luego ordenar los datos según la columna "rama", finalmente con la función `z.show()` hacemos llamado a la variable "ingresoRama" y nos presentara la gráfica de la consulta.
```scala
val ingresoRama = finalData.groupBy("rama").pivot("genero").max("ingreso").orderBy("rama")
z.show(ingresoRama)
```