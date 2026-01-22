# AutoCRUD

*Português (pt-br)

Uma extensão simples para criar automaticamente um CRUD para projetos .NET usando minimal APIs no .NET 8.

Ele é usado para criar endpoints para operações de criação, leitura, atualização e exclusão de uma entidade específica por meio dos métodos de extensão das classes base **WebApplicationBuilder** e **WebApplication**. Estas extensões estão disponiveis no namespace **AutoCRUD.Extensions**.

Também permite integrar validações personalizadas para cada endpoint usando a interface **IServiceAutoCRUDValidation** disponível no namespace **AutoCRUD.Services**.

Inicialmente ela possui integração com o postgresSQL et SQLServer através de duas implementações genéricas da interface **IRepository<E,I>** disponíveis nos namespaces **AutoCRUD.Data.NpgSql** et **AutoCRUD.Data.SqlClient** respectivamente. Para isso, AutoCRUD utiliza o pacote Dapper.

O AutoCRUD se tornará um pacote quando atingir mais maturidade (vs >= 1.0) e será disponibilizado no Nuget.

### Como adicionar o AutoCRUD no seu projeto

1. Para o momento, clone o projeto com o comando: 
git clone https://github.com/AlexandrePatrocinio/AutoCRUD_Pkg.git

2. Depois compile o projeto com o comando:
dotnet build -c Release

3. Copie a dll gerada (AutoCRUD.dll) no caminho AutoCRUD_Pkg/AutoCRUD/bin/Release/net8.0 e cole em uma pasta apropriada de seu projeto.

4. Faça a referência a dll em seu arquivo .csproj como o exemplo a seguir modificando o caminho para o seu contexto:
    <Reference Include="AutoCRUD">
      <HintPath>.\AutoCRUD\AutoCRUD.dll</HintPath>
    </Reference>

5. Se preferir pode fazer uma referência direta ao projeto AutoCRUD_Pkg como abaixo adaptando igualmente o caminho para o seu contexto. Este caso é mais indicado para Debug e compreensão de como funciona as extentions:
<ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

### Como configurar as entidades

Primeiramente vamos identificar as entidades de sua aplicação que serão referenciadas pelo AutoCRUD e posteriormente persistidas na sua base de dados.

O AutoCRUD usa a biblioteca **Dapper** para a interação com a base de dados. A escolha foi motivada pela performance conhecida desta biblioteca e natureza mais simples desta versão do AutoCRUD. Na versão atual, os testes do AutoCRUD asseguram apenas o mapeamento de entidades simples com propriedades de dados primitivos do .NET usando o **Dapper**. Para exemplificar, as implementações dos Repositorys disponíveis no AutoCRUD garantem apenas entidades com propriedades dos tipos **int**, **string**, **decimal**, bem como propriedades do tipo **Array** de tipos primitivos igualmente. Veremos mais abaixo um exemplo.

Caso necessário, você poderá criar sua própria versão do repositório que se adapte melhor a sua necessidade. Basta implementar a interface **IRepository<E,I>** disponível no namespace **AutoCRUD.Data** e configurar o container de injeção de dependências do .NET para reconhecer sua nova classe Repository.

