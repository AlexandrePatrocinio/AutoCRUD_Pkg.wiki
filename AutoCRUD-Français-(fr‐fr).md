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

   < Reference Include="AutoCRUD">

     < HintPath>.\AutoCRUD\AutoCRUD.dll< /HintPath>

   < /Reference>

5. Vous pouvez également créer une référence directe au projet AutoCRUD_Pkg comme indiqué ci-dessous, en adaptant le chemin à votre contexte. Ce cas est idéal pour le débogage et la compréhension du fonctionnement des extensions :

   < ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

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