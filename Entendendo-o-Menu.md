APRENDENDO A ULTILIZAR O NOSSO SISTEMA

("1 - Testar conexão com banco de dados")
("2 - Criar estruturas de tabela no banco de dados")
("3 - Apagar todos as tabelas do Banco de dados\n")
("4 - Carregar dados via csv e iniciar migração para banco de dados\n")
("5 - Sumarizar dados salvos no Banco de dados")
("6 - Apagar todos os dados do Banco de dados")
("7 - Sair")

case 1: Chama o metodo ServiceODBC.testConnection() para conectar o banco de dados
case 2: Chama o método ServiceDados.criarTabelasDBC para criar estruturas de tabela
case 3: Chama o ServiceODBC.dropAllTables() para Apagar todos as tabelas do Banco de dados
case 4: Chama o erviceDados.carregareMigrar() para Carregar dados do CSV
case 5: Chama o ServiceDados.sumarizarDB() para  Sumarizar dados salvos no Banco de dados
case 6: Chama o ServiceODBC.deleteAllTables() para Apagar todos os dados do Banco de dados
case 7: break

Service Dados

class ServiceDados:
@staticmethod
    def carregareMigrar():

clientes_csv = ServicePandas.readDataCliente() Service pandas retorna o caminho do novo arquivo CSV que foi compilado
        cliente_local = ServicoClienteLocal(clientes_csv) instancia o Service cliente local passando o atributo nome do arquivo
        
        transacao_csv = ServicePandas.readDataTransacao() Service pandas retorna o caminho do novo arquivo CSV que foi compilado
        transacao_local = ServicoTransacaoLocal(transacao_csv) Instancia o Service cliente local passando o atributo nome do arquivo

        cliente_remoto = ServicoClienteRemoto(ServiceODBC.openConnection()) Tem como parametro uma conexao de BD
        ServiceDados.migracaoCliente(cliente_local, cliente_remoto)

        transacao_remoto = ServicoTransacaoRemoto(ServiceODBC.openConnection())
        ServiceDados.migracaoTransacao(transacao_local, transacao_remoto)
      
def migracaoCliente(de:ServicoCliente,para:ServicoCliente):
        clientes = de.ler() encher nosso yield
        para.escrever(clientes) passando nosso objeto do tipo cliente_local que tem o yield com todos os clientes estanciados 
                  para o método escrever do objeto cliente_remoto 
def migracaoTransacao(de:ServicoTransacao,para:ServicoTransacao):
        transacoes = de.ler()
        para.escrever(transacoes)

@staticmethod
def criarTabelasDB():
        
        cliente_remoto = ServicoClienteRemoto(ServiceODBC.openConnection())
        cliente_remoto.createTable()

        transacao_remoto = ServicoTransacaoRemoto(ServiceODBC.openConnection())
        transacao_remoto.createTable()

@staticmethod
def dropAllTables():
        ServiceODBC.deleteAllTables()

@staticmethod 
def sumarizarDB():
        tabelas = ['CLIENTES', 'TRANSACOES']

        try:
            for item in tabelas:
                conn = ServiceODBC.openConnection()
                if ServiceODBC.checkIfTableExists(item):
                    comando_sql = f"SELECT count(id) as QTD FROM [dbo].[{item}]"
                    r =conn.cursor().execute(comando_sql)
                    row = r.fetchone() #trazer uma linha só 
                    print(f'Na tabela {item} temos {row[0]} registros')  O row retona mais ou menos nesse formato --> ('AL',    'total',  2013,   4833722.0) portanto no azure não da pra acessar pelo nome da coluna, só pela posição
                        
                    
                    conn.close()
                        

else:
print(f"Tabela {item} não existe no banco de dados")

except Error as e:
       print(f"Erro ao sumarizar dados do banco de dados : {str(e)}")
except OSError as err:
         print("Erro de Sistema Operacional: {0}".format(err))
except ValueError:
        print("Não foi possível fazer a conversão de tipo")
 except BaseException as err:
        print(f"Erro inesperado {err=}, {type(err)=}")

SERVICE CLIENTE 

class ServicoCliente(): #classe base/ classe pai  - os metodos são herdados pelos filhos
def ler(self) -> Iterable[Cliente]: Ler os dados do csv, instancia, e armazenar no yielt e "retorna" o yielt 
        raise NotImplementedError() Nao ta implementado o metodo --> pq vai ser implementado nos filhos

def escrever(self,clientes:Iterable[Cliente]): Recebe  o yielt, e vai iterar (FOR) e vai salvar no banco de dados
        raise NotImplementedError() 

SERVICE CLIENTE LOCAL

class ServicoClienteLocal(ServicoCliente): Classe filho da Servico cliente
def __init__(self,arquivo):
        self.arquivo = arquivo
        self.len = 0 - A ideia é indicar o comprimento do yield

def ler(self):
     with open(self.arquivo,'r',encoding='utf-8') as dado: #open abre arquivo linha por linha
            for linha in csv.DictReader(dado,delimiter=';',quoting=csv.QUOTE_NONE): Csv dict reader: transforma nosso csv num dicionario de python
                try:
                    cliente=Cliente.dadoBruto(linha)
                    yield cliente #guarda dentro do yield (é quase uma lista que se limpa sozinha e que só existe dentro do método)
                    self.len += 1 
                except Exception as erro:
                    raise Exception(f'Erro na linha => {linha} ',erro)
        print(f"Os {self.len} registros dos clientes foram salvos com sucesso")

SERVICE CLIENTE REMOTO 

Service cliente remoto esta relacionado com o banco de dados --> por isso seu init recebe uma conexao de BD
class ServicoClienteRemoto(ServicoClienteLocal):
def __init__(self,conexao,tabela='CLIENTES'):
        self.conexao = conexao
        self.tabela = tabela
