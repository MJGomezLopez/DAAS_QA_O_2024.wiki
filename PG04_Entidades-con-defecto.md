En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**


|     C1     |     C2    |         C3       |    C4                                                                                                                                                            |          C5             |        C6          |
|------------|-----------|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
|  COMMENT   |   CLASE   |RequestInterceptor|<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/RequestInterceptor.java">Toda la clase</a>|                         |        PMD         |
|  COMMENT   |   CLASE   |Listener          |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/Listener.java">Toda la clase</a>          |                         |        PMD         |
|  COMMENT   |   CLASE   |TutorialListener  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/TutorialListener.java">Toda la clase</a>  |                         |        PMD         |
|  COMMENT   |   CLASE   |PokemonListener   |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/PokemonListener.java">Toda la clase</a>   |                         |        PMD         |
|  COMMENT   |   CLASE   |HeartbeatListener |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/HeartbeatListener.java">Toda la clase</a> |                         |        PMD         |
|  COMMENT   |   CLASE   |LocationListener  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/listener/LocationListener.java">Toda la clase</a>  |                         |        PMD         |


**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3        |    C4                                                                                                                                                       |          C5             |     C6             |
|------------|-----------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
|GOD CLASS   |   CLASE   |Pokemon        |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/pokemon/Pokemon.java">Toda la clase</a>       |                         |        InCode      |
|GOD CLASS   |   CLASE   |Battle         |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java">Toda la clase</a>            |                         |    InCode          |
|GOD CLASS   |   CLASE   |RequestHandler |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/main/RequestHandler.java">Toda la clase</a>       |                         |      InCode        |
|GOD CLASS   |   CLASE   |PokemonDetails |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/player/PlayerProfile.java">Toda la clase</a>  |                         |      InCode        |
|GOD CLASS   |   CLASE   |PlayerProfile  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/pokemon/PokemonDetails.java">Toda la clase</a>|                         |         InCode     |





**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|      C1      |     C2    |             C3             |    C4                                                                                                                                                              |          C5             |     C6             |
|--------------|-----------|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
|NULLASSIGNMENT|   CLASE   |GoogleUserCredentialProvide |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleUserCredentialProvider.java">Toda la clase</a>|                         |        PMD         |
|NULLASSIGNMENT|   CLASE   |PtcCredentialProvider       |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/PtcCredentialProvider.java">Toda la clase</a>       |                         |        PMD         |
|NULLASSIGNMENT|   CLASE   |GoogleAuthTokenJson         |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleAuthTokenJson.java">Toda la clase</a>         |                         |        PMD         |
|NULLASSIGNMENT|   CLASE   |GoogleAutoCredentialProvider|<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleAutoCredentialProvider.java">Toda la clase</a>|                         |        PMD         |
|NULLASSIGNMENT|   CLASE   |GoogleCredentialProvide     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleCredentialProvider.java">Toda la clase</a>    |                         |        PMD         |
|              |           |                            |                                                                                                                                                                    |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| DATA CLASS  |   CLASE   |Settings                                                                                                                                                                                |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/settings/Settings.java">Toda la clase</a>|                         |InCode              |
| DATA CLASS  |   CLASE   |MapSettings                                                                                                                                                                             |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/settings/MapSettings.java">Toda la clase</a>|                         |InCode              |
| DATA CLASS  |   CLASE   |GoogleAuthTokenJson                                                                                                                                                                     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleAuthTokenJson.java">Toda la clase</a>|                         |InCode y PMD        |
| DATA CLASS  |   CLASE   |Response                                                                                                                                                                                |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/pokehash/PokeHashProvider.java">Toda la clase</a>|                         |InCode              |
| DATA CLASS  |   CLASE   |Evolution                                                                                                                                                                               |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/Hash.java">Toda la clase</a>|                         |InCode              |
| DATA CLASS  |   CLASE   |Hash                                                                                                                                                                                    |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/pokemon/Evolution.java">Toda la clase</a>|                         |InCode              |



**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
