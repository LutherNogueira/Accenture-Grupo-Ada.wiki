# Criando a VM

Pesquisa por Virtual Machine no portal do azure e completa com as informações

- **Subscription :** Avaliação Gratuita
- **Resource group :** escolha o grupo de recursos de sua preferência
- **Virtual machine name**: escolha o nome de sua preferência
- **Region:** Brazil South
- **Availability options:** No infrastructure redundancy required
- **Security type:** Standard
- **Image:** Ubuntu Server 20.04 LTS - Gen2
- **Size**: Standard B2ms (2 vcpu, 8 GiB memory)
- **Authentication type:** Password
- **Username:** escolha de sua preferência (guarde bem, vamos usar)
- **Password**: escolha de sua preferência (guarde bem, vamos usar)
- **Public inbound ports**: Allow selected ports
- **Select inbound ports**: SSH(22)
- **OS disk type:** Standard SSD LRS
- **Data disk**: Create new disk
  - Size: 128gb
  - Delete disk with VM: True

Então selecione Review + Create. Após todas as checagens darem certo, crie a VM.

# Conectando na VM

Assim que a VM estiver disponível vá para o recurso e copie o Public IP address.

No seu computador, abra o terminal e dê o seguinte comando:

`ssh user_name@publicAddress`

* Substitua user_name pelo UserName informado ao criar a VM, e o publicAddress pelo Public Addres copiado da VM. 
* Assim que você rodar o comando uma senha vai ser solicitada. Basta informar a Password que foi criado na VM.

Esse comando vai conectar o terminal do seu computador com o terminal da VM. Assim todos os comando que forem dados vão ser rodados na VM e não no seu computador. 

## Clonando o repositório

Essa imagem do ubuntu já vem com o python 3.8 instalado, então vamos começar atualizando a lista das versões dos pacotes disponíveis do **apt-get**

`sudo apt-get update`

O comando `sudo` nos dá permissão de administrador. Alguns comandos só podem rodados com permissão de administrador. Agora vamos instalar o git:

`sudo apt-get install git-all`

O comando abaixo clona o repositório Accenture-Grupo-Ada:

`git clone https://github.com/LutherNogueira/Accenture-Grupo-Ada.git`

## Instalando dependências do projeto

Agora vamos instalar alguns pacotes pra poder rodar o script. Primeiro começamos com o pacote `unixodbc-dev` que vai nos permitir fornecer um ODBC (padrão de acesso de sistemas de banco de dados) que funciona com sistemas baseados em unix, como ubuntu,  que nos permite acessar via API os dados dos banco de dados.

`sudo apt install unixodbc-dev`

Nesse projeto usamos o Azure SQL Databases, portanto, precisamos instalar o driver apropriado pra comunicação entre a VM e o Banco de dados ocorrer sem problemas. No comando abaixo vamos adicionar a nossa lista de fornecedores de pacotes do apt-ger o link dos pacotes de SQL da Microsoft:

`sudo su`

`curl https://packages.microsoft.com/keys/microsoft.asc | apt-key add -`

`curl https://packages.microsoft.com/config/ubuntu/20.04/prod.list > /etc/apt/sources.list.d/mssql-release.list`

`exit`

Vamos atualizar o apt-get pra adicionação de fornecedores de pacotes fazer efeito e instalar o driver de SQL Server:

`sudo apt-get update`

`sudo ACCEPT_EULA=Y apt-get install -y msodbcsql17`

Pip é o gerenciador de pacotes do python, então precisamos instala-lo pra poder baixar e gerenciar pacotes de python.

`sudo apt install python3-pip`

O pip sempre deve estar atualizado, por isso vamos atualiza-lo:

`pip install --upgrade pip`

Vamos agora entrar no projeto que clonamos e instalar as dependências:

`cd Accenture-Grupo-Ada/`

`pip install -r requirements.txt`

Pra conectar o banco de dados precisamos antes informar ao software nossas credenciais. Para isso vamos adicionar algumas variáveis de ambiente(válidas somente durante a sessão): (Coloque entre as aspas suas credenciais)

* `export SERVER=""` 
* `export DATABASE=""` 
* `export DBUSERNAME=""` 
* `export PASSWORD=""` 

**OBS**: Se sua senha tiver caracteres especiais como $, " ou ' será necessário colocar \ antes delas. Se não o ubuntu pode entender esse caracteres como comando e não como string.
E não pode haver espaço entre o nome da variável, o símbolo de = e o valor da variável
## Rodando o projeto

O projeto trata de migração de dados do CSV pro banco de dados. Então precisamos prover pra nossa aplicação os CSVs que deverão ser lidos. Para tanto dê `exit` no terminal e encontre o caminho na sua máquina local para seus CSVs. Então execute o comando: (no meu caso os CSVs então em (./Desktop/migracao/files/)

`scp ./Desktop/migracao/files/*  user_name@public_IPAddress:~/Accenture-Grupo-Ada/files`
* UserName: Nome de usuário criado na Máquina Virtual
* public_IPAddress: Ip público da máquina virtual
* O primeiro caminho é o caminho na sua máquina, na pasta que os arquivos estão. O * vai copiar todos os arquivo que estiverem na pasta
* O segundo caminho é dentro da máquina virtual. É onde o software espera receber os CSVs

O comando scp faz a cópia de arquivos entre máquinas remotas usando o procolo SSH.

Agora que as configurações de ambiente já estão OK e os CSVs já estão importados a plicação está pronta para ser executada.Pra rodar o projeto basta entrar novamente na máquina virtual e executar o comando:

`python3 src/core/__main__.py`

Depois de rodado o programa todos os csv podem ser excluidos, basta rodar o comando:

`cd files`

`rm *.csv`
 




