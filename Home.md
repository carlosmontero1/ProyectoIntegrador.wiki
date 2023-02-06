Welcome to the ProyectoIntegrador wiki!

Integrantes:

* Carlos Montero
* Isaac Quezada
* Felipe Jimenez 

## Descripción de los datos

### Tabla de Datos

El .CSV es de tipo de dato **Map[String, String]**

Al realizar un mapeo (.map) y obtener (.get) de la columna que es de tipo de data **(key: String)**, retorna un tipo de dato **Option[String]**

Es por esto que utilizamos un (.flatMap) el cual devuelve una nueva colección del mismo tipo de dato que la colección original

| Nombre de la Columna  | Tipo             | Proposito     | Observaciones |
| -------------         | -------------    | ------------- | ------------- |
| index                 | String => int    | Enumerar las diferentes filas / entradas en orden secuencial de 1 en 1 empezando desde el valor 0 | - Ningún valor numérico se repite <br> - Puede servir como llave primaria |
| budget                | String => int    | Almacenar el numero entero de la cantidad de dinero que se ha invertido y se ha utilizado en la producción de la película  | - No existen valores nulos <br> - Existen valores 0 lo cual puede significar que se ingreso 0 en representación de un valor nulo ya que no se conocía el valor de este dato y era necesario ingresar un valor ya que pudo ser un campo NOT NULL donde es obligatorio ingresar un dato <br> -Al ser números tan extensos, se lo debería trabajar con el tipo de dato requerido |
| genres                | String           | Almacenar los diferentes géneros por los cuales ha sido clasificada la película | - Todos los géneros están ingresados en una sola linea (en un solo string) <br> - Cada genero esta separado por un espacio <br> - En el caso de Science Fiction, debería estar junto como Science-Fiction. Un humano puede darse cuenta de este error pero la computadora no se da cuenta de esto. Por eso se debe crear una condición o establecer una manera de que se mantengan unidos |
| homepage              | String (URI)     | Almacenar la pagina web (URL) de la película  | - Existen filas con un valor dentro de este campo, pero existen muchas mas filas sin un valor en este campo <br> - Es posible que no todas las películas tengan una pagina web   |
| id                    | String => int    | Almacena el valor del id de la pelicula | - No se sabe de que registro pertenece este id <br> - Los valores no estan en orden secuencial <br> - No existen campos vacíos, todas las películas tienen un id ingresado |
| keywords              | String           | Almacenar diferentes palabras claves (keywords) por las cuales ha sido clasificada la película | - Existen valores nulos <br> - Cada keyword esta separado por un espacio <br> - Igual que en genres, hay palabras como high school que deben permanecer unidas y no separadas como high-school (Ejemplos: kung fu = kung-fu, based on comic book = based-on-comic-book)  |
| original_language     | String           | Almacenar el lenguaje original en el que la película fue grabada en  | - El lenguaje original esta almacenado en formato de código ISO 639-1 el cual utiliza dos letras para identificar el lenguaje original   |
| original_title        | String           | Almacenar el titulo original de la película   | - Dependiendo del país y el lenguaje de la película, el original_title esta almacenado en el idioma original en el país/lenguaje de la película   |
| overview              | String           | Almacenar un resumen abstracto de lo que trata la película con una recopilación de eventos importantes y una descripción de los personajes principales  | - Existen 3 valores que son nulos, a simple vista parecen ser 4, pero una película de ellos (The Helix... Loaded) contiene un espacio en blanco en su overview, lo cual hace que no este vacío  |
| popularity            | String => double | Almacenar un numero real del 0 hasta el 100 que establece la popularidad de la película  | - Parece ser un valor de porcentaje <br> - tiene dos valores (7.794 y 18.913) los cuales tienen tres dígitos después del punto decimal (los únicos con esta característica) que se orden fuera del rango 0-100 en la app Numbers.   |
| production_companies  | String => JSON   | Almacenar el name (nombre) y el id de la(s) compañía(s) que participaron en la producción de la película | - Existen películas con valores nulos ya que se desconoce el valor del dato <br> - Hay casos en el que una película no tiene una compañía de producción, pero los demás tienen 1, o dos o mas  |
| production_countries  | String => JSON   | Almacenar el código iso_3166_1 y name (nombre) del país o países en donde se realizo la producción de la película | - Existen valores nulos <br> - La gran mayoría de películas fue producida solamente en "United States of America" o "United States of America" esta entre sus países de producción. |
| release_date          | String (Date)    | Almacenar la fecha de lanzamiento de la película  | - Existe solamente una fila que tiene un valor nulo en esta columna <br> - El formato es ISO 8601 de Año - Mes - Día. ISO 8601 es un estándar internacional para comunicar la fecha.  |
| revenue               | String => int    | Almacenar el numero entero de ganancias de la película | - No existen valores nulos <br> - Si se desconoce la cantidad de ganancias es posible que se haya ingresado 0 debido a que es posible que el campo sea NOT NULL <br> -Al ser números tan extensos, se lo debería trabajar con el tipo de dato requerido |
| runtime               | String => double | Almacenar un numero real que muestra el tiempo de duración de la película  | - No existen valores nulos <br> - Todos son valores reales con decimal, pero no existe un valor que después de la coma tenga un numero que no sea 0 <br> - El tiempo de duración este dado en minutos   |
| spoken_languages      | String => JSON   | Almacenar el código iso_639_1 y name (nombre) de los idiomas que se hablan en la película | - Existen películas en el que no existe conversación en ella por lo cual unas películas no tienen un valor en este campo <br> - La mayoría esta hablada o incluye el lenguaje "English" con el iso_639_1 "en"  |
| status                | String           | Almacena el status de la película, si esta Released (lanzada), Rumored (rumoreada), o Post Production (post-producción) | - No existen valores nulos <br> - La gran mayoría, a excepción de menos de 10 películas tienen el estado "Released"  |
| tagline               | String           | Almacena el eslogan de la película  | - La gran mayoría tiene un tagline <br> - La gran mayoría parecen estar en ingles |
| title                 | String           | Almacena la traducción del titulo original a ingles  | - El original title esta en ingles, mientras que el title es el titulo universal en ingles  |
| vote_average          | String => double | Almacena un numero real del 0 al 10 el promedio de votación de la calificación de la película  | - Al ordenar la columna en orden ascendente o descendente, el valor 10.0 (el único valor que tiene dos dígitos a la izquierda del punto) son puestos entre el 1.9 y 2.0 y no al inicio o final.  |
| vote_count            | String => int    | Almacena un numero entero de la cantidad de votos utilizados para generar el vote_average | - Cuando existe la cantidad de 0 votos, el vote_average es igual a 0. Solamente existe un valor de 0 en vote_average y es de un voto en vote_count. <br> - Los votos son ingresados como numero entero porque no puede existir medio voto o un tercio de voto  |
| cast                  | String           | Almacena los nombres y apellidos de los actores de la película  | - Todo el cast tiene un nombre y un apellido ingresado <br> - Existen casos en donde se incluye un segundo nombre o inicial, o una abreviación como jr. y se dificulta al momento de separar el nombre completo de una persona en cast con otra <br> - Esta columna usa el juego de caracteres UTF-8, el cual contiene caracteres especiales de símbolos no alfanuméricos, por ejemplo \\u00e9a remplaza a "ë" |
| crew                  | String => JSON   | Almacena el name (nombre), gender (genero), department (departamento), job (posición de trabajo), credit_id (id de crédito) y id (id)  | - Existe genero y tiene valores de 0, 1 y 2, se necesita mas contexto para entender que significa cada número <br> - En vez de ", el Json tiene ' <br>  |
| director              | String           | Almacena el nombre del directo de la película  | - Solo existe un director en cada fila <br> - Se repiten los directores mas populares <br> - A diferencia de cast, no es necesario separar los nombres/apellidos ya que solamente existe un nombre por fila así que se trabaja a toda la fila como un valor <br> -Así como la columna cast, director también usa caracteres especiales |

