Welcome to the Accenture-Grupo-Ada wiki!

### SERVICE DADOS

 **Método `carregareMigrar`**

Responsável por chamar o ServicePandas que cria um arquivo compilado dos CSVs disponibilizados e de instanciar os Services de Cliente e Transação que posteriormmente são passados por parâmetro para o método de migração

**Método `migracaoCliente`**

Responsável por receber por parâmetro os objetos de Service cliente local e remoto e realizar a passagem dos objetos instânciados do tipo cliente (pelo método ler de service cliente local) para o método escrever de do service cliente remoto que faz a inserção dos dados no banco de dados


**Método `criarTabelasDB`**

Método responsável por criar instâncias de cliente e transação que irão chamar o método de criar seuas respectivas tabelas.

**Método `dropAllTables`**

Apaga todas as tabelas do banco de dados

**Método `sumarizarDB`**

Traz a qauntidade de registros das tabelas do banco de dados

### SERVICE CLIENTE

**Método `ler`**

Método asbtrato

**Método `escrever`**

Método asbtrato

### SERVICE CLIENTE LOCAL

**Método `ler`**

Realiza a leitura do arquivo compilado de clientes. Cria uma instância de cliente para cada linha de dados e acumula os clientes instanciados no YIELD

### SERVICE CLIENTE REMOTO

**Método `createTable`**

Cria a tabela de clientes

**Método `insert`**

Insere os dados na tabela de clientes

**Método `escrever`**

Percorre o YIELD e passa por parâmetro a instância de cliente para o método de insert 

### SERVIÇO ODBC

**Método `openConnection`**

Abra a conexão com o banco de dados e retorna uma conexão

**Método `deleteAllTables`**

Apaga todos os registros do banco de dados

**Método `testConnection`**

Teste se a conexão com o banco de dados foi estabelecida e escreve uma mensagem na tela

**Método `checkIfTableExists`**

Método que recebe uma nome de tabela como  parâmetro e checa se ela existe no schema no banco de dados. Retorna verdadeiro quando a tabela existe e falso caso não exista.

### SERVICE PANDAS

**Método `lerPandas`**

Método recursivo de ler e  juntar arquivos do tipo csv.

**Método `readDataTransacao`**

Método que fornece ao lerPandas o nome parcial do arquivo de transacao (in e out), o indice, e uma tabela base para iniciar a leitura (ou None)

**Método `readDataCliente`**

Método que fornece ao lerPandas o nome parcial do arquivo de clientes, o indice, e uma tabela base para iniciar a leitura (ou None)

### SERVICO TRANSAÇÃO

**Método `ler`**

Método abstrato

**Método `escrever`**

Método abstrato

### SERVICE TRANSAÇÃO LOCAL

**Método `ler`**

Realiza a leitura do arquivo compilado de transações. Cria uma instância de transacao para cada linha de dados e acumula as transações instanciadas no YIELD

### SERVICE TRANSACAO REMOTO

**Método `createTable`**

Cria a tabela de transação

**Método `insert`**

Insere os dados na tabela de transação

**Método `escrever`**

Percorre o YIELD e passa por parâmetro a instância de transação para o método de insert 
