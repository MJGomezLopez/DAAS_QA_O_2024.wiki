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

|     C1      |     C2    |     C3                                                                                                                                                                                 |    C4                                                                                                                                                                 |          C5             |     C6             |
|-------------|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
| DATA CLASS  |   CLASE   |Settings                                                                                                                                                                                |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/settings/Settings.java">Toda la clase</a>               |WMC, LCOM y NOA          |InCode              |
| DATA CLASS  |   CLASE   |MapSettings                                                                                                                                                                             |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/settings/MapSettings.java">Toda la clase</a>            |WMC, LCOM y NOA          |InCode              |
| DATA CLASS  |   CLASE   |GoogleAuthTokenJson                                                                                                                                                                     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/auth/GoogleAuthTokenJson.java">Toda la clase</a>            |WMC, LCOM y NOA          |InCode y PMD        |
| DATA CLASS  |   CLASE   |Response                                                                                                                                                                                |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/pokehash/PokeHashProvider.java">Toda la clase</a> |WMC, LCOM y NOA          |InCode              |
| DATA CLASS  |   CLASE   |Evolution                                                                                                                                                                               |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/Hash.java">Toda la clase</a>                      |WMC, LCOM y NOA          |InCode              |
| DATA CLASS  |   CLASE   |Hash                                                                                                                                                                                    |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/pokemon/Evolution.java">Toda la clase</a>               |WMC, LCOM y NOA          |InCode              |
| DATA CLUMPS |  METODO   |onAttackedSpecial(PokemonGo api, Battle battle, BattlePokemon attacked, BattlePokemon attacker, int durationt long damageWindowStart, long damageWindowEnd, ServerAction action) : void |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L51">Linea 251</a>             |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onAttackedSpecial(PokemonGo api, Battle battle, BattlePokemon attacked, BattlePokemon attacker, int duration, long damageWindowStatt, long damageWindowEnd, ServerAction action) : void |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L1013">Linea 1013</a>                   |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onAttacked(PckemcnGo api, Battle battlE, BattlePckemcn attacked, BattlePokemon attacker, int duration, Ion dama eWindcwStart, Ion dama eWindcwEnd, ServerAction action) : void          |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L283">Linea 283</a>            |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onAttacked(PokemonGo apir Battle battle, BattlePckemcn attacked, BattlePokemon attacker, int duration, long damageWindowStart, long damageWindowEnd, ServerAction action) : void        |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L998">Linea 998</a>                     |NP                       |InCode              |
| DATA CLUMPS |  METODO   |provide(long timestampt double latitude double longitude, double altitude, byte authT1ckett byte sessionDatat byte requests) : Hash                                                     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/HashProvider.java#L34">Linea 34</a>               |NP                       |InCode              |
| DATA CLUMPS |  METODO   |provide(long timestamp, double latitude, double longitude double altitude byte authTlcket, byte sesionData, byte requests) : Hash                                                       |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/legacy/LegacyHashProvider.java#L31">Linea 31</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |Request(double latitude, double longitude, double altitude, long timestamp, byte authT•cket, byte sessionData, byte requests)                                                           |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/pokehash/PokeHashProvider.java#L229">Linea 229</a>|NP                       |InCode              |
| DATA CLUMPS |  METODO   |provide(long timestamp, double latitude, double longitude, double altitude, byte authTlcket, byte sessionData, byte requests) : Hash                                                    |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/hash/pokehash/PokeHashProvider.java#L88">Linea 88</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |test(S2Point a0, S2Point abl, S2Pcint a2, S2Point b0, S2Point b2) : int                                                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/google/common/geometry/S2EdgeUtil.java#L380">Linea 380</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |test(S2Point a0, S2Point abl, S2Pcint a2, S2Point b0, S2Point b2) : int                                                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/google/common/geometry/S2EdgeUtil.java#L422">Linea 422</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |test(S2Point a0, S2Point abl, S2Pcint a2, S2Point b0, S2Point b2) : int                                                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/google/common/geometry/S2EdgeUtil.java#L377">Linea 377</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |test(S2Point a0, S2Point abl, S2Pcint a2, S2Point b0, S2Point b2) : int                                                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/google/common/geometry/S2EdgeUtil.java#L452">Linea 452</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |test(S2Point a0, S2Point abl, S2Pcint a2, S2Point b0, S2Point b2) : int                                                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/google/common/geometry/S2EdgeUtil.java#L405">Linea 405</a>  |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onDefenderHealthUpdate(PokemonGo api, Battle battle, int lastHealth, int health, int maxHealth) : void                                                                                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L318">Linea 318</a>            |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onDodge(PokemonGo api, Battle battle BattlePokemon pokemon, int duration, ServerAction action) : void                                                                                   |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L333">Linea 333</a>            |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onAttackerHealthUpdate(PokemonGo api, Battle battle, int lastHealth, int health, int maxHealth) : void                                                                                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L1093">Linea 1093</a>                   |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onAttackerHealthUpdate(PokemonGo api, Battle battle, int lastHealth, int health, int maxHealth) : void                                                                                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L998">Linea 998</a>                     |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onDefenderHealthUpdate(P okemonGo apir Battle battle, int lastHealth, int health, int maxHealth) : void                                                                                 |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L212">Linea 212</a>            |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onFaint(PokemonGo api, Battle battle, BattlePokemon pokemon, int durationt ServerAction action) : void                                                                                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L140">Linea 140</a>                     |NP                       |InCode              |
| DATA CLUMPS |  METODO   |onDodge(PokemonGo api, Battle battle, BattlePokemon pokemon, int duration, ServerAction action) : void                                                                                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Battle.java#L1082">Linea 1082</a>                   |NP                       |InCode              |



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

|     C1            |     C2      |     C3                       |    C4                                                                                                                                                         |          C5             |     C6             |
|-------------------|-------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
|Feature Class      |   MÉTODO    |setSignature()                |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/util/Signature.java#L46">Linea 46</a>               |CBO y LCOM               |InCode              |
|Feature Class      |   MÉTODO    |getDefault()                  |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/device/LocationFixes.java#L41">Linea 41</a>     |CBO y LCOM               |InCode              |
|Feature Class      |   MÉTODO    |encounter()                   |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/map/pokemon/DiskEncounter.java#L24">Linea 24</a>|CBO y LCOM               |InCode              |
|Feature Class      |   MÉTODO    |details()                     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/map/pokemon/Encounter.java#L78">Linea 78</a>    |CBO y LCOM               |InCode              |
|Feature Class      |   MÉTODO    |encounter()                   |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/gym/Gym.java#L112">Linea 112</a>                |CBO y LCOM               |InCode              |
|Message Chains     |   MÉTODO    |main()                        |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/sample/src/main/java/com/pokegoapi/examples/FightGymExample.java#L65">Linea 65</a>      |CBO y RPC                |InCode              |
|Message Chains     |   MÉTODO    |size()                        |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/inventory/PokeBank.java#L207">linea 207</a>     |CBO y RPC                |InCode              |
|Message Chains     |   MÉTODO    |inRangeForLuredPokemon()      |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/map/fort/Fort.java#L87">linea 87</a>            |CBO y RPC                |InCode              |
|Message Chains     |   MÉTODO    |inRange()                     |<a href="https://github.com/Grover-c13/PokeGOAPI-Java/blob/Development/library/src/main/java/com/pokegoapi/api/map/fort/Pokestop.java#L56">linea 56</a>        |CBO y RPC                |InCode              |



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