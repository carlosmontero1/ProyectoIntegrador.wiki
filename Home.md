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
En un valor llamado reader, abrimos el archivo CSV en la ruta que se encuentra almacenda y utiliza la clase CSVReader para su lectura. En un valor, al cual le asignamos el nombre de data, guardamos la informacion de reader con el metodo de allWithHeaders() para obtener todas las filas como una lista de mapas. Utilizamos el reader.close() para terminar la lectura y cerrar el archivo. <br>
El CSV es de tipo de dato Map[String, String]. Al realizar un mapeo (.map) y obtener (.get) de la columna que es de tipo de data (key: String), retorna un tipo de dato Option[String]. Es por esto que utilizamos un (.flatMap) el cual devuelve una nueva colección del mismo tipo de dato que la colección original. 

 
## Análisis exploratorio
### Columna Genres
Existen cuatro columnas que debemos limpiar y transformar. Empezamos por la columna “genres” donde podemos encontrar los diferentes géneros de las películas dentro de en un String, separados por un espacio. El objetivo es encontrar la forma de no separar palabras que deben estar unidas, por ejemplo, la palabra Science y la palabra Fiction. Estas dos palabras primero se deben transformar en un solo elemento, ya sea quitando el espacio entre ellos al borrar el espacio o reemplazarlo con un carácter especial como un guion o un guion bajo. En nuestro caso, lo reemplazamos con un guion para que el elemento sea Science-Fiction y asi poder realizar la división de elementos mediante el método Split mediante el espacio en blanco. 

### Columna Cast
En el caso de la columna “cast”, tuvimos la misma idea de separar por los espacios, los nombres y apellidos de los cast members. Al analizar los valores ingresados en la columna, nos dimos cuenta de que no hay un estándar para el ingreso de nombres, por ejemplo, nombre y apellido. Existen casos donde actores tienen ingresados su primer y seguno nombre, junto con el apellido. Es por esto por lo que la división de elementos mediante el espacio en blanco no sería una opción viable debido a que un nombre puede estar formado por un nombre, dos, o una combinación con sus apellidos. Es por esto que se utilizó una herramienta llamada Topics Extraction perteneciente a Meaning Cloud el cual nos permite extraer información sobre entidades dentro de un cuerpo de texto, tal como las personas que se encuentran en la columna “cast”.  <br><br>

Primero, ingresamos a la página oficial de Meaning Cloud, donde creamos una cuenta utilizando nuestro correo electrónico institucional donde nos otorga un License Key, el mismo que utilizaremos como nuestro API Key para utilizar la herramienta Topics Extraction que mencionamos anteriormente.  <br><br>

Segundo, dentro de nuestro Main en Scala, creamos una función definida con el nombre de actorsNames donde le enviaremos el String de los nombres de “cast”, de ahí se hace una solicitud utilizando requests, lo cual devolverá el resultado que será almacenado en el valor response. Introducimos nuestro API Key, el texto que enviamos es el String que le asignamos el nombre dataRaw. Escogimos que la función tenga un tiempo de espera de 500ms y si la respuesta es 200, significa el texto tuvo una respuesta con un Option, caso contrario, se devolverá un Option vacio. <br><br>

El resultado de la separación de nombres será almacenado en un valor con el nombre de cast, donde utilizaremos el valor data creado al inicio para la lectura del CSV.  Realizamos un mapeo donde obtenemos la cada fila de “cast” para asi tener una lista de tipo de dato String. Se realiza un filtro con la condición de que los String no esten vacíos. Despues, se soluciona el problema de valores de Unicode characters realizando un mapeo para procesar secuencias de escapes mediante processEscapes utilizando la clase StringContext. Ahora es el momento donde utilizamos la función definida actorsNames realizando un mapeo de cada String en la Lista al enviar el String como parámetro de la función.   <br><br>

## Limpieza

## Trabajo con base de datos
