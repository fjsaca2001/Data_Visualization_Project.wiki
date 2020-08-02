# Introducción
Proyecto de Programación Avanzada de la carrera de Ciencias de la Computación de la Universidad Técnica Particular de Loja que presenta el uso de un análisis exploratorio de datos y visualización de datos con la finalidad de tratar un [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) generado mediante una encuesta referente al empleo del Ecuador. El objetivo del proyecto es analizar a través de distintas tecnologías tales como Scala y Apache Spark (DataFrame) las columnas presentadas en el [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) y posteriormente visualizarlas con herramientas como [Apache Zeppelin](https://zeppelin.apache.org/), [Apache Spark](https://spark.apache.org/) o [DataBricks](https://databricks.com/). Los lenguajes de programación a usar son [Java 8](https://www.java.com/es/download/faq/java8.xml) y [Scala](https://www.scala-lang.org/) 2.11.

Los resultados esperados se relacionan con la obtención de diversas gráficas que manifiesten los análisis realizados y brinden información relevante que permitan una fácil comprensión y calidad de los datos expuestos.

# Descripción detallada
## Cargar DataFrame
Para realizar el análisis respectivo (EDA) al [dataset](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data) se parte con la carga de un [DataFrame](https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data), para ello se utiliza un elemento de spark, que es en sí un objeto, a través de una variable.

`val data = spark`


Se utiliza un método llamado *.read* que, valga la redundancia, leerá un archivo .csv que se le enviará posteriormente.

`.read`

Luego, se le enviarán distintas opciones a la variable a través de la sentencia *.option*. La primer opción recibirá 2 parámetros en los que se inferirá el esquema enviado:

`.option("inferSchema", "true")`

La segunda opción le indicará y/o afirmará a la variable que el archivo posee un encabezado o una fila de cabecera:

`.option("header", "true")`

La tercera opción indicará a la variable que las columnas presentes en el archivo están delimitadas por medio de un caracter específico (para nuestro caso es un delimitador de tabulación "\t"):

`.option("delimiter", "\t")`

Para finalizar la carga, se procede a enviar la dirección de la ubicación del archivo, sea absoluta o relativa, mediante el uso de la siguiente sentencia:

`.csv("Dirección")`

Al tener claro cada función que nos ofrece _Spark_ procedemos a crear la sentencia de código que nos quedara algo así: 

```scala
val data = spark.read.option("inferSchema", "true")
                     .option("header", "true")
                     .option("header", "true")
                     .csv("C:\\users\\user\\Documentos\\data.csv")
```