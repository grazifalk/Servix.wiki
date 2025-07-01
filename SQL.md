**SQL** Linguagem de Consulta Estruturada
A linguagem SQL é usada para gerenciar banco de dados e executar operações nele. Segue padrão quer foi adotado pela ANSI e pela ISO. As instruções SQL são usadas para executar tarefas como inserir, atualizar, remover e recuperar dados de um banco de dados.

**DML** - linguagem de manipulação de dados. Usamos para Inserir, Atualizar e Remover registros de uma tabela.
**DDL** - linguagem de definição de dados. Usamos para criar objetos como tabela, view, campos e índices.
**DCL** - linguagem de controle de dados. Usamos para gerenciar permissões de usuários (exemplo: controlar o que pode e não pode executar no banco de dados).
**DTL** - linguagem de transação de dados. Usamos para garantir a integridade dos dados quando precisamos executar operações atômicas (exemplo: quando precisamos inserir vários registros e garantir que seja persistido tudo ou nada).
**DQL** - linguagem de consulta de dados. Usada para efetuar consultas em banco de dados (mais utilizada e mais conhecida).

**SQL SERVER** é um SGBDR (Sistema Gerenciador de Banco de Dados Relacional).

**Modelo Relacional** é uma forma de representação de dados. Os dados são representados como uma coleção de tabelas que podem possui relações. Cada tabela deve possuir um nome único dentro daquele contexto e um conjunto de atributos. Todos os valores de uma coluna devem ser do mesmo tipo de dados. A cardinalidade é um dos principais princípios desse modelo, através dela é definido o grau de relação entre duas tabelas.
Níveis de relacionamento: um pra um, um pra muitos, muitos para muitos.

**Banco de dados** é uma coleção organizada de dados estruturados. Esses dados podem ser armazenados na memória ou arquivo no disco e é gerenciado por um SGDB.

**Tabela** é uma estrutura de dados formada por alguns atributos.

**Chave primária** é uma ou mais colunas que faz com que um registro ou uma linha seja totalmente exclusiva. Podemos definir chaves compostas por uma ou mais coluna. Não permite a duplicidade de dados para uma tabela.

**Chave estrangeira** é usada para fazer relação entre duas tabelas. Campo de uma tabela que faz referência a chave primária de outra tabela.

**T-SQL** (Transact-SQL) é uma extensão do SQL com algumas melhorias. Geralmente é usado pra functions, stored procedures e variáveis no SQL server.