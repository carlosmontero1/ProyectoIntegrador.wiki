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

| Nombre de la Columna  | Tipo             | Proposito     | Observaciones |Contiene valor nulo|
| -------------         | -------------    | ------------- | ------------- |------------- |
| index                 | String => int    | Enumerar las diferentes filas / entradas en orden secuencial de 1 en 1 empezando desde el valor 0 | - Ningún valor numérico se repite <br> - Puede servir como llave primaria | false |
| budget                | String => int    | Almacenar el numero entero de la cantidad de dinero que se ha invertido y se ha utilizado en la producción de la película  | - No existen valores nulos <br> - Existen valores 0 lo cual puede significar que se ingreso 0 en representación de un valor nulo ya que no se conocía el valor de este dato y era necesario ingresar un valor ya que pudo ser un campo NOT NULL donde es obligatorio ingresar un dato <br> -Al ser números tan extensos, se lo debería trabajar con el tipo de dato requerido | false |
| genres                | String           | Almacenar los diferentes géneros por los cuales ha sido clasificada la película | - Todos los géneros están ingresados en una sola linea (en un solo string) <br> - Cada genero esta separado por un espacio <br> - En el caso de Science Fiction, debería estar junto como Science-Fiction. Un humano puede darse cuenta de este error pero la computadora no se da cuenta de esto. Por eso se debe crear una condición o establecer una manera de que se mantengan unidos | true |
| homepage              | String (URI)     | Almacenar la pagina web (URL) de la película  | - Existen filas con un valor dentro de este campo, pero existen muchas mas filas sin un valor en este campo <br> - Es posible que no todas las películas tengan una pagina web   | true |
| id                    | String => int    | Almacena el valor del id de la pelicula | - No se sabe de que registro pertenece este id <br> - Los valores no estan en orden secuencial <br> - No existen campos vacíos, todas las películas tienen un id ingresado | false |
| keywords              | String           | Almacenar diferentes palabras claves (keywords) por las cuales ha sido clasificada la película | - Existen valores nulos <br> - Cada keyword esta separado por un espacio <br> - Igual que en genres, hay palabras como high school que deben permanecer unidas y no separadas como high-school (Ejemplos: kung fu = kung-fu, based on comic book = based-on-comic-book)  | true |
| original_language     | String           | Almacenar el lenguaje original en el que la película fue grabada en  | - El lenguaje original esta almacenado en formato de código ISO 639-1 el cual utiliza dos letras para identificar el lenguaje original   | false |
| original_title        | String           | Almacenar el titulo original de la película   | - Dependiendo del país y el lenguaje de la película, el original_title esta almacenado en el idioma original en el país/lenguaje de la película   | false |
| overview              | String           | Almacenar un resumen abstracto de lo que trata la película con una recopilación de eventos importantes y una descripción de los personajes principales  | - Existen 3 valores que son nulos, a simple vista parecen ser 4, pero una película de ellos (The Helix... Loaded) contiene un espacio en blanco en su overview, lo cual hace que no este vacío  | true |
| popularity            | String => double | Almacenar un numero real del 0 hasta el 100 que establece la popularidad de la película  | - Parece ser un valor de porcentaje <br> - tiene dos valores (7.794 y 18.913) los cuales tienen tres dígitos después del punto decimal (los únicos con esta característica) que se orden fuera del rango 0-100 en la app Numbers.   | false |
| production_companies  | String => JSON   | Almacenar el name (nombre) y el id de la(s) compañía(s) que participaron en la producción de la película | - Existen películas con valores nulos ya que se desconoce el valor del dato <br> - Hay casos en el que una película no tiene una compañía de producción, pero los demás tienen 1, o dos o mas  | true |
| production_countries  | String => JSON   | Almacenar el código iso_3166_1 y name (nombre) del país o países en donde se realizo la producción de la película | - Existen valores nulos <br> - La gran mayoría de películas fue producida solamente en "United States of America" o "United States of America" esta entre sus países de producción. | true |
| release_date          | String (Date)    | Almacenar la fecha de lanzamiento de la película  | - Existe solamente una fila que tiene un valor nulo en esta columna <br> - El formato es ISO 8601 de Año - Mes - Día. ISO 8601 es un estándar internacional para comunicar la fecha.  | true |
| revenue               | String => int    | Almacenar el numero entero de ganancias de la película | - No existen valores nulos <br> - Si se desconoce la cantidad de ganancias es posible que se haya ingresado 0 debido a que es posible que el campo sea NOT NULL <br> -Al ser números tan extensos, se lo debería trabajar con el tipo de dato requerido | false |
| runtime               | String => double | Almacenar un numero real que muestra el tiempo de duración de la película  | - No existen valores nulos <br> - Todos son valores reales con decimal, pero no existe un valor que después de la coma tenga un numero que no sea 0 <br> - El tiempo de duración este dado en minutos   | true |
| spoken_languages      | String => JSON   | Almacenar el código iso_639_1 y name (nombre) de los idiomas que se hablan en la película | - Existen películas en el que no existe conversación en ella por lo cual unas películas no tienen un valor en este campo <br> - La mayoría esta hablada o incluye el lenguaje "English" con el iso_639_1 "en"  | true |
| status                | String           | Almacena el status de la película, si esta Released (lanzada), Rumored (rumoreada), o Post Production (post-producción) | - No existen valores nulos <br> - La gran mayoría, a excepción de menos de 10 películas tienen el estado "Released"  | false |
| tagline               | String           | Almacena el eslogan de la película  | - La gran mayoría tiene un tagline <br> - La gran mayoría parecen estar en ingles | true |
| title                 | String           | Almacena la traducción del titulo original a ingles  | - El original title esta en ingles, mientras que el title es el titulo universal en ingles  | false |
| vote_average          | String => double | Almacena un numero real del 0 al 10 el promedio de votación de la calificación de la película  | - Al ordenar la columna en orden ascendente o descendente, el valor 10.0 (el único valor que tiene dos dígitos a la izquierda del punto) son puestos entre el 1.9 y 2.0 y no al inicio o final.  | false |
| vote_count            | String => int    | Almacena un numero entero de la cantidad de votos utilizados para generar el vote_average | - Cuando existe la cantidad de 0 votos, el vote_average es igual a 0. Solamente existe un valor de 0 en vote_average y es de un voto en vote_count. <br> - Los votos son ingresados como numero entero porque no puede existir medio voto o un tercio de voto  | false |
| cast                  | String           | Almacena los nombres y apellidos de los actores de la película  | - Todo el cast tiene un nombre y un apellido ingresado <br> - Existen casos en donde se incluye un segundo nombre o inicial, o una abreviación como jr. y se dificulta al momento de separar el nombre completo de una persona en cast con otra <br> - Esta columna usa el juego de caracteres UTF-8, el cual contiene caracteres especiales de símbolos no alfanuméricos, por ejemplo \\u00e9a remplaza a "ë" | true |
| crew                  | String => JSON   | Almacena el name (nombre), gender (genero), department (departamento), job (posición de trabajo), credit_id (id de crédito) y id (id)  | - Existe genero y tiene valores de 0, 1 y 2, se necesita mas contexto para entender que significa cada número <br> - En vez de ", el Json tiene ' <br>  | true |
| director              | String           | Almacena el nombre del directo de la película  | - Solo existe un director en cada fila <br> - Se repiten los directores mas populares <br> - A diferencia de cast, no es necesario separar los nombres/apellidos ya que solamente existe un nombre por fila así que se trabaja a toda la fila como un valor <br> -Así como la columna cast, director también usa caracteres especiales | true |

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

