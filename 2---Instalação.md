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

### Inicializar Mongo (mongod) como serviço
* Para não ter que abrir um terminal e digitar "mongod" para iniciar o serviço do mongo DB, basta encerrar o "mongo" e o "mongod" caso estejam em execução.
* Criar uma pasta para armazenar _os logs_, criar na pasta padrão: _C:\data\log_
* Abrir um novo terminal e digitar: _mongod --install --serviceName "Mongo DB" --serviceDisplayName "Mongo DB" --logpath c:\data\log\log.log_
* Abrir serviços do Windows (services.msc), e basta encontrar o serviço criado "Mongo DB" e iniciar.

 