Como exemplo, usarei o projeto [api](https://github.com/AlexandrePatrocinio/api) disponível em meu github. Nesta api de exemplo, foi identificada a entidades "Person". Uma classe de modelo ou DTO foi criada para esta entidade. Ela implementa a interface genérica **IEntity< I >** disponível no namespace **AutoCRUD.Models**. O parâmetro genérico de tipo **I** precisa ser uma **struct** e representa o tipo do identificador único da entidade. Ele é normalmente a chave primária da tabela a ser mapeada na base de dados. No exemplo da entidade "Person" usado nesta api, o tipo **Guid** foi usado na propriedade **Id**. Veja a implementação da classe no link disponíveis abaixo:

[https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs)

### Como configurar os repositórios

Para adicionar o serviço de repositório do AutoCRUD no container de injeção de dependências da aplicação basta fazer como no exemplo abaixo em seu arquivo de startup normalmente o **Program.cs**. Para tanto basta importar o namespace **AutoCRUD.Extensions**:

builder.Services.AddNpgSqlRepository<Person,Guid>("Persons", "ID", connectionString, "Search");

O tipo da entidade a ser mapeada (Person) mais o tipo de seu identificador único (Guid) são passados como parâmetros genéricos de tipo no método de extensão **AddNpgSqlRepository<E,I>()** do AutoCRUD. O primeiro parâmetro do método diz qual é a tabela a ser usada na base de dados ("Persons"), o segundo o nome da propriedade chave para o identificador único da entidade (ID), o terceiro a connectionstring do banco e por fim o nome da propriedade usada para as pesquisas de entidades na API. Este último parâmetro é opcional. Quando ele não é informado, a propriedade chave especificada no segundo parâmetro é usada para realizar as pesquisas por padrão.

No caso da pesquisa de entidades na api, vale ressaltar a importância da performance e da abrangência da pesquisa. A pesquisa é feita por correspondência de caracteres em qualquer parte do campo pesquisado: inicio, meio ou fim. Como boa prática, é sugerido criar-se um campo computado e persistente na tabela que representa a entidade. O conteúdo deste campo será a concatenação de todos os campos nos quais a pesquisa deverá ser aplicada. Um índice deverá ser criado para agilizar as pesquisas neste campo. A classe da entidade não precisa ter este campo de pesquisa mapeado em suas propriedades. É altamente recomendado usar este campo como parâmetro para o campo de pesquisas do método de extensão genérico **AddNpgSqlRepository<E,I>()** que configura o repositório. No nosso exemplo acima, o campo de pesquisa usado é o campo "Search" na tabela "Persons" que representa a entidade na base de dados. Veja no link abaixo um script SQL de como ele pode ser criado na base de dados Postgres para a tabela "Persons":

[https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql](https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql)

### Como configurar o serviço de AutoCRUDValidation

A validação dos parâmetros de entrada, nos endpoints da api gerada pelo AutoCRUD, é obrigatória. Assim sendo, sua aplicação deverá implementar de forma apropriada todos os métodos da interface genérica **IServiceAutoCRUDValidation<E,I>**. Da mesma forma como no método de extensão do repositório, o tipo genérico "E" é a entidade e o tipo genérico "I" o tipo do seu identificador único.

O padrão de resposta dos métodos de validação são sempre uma tupla com dois campos. O primeiro campo é sempre um tipo boolean que diz se a validação foi ou não bem sucedida. O segundo campo é normalmente a entidade ou o identificador único a ser validado. Veja este exemplo de implementação:

[https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs)

Após implementar essa interface, basta usar igualmente o método genérico de extensão do AutoCRUD **AddServiceAutoCRUDValidation<E,I>()** a partir do buider da sua aplicação. Ela adicionará a classe de validação criada ao serviço de injeção de dependências da aplicação como abaixo:

builder.Services.AddServiceAutoCRUDValidation<Person, Guid, ServicePersonValidation>();

### Como usar a api

O maior trabalho na utilização do AutoCRUD é realmente a criação das entidades e a validação dos dados de entrada na api. Para que a extensão crie a api para o seu projeto, basta apenas chamar o método genérico de extensão a partir do objeto **WebApplication** da sua aplicação como abaixo:

app.UseAutoCRUD<Person, Guid>()

*Français (fr-fr)

Une extension simple permettant de créer automatiquement des opérations CRUD pour les projets .NET à l'aide des minimal APIs dans .NET 8.

Elle sert à créer des points de terminaison pour les opérations de création, de lecture, de mise à jour et de suppression d'une entité spécifique via des méthodes d'extension des classes de base **WebApplicationBuilder** et **WebApplication**. Ces extensions sont disponibles dans l'espace de noms **AutoCRUD.Extensions**.

Elle permet également d'intégrer des validations personnalisées pour chaque point de terminaison grâce à l'interface **IServiceAutoCRUDValidation** disponible dans l'espace de noms **AutoCRUD.Services**.

Dans un premier temps, elle s'intègre à PostgreSQL et SQL Server via deux implémentations génériques de l'interface **IRepository<E,I>**, disponibles respectivement dans les espaces de noms **AutoCRUD.Data.NpgSql** et **AutoCRUD.Data.SqlClient**. Pour cela, AutoCRUD utilise le package Dapper.

AutoCRUD deviendra un package lorsqu'il aura atteint une plus grande maturité (vs >= 1.0) et sera disponible sur NuGet.

### Comment ajouter AutoCRUD à votre projet

1. Pour commencer, clonez le projet à l'aide de la commande :

git clone https://github.com/AlexandrePatrocinio/AutoCRUD_Pkg.git

2. Compilez ensuite le projet à l'aide de la commande :

dotnet build -c Release

3. Copiez la DLL générée (AutoCRUD.dll) depuis le répertoire AutoCRUD_Pkg/AutoCRUD/bin/Release/net8.0 et collez-la dans un dossier approprié de votre projet.

4. Ajoutez une référence à la DLL dans votre fichier .csproj comme dans l'exemple suivant, en adaptant le chemin à votre contexte :

<Reference Include="AutoCRUD">
  <HintPath>.\AutoCRUD\AutoCRUD.dll</HintPath>
</Reference>

5. Vous pouvez également créer une référence directe au projet AutoCRUD_Pkg comme indiqué ci-dessous, en adaptant le chemin à votre contexte. Ce cas est idéal pour le débogage et la compréhension du fonctionnement des extensions :

<ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

### Configuration des entités

Commençons par identifier les entités de votre application qui seront référencées par AutoCRUD et ensuite enregistrées dans votre base de données.

AutoCRUD utilise la bibliothèque **Dapper** pour interagir avec la base de données. Ce choix s'explique par les performances reconnues de cette bibliothèque et la simplicité de cette version d'AutoCRUD. Dans la version actuelle, les tests d'AutoCRUD garantissent uniquement le mappage des entités simples avec des propriétés de données .NET primitives à l'aide de **Dapper**. Par exemple, les implémentations des dépôts disponibles dans AutoCRUD garantissent uniquement les entités avec des propriétés de types **int**, **string**, **decimal**, ainsi que les propriétés de type **Array** de types primitifs. Un exemple sera présenté ci-dessous.

Si nécessaire, vous pouvez créer votre propre version du dépôt, mieux adaptée à vos besoins. Il suffit d'implémenter l'interface **IRepository<E,I>** disponible dans l'espace de noms **AutoCRUD.Data** et de configurer le conteneur d'injection de dépendances .NET pour qu'il reconnaisse votre nouvelle classe Repository.

À titre d'exemple, j'utiliserai le projet [api](https://github.com/AlexandrePatrocinio/api) disponible sur mon GitHub. Dans cette API, l'entité « Person » a été identifiée. Une classe de modèle (ou DTO) a été créée pour cette entité. Elle implémente l'interface générique **IEntity<I>** disponible dans l'espace de noms **AutoCRUD.Models**. Le paramètre générique de type **I** doit être une **structure** et représente le type de l'identifiant unique de l'entité. Il s'agit généralement de la clé primaire de la table à mapper dans la base de données. Dans l'exemple d'entité « Person » utilisé dans cette API, le type **Guid** a été utilisé pour la propriété **Id**. Consultez l'implémentation de la classe au lien ci-dessous :

[https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs)

### Configuration des dépôts

Pour ajouter le service de dépôt AutoCRUD au conteneur d'injection de dépendances de l'application, suivez simplement l'exemple ci-dessous dans votre fichier de démarrage, généralement **Program.cs**. Pour ce faire, importez l'espace de noms **AutoCRUD.Extensions** :

builder.Services.AddNpgSqlRepository<Person,Guid>("Persons", "ID", connectionString, "Search");

Le type d'entité à mapper (Person) et le type de son identifiant unique (Guid) sont passés comme paramètres de type générique à la méthode d'extension AutoCRUD **AddNpgSqlRepository<E,I>()**. Le premier paramètre de la méthode spécifie la table à utiliser dans la base de données (« Personnes »), le deuxième le nom de la propriété clé correspondant à l'identifiant unique (ID) de l'entité, le troisième la chaîne de connexion à la base de données et enfin le nom de la propriété utilisée pour les recherches d'entités dans l'API. Ce dernier paramètre est facultatif. S'il n'est pas fourni, la propriété clé spécifiée dans le deuxième paramètre est utilisée par défaut pour effectuer les recherches.

Dans le cadre des recherches d'entités via l'API, il est essentiel de souligner l'importance des performances et de la portée de la recherche. Celle-ci s'effectue en faisant correspondre des caractères n'importe où dans le champ recherché : début, milieu ou fin. Il est recommandé de créer un champ calculé et persistant dans la table représentant l'entité. Le contenu de ce champ sera la concaténation de tous les champs sur lesquels la recherche doit s'appliquer. Un index doit être créé pour accélérer les recherches dans ce champ. Il n'est pas nécessaire que la classe d'entité ait ce champ de recherche mappé dans ses propriétés. Il est fortement recommandé d'utiliser ce champ comme paramètre pour le champ de recherche de la méthode d'extension générique `AddNpgSqlRepository<E,I>()` qui configure le référentiel. Dans notre exemple, le champ de recherche utilisé est le champ « Search » de la table « Persons » qui représente l'entité dans la base de données. Vous trouverez ci-dessous un lien vers un script SQL montrant comment le créer dans une base de données Postgres pour la table « Persons » :

[https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql](https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql)

### Configuration du service AutoCRUDValidation

La validation des paramètres d'entrée des points de terminaison de l'API générée par AutoCRUD est obligatoire. Votre application doit donc implémenter correctement toutes les méthodes de l'interface générique **IServiceAutoCRUDValidation<E,I>**. À l'instar de la méthode d'extension du dépôt, le type générique « E » représente l'entité et le type générique « I » son identifiant unique.

La réponse standard des méthodes de validation est toujours un tuple à deux champs. Le premier champ est toujours de type booléen et indique si la validation a réussi ou non. Le second champ correspond généralement à l'entité ou à l'identifiant unique à valider. Voir cet exemple d'implémentation :

[https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs)

Après avoir implémenté cette interface, utilisez simplement la méthode d'extension générique AutoCRUD **AddServiceAutoCRUDValidation<E,I>()** depuis le builder de votre application. Elle ajoutera la classe de validation créée au service d'injection de dépendances de l'application, comme suit :

builder.Services.AddServiceAutoCRUDValidation<Person, Guid, ServicePersonValidation>();

### Utilisation de l'API

La principale tâche liée à l'utilisation d'AutoCRUD consiste à créer les entités et à valider les données d'entrée dans l'API. Pour que l'extension crée l'API de votre projet, il vous suffit d'appeler la méthode d'extension générique correspondante depuis l'objet **WebApplication** de votre application, comme indiqué ci-dessous :

app.UseAutoCRUD<Person, Guid>()

*English (en-us)

A simple extension for automatically creating CRUD operations for .NET projects using the minimal APIs in .NET 8.

It creates endpoints for creating, reading, updating, and deleting specific entities through extension methods of the base classes **WebApplicationBuilder** and **WebApplication**. These extensions are available in the **AutoCRUD.Extensions** namespace.

It also allows for the integration of custom validations for each endpoint using the **IServiceAutoCRUDValidation** interface, available in the **AutoCRUD.Services** namespace.

Initially, it integrates with PostgreSQL and SQL Server via two generic implementations of the **IRepository<E,I>** interface, available in the **AutoCRUD.Data.NpgSql** and **AutoCRUD.Data.SqlClient** namespaces, respectively. For this, AutoCRUD uses the Dapper package.

AutoCRUD will become a package once it reaches a higher level of maturity (vs >= 1.0) and is available on NuGet.

### How to add AutoCRUD to your project

1. To begin, clone the project using the command:

git clone https://github.com/AlexandrePatrocinio/AutoCRUD_Pkg.git

2. Then compile the project using the command:

dotnet build -c Release

3. Copy the generated DLL (AutoCRUD.dll) from the AutoCRUD_Pkg/AutoCRUD/bin/Release/net8.0 directory and paste it into a suitable folder within your project.

4. Add a reference to the DLL in your .csproj file as in the following example, adapting the path to your context:

<Reference Include="AutoCRUD">
  <HintPath>.\AutoCRUD\AutoCRUD.dll</HintPath>
</Reference>

5. You can also create a direct reference to the AutoCRUD_Pkg project as shown below, adapting the path to your context. This is ideal for debugging and understanding how extensions work:

<ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

### Entity Configuration

Let's start by identifying the entities in your application that will be referenced by AutoCRUD and then stored in your database.

AutoCRUD uses the **Dapper** library to interact with the database. This choice is based on the library's proven performance and the simplicity of this version of AutoCRUD. In the current version, AutoCRUD tests only guarantee the mapping of simple entities to primitive .NET data properties using **Dapper**. For example, the repository implementations available in AutoCRUD only guarantee entities with properties of types **int**, **string**, **decimal**, and **Array** properties of primitive types. An example will be shown below.

If necessary, you can create your own version of the repository, better suited to your needs. Simply implement the **IRepository<E,I>** interface available in the **AutoCRUD.Data** namespace and configure the .NET dependency injection container to recognize your new Repository class.

As an example, I will use the [api](https://github.com/AlexandrePatrocinio/api) project available on my GitHub. In this API, the entity "Person" has been identified. A model class (or DTO) has been created for this entity. It implements the generic **IEntity<I>** interface available in the **AutoCRUD.Models** namespace. The generic parameter of type **I** must be a **structure** and represents the type of the entity's unique identifier. This is usually the primary key of the table to be mapped in the database. In the example entity "Person" used in this API, the **Guid** type has been used for the **Id** property. See the class implementation at the link below:

[https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Models/Person.cs)

To add the AutoCRUD repository service to your application's dependency injection container, simply follow the example below in your startup file, typically **Program.cs**. To do this, import the **AutoCRUD.Extensions** namespace:

builder.Services.AddNpgSqlRepository<Person,Guid>("Persons", "ID", connectionString, "Search");

The entity type to map (Person) and the type of its unique identifier (Guid) are passed as generic type parameters to the AutoCRUD extension method **AddNpgSqlRepository<E,I>()**. The first parameter of the method specifies the table to use in the database ("Persons"), the second the name of the key property corresponding to the entity's unique identifier ("ID"), the third the database connection string, and finally the name of the property used for entity searches in the API. This last parameter is optional. If it is not provided, the key property specified in the second parameter is used by default to perform searches.

When searching for entities via the API, it is essential to emphasize the importance of search performance and scope. The search is performed by matching characters anywhere within the searched field: beginning, middle, or end. It is recommended to create a calculated and persistent field in the table representing the entity. The content of this field will be the concatenation of all the fields on which the search should be applied. An index should be created to speed up searches in this field. The entity class does not need to have this search field mapped in its properties. It is strongly recommended to use this field as a parameter for the search field in the generic extension method **AddNpgSqlRepository<E,I>()** which configures the repository. In our example, the search field used is the "Search" field in the "Persons" table, which represents the entity in the database. Below is a link to an SQL script showing how to create it in a Postgres database for the "Persons" table:

[https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql](https://github.com/AlexandrePatrocinio/api/blob/main/SQLScripts/Postgres/pg_script.sql)

### Configuring the AutoCRUDValidation Service

Validation of input parameters for the API endpoints generated by AutoCRUD is mandatory. Therefore, your application must correctly implement all methods of the generic interface **IServiceAutoCRUDValidation<E,I>**. Similar to the repository extension method, the generic type "E" represents the entity and the generic type "I" its unique identifier.

The standard response from the validation methods is always a two-field tuple. The first field is always a boolean and indicates whether the validation was successful or not. The second field typically corresponds to the entity or unique identifier to be validated. See this example implementation:

[https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs](https://github.com/AlexandrePatrocinio/api/blob/main/Services/ServicePersonValidation.cs)

After implementing this interface, simply use the generic AutoCRUD extension method **AddServiceAutoCRUDValidation<E,I>()** from your application's builder. This will add the created validation class to the application's dependency injection service, as follows:

builder.Services.AddServiceAutoCRUDValidation<Person, Guid, ServicePersonValidation>();

### Using the API

The main task when using AutoCRUD is to create entities and validate input data in the API. To have the extension create the API for your project, simply call the corresponding generic extension method from your application's **WebApplication** object, as shown below:

app.UseAutoCRUD<Person, Guid>()

### Endpoints examples

**POST http://domain.com/persons
body
{
    "Alias": "Ben",
    "Name": "Bernardo Barbosa Silva",
    "Birthdate": "1991-10-09",
    "Stack": ["C#","Unity","Postgres"]
}**

*RESPONSE http 201 Created
body
{
    "id": "664ffa0e-2d4d-4516-858c-39aab60b1aa4",
    "alias": "Ben",
    "name": "Bernardo Barbosa Silva",
    "birthdate": "1991-10-09T00:00:00",
    "stack": [
        "C#",
        "Unity",
        "Postgres"
    ]
}*
--------------------------------------------------------------------------

**POST http://domain.com/persons/batch
body
[
    {
        "alias": "Ale",
        "name": "Alexandre Roberto Alcantra",
        "birthdate": "1996-02-21T00:00:00",
        "stack": ["kotlin","mobile","MongoDb"]
    },
    {
        "alias": "ALP",
        "name": "Alexandre Lino Pereira",
        "birthdate": "1998-05-17T00:00:00",
        "stack": ["elixir","Fenix","MariaDB"]
    },
    {
        "alias": "Bar",
        "name": "Bruno Almeida Leite",
        "birthdate": "1990-01-13T00:00:00",
        "stack": ["F#","MAUI","CosmoDB"]
    }    
]**

*RESPONSE http 201 Created
body
3 /*Number of entities created*/*
--------------------------------------------------------------------------

**PUT http://domain.com/persons
body
{
    "id": "664ffa0e-2d4d-4516-858c-39aab60b1aa4",
    "alias": "Ben",
    "name": "Bernardo Barbosa Silva",
    "birthdate": "1990-10-09T00:00:00",
    "stack": ["C#","Unity","MongoDB"]
}**

*RESPONSE http 200 OK
body
{
    "id": "664ffa0e-2d4d-4516-858c-39aab60b1aa4",
    "alias": "Ben",
    "name": "Bernardo Barbosa Silva",
    "birthdate": "1990-10-09T00:00:00",
    "stack": [
        "C#",
        "Unity",
        "MongoDB"
    ]
}*
--------------------------------------------------------------------------

**GET http://domain.com/persons?t=ale /*t = search term*/**

*RESPONSE http 200 OK
body
[
    {
        "id": "da1f440c-b603-462b-8fc2-d5e4425719a9",
        "alias": "Ale",
        "name": "Alexandre Roberto Alcantra",
        "birthdate": "1996-02-21T00:00:00",
        "stack": [
            "kotlin",
            "mobile",
            "MongoDb"
        ]
    },
    {
        "id": "ec93f941-32d2-45d2-928f-96ffa81b1759",
        "alias": "ALP",
        "name": "Alexandre Lino Pereira",
        "birthdate": "1998-05-17T00:00:00",
        "stack": [
            "elixir",
            "Fenix",
            "MariaDB"
        ]
    }
]*
--------------------------------------------------------------------------

**GET http://domain.com/persons?o=Alias&pg=2&sz=3 /*o = order by field; pg = page number; sz = page size*/**

*RESPONSE http 200 OK
body
[
    {
        "id": "d4f7779c-8887-4b69-894a-15de363074b2",
        "alias": "Bar",
        "name": "Bruno Almeida Leite",
        "birthdate": "1990-01-13T00:00:00",
        "stack": [
            "F#",
            "MAUI",
            "CosmoDB"
        ]
    },
    {
        "id": "664ffa0e-2d4d-4516-858c-39aab60b1aa4",
        "alias": "Ben",
        "name": "Bernardo Barbosa Silva",
        "birthdate": "1990-10-09T00:00:00",
        "stack": [
            "C#",
            "Unity",
            "MongoDB"
        ]
    },    
    {
        "id": "604a4956-9518-41a5-8bc4-30116751e7f5",
        "alias": "Lau",
        "name": "Lauro Mendonça Magalhães",
        "birthdate": "1985-07-06T00:00:00",
        "stack": [
            "Java",
            "React",
            "Oracle"
        ]
    }
]*
--------------------------------------------------------------------------

**GET http://domain.com/persons/e68df3dd-ee28-4067-a4ea-dca421828306**

*RESPONSE http 200 OK
body
{
    "id": "e68df3dd-ee28-4067-a4ea-dca421828306",
    "alias": "Mia",
    "name": "Michelle Miranda Golveia",
    "birthdate": "1996-09-05T00:00:00",
    "stack": [
        "Javascript",
        "node",
        "MariaDB"
    ]
}*
--------------------------------------------------------------------------

**DELETE http://domain.com/persons/e55fa387-2db1-4c01-99ac-89906c2b8cae**

*RESPONSE http 200 OK
body
{
    "id": "e55fa387-2db1-4c01-99ac-89906c2b8cae",
    "alias": "LMM",
    "name": "Lauro Mendonça Magalhães",
    "birthdate": "1985-07-06T00:00:00",
    "stack": [
        "Java",
        "React",
        "Oracle"
    ]
}*
--------------------------------------------------------------------------

**GET http://domain.com/count-persons**

*RESPONSE http 200 OK
body
32*

### Package dependencies

- Dapper Version="2.1.66"
- Microsoft.AspNetCore.Mvc Version="2.3.0"
- Npgsql Version="9.0.3"
- Microsoft.Data.SqlClient Version="6.1.0"
- System.Data.SqlClient Version="4.9.0

***