Para comparar datos de las columnas numéricas, encontramos el máximo, mínimo y promedio de los valores de estos campos. Existen columnas que tienen ingresado el valor 0. Es por esto que se realizo un promedio incluyendo esto valores, y un promedio sin ellos.

Empezamos con el val data donde realizamos un `flatMap(x => x.get("budget"))` donde budget es el nombre de la columna y filtramos que no exista una fila vacía.

Para encontrar el maximo, utilizamos un .maxBy donde encontramos el valor maximo después de analizar los valores convertidos al tipo de dato de la columna, el cual en este caso fue Int. 

Para el mínimo utilizamos un minBy con el mismo proceso de antes. Pero para el mínimo sin incluir el valor cero, utilizamos el mismo proceso de mínimo pero incluimos otro filter donde obtenemos una nueva lista de valores diferentes a 0.

Para el promedio realizamos un `flatMap(x => x.get("budget"))` y filter que no este la fila vacía, y mapeamos los datos al tipo de dato double (para poder realizar la division y obtener un valor preciso) y al final .sum para encontrar la suma de la lista. Dividimos por el tamaño de la misma consulta y obtenemos el promedio. Para el promedio sin cero, hacemos el mismo procedimiento, solo que ahora, al dividir, filtramos que las filas no tengan 0 y trabajamos con ese tamaño.