## Lectura del CSV

Creamos un nuevo Scala Objecto Main donde el object Main extends App. Para la lectura del archivo move_dataset.csv con el cual vamos a realizar todos los pasos, agregamos la dependencia de scala-csv de tototoshi en Github y dentro del Main, importamos el CSVReader de tototoshi.csv, proveniente de Github. <br>

```Scala
  libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10" // lectura CSV
```
```Scala
  import com.github.tototoshi.csv.CSVReader
```

En un valor llamado reader, abrimos el archivo CSV en la ruta que se encuentra almacenda y utiliza la clase CSVReader para su lectura. En un valor, al cual le asignamos el nombre de data, guardamos la informacion de reader con el metodo de allWithHeaders() para obtener todas las filas como una lista de mapas. Utilizamos el reader.close() para terminar la lectura y cerrar el archivo. <br>
El CSV es de tipo de dato Map[String, String]. Al realizar un mapeo (.map) y obtener (.get) de la columna que es de tipo de data (key: String), retorna un tipo de dato Option[String]. Es por esto que utilizamos un (.flatMap) el cual devuelve una nueva colección del mismo tipo de dato que la colección original. 

```Scala
  val reader = CSVReader.open(new File("/Users/carlosmontero/Desktop/movie_dataset.csv"))
  val data: List[Map[String, String]] = {
    reader.allWithHeaders()
  }
  reader.close()
```
 
