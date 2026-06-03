# Aulas 
(Mais recentes no topo)

<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

***
# 03/06/2026
## Sumário

  1. Hoje - Suporte e esclarecimento de dúvidas para conclusão do trabalho.
  1. What's next?
     1. Data entrega: 13/06/2026
     1. Semana de discussões: 08/06 a 20/06
        - em situações excecionais poderemos incluir sábado
        - Para os grupos que terminem antes do dia 13, podemos antecipar as discussões.

| Dia/Hora | Grupo |
| ------------- | ------------- |
| xx/06 xx:00 | G1 |
| xx/06 xx:30 | G2 |
| xx/06 xx:00 | G3 |
| ------------- | ------------- |
| xx/06 xx:00 | G4 |
| xx/06 xx:30 | G5 |
| xx/06 xx:00 | G6 |



***
# 27/05/2026
## Sumário

  1. Enunciado fase 4
     1. Novas operações - Gestão users e autenticação
     1. Refactoring
     1. Report
  1. What's next?
     1. Última aula: 03/06/2026
     1. Data entrega: 13/06/2026
     1. Semana de discussões: 15/06 a 19/06

| Dia/Hora | Grupo |
| ------------- | ------------- |
| 15/06 19:00 | G6 |
| 15/06 19:30 | G5 |
| 15/06 20:00 | G4 |
| ------------- | ------------- |
| 17/06 19:00 | G3 |
| 17/06 19:30 | G2 |
| 17/06 20:00 | G1 |

  3. Gestão de sessões
     1. Http Stateless
     1. cookie
     1. Browser local Storage
     1. Javascript variable
  5. Hosting em Render
     1. Arquitetura (Docker, App, Registry, Render)
     1. [Checklist](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-4#hosting-on-render)

```
git clone https://github.com/isel-leic-ls/2526-2-common.git
docker login

# build app
./gradlew build

# Build Image
docker build -t fstn75/img-ls-2526-2-leic41n-g00 .
docker push fstn75/img-ls-2526-2-leic41n-g00

# WebService
docker.io/fstn75/img-ls-2526-2-leic41n-g00

```


***
# 06/05/2026
## Sumário
  1. Evaluation (90 m)
     [variante.1](https://github.com/isel-leic-ls/2526-2-LEIC41N/blob/0bbfd59efb07b2e6d15376beda63ee793eafe260/doc/Ficha-Variante1.pdf);
     [variante.2](https://github.com/isel-leic-ls/2526-2-LEIC41N/blob/0bbfd59efb07b2e6d15376beda63ee793eafe260/doc/Ficha-Variante2.pdf);
     [variante.3](https://github.com/isel-leic-ls/2526-2-LEIC41N/blob/0bbfd59efb07b2e6d15376beda63ee793eafe260/doc/Ficha-Variante3.pdf)
     
  1. Group Demonstrations (15m each | Total 90m) - [Check Guide](https://github.com/isel-leic-ls/2526-2-common/wiki/Demonstration)
  1. Forms ; Events
  1. Kind Reminder:
   *  Next class will be remote: 13/05
   *  Phase 3 to be deliverable: 23/05
   *  Phase 4 to be deliverable: 06/06
   *  Project discussions      : 08/06 - 19/06



***
# 01/04/2026 | Class #06
## Sumário
  1. Status do Trabalho
  1. Enunciado Fase II
  1. SPA ; DOM

## Status do Trabalho
The project must be delivered until end of week 5,
via the creation of a 0.1.0 tag on the GitHub repository.

* G1: OK
* G2: OK
* G3: OK
* G4: OK
* G5: OK
* G6: OK

***
## Enunciado Fase 2
* [Enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-2)


## Conceitos
* Cache (retrieving house details)
* Modelo SPA
* Modelo DOM
* Fase II (checklist de )
  * Carregamento de estáticos "org.http4k.routing.singlePageApp"
  * dom getElementById
  * Estrutura: (index, router, handlers, business logic) 
  * div mainContent 
  * addEventListener
  * load, hashchange
  * getRouteHandler
  * dom replaceChildren
  * javascript fetch
  
## Enunciado Fase 2 - Again !!!
* [Enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-2)

***


# 25/03/2026 | Class #05
## Sumário
  1. Data Transformation Objects (DTOs)
  1. Trabalho em Grupo - Fase I

***

## Estruturas de dados
![](https://github.com/isel-leic-ls/FSTN/blob/main/images/packages.png)

* Entidades de Dominio
```kotlin
class User(
    val id: Long,
    val name: String
)
```


* Data Transfer Object (DTO)
```kotlin
data class UserCreateRequest(
    val name: String
)

fun UserCreateRequest.toEntity() = User(
    name = name
)

data class UserUpdateRequest(
    val name: String
)

fun UserUpdateRequest.toEntity(id: Long) = User(
    id = id,
    name = name
)

// RESPONSE

data class UserResponse(
    val id: Long,
    val name: String
)

fun User.toResponse() = UserResponse(
    id = id,
    name = name
)
```



***

# 11/03/2026 | Class #04
## Sumário
  1.  Enunciado do trabalho
  1.  Recomendações sobre o trabalho
  1. http4k
  1. Data Domains
  1. DTO
  1. Data Mappers
  1. Estrutura do projeto
  1. Próxima aula remota / Teams

## Estrutura da aplicação
1. [Enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-1)
1. Recomendações

    * Postgres
    * Paginação (menos prioritário)
    * Price predictor (regressão linear, LLM, AI outro, calculo pode ser parcial, Justificação do modelo seguido...)
    * Token de autenticação
    * Permissões standard (todos vem tudo, apenas o proprio pode alterar e modificar)

1. **Arquitetura Alto nivel** - Layers (webapi -> services --> data)
1. **Estrutura Alto nivel** - [Info](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-1#guidelines-for-design-and-implementation)

## API - Revisão
1. **REST**
1. **JSON**
1. **PATH Variables**
1. **Headers** - (e.g Authorization)
1. **VERBS** - GET, PUT, DELETE, POST, PATCH

## Http4k
1. **Server** - [Sample](https://github.com/isel-leic-ls/2526-2-common/blob/main/src/main/kotlin/pt/isel/ls/http/HTTPServer.kt)
1. Routes
1. Estrutura de um handler
 * Log
 * request object (query, path, body)
 * response object (status, header, body)
 * Json.encodeToString / Json.decodeFromString / @Serializable

## Tratamento de erros
* através de excepções

* Criar as exceções a nivel dos serviços

* Na webApi catch/mapear as exceções de negócio em códigos de erro http e Body
   * 20x OK
   * 40x Erros aplicacionais (e.g 404 Not Found)
   * 50x Erros de servidor

## Estruturas de dados
![](https://github.com/isel-leic-ls/FSTN/blob/main/images/packages.png)

* Entidades de Dominio
```kotlin
class User(
    val id: Long,
    val name: String
)
```


* Data Transfer Object (DTO)
```kotlin
data class UserCreateRequest(
    val name: String
)

fun UserCreateRequest.toEntity() = User(
    name = name
)

data class UserUpdateRequest(
    val name: String
)

fun UserUpdateRequest.toEntity(id: Long) = User(
    id = id,
    name = name
)

// RESPONSE

data class UserResponse(
    val id: Long,
    val name: String
)

fun User.toResponse() = UserResponse(
    id = id,
    name = name
)
```


## Testes á API
> A documentação da API (ficheiro yaml openAPI) deverá ser realizada manualmente



## Revisão de Grupo
- Cada Grupo entrará na sua BreakDown Room
- Em Grupo deverão avançar com os vossos trabalhos até que o professor entre na Room do Grupo
- Por grupo será solicitado que partilhem o ecrã para em conjunto visualizar o estado de:
    - Estrutura: 
        - WebApi
        - Services
        - Data
        - Entidades de Dominio (next)
        - DTOs (next)
    - Testes
    - Modelo de dados: Memória / BD
    - Definição dos caminhos e metodos HTTP
    - Participação



***

# 04/03/2026 | Class #03
## Sumário
  1.  Setup do posto de trabalho
  1.  Preparação do ambiente para fase 0
  1.  Noções JDBC e SQL
  1.  Dúvidas entrega fase 0

## 1. Setup do posto de trabalho
|TASK|Link|TEST|
|-|-|-|
|**Tools**|
|1. install git|[Git](https://git-scm.com/)|git -v|
|2. install JDK|[JDK 21](https://www.oracle.com/java/technologies/downloads/#java21)|java -version |
|3. install IntelliJ |[IntelliJ](http://www.jetbrains.com/idea/download/)|
|4. install PostgreSQL |[Download Page](https://www.postgresql.org/download/)|psql -version|
|5. install PgAdmin |[Download Page](https://www.pgadmin.org/download/)||

## 2. Preparação do ambiente para fase 0
|TASK|Notes|TEST|
|-|-|-|
|**Tools**|
|1. Clone Repo Common|
|2. Adicionar Repo do Grupo como Remote | git pull --rebase origin main
|3. Realizar instruções do [enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-0)
|| a. Perform the following operations only once for each group
|| b. Correct errors and add tests

## 3. Noções JDBC e SQL
|TASK|Notes|TEST|
|-|-|-|
|**Tools**|
|1. BD Relacional |
|2. SQL (CRUD) + Commit/Rollback|
|3. Postgres CLI | [CLI](https://github.com/isel-leic-ls/2526-2-common/wiki/PostgreSQL)
|4. [JDBC] | https://github.com/isel-leic-ls/2526-2-common/wiki/JDBC
|5. Realizar instruções do [enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-0) (Cont.)
|| a. Database configuration and connectivity test |
|| b. Create tag |


