Welcome to the Accenture-Grupo-Ada wiki!

### SERVICE DADOS

 **Método `carregareMigrar`**

Responsável por chamar o ServicePandas que cria um arquivo compilado dos CSVs disponibilizados e de instanciar os Services de Cliente e Transação que posteriormmente são passados por parâmetro para o método de migração

**Método `migracaoCliente`**

Responsável por receber por parâmetro os objetos de Service cliente local e remoto e realizar a passagem dos objetos instânciados do tipo cliente (pelo método ler de service cliente local) para o método escrever de do service cliente remoto que faz a inserção dos dados no banco de dados


**Método criarTabelasDB**

Método responsável por criar instâncias de cliente e transação que irão chamar o método de criar seuas respectivas tabelas.

**Método dropAllTables**

Apaga todas as tabelas do banco de dados

**Método sumarizarDB**

Traz a qauntidade de registros das tabelas do banco de dados

### SERVICE CLIENTE

* Método ler

* Método escrever

### SERVICE CLIENTE LOCAL

* Método ler

### SERVICE CLIENTE REMOTO

* Método createTable

* Método insert

* Método escrever

### SERVIÇO ODBC

* Método openConnection

* Método closeConnection

* Método deleteAllTables

* Método testConnection

* Método checkIfTableExists

### SERVICE PANDAS

* Método lerPandas
* Método readDataTransacao

* Método readDataCliente

### SERVICE TRANSAÇÃO

* ServicoTransacao

### SERVICE TRANSAÇÃO LOCAL

* Método ler

### SERVICE TRANSACAO REMOTO

* Método createTable

* Método insert

* Método escrever