## Análisis exploratorio

## Gráficos

### Columnas Numéricas 

![Top10BudgetMovies](https://user-images.githubusercontent.com/93013024/216855202-909f542f-98f8-4244-943e-b01fdf573b76.png)
![Top10PopularityMovies](https://user-images.githubusercontent.com/93013024/216855204-b6a64248-642e-4220-938e-e5fdfc6b6ec3.png)
![Top10RevenueMovies](https://user-images.githubusercontent.com/93013024/216855205-3342e452-7eec-460f-8535-a46fae035876.png)
![Top10RuntimeMovies](https://user-images.githubusercontent.com/93013024/216855206-3bf2112d-5e5d-4edc-adf7-7a1157d183f6.png)
![Top10Vote_averageMovies](https://user-images.githubusercontent.com/93013024/216855208-34087fcc-199b-4971-b763-06f2a0022bef.png)
![Top10Vote_countMovies](https://user-images.githubusercontent.com/93013024/216855209-b0659ed0-69d0-42d6-88f3-176f147c912c.png)
![BudgetIntervals](https://user-images.githubusercontent.com/93013024/216855257-8ff677f9-64b0-4ceb-81fc-9fdccc152a01.png)
![PopularityIntervals](https://user-images.githubusercontent.com/93013024/216855258-0aae4cb8-f74f-4eb3-bf97-eabbd65734f4.png)
![RevenueIntervals](https://user-images.githubusercontent.com/93013024/216855261-8a9f979f-b0b5-414a-b0a7-637faf2642c7.png)
![RuntimeIntervals](https://user-images.githubusercontent.com/93013024/216855262-89e0c2c0-d5bf-4a5a-8008-bca996bccff4.png)
![Vote_countIntervals](https://user-images.githubusercontent.com/93013024/216855263-d3cb6bec-f2d7-4ad7-bb1f-eb1503de759e.png)
![homepageIsEmpty](https://user-images.githubusercontent.com/93013024/216855321-66320f6e-81dc-4dd0-b4e4-9be302b0aad8.png)
![isEmpty](https://user-images.githubusercontent.com/93013024/216855322-865a5623-1b8a-4df3-a48d-4c134a9fca3f.png)
![keywordsIsEmpty](https://user-images.githubusercontent.com/93013024/216855324-e38d52a9-ac60-42a4-b0c5-c7a7adaee71d.png)
![taglineIsEmpty](https://user-images.githubusercontent.com/93013024/216855327-12bdfcfa-f219-42d0-817e-472a810e16bf.png)


### Columnas No Numéricas

![Gender2](https://user-images.githubusercontent.com/93013024/216449327-3c5511f2-9cca-43e1-988a-b5e012d4dc31.png)
![Genres](https://user-images.githubusercontent.com/93013024/216449329-057b5ce2-112b-45a3-91d5-712b3c9b2c7d.png)
![Keywords](https://user-images.githubusercontent.com/93013024/216449336-6f7e9152-7e9f-416c-81ed-fe056b5f53c3.png)
![Production_companiesTop10](https://user-images.githubusercontent.com/93013024/216449338-7458d18b-56c5-4052-981d-4ca8f74f9136.png)
![Production_countriesTop10](https://user-images.githubusercontent.com/93013024/216449340-93364780-00cb-4e58-8b65-f837043f9079.png)
![Spoken_languagesTop10](https://user-images.githubusercontent.com/93013024/216449341-5ceaf0be-7ad0-44fd-8cc8-1c3c95c3d769.png)
![Status](https://user-images.githubusercontent.com/93013024/216449343-a593d77d-4272-4784-8c99-30e0496aefd1.png)
![Title](https://user-images.githubusercontent.com/93013024/216449346-554756a8-d9a0-46d1-a9d2-aa9d0a51c6e2.png)
![Top5Deparments](https://user-images.githubusercontent.com/93013024/216449351-4c14c0fd-640d-499a-9453-1c2ae92b8451.png)
![Year](https://user-images.githubusercontent.com/93013024/216449353-25b6e879-b391-49ea-862e-cf8a94c96431.png)

## Limpieza

### Columna Genres

Existen cuatro columnas que debemos limpiar y transformar. Empezamos por la columna “genres” donde podemos encontrar los diferentes géneros de las películas dentro de en un String, separados por un espacio. Para limpiar esta columna, debemos separar los elementos dentro del String para no tener solamente uno, sino una lista de String. El objetivo es encontrar la forma de no separar palabras que deben estar unidas, por ejemplo, la palabra Science y la palabra Fiction. Estas dos palabras primero se deben transformar en un solo elemento, ya sea quitando el espacio entre ellos al borrar el espacio o reemplazarlo con un carácter especial como un guion o un guion bajo. En nuestro caso, lo reemplazamos con un guion para que el elemento sea Science-Fiction y asi poder realizar la división de elementos mediante el método Split mediante el espacio en blanco. 

```Scala
  val Genre = data
    .flatMap(x => x.get("genres"))
    .filter(_.nonEmpty)
    .map(x => x.replace("Science Fiction", "Science-Fiction"))
    .flatMap(x => x.split(" "))
    .distinct
    .sorted
```

### Columna Cast

En el caso de la columna “cast”, tuvimos la misma idea de separar por los espacios, los nombres y apellidos de los cast members. Al analizar los valores ingresados en la columna, nos dimos cuenta de que no hay un estándar para el ingreso de nombres, por ejemplo, nombre y apellido. Existen casos donde actores tienen ingresados su primer y seguno nombre, junto con el apellido. Es por esto por lo que la división de elementos mediante el espacio en blanco no sería una opción viable debido a que un nombre puede estar formado por un nombre, dos, o una combinación con sus apellidos. Es por esto que se utilizó una herramienta llamada Topics Extraction perteneciente a Meaning Cloud el cual nos permite extraer información sobre entidades dentro de un cuerpo de texto, tal como las personas que se encuentran en la columna “cast”.  <br>

Primero, ingresamos a la página oficial de Meaning Cloud, donde creamos una cuenta utilizando nuestro correo electrónico institucional donde nos otorga un License Key, el mismo que utilizaremos como nuestro API Key para utilizar la herramienta Topics Extraction que mencionamos anteriormente.  <br>

Segundo, dentro de nuestro Main en Scala, creamos una función definida con el nombre de actorsNames donde le enviaremos el String de los nombres de “cast”, de ahí se hace una solicitud utilizando requests, lo cual devolverá el resultado que será almacenado en el valor response. Introducimos nuestro API Key, el texto que enviamos es el String que le asignamos el nombre dataRaw. Escogimos que la función tenga un tiempo de espera de 500ms y si la respuesta es 200, significa el texto tuvo una respuesta con un Option, caso contrario, se devolverá un Option vacio. <br>

```Scala
  def actorsNames(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "1f53fad65cf65815811ac6ff5bdc8c49",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(500)
    if (response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }
```

El resultado de la separación de nombres será almacenado en un valor con el nombre de cast, donde utilizaremos el valor data creado al inicio para la lectura del CSV.  Realizamos un mapeo donde obtenemos la cada fila de “cast” para asi tener una lista de tipo de dato String. Se realiza un filtro con la condición de que los String no esten vacíos. Despues, se soluciona el problema de valores de Unicode characters realizando un mapeo para procesar secuencias de escapes mediante processEscapes utilizando la clase StringContext. Ahora es el momento donde utilizamos la función definida actorsNames realizando un mapeo de cada String en la Lista al enviar el String como parámetro de la función. <br>

```Scala
val Cast = data
      .map(row => row("cast"))
      .filter(_.nonEmpty)
      .map(StringContext.processEscapes)
      .map(actorsNames)
      .map(json => Try(Json.parse(json.get)))
      .filter(_.isSuccess)
      .map(_.get)
      .flatMap(json => json("entity_list").as[JsArray].value)
      .map(_("form"))
      .map(data => data.as[String])
      .toSet // Para elimnar duplicados
```

### Crew

La columna “crew” fue una columna muy interesante al momento de realizar la limpieza de ella. En este caso, “crew” almacena un arreglo de elemtos JSON. Al abrir el CSV en la aplicación de Numbers, evidenciamos un detalle que nos llama la atención. Los keys de los JSON tienen comillas simples.  <br>

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/93013024/216445200-1141e91e-078e-444e-a533-a6d9f548e684.png">

Este problema se hace presente al momento de querer realizar el método parse de la clase Json. Si intentamos realizar un mapeo utilizando el método parse con el String con el que estamos trabajando, data.map(x => x("crew")).map(Json.parse), se produce un error debido a las comillas donde el IDE IntelliJ nos comunica que “esperaba comillas dobles para comenzar el nombre del campo” <br>

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/93013024/216445242-a5368a7f-a8a4-4f43-86a1-4d3f07e8cd10.png">

La primera idea que se nos viene a la mente es realizar un mapeo donde se realiza el reemplazo de cada comilla simple por comillas dobles. Ejecutamos data.map(x => x("crew")).map(x => x.replace("\'", "\"")).map(Json.parse) pero nos encontramos con otro error, el cual nos dice “esperaba una coma para separar las entradas de Object”. Al no obtener el resultado esperado, era momento de analizar el código para encontrar el origen del problema así que se realizó un análisis de los datos dentro de la columna “cast”.  <br>

Encontramos dentro de ‘name’ valores de nombres que contenían una comilla simple como es el caso del ‘name’: "Dan O'Connell", "Carrick O'Quinn", "Anne O'Brien" o "Louis D'Esposito". El siguiente caso fue cuando dentro de ‘name’ se encuentran presentes dos comillas separando un nombre y por el contexto, lo que está dentro de las comillas es el apodo del crew member y como ejemplo tenemos ‘name’: 'Mark "Tubby" Taylor', “Chris 'Flimsy' Howes”, "Carolyn 'Cal' Loucks" o "Mark 'Crash' McCreery". El otro caso que se encontró es cuando el apodo se encuentra al inicio, por ejemplo ‘name’: ‘Weird Al" Yankovic’. Se realizo un extenso análisis y se decidio que la mejor manera de abarcar el problema era mediante el uso de expresiones regulares ya que es necesario buscar secuencias de caracteres que conforman un patrón de búsqueda. Expresión regular son patrones para encontrar una determinada combinación de caracteres dentro de una cadena de texto. <br>

Se decidio trabajar con el caso de O’ con la expresión (\\s\"(.*?)\",), cuando aparece un apodo con comillas simples en medio de dos nombres se utiliza ([a-z]\\s\"(.*?)\"\\s*[A-Z]) y cuando el apodo con comillas simples aparece al inicio de la cadena, se utiliza (:\\s'\"(.*?)',). <br>

```Scala
  val pattern: Regex = "(\\s\"(.*?)\",)".r
  val pattern2: Regex = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r
  val pattern3: Regex = "(:\\s'\"(.*?)',)".r

  val patternsTR = List(
    (pattern2, "\"", "-u0022"),
    (pattern, "'", "-u0027"),
    (pattern3, "\"", "-u0022")
  )
```

Se creo 3 valores llamados pattern, pattern2 y pattern3 de tipo de dato Regex y el r al final crea un objeto Regex del String que se asigno, el cual es una expresion regular. Se almacena estos valores en una lista de tuplas de de tres elementos donde cada tupla contiene tipos de datos Regex, String, String, los cuales son el pattern, el valor que va a ser reemplazado, y el valor que reemplazara al valor anterior. Es importante notar el orden en el que han sido guardadas los pattern ya que para una limpieza correcta, se debe ejecutar primero el pattern2, seguido por el pattern y finalmente el pattern3. <br>

```Scala
  def replacePatterns(original: String, patternsTR: List[(Regex, String, String)]) = {

    var txtOr = original
    for (p <- patternsTR) {
      for (m <- p._1.findAllIn(txtOr)) {
        val textOriginal = m
        val replacementText = m.replace(p._2, p._3)
        txtOr = txtOr.replace(textOriginal, replacementText)
      }
    }
    txtOr
  }
```

Creamos una funcion definida, al cual se le asigna el nombre replacePatterns, que recibira el texto original como String y la lista de tuplas llamada patternsTR. Se guardara en una variable asignada el nombre txtOr el texto original y se realizara un ciclo for donde por cada pattern dentro de la lista de tuplas patternsTR, se realizara otro ciclo for donde por cada valor que se encuentre del Regex respectivo, asignado como m, del pattern del ciclo for, se asignara a un valor llamado textOriginal y se tendra un nuevo valor llamado replacementText que sera asignado el valor de m despues de reemplzar el segundo elemento de la tupla con el tercer valor. Ahora txtOr sera asignado el valor de si mismo despues de reemplazar el textOriginal con el replacementText. Se continua el ciclo for hasta que se realice el mismo procedimiento con todos los patterns y se obtiene el nuevo txtOr. <br>

```Scala
  val crew = data
    .map(row => row("crew"))
    .map(replacePatterns(_, patternsTR))
    .map(text => text.replace("'", "\""))
    .map(text => text.replace("-u0027", "'"))
    .map(text => text.replace("-u0022", "\\\""))
    .map(text => Try(Json.parse(text)))
    .filter(_.isSuccess)
```

## Trabajo con base de datos

Existen dos maneras en las que podemos poblar nuestra base de datos. Es posible crear las tablas desde MySQL WORKBENCH, pero nuestro equipo ha decidido crear las tablas desde el entorno IntelliJ, ademas de la creación de scripts SQL donde las sentencias fueron creadas desde Scala. 

### Coneccion a Base de Datos

Para la creación de las tablas, nos basamos en nuestros modelos conceptuales, lógicos y físicos.

Realizamos la importación de ScalikeJDBC

```Scala
import scalikejdbc._
```

Nos conectamos a la base de datos utilizando el siguiendo código.

```Scala
  Class.forName("com.mysql.cj.jdbc.Driver")
  ConnectionPool.singleton("jdbc:mysql://localhost:3306/MoviesTaller", "root", "PASSWORD")
  implicit val session: DBSession = AutoSession
``` 

Colocamos nuestra contraseña donde dice PASSWORD y asi conectarnos a nuestra base de datos.

### Creación de tablas

Creamos una sentencia SQL, con el nombre de la respectiva tabla, sus columnas y respectivos typos de datos y tamaño de cada columna. Especificamos llaves primarias y foráneas. Finalmente utilizamos el método stripMargin para formatear el texto al eliminar el | y espacios en blancos después de el carácter. Utilizamos el método update.apply() para ejecutar la sentencia SQL y crear la tabla.

```Scala
  val newTableMovie =
    sql"""
         |CREATE TABLE Movie (
         |    `index` int,
         |    budget bigint,
         |    homepage varchar(255),
         |    idMovie int PRIMARY KEY,
         |    name_original_language varchar(255),
         |    original_title varchar(255),
         |    overview TEXT,
         |    popularity double,
         |    release_date varchar(255),
         |    revenue bigint,
         |    runtime double,
         |    nameStatus varchar(255),
         |    tagline varchar(255),
         |    title varchar(255),
         |    vote_average double,
         |    vote_count int,
         |    nameDirector varchar(255)
         |);""".stripMargin
      .update
      .apply()

  val newTableStatus =
    sql"""
         |CREATE TABLE `Status` (
         |    nameStatus varchar(100) PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableDirector =
    sql"""
         |CREATE TABLE Director (
         |    nameDirector varchar(100) PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableOriginalLanguage =
    sql"""
         |CREATE TABLE original_language (
         |    name_original_language varchar(100) PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableGenre =
    sql"""
         |CREATE TABLE Genre (
         |	nameGenre varchar(100) PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieGenres =
    sql"""
         |CREATE TABLE Movie_Genres (
         |	idMovie int,
         |	nameGenre varchar(100),
	       |  PRIMARY KEY (idMovie, nameGenre),
         |  FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |  FOREIGN KEY (nameGenre) REFERENCES Genre(nameGenre)
         |);""".stripMargin
      .update
      .apply()

  val newTableProductionCompanies =
    sql"""
         |CREATE TABLE production_companies (
         |	namePCompany varchar(255),
         |  idPCompany int PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieProductionCompanies =
    sql"""
         |CREATE TABLE Movie_production_companies (
         |	idMovie int,
         |	idPCompany int,
         |  PRIMARY KEY(idMovie, idPCompany),
         |    FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |    FOREIGN KEY (idPCompany) REFERENCES production_companies(idPCompany)
         |);""".stripMargin
      .update
      .apply()

  val newTableProductionCountries =
    sql"""
         |CREATE TABLE production_countries (
         |	iso_3166_1 varchar(10) PRIMARY KEY,
         |  namePCountry varchar(255)
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieProductionCountries =
    sql"""
         |CREATE TABLE Movie_production_countries (
         |	idMovie int,
         |	iso_3166_1 varchar(10),
         |	PRIMARY KEY(idMovie, iso_3166_1),
         |    FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |    FOREIGN KEY (iso_3166_1) REFERENCES production_countries(iso_3166_1)
         |);""".stripMargin
      .update
      .apply()

  val newTableSpokenLanguages =
    sql"""
         |CREATE TABLE spoken_languages (
         |	iso_639_1 varchar(2) PRIMARY KEY,
         |  nameSLang varchar(255)
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieSpokenLanguages =
    sql"""
         |CREATE TABLE Movie_spoken_langauges (
         |	idMovie int,
         |	iso_639_1 varchar(2),
         |	PRIMARY KEY(idMovie, iso_639_1),
         |    FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |    FOREIGN KEY (iso_639_1) REFERENCES spoken_languages(iso_639_1)
         |);""".stripMargin
      .update
      .apply()

  val newTableCast =
    sql"""
         |CREATE TABLE `Cast` (
         |    nameCast varchar(255) PRIMARY KEY
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieCast =
    sql"""
         |CREATE TABLE Movie_Cast (
         |	idMovie int,
         |	nameCast varchar(100),
         |	PRIMARY KEY (idMovie, nameCast),
         |    FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |    FOREIGN KEY (nameCast) REFERENCES `Cast`(nameCast)
         |);""".stripMargin
      .update
      .apply()

  val newTableCrew =
    sql"""
         |CREATE TABLE Crew (
         |    nameCrew varchar (255),
         |    gender varchar (255),
         |    department varchar (255),
         |    job varchar (255),
         |    credit_id varchar (255),
         |    idCrew varchar (255),
         |    PRIMARY KEY (credit_id)
         |);""".stripMargin
      .update
      .apply()

  val newTableMovieCrew =
    sql"""
         |CREATE TABLE Movie_Crew (
         |	idMovie int,
         |  credit_id varchar (255),
         |  PRIMARY KEY (idMovie, credit_id),
         |    FOREIGN KEY (idMovie) REFERENCES Movie(idMovie),
         |    FOREIGN KEY (credit_id) REFERENCES Crew(credit_id)
         |);""".stripMargin
      .update
      .apply()
```