```Scala
  val highestBudget = data.flatMap(x => x.get("budget")).filter(_.nonEmpty).maxBy(x => x.toInt)

  val lowestBudget = data.flatMap(x => x.get("budget")).filter(_.nonEmpty).minBy(x => x.toInt)

  val lowestBudgetSin0 = data.flatMap(x => x.get("budget")).filter(_.nonEmpty).filter(x => x.toInt != 0).minBy(x => x.toInt)

  val promedioConCero = data.flatMap(x => x.get("budget")).filter(_.nonEmpty).map(x => x.toDouble).sum / data.flatMap(x => x.get("budget")).filter(_.nonEmpty).map(x => x.toDouble).size

  val promedioSinCero = data.flatMap(x => x.get("budget")).filter(_.nonEmpty).map(x => x.toDouble).sum / data.flatMap(x => x.get("budget")).filter(_.nonEmpty).filter(x => x.toInt != 0).map(x => x.toDouble).size
```

Ahora, generaremos diagramas en base a las columnas numéricas.

Para poder realizar la generación de del diagrama BarChart, es necesario enviar una lista de Strings para describir la columna y un lista de números tipo double identificando la cantidad.

Para encontrar los nombres de las películas con los budget mas altos, guardamos nuestro resultado en un val llamado budget, donde partimos de data y realizamos un mapeo para generar tuplas con el primer elemento siendo el titulo y el segundo siendo su budget, el cual se convierte un tipo de dato Long. Después, ordenamos de mayor a menor por el budget y tomamos los 10 primeros resultados.  

```Scala
  val budget = data
    .map(x => (x("title"), x("budget").toLong))
    .filter(_._1.nonEmpty)
    .sortBy(_._2)
    .reverse
    .take(10)
```

Para la generación de su respectivo diagrama BarChart, enviamos como parámetro el mapeo de budget que obtiene los segundos elementos (budget) convertidos a Double. En el xAxis enviamos el mapeo de budget para obtener la primera columna, los títulos de las películas como String para que aparezcan como los nombres de las columnas. Para mejor visualización del diagrama, hemos escogido que en ybounds, el numero desde donde empiezan las cantidades es 200000000 en y.

```Scala
  BarChart(budget.map(_._2.toDouble))
    .title("Top 10 movies por mayor presupuesto")
    .xAxis(budget.map(_._1))
    .yAxis()
    .ybounds(200000000)
    .frame()
    .yLabel("Valor")
    .render()
    .write(new File("/Users/carlosmontero/Desktop/ColumnasNumericas/Top10BudgetMovies.png"))
```

Observaciones:
* Al momento de generar las tuplas, es necesario convertir los valores numéricos al tipo de dato que son.
* En el caso de runtime, tiene valores de tipo double, pero ademas, contiene dos filas que tienen ingresados un String sin un numero decimal. Estos dos valores no se pueden convertir a valores de tipo double, es por esto que realizamos un filter donde se obtengan solamente valores que tengan un "." utilizando el método `filter(_._2.contains("."))`
* Dependiendo de que tan amplia es la diferencia entre valores de distintas columnas, modificamos el valor desde donde parten los valores en yBounds del BarChart.
* Dependiendo de que tan amplia es la diferencia, en algunos casos aplicamos la raíz cubica para mostrar los resultados en base 3. Al calcular valores, como por ejemplo las cantidades de intervalos en budget, aplicamos cbrt los valores calculados.

