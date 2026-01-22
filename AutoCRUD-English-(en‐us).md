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

   < Reference Include="AutoCRUD">

     < HintPath>.\AutoCRUD\AutoCRUD.dll< /HintPath>

   < /Reference>

5. You can also create a direct reference to the AutoCRUD_Pkg project as shown below, adapting the path to your context. This is ideal for debugging and understanding how extensions work:

   < ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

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