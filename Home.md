Welcome to the ProyectoIntegrador wiki!

## Tabla de Datos

El .CSV es de tipo de dato **Map[String, String]**

Al realizar un mapeo (.map) y obtener (.get) de la columna que es de tipo de data **(key: String)**, retorna un tipo de dato **Option[String]**

Es por esto que utilizamos un (.flatMap) el cual devuelve una nueva colección del mismo tipo de dato que la colección original

| Nombre de la Columna  | Tipo             | Proposito     | Observaciones |
| -------------         | -------------    | ------------- | ------------- |
| index                 | String => int    | Enumerar las diferentes filas / entradas en orden secuencial de 1 en 1 empezando desde el valor 0 | * Ningún valor numérico se repite 
*** * Puede servir como llave primaria

  |
| budget                | String => int    | Almacenar el numero entero de la cantidad de dinero que se ha invertido y se ha utilizado en la producción de la película  | Content Cell  |
| genres                | String           | Almacenar los diferentes géneros por los cuales ha sido clasificada la película | Content Cell  |
| homepage              | String (URI)     | Almacenar la pagina web (URL) de la pelicula  | Content Cell  |
| id                    | String => int    | Content Cell  | Content Cell  |
| keywords              | String           | Almacenar diferentes palabras claves (keywords) por las cuales ha sido clasificada la película | Content Cell  |
| original_language     | String           | Almacenar el lenguaje original en el que la película fue grabada en  | Content Cell  |
| original_title        | String           | Almacenar el titulo original de la pelicula   | Content Cell  |
| overview              | String           | Almacenar un resumen abstracto de lo que trata la película con una recopilación de eventos importantes y una descripción de los personajes principales  | Content Cell  |
| popularity            | String => double | Almacenar un numero real que establece la popularidad de la película  | Content Cell  |
| production_companies  | String => JSON   | Almacenar el name (nombre) y el id de la(s) compañía(s) que participaron en la producción de la película | Content Cell  |
| production_countries  | String => JSON   | Almacenar el código iso_3166_1 y name (nombre) del pais o países en donde se realizo la producción de la película | Content Cell  |
| release_date          | String (Date)    | Almacenar la fecha de lanzamiento de la película  | Content Cell  |
| revenue               | String => int    | Almacenar el numero entero de ganancias de la película | Content Cell  |
| runtime               | String => double | Almacenar un numero real que muestra el tiempo de duración de la película  | Content Cell  |
| spoken_languages      | String => JSON   | Almacenar el código iso_639_1 y name (nombre) de los idiomas que se hablan en la película | Content Cell  |
| status                | String           | Almacena el status de la película, si esta Released (lanzada), Rumored (rumoreada), o Post Production (post-producción) | Content Cell  |
| tagline               | String           | Almacena el eslogan de la pelicula  | Content Cell  |
| title                 | String           | Almacena la traducción del titulo original a ingles  | Content Cell  |
| vote_average          | String => double | Almacena un numero real del 0 al 10 el promedio de votación de la calificación de la película  | Content Cell  |
| vote_count            | String => int    | Almacena un numero entero de la cantidad de votos utilizados para generar el vote_average | Content Cell  |
| cast                  | String           | Almacena los nombres y apellidos de los actores de la película  | Content Cell  |
| crew                  | String => JSON   | Almacena el name (nombre), gender (genero), department (departamento), job (posición de trabajo), credit_id (id de crédito) y id (id)  | Content Cell  |
| director              | String           | Almacena el nombre del directo de la película  | Content Cell  |



* * 