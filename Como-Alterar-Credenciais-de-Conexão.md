## Como Alterar Credenciais de Conexão com o Banco de Dados

Nosso sistema faz utilização de uma conexão através da classe `ServiceODBC()`

Para garantir segurança no acesso ao banco nós passamos através da leitura de um arquivo oculto `.env` os parâmetros de conexão

`server =os.getenv('SERVER')` `database =os.getenv('DATABASE')` `username =os.getenv('DBUSERNAME') ` e `password =os.getenv('PASSWORD')`

O arquivo `.env `deve ficar na pasta raiz do projeto e conter os parâmetros de acesso da seguinte forma:

SERVER=`nome/url do servidor`

DATABASE=`nome do database`

DBUSERNAME=`usuário criado para fazer o acesso`

PASSWORD=`senha do usuário`

