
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

### OPERADORES
* Inserir alguns registos para testar cada um dos operadores:
* db.pessoa.insert({nome:'maria 1', idade:10, estadocivil:'solteira'})
* db.pessoa.insert({nome:'maria 2', idade:15, estadocivil:'solteira'})
* db.pessoa.insert({nome:'maria 3', idade:20, estadocivil:'solteira'})
* db.pessoa.insert({nome:'maria 4', idade:25, estadocivil:'casada'})
* db.pessoa.insert({nome:'MARIA', idade:30, estadocivil:'casada'})
* db.pessoa.insert({nome:'dona maria', idade:50, estadocivil:'casada'})
* db.pessoa.find()

* **$eq** -> db.pessoa.find({idade:{$eq:15}})
* **$gt** -> db.pessoa.find({idade:{$gt:15}})
* **$gte** -> db.pessoa.find({idade:{$gte:15}})
* **$lt** -> db.pessoa.find({idade:{$lt:15}})
* **$lte** -> db.pessoa.find({idade:{$lte:15}})
* **$ne** -> db.pessoa.find({estadocivil:{$ne:'casada'}})
* **$in** -> db.pessoa.find({idade:{$in:[10,20,30]}})
* **$nin** -> db.pessoa.find({idade:{$nin:[10,20,30]}})
* **distinct** -> db.pessoa.distinct('estadocivil')
* **$regex** -> db.pessoa.find({nome:{$regex:/^maria/}}) -> apenas registro que começam com "maria"
* **$regex** -> db.pessoa.find({nome:{$regex:/.*maria.*/}}) -> todos os registro que tenham maria
* **$or** -> db.pessoa.find({$or:[{nome:{$eq:'maria'}}, {idade:{$eq:15}}]})
* **$and** -> db.pessoa.find({$and:[{nome:{$regex:/.*maria.*/}}, {idade:{$eq:15}}]})
* **$exists** -> db.pessoa.find({idade:{$exists:true}}) -> retorna todos os documentos (registros) que estejam com o campo idade preechido, os que tiverem com ele vazio são ignorados
* **$like** -> db.pessoa.find({nome:/maria/}) -> todos os documentos que possuem maria
* **$like** -> db.pessoa.find({nome:/maria$/}) -> todos os documentos que terminam com maria
* **$like** -> db.pessoa.find({nome:/^maria/}) -> todos os documentos que começam com maria (minusculo)
* **$like** -> db.pessoa.find({nome:/^MARIA/}) -> todos os documentos que começam com MARIA (maiúsculo)
* **$like** -> db.pessoa.find({nome:/^MARIA/i}) -> todos os documentos que começam com MARIA (minusculo / maiúsculo)







