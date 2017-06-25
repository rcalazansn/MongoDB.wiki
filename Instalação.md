### Comparativo (banco de dados)

SQL Sever   MongoDB
Tabelas     Collections
Linhas      Documentos
Colunas     Campos

### Instalação
https://www.mongodb.com/ (download MSI para facilitar)

### Criar variável de ambiente
* Copiar o endereço de instalação do mongo, por exemplo:
* _c:\arquivos de programa\mongo\server\3.4\bin_ (caminho pode mudar de acordo com a versão da instalação)
* Abrir variáveis de ambiente windows
* PATH -> editar, e final colocar o caminho do mongo (até a basta bin)->OK 

### verificar instalação/versão
* cmd (administrador)
* mongo (enter) -> será mostrada a versão
  Obs: mensagem de falha de conexão normal, pois o serviço não está ativo ainda.

### Banco de dados (mongoDB)
* Por padrão o banco de dados mongoDB fica em: c:\data\db 
  (caso não tenha criar está estrutura de pastas)

### Serviço mongoDB
* cmd-> mongod 
(será levantado o serviço mongoDB, será criada algumas pastas e arquivos no diretório c:\data\db)

 ### Criar banco de dados
* Abrir novo cmd
* digitar "mongo" (será realizada a conexão com o servidor "mongod")
* digitar "use dbTeste", nome do banco de dados a ser criado
* digitar "show dbs", mostra os banco de dados
* digitar "db", mostra o banco de dados atual

### Comandos
* Criar coleção: "db.pessoa", sobre a base de dados que se deseja (caso a coleção não exista ela será criada)

#### INSERT
* INSERT: "db.pessoa.insert({nome:'Rodrigo', email:'rcalazansn@gmail.com'})", formato json
será exibida a quantidade de documentos(linhas) afetadas para coleção(tabela), no caso 1.
* INSERT: "db.pessoa.insert({nome:'Joao', idade:'30'})", mesma coleção foi possível inserir novo documento (sem a "propriedade email, e com uma nova "idade")
* INSERT: "db.pessoa.insert({nome:'Maria', idade:'50',email:'maria@testemongo.com'})", qualquer tipo de estrutura (respeitando um json definido inicialmente)

#### SELECT
* SELECT: "db.pessoa.find()", será exibido os documentos (linhas) da coleção (tabela)
* SELECT: "db.pessoa.find().pretty()", será formatada a exibição dos documentos (linhas)
* SELECT: "db.pessoa.find({nome:'rodrigo'})", a consulta retorna o documento encontrado (where)
* SELECT: "db.pessoa.findOne()", a consulta retorna um documento (primeiro)
* SELECT: "db.pessoa.find({email:'rcalazansn@gmail.com'}, {nome:0})", a consulta retorna um documento (de acordo com where), sem o campo "coluna" _nome_ (0=não exibe campo 1=exibe campo)

#### UPDATE
* UPDATE: "db.pessoa.update({nome:'Maria'}, {idade:40})", será apresentado que encontrou o documento e o alterou
* SELECT: "db.pessoa.find({idade:40})", será apresentado o documento "maria", porém sem a campo nome, este comportamento é padrão mongo. Quando é realizado um "update" é substitui o documento encontrado pelo novo, o que inclui os campos.
* INSERT: "db.pessoa.insert({nome:'maria', idade:48})"
* SELECT: "db.pessoa.find().pretty(), exibir todos os documentos, incluindo o que acabou ser ser incluído "maria"
* UPDATE: "db.pessoa.update({nome:maria},{$set:{idade:32}})", utilizando o comando _$set:_ será alterada o campo "idade" mas mantendo o campo "nome"
* SELECT: "db.pessoa.find({nome:'maria'})
* UPDATE: "db.pessoa.update({nome:'maria'},{$set:{nome:'joao'}})", agora temos dois registros como nome igual a 'joao' ("db.pessoa.find({nome:'joao'}).pretty()")
* UPDATE: "db.pessoa.update({nome:'joao'},{$set:{nome:'joao alterado'}})", altera apenas 1 documento, mesmo a condição trazendo 2 documentos, isto acontece por segurança, por padrão o mongodb altera sempre 1 documento (registro) encontrado no filtro de busca, desta forma evitar uma atualização incorreta por engano por exemplo: _update _sem _where_
* INSERT: inserir dois documentos novos com o mesmo nome: "db.pessoa.insert({nome:'carlos', idade:12})" e "db.pessoa.insert({nome:'carlos', idade:10})"
* SELECT: "db.pessoa.find({nome:'carlos'})", será retornado os dois registros "carlos" que acabaram de ser incluídos
* UPDTE: "db.pessoa.update({nome:'carlos'},{$set:{nome:'carlos alterado'}}, {multi:true})", agora utilizando o parâmetro _multi:true_, desta forma será alterado todos os documentos que atendam a condição _where_.
SELECT: "db.pessoa.find({nome:'carlos alterado'}).pretty()", os dois registros que foram alterados.
* INSERT / UPDATE: " db.pessoa.update({nome:'luiz'},{$set:{idade:2}},{multi:true, upsert:1})", o parâmetro _upsert:1_, faz a verificação se o registro existe ou não, caso exista é atualizado caso contrario ele é criado. "db.pessoa.find({nome:'luiz'}).pretty()"

#### REMOVE
* REMOVE: "db.pessoa.remove({nome:'rodrigo'}), remove o documento encontrado
* REMOVE: "db.pessoa.remove({nome:'carlos alterado'}), remove os documentos encontrados, não existe um parâmetro de segurança como no update (atualiza apenas um documento por vez)

### Inicializar Mongo (mongod) como serviço
* Para não ter que abrir um terminal e digitar "mongod" para iniciar o serviço do mongo DB, basta encerrar o "mongo" e o "mongod" caso estejam em execução.
* Criar uma pasta para armazenar _os logs_, criar na pasta padrão: _C:\data\log_
* Abrir um novo terminal e digitar: _mongod --install --serviceName "Mongo DB" --serviceDisplayName "Mongo DB" --logpath c:\data\log\log.log_
* Abrir serviços do Windows (services.msc), e basta encontrar o serviço criado "Mongo DB" e iniciar.

 







