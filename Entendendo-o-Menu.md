## APRENDENDO A ULTILIZAR O NOSSO SISTEMA

**1 - Testar conexão com banco de dados**

Chama o metodo `ServiceODBC.testConnection` para conectar o banco de dados

**2 - Criar estruturas de tabela no banco de dados**

Chama o método `ServiceDados.criarTabelasDBC` para criar estruturas de tabela

**3 - Apagar todos as tabelas do Banco de dados**

Chama o `ServiceODBC.dropAllTables` para Apagar todos as tabelas do Banco de dados

**4 - Carregar dados via csv e iniciar migração para banco de dados**

Chama o `ServiceDados.carregareMigrar` para Carregar dados do CSV

**5 - Sumarizar dados salvos no Banco de dados**

Chama o `ServiceDados.sumarizarDB` para  Sumarizar dados salvos no Banco de dados

**6 - Apagar todos os dados do Banco de dados**

Chama o `ServiceODBC.deleteAllTables` para Apagar todos os dados do Banco de dados




### SERVICE DADOS

Método carregareMigrar

Método migracaoCliente
      
Método criarTabelasDB
        
Método dropAllTables
      
Método sumarizarDB
                    


### SERVICE CLIENTE 

Método ler 

Método escreve

### SERVICE CLIENTE LOCAL

Método ler

### SERVICE CLIENTE REMOTO 

Método createTable

Método insert

Método escrever



### SERVIÇO ODBC 

Método openConnection

Método closeConnection
            
Método deleteAllTables

Método testConnection

Método checkIfTableExists


   
### SERVICE PANDAS

Método readDataTransacao
      
Método readDataCliente



### SERVICE TRANSAÇÃO 

ServicoTransacao


### SERVICE TRANSAÇÃO LOCAL 

Método ler


### SERVICE TRANSACAO REMOTO

Método createTable

Método insert

Método escrever