![Top10BudgetMovies](https://user-images.githubusercontent.com/93013024/217103329-b7ab59e3-7ad3-4065-ae55-9745e5e95e34.png)
![Top10PopularityMovies](https://user-images.githubusercontent.com/93013024/217103332-60d91a5b-594c-4606-828b-5d444721751e.png)
![Top10RevenueMovies](https://user-images.githubusercontent.com/93013024/217103335-ed1b5857-ad53-45be-a918-e07211f21251.png)
![Top10RuntimeMovies](https://user-images.githubusercontent.com/93013024/217103336-e08beedd-5506-41c9-986f-de55bc8390fe.png)
![Top10Vote_averageMovies](https://user-images.githubusercontent.com/93013024/217103339-26d1ecef-6093-4766-81ac-4b4f24849161.png)
![BudgetIntervals](https://user-images.githubusercontent.com/93013024/217103362-7de9b4fc-0f9a-4012-ac37-75d93dd6436c.png)
![PopularityIntervals](https://user-images.githubusercontent.com/93013024/217103365-b8978f0d-58b0-4254-8883-d98e5357793e.png)
![RevenueIntervals](https://user-images.githubusercontent.com/93013024/217103368-efa1dcef-7752-4e24-a192-64de38250c8b.png)
![RuntimeIntervals](https://user-images.githubusercontent.com/93013024/217103370-08284c54-4224-4002-9151-3d0ec83755bb.png)
![Top10Vote_countMovies](https://user-images.githubusercontent.com/93013024/217103374-34f0e5dd-97db-4e01-85ed-3581b5097748.png)
![Vote_countIntervals](https://user-images.githubusercontent.com/93013024/217103377-1836398b-00ff-47e8-bc35-de960181c25f.png)
![isEmpty](https://user-images.githubusercontent.com/93013024/217103448-581025d3-cb3c-4101-8370-2afd8d5d5c48.png)
![homepageIsEmpty](https://user-images.githubusercontent.com/93013024/217103470-6e0881d9-28bb-42d1-9056-c922c953a05b.png)
![keywordsIsEmpty](https://user-images.githubusercontent.com/93013024/217103478-5ef262f3-39a6-45aa-a50d-7edaf748d40d.png)
![taglineIsEmpty](https://user-images.githubusercontent.com/93013024/217103482-af4ce084-11ce-4e7b-9db5-eb15d36f9288.png)

### Columnas No Numéricas

Para las columnas numéricas, es necesario agrupar los valores de cada columna para obtener el tamaño de sus apariciones. Es por esto que creamos una función anónima, la cual es asignada al val groupBy donde se recibe una lista de tipo de dato String. Agrupamos los elementos por cada nombre y obtenemos una tupla con el nombre del elemento, y la lista de todos esos elementos en la lista. Utilizamos el método mapeo para convertir las tuplas en tuplas del nombre del elemento y el tamaño de la lista de elementos. Convertimos a una lista y ordenamos por el numero de mayor a menor. 

```Scala
  val groupBy = (list: List[String]) => {
    list.groupBy{
      x => x
    }.map{
      x => (x._1, x._2.size)
    }
      .toList
      .sortBy(_._2)
      .reverse
  }
```

Para utilizar la la función, partimos de nuestro val Data donde es necesario hacer un `flatMap(x => x.get("title"))` con el nombre de la columna, en este caso utilizamos como ejemplo title, y filtramos que no este vacía la fila. Guardamos los resultados en un val del nombre de la columna y la utilizamos como parámetro de la función groupBy. Obtendremos la lista de filas de tuplas con el elemento y cantidad de apariciones. 

```Scala
    val title = data
    .flatMap(x => x.get("title"))

  val titleGroupBy = groupBy(title)
```

Observaciones:
* Existen títulos repetidos, los cuales fueron encontrados mediante un filtro donde después de agrupar los títulos, filtramos que la cantidad de apariciones se mayor a 1 y lo guardamos en un `val repeatedTitles = titleGroupBy.filter(_._2 > 1).` Como resultado obtuvimos "Out of the Blue", "The Host" y "Batman"
* En la columna de keywords, existían casos en los que debíamos reemplazar ciertas palabras que tenían espacios entre ellos con un guion, o palabras de unión como and, or, on, of, etc… con un guion antes y después de ellos. Despues se realiza un flatMap donde se realiza un Split según los espacios en blanco.  

Para las columnas JSON utilizamos la siguiente función:

```Scala
  val parse = (columna: String) => {
    data.flatMap(x => x.get(columna)).filter(_.nonEmpty).map(Json.parse)
  }
```

Se realiza el método parse de la clase Json, después realizamos la agrupación de los valores con el key "name" convertidos a String. Enviamos el resultado a la función groupBy para obtener la agrupación con la cantidad de apariciones y tomamos 10. Realizamos el mismo proceso para construir el BarChart.

```Scala
  val production_companies = parse("production_companies")

  val production_companiesName = production_companies.flatMap(_ \\ "name").map(_.toString)
  val production_companiesGroupBy = groupBy(production_companiesName)

  val top10Production_companies = production_companiesGroupBy.take(10)
```

![Gender2](https://user-images.githubusercontent.com/93013024/217103577-e9d63501-04b9-4ffb-a62d-367855c3f3de.png)
![Genres](https://user-images.githubusercontent.com/93013024/217103588-0d0de1e4-801a-422c-a7b8-35738315f249.png)
![Keywords](https://user-images.githubusercontent.com/93013024/217103590-bcdf637a-f220-44aa-ad6e-cd821777ab5a.png)
![Production_companiesTop10](https://user-images.githubusercontent.com/93013024/217103591-5feb3cc1-a84c-4ae5-842e-ad4e64d355ba.png)
![Production_countriesTop10](https://user-images.githubusercontent.com/93013024/217103594-97d0ff56-23fb-4c24-b57b-53219bd71eb6.png)
![Spoken_languagesTop10](https://user-images.githubusercontent.com/93013024/217103598-3a39794d-4bb5-4022-9584-b12e2da413f7.png)
![Status](https://user-images.githubusercontent.com/93013024/217103625-c6fb368e-10f0-4339-b75e-5a367371187b.png)
![Top5Deparments](https://user-images.githubusercontent.com/93013024/217103628-ce5c889b-b878-40e6-8356-c2d53efbe435.png)
![TopAños](https://user-images.githubusercontent.com/93013024/217103632-0c968536-7391-4aed-b183-c7956fa7e0a5.png)
![Year](https://user-images.githubusercontent.com/93013024/217103636-1570da92-271f-4ffc-adb9-40664078cd6c.png)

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

### Director

Al realizar el análisis de la columna director, nos dimos cuenta de que existían nombres como Roland Joff\u00e9 los cuales contenían caracteres unicode. Creamos un val llamado Director donde obtendremos los nombres almacenados en la columna "director" y filtramos los elementos que contienen nombres. Realizamos un mapeo con el método processEscapes de la clase StringContext y a los resultados aplicamos .distinct para obtener valores no repetidos y .sorted para que se encuentren en orden.

```Scala
  val Director = data
    .flatMap(x => x.get("director"))
    .filter(!_.equals(""))
    .map(StringContext.processEscapes)
    .distinct
    .sorted
```

## Trabajo con base de datos

Existen dos maneras en las que podemos poblar nuestra base de datos. Es posible crear las tablas desde MySQL WORKBENCH, pero nuestro equipo ha decidido crear las tablas desde el entorno IntelliJ, ademas de la creación de scripts SQL donde las sentencias fueron creadas desde Scala. 

### Conexión a Base de Datos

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
```

Tenemos distintas tipos de tablas y relaciones entre ellas. Existen relaciones de uno a muchos y muchos a muchos. Dependiendo de las tablas, en el caso de uno a muchos, debemos crear la tabla (uno) primero, debido a que sirve como llave foránea de la tabla (muchos). No podemos crear una tabla que utiliza referencias a claves foráneas si la tabla en donde las claves foráneas no esta creada primero.

Por eso es que primero creamos las siguientes tablas: Status, Director y original_language.

Seguimos con la tabla Movie que utiliza la llave primaria de las anteriores tablas como llave foránea en sus columnas del mismo nombre.

Después, creamos las tablas de relación muchos a muchos: Genre, production_companies, production_countries, spoken_languages, Cast y Crew.

Finalmente creamos las tablas que se crean a partir de la relación muchos a muchos como: Movie_Genres, Movie_production_companies, Movie_production_countries, Movie_spoken_languages, Movie_Cast y Movie_Crew.

### Inserción de datos

### Opc1: Proceso mediante Lenguaje de Programación​

Una vez que nos encontramos conectados a la base de datos, utilizamos la función map para obtener una lista de tuplas de 17 elementos, en base a nuestros modelos de base de datos, para obtener una lista de tuplas con los valores requeridos para insertarlos a la tabla. Ademas, como todos los valores son tipo de dato String, los convertimos al tipo de dato de la columna de la tabla que recibe estos valores. Utilizamos x("name") en vez de x.get("name") para obtener el valor asociado con la llave "name". En caso de "runtime" si el valor es vacío, devolvemos un 0.0, y en caso de ser un valor real, devolvemos el valor real. Esto es debido a que no podemos convertir un String a double.

```Scala 
  val Movie = data
    .map(x =>
      (
        x("index").toInt,
        x("budget").toLong,
        x("homepage"),
        x("id").toInt,
        x("original_language"),
        x("original_title"),
        x("overview"),
        x("popularity").toDouble,
        x("release_date"),
        x("revenue").toLong,
        x("runtime") match {
          case valueOfRT if valueOfRT.isEmpty => 0.0
          case valueOfRT => valueOfRT.toDouble
        },
        x("status"),
        x("tagline"),
        x("title"),
        x("vote_average").toDouble,
        x("vote_count").toInt,
        x("director")
      ))
```

En cuestión a los JSON, hicimos un flatMap(_.get("nombreJSON")) para obtener una lista de String, el cual aplicamos map(Json.parse) y después un flatMap(_.as[List[JsValue]]) para obtener una lista de valores JsValue. Mapeamos todo a una tupla con "name" como String y "id" como Int. Escogemos los distintos y ordenamos por el segundo elemento de la tupla, "id".

```Scala
  val production_companies = data
    .flatMap(_.get("production_companies"))
    .map(Json.parse)
    .flatMap(_.as[List[JsValue]])
    .map(x => (x("name").as[String], x("id").as[Int]))
    .distinct
    .sortBy(_._2)
```

Para insertar los datos, como ejemplo utilizando el val Movie mostrado anteriormente, creamos un val newRowMovie donde guardamos el mapeo de Movie donde cada valor es insertado en una sentencia INSERT para ingresar los datos en la tabla Movie y especificamos a que columnas vamos a ingresar datos, seguido por VALUES y los valores que están dentro de la tupla.

```Scala
  val newRowMovie = Movie.map(x =>
    sql"""
         |INSERT INTO Movie (`index`, budget, homepage, idMovie, name_original_language, original_title, overview, popularity, release_date, revenue, runtime, nameStatus, tagline, title, vote_average, vote_count, nameDirector)
         |VALUES
         |(${x._1}, ${x._2}, ${x._3}, ${x._4}, ${x._5}, ${x._6}, ${x._7}, ${x._8}, ${x._9}, ${x._10}, ${x._11}, ${x._12}, ${x._13}, ${x._14}, ${x._15}, ${x._16}, ${x._17})
           """.stripMargin
      .update
      .apply())
```

### Opc2: Script SQL (DDL)

Obtenemos los valores de original_language y los guardamos en un val llamado del mismo nombre al realizar un flatMap(x => x.get("original_language")) donde filtramos que la fila no este vacía. Seleccionamos los valores distintos y los ponemos en orden alfabético.

```Scala
  val original_language = data
    .flatMap(x => x.get("original_language"))
    .filter(_.nonEmpty)
    .distinct
    .sorted
```

Guardamos el val con el INSERT PATTERN en SQL de original_language y colocamos entre """ """ la sentencia especificando el nombre de la tabla y el nombre de la columna seguido por VALUES y ('%s') para guardar el lugar para un valor String que ser insertado después.

Creamos un nuevo val llamado scriptDataOriginal_language donde se realiza un mapeo de original_language donde es aplicado el formatLocal a cada fila de original_language, con Locale.US para formatear el String, para reemplazar ('%s') con el valor de String.

Despues, se crea un nuevo objeto File con el nombre original_language.sql en la dirección especificada. Si ya se existe en el sistema, es eliminada para que el nuevo File pueda ser creado.

Finalmente para cada scriptFileOriginal_language, se realiza un mapeo para escribir dentro del File e insertar cada fila. Se crea un nuevo File si no existe y se utiliza append para agregar la fila en el File.

```Scala
  val SQL_INSERT_PATTERN_Original_language =
    """INSERT INTO `original_language` (`name_original_language`)
      |VALUES
      |('%s');
      |""".stripMargin

  val scriptDataOriginal_language = original_language
    .map(x => SQL_INSERT_PATTERN_Original_language.formatLocal(java.util.Locale.US,
      x,
    ))

  val scriptFileOriginal_language = new File("/Users/carlosmontero/Desktop/original_language.sql")
  if (scriptFileOriginal_language.exists()) scriptFileOriginal_language.delete()

  scriptDataOriginal_language.foreach(insert =>
    Files.write(Paths.get("/Users/carlosmontero/Desktop/original_language.sql"),
      insert.getBytes(StandardCharsets.UTF_8),
      StandardOpenOption.CREATE,
      StandardOpenOption.APPEND)
  )
```

### Métodos escogidos

Existen dos maneras de poblar la base de datos.

* Opc1: Proceso mediante Lenguaje de Programación​
* Opc2: Script SQL (DDL)

Dependiendo de que tipo de tabla queríamos poblar, utilizamos la opción 1 para unas tablas y la opción 2 para otras.

Para las tablas que eran de relación uno a muchos (Status, Director y original_language) hicimos inserción a la base de datos mediante la opción 2. Ademas, ingresamos los datos para la tabla Genre mediante script.

