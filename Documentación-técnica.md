# Introducción
Proyecto de Programación Avanzada de la carrera de Ciencias de la Computación de la Universidad Técnica Particular de Loja que presenta el uso de un análisis exploratorio de datos y visualización de datos con la finalidad de tratar un [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) generado mediante una encuesta referente al empleo del Ecuador. El objetivo del proyecto es analizar a través de distintas tecnologías tales como Scala y Apache Spark (DataFrame) las columnas presentadas en el [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) y posteriormente visualizarlas con herramientas como [Apache Zeppelin](https://zeppelin.apache.org/), [Apache Spark](https://spark.apache.org/) o [DataBricks](https://databricks.com/). Los lenguajes de programación a usar son [Java 8](https://www.java.com/es/download/faq/java8.xml) y [Scala 2.11](https://www.scala-lang.org/).

Los resultados esperados se relacionan con la obtención de diversas gráficas que manifiesten los análisis realizados y brinden información relevante que permitan una fácil comprensión y calidad de los datos expuestos.

# Descripción detallada
## 1. Creación propia de un esquema
Como podemos visualizar nuestras columnas, podemos crear una estructura propia para nuestro _DataFrame_ para lo cual se usa una librería propia de _Apache-Spark_. La cual nos permitirá colocar el tipo de dato mas conveniente para cada una de nuestras columnas
```scala
import org.apache.spark.sql.types._
```
Una vez importada la librería, podemos usar la funcion _"StructType"_ para poder armar nuestra estructura y _"Array"_ para crear un arreglo de _"StructField"_, donde podremos colocar el nombre de nuestra columna, el tipo de dato y un valor **_True_** o **_False_** que nos servirá para saber si la columna puede tener valores nulos, Ahora procedemos a crear nuestro esquema, el cual nos quedara de la siguiente manera: 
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

Se utiliza un método llamado *.read* que, valga la redundancia, leerá un archivo .csv que se le enviará posteriormente.
```scala 
.read 
```


Luego, llamamos a la funcion *.schema* al que se le enviarán la estructura ya creada en el punto anterior :
```scala 
.schema(dataSchema)
```

La segunda opción le indicará y/o afirmará a la variable que el archivo posee un encabezado o una fila de cabecera:

```scala
.option("header", "true")
```
La tercera opción indicará a la variable que las columnas presentes en el archivo están delimitadas por medio de un caracter específico (para nuestro caso es un delimitador de tabulación "\t"):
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
Como podemos observar en el codigo anterior vamos a unir los nombres de las provincias a nuestro DataFrame principal teniendo en cuanta que esto se hará con el código de cada provincia para evitar la inconsistencia de datos.

