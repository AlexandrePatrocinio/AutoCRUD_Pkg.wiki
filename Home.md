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

    < Reference Include="AutoCRUD">

      < HintPath>.\AutoCRUD\AutoCRUD.dll < /HintPath>

    < /Reference>

5. Se preferir pode fazer uma referência direta ao projeto AutoCRUD_Pkg como abaixo adaptando igualmente o caminho para o seu contexto. Este caso é mais indicado para Debug e compreensão de como funciona as extentions:

< ProjectReference Include="..\AutoCRUD_Pkg\AutoCRUD\AutoCRUD.csproj" />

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
