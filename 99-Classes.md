# Aulas 
(Mais recentes no topo)

<img src="https://www.isel.pt/themes/gavias_unix/images/01_ISEL-Logotipo-RGB_Horizontal-Principal-900.png" width="35%" height="35%">

***

# 11/03/2026 | Class #04
## Sumário
  1.  Enunciado do trabalho
  1.  Recomendações sobre o trabalho
   
    * Postgres
    * Paginação (menos prioritário)
    * Price predictor (regressão linear, LLM, AI outro, calculo pode ser parcial, Justificação do modelo seguido...)
    * Token de autenticação
    * Permissões standard (todos vem tudo, apenas o proprio pode alterar e modificar)
  3. http4k
  4. Data Domains
  5. DTO
  5. Data Mappers
  6. Estrutura do projeto

## Estrutura da aplicação
1. ** [Enunciado](https://github.com/isel-leic-ls/2526-2-common/wiki/Phase-1)
1. **Arquitetura Alto nivel** - Layers (webapi -> services --> data)
1. **Estrutura Alto nivel** - Packages e dependencias

`courtsServer.kt -> courtsWebApi.kt -> courtsServices.kt -> courtsDataMem.kt`

`courtsServer.kt -> usersWebApi.kt -> usersServices.kt -> usersDataMem.kt`

## API
1. **REST**
1. **JSON**
1. **PATH Variables**
1. **Headers** - (e.g Authorization)
1. **VERBS** - GET, PUT, DELETE, POST, PATCH

## Http4k
1. **Server** - [Sample](https://github.com/isel-leic-ls/2425-2-common/blob/main/src/main/kotlin/pt/isel/ls/http/HTTPServer.kt)
1. Routes
1. Estrutura de um handler
 * Log
 * request object (query, path, body)
 * response object (status, header, body)
 * Json.encodeToString / Json.decodeFromString / @Serializable


<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

<br>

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


> **Opção 1: Importar a App e fazer pedidos com a mesma.**

Na prática é necessário importar a "app" com os vários routes. O mais simples é retirar a "app" dentro do main do courtsServer de forma que possa ser importado pela class de teste
```gradle

// When: A GET request is made for the club
val request = Request(Method.GET, "/clubs/$clubId")

val response: Response = app(request)
// Then: The response should be OK with the club data
assertEquals(Status.OK, response.status)
```


## Revisão de Grupo
- Cada Grupo entrará na sua BreakDown Room
- Em Grupo deverão avançar com os vossos trabalhos até que o professor entre na Room do Grupo
- Por grupo será solicitado que partilhem o ecrã para em conjunto visualizar o estado de:
    - Estrutura: 
        - WebApi
        - Services
        - Data
        - Entidades de Dominio
        - DTOs
    - Testes
    - Modelo de dados: Memória
    - Definição dos caminhos e metodos HTTP
    - Participação




<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

<br>

## Revisão
- Data Entrega 29/03
- Relatório .md da pasta docs
- API é para documentarem formato openAPI
- Paginação poderá ficar para após sábado
- Repositório em memória e Database

- Security Filters Http4K
[https://www.http4k.org/howto/secure_and_auth_http/](https://www.http4k.org/howto/secure_and_auth_http/)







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