def createTable(self):
        try: 
          cursor = self.conexao.cursor()
            cursor.execute(
                f'''
                CREATE TABLE {self.tabela}(
                    ID INT PRIMARY KEY,
                    NOME VARCHAR(100),
                    EMAIL VARCHAR(100),
                    DATA_CADASTRO DATETIMEOFFSET,
                    TELEFONE VARCHAR(20)
                )'''
            )
            self.conexao.commit()
            cursor.close()
            print(f"Tabela {self.tabela} criada com sucesso\n")
        except Error as e:
            print(f"Erro ao criar tabela {self.tabela } no banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

def insert(self,cliente:Cliente):
        try:
            cursor = self.conexao.cursor()
            cursor.execute(
                f'''
                INSERT INTO {self.tabela}(ID, NOME, EMAIL, DATA_CADASTRO, TELEFONE)
                VALUES(?,?,?,?,?)
                ''',
                [cliente.id,cliente.nome,cliente.email,cliente.data_cadastro,cliente.telefone]
            )
            cursor.close()
            print(f"Cliente: {cliente.nome} inserido com sucesso no banco de dados")
        except Error as e:
            print(f"Erro ao inserir {cliente} no banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

def escrever(self, clientes: Iterable[Cliente]): Iterable[Cliente] --> é o método ler() do cliente_local(que por ter o yield dentro dele se torna do tipo itereable)
                                                        É como esse Yield esta guardando nosso clientes, ele é um iterable do tipo cliente
        for cliente in clientes: #for esta sendo feito emcima do método ler da objeto cliente_local 
            self.insert(cliente)
        self.conexao.commit()

SERVIÇO ODBC 

class ServiceODBC():
    server =os.getenv('SERVER')
    database =os.getenv('DATABASE') 
    username =os.getenv('DBUSERNAME') 
    password =os.getenv('PASSWORD')

@staticmethod
def openConnection():
        try:
            conn = pyodbc.connect('DRIVER={ODBC Driver 17 for SQL Server};  \
                                SERVER='+ServiceODBC.server + ';             \
                                DATABASE='+ServiceODBC.database+';            \
                                UID='+ServiceODBC.username+';                  \
                                PWD=' + ServiceODBC.password)
            return conn
        except pyodbc.Error as e:
            print(f"Erro ao conectar ao banco de dados : {str(e)}")
  
@staticmethod
def closeConnection(cursor: pyodbc.Cursor, conn: pyodbc.Connection):
        cursor.close()
        conn.close()

    @staticmethod
    def dropAllTables():
        try:
            
            tables = ["TRANSACOES","CLIENTES"]

            
            for item in tables:
                
                if ServiceODBC.checkIfTableExists(item):

                    sqlcommand=f''' 
                        DROP TABLE IF EXISTS {item}; 
                    '''
                    conn =ServiceODBC.openConnection()
                    conn.cursor().execute(sqlcommand)
                    conn.commit()
                    conn.close()

                    print(f'Tabela {item} foi apagada com sucesso!' )
                else:
                    print(f'Tabela {item} não pode ser apagada' )

        except pyodbc.Error as e:
            print(f"Erro ao apagar dados do banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

    @staticmethod
    def deleteAllTables():
        try:
            
            tables = ["TRANSACOES","CLIENTES"]
            
            for item in tables:
                
                if ServiceODBC.checkIfTableExists(item):

                    sqlcommand=f''' 
                        DELETE FROM {item}; 
                    '''
                    conn = ServiceODBC.openConnection()
                    conn.cursor().execute(sqlcommand)
                    conn.commit()
                    conn.close()

                    print(f'Registros da tabela {item} foram apagados com sucesso!' )
                else:
                    print(f'Registros da tabela  {item} não puderam ser apagados' )

        except pyodbc.Error as e:
            print(f"Erro ao apagar dados do banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

@staticmethod
def testConnection():
        try:
            conexao = ServiceODBC.openConnection()
            cursor = conexao.cursor()
            if cursor is not None:
                print("Conexão estabelecida com sucesso")
                ServiceODBC.closeConnection(cursor,conexao)
        except pyodbc.Error as e:
            print(f"Falha em estabelecer conexão com Banco de Dados => {e}")

def checkIfTableExists(table_name):
        try:
            conn =ServiceODBC.openConnection()
            
            sqlcommand=f''' 
                SELECT *
                FROM INFORMATION_SCHEMA.TABLES
                WHERE TABLE_SCHEMA = 'dbo'
                AND TABLE_NAME = '{table_name}'; 
            '''

            r = conn.cursor().execute(sqlcommand)
            if r.fetchone() is None:
                conn.close()
                return False
            else: 
                conn.close()
                return True
            
        except pyodbc.Error as e:
            print(f"Erro ao checar tabela {table_name}: {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")
        
SERVICE PANDAS


class ServicePandas:

    path = os.path.abspath("..\..\src\\db")
@staticmethod
def readDataTransacao():
        try: 
            for i in range(1, 10):
                caminho = f"{ServicePandas.path}\\transaction-in-{i:03d}.csv"

                if i == 1:
                    temp = pd.read_csv(caminho, header=0,
                                        keep_default_na=False, sep=";")
                    df_transacao = temp

                else:
                    col_name = df_transacao.columns
                    temp = pd.read_csv(caminho, header=None,
                                        keep_default_na=False, sep=";", names=col_name)
                    df_transacao = pd.concat([temp, df_transacao])


            for i in range(1, 64):
                caminho = f"{ServicePandas.path}\\transaction-out-{i:03d}.csv"
                col_name = df_transacao.columns
                if i == 1:
                    temp = pd.read_csv(caminho, header=None, skiprows=1, keep_default_na=False, sep=";", names=col_name)
                    df_transacao = pd.concat([temp, df_transacao])
                else:
                    col_name = df_transacao.columns
                    temp = pd.read_csv(caminho, header=None,
                                    keep_default_na=False, sep=";", names=col_name)
                    df_transacao = pd.concat([temp, df_transacao])
            df_transacao.reset_index()
            df_transacao.to_csv(f"{ServicePandas.path}\\compilado_transacoes.csv",index=False, sep=";")

            print("Arquivo compilado de transações criado com sucesso")

            return f"{ServicePandas.path}\\compilado_transacoes.csv"
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

def readDataCliente():
        try:
            for i in range(1, 5):
                caminho = f"{ServicePandas.path}\\clients-{i:03d}.csv"
                if i == 1:
                    temp = pd.read_csv(caminho, header=0,
                                    keep_default_na=False, sep=";")
                    df_cliente = temp

                else:
                    col_name = df_cliente.columns
                    temp = pd.read_csv(caminho, header=None,
                                    keep_default_na=False, sep=";", names=col_name)
                    df_cliente = pd.concat([temp, df_cliente])

            df_cliente.reset_index()
            df_cliente.to_csv(f"{ServicePandas.path}\\compilado_clientes.csv",index=False, sep=";")
            print("Arquivo compilado de clientes criado com sucesso")

            return f"{ServicePandas.path}\\compilado_clientes.csv"

        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

SERVICE TRANSAÇÃO 

class ServicoTransacao(): #classe base, classe pai
    def ler(self) -> Iterable[Transacao]:ler os dados do csv, instancia, e armazenar no yielt e "retorna" o yielt 
        raise NotImplementedError() #nao ta implementado o metodo --> pq vai ser implementado nos filhos

    def escrever(self,transacoes:Iterable[Transacao]): #recebe  o yielt, e vai iterar (FOR) e vai salvar no banco de dados
        raise NotImplementedError()

SERVICE TRANSAÇÃO LOCAL 

class ServicoTransacaoLocal(ServicoTransacao): Classe filho da Servico Transacao
    def __init__(self,arquivo):
        self.arquivo = arquivo
        self.len=0 #a ideia é indicar o comprimento do yield

def ler(self):
        if not exists(self.arquivo):
            print("Arquivo não encontrado. Revise o nome do arquivo.")
        else:
            print("Arquivo encontrado. Iniciando leitura...")
            with open(self.arquivo,'r',encoding='utf-8') as dado:  #open abre arquivo linha por linha
                for linha in csv.DictReader(dado,delimiter=';',quoting=csv.QUOTE_NONE):  #csv dict reader: transforma nosso csv num dicionario de python
                    try:
                        transacao=Transacao.dadoBruto(linha)
                        yield transacao #guarda dentro do yield (é quase uma lista que se limpa sozinha e que só existe dentro do método)
                        self.len += 1
                    except Exception as erro:
                        raise Exception(f'Erro na linha => {linha} ',erro)
            print(f"Os {self.len} registros das transacoes foram salvos com sucesso")

SERVICE TRANSACAO REMOTO

Servico transacao remoto esta relacionado com o banco de dados --> por isso seu init recebe uma conexao de BD
class ServicoTransacaoRemoto(ServicoTransacaoLocal):
    def __init__(self,conexao,tabela='TRANSACOES'):
        self.conexao = conexao
        self.tabela = tabela
    
    def createTable(self):
        try:

            if ServiceODBC.checkIfTableExists(self.tabela):
                    print(f'Tabela {self.tabela} já existe! Tabela não foi criada')
            else:
                cursor = self.conexao.cursor()
                cursor.execute(
                    f'''
                    CREATE TABLE {self.tabela}(
                                ID INT PRIMARY KEY NOT NULL,
                                CLIENTE_ID INT NOT NULL,
                                VALOR FLOAT,
                                DATA DATETIMEOFFSET
                    )'''
                )
                self.conexao.commit()
                cursor.close()
                print(f"Tabela {self.tabela} criada com sucesso")

        except Error as e:
            print(f"Erro ao criar tabela {self.tabela} no banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

    def insert(self,transacao:Transacao):
        
        try:
            cursor = self.conexao.cursor()
            cursor.execute(
                f'''
                INSERT INTO {self.tabela} (ID, CLIENTE_ID, VALOR, DATA)
                    VALUES(?,?,?,?)
                ''',
                [transacao.id, transacao.cliente_id, transacao.valor, transacao.data]
            )
            cursor.close()
            print(f"Transação: {transacao.id} inserido com sucesso no banco de dados")
        except Error as e:
            print(f"Erro ao inserir transacao {transacao} no banco de dados : {str(e)}")
        except OSError as err:
            print("Erro de Sistema Operacional: {0}".format(err))
        except ValueError:
            print("Não foi possível fazer a conversão de tipo")
        except BaseException as err:
            print(f"Erro inesperado {err=}, {type(err)=}")

    def escrever(self, transacoes: Iterable[Transacao]): #Iterable[Transacao] --> é o método ler() do transacao_local(que por ter o yield dentro dele se torna do tipo itereable)
                                                   É como esse Yield esta guardando nosso transacao, ele é um iterable do tipo transacao
        for transacao in transacoes:            FOR esta sendo feito emcima do método ler da objeto transacao_local
            self.insert(transacao)
        self.conexao.commit()
