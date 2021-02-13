# Data Lake Enginner
Criar usuário na Aws com permissão total ( devops )
Criar o projeto no GitHub
	Git Clone
	Git ignore ( Ex: add postgres_data, criava para o Airflow quando era local )
	Git Action (Cria uma pasta no projeto chamado .github  => wokflows => deploy.yml (Código de exemplo do git ) )
	Criar as credenciais de ambiente da Aws  no git ( arquivo das credenciais - devops )
	Criar arquivo setup.py ( ele faz subir os arquivos do git para Aws, tem que add quais arquivos vc quer subir )
	Criar o arquivo requirements.txt ( Ex: boto3, python )
	Criar pasta tests ( Para criar testes automatizados para subir o cloudformation para Aws)
Criação arquivos Cloud Formation ( Commit e ele vai fazer a IAC na Aws ) (Manual: Roda o 1 2 3 4 5 6)



# Airflow ( Não tem IAC, pq vou rodar apenas 1 vez )
	Export nas variáveis de ambiente da AWS (readme)
	Docker tem que está rodando na maquina local
	Make airflow-deploy ( Criar a imagem e todos os serviços da AWS, arquivo config acrescenta + configuraçoes e dags )
        Depois que o Airflow subir e tiver rodando, entro nele e configuro todas as variaveis de ambiente que precisa ( variaveis de ambiente da aws + as variáveis do banco de dados para o NetImoveis )
	Executar as dags ( se for manualmente )

Rodar os crawlers do glue ( RAW )
Entrar no Job do glue e informar qual o diretório temporário s3 (s3://aws-glue-temporary-736529293817-us-east-2)
Roda o Job do glue para converter json para Parquet ( existe um schedule agendado )
Rodar os crawlers do glue ( Processed )


DBT ( Estou rodando local)
    Criar pasta dbt
    pip install dbt
    dbt init datawarehouse

    cd /Users/resale/.dbt
    alterou o profiles.yml ( configurações do Redshift no Secret Manager da Aws )
    Altera o arquivo dbt_project.yml ( Nome do projeto, configurar o comportamento Ex: staging:materialized: ephemeral => imprimir na tela  ou  mart:materialized: table => salva na tabela )

    Rodar no Redshift pra criar a referencia ( Criar para o Redshift enxergar o glue database ):
    CREATE EXTERNAL SCHEMA glue_data_lake_processed
    FROM DATA CATALOG
    DATABASE 'database_mvp_processed'
    REGION 'us-east-2'
    iam_role 'arn:aws:iam::736529293817:role/redshift-IamProductionRedshiftSpectrumRole-LGW3N55ZVXBV';

    CREATE EXTERNAL SCHEMA glue_data_lake_raw
    FROM DATA CATALOG
    DATABASE 'database_mvp_raw'
    REGION 'us-east-2'
    iam_role 'arn:aws:iam::736529293817:role/redshift-IamProductionRedshiftSpectrumRole-LGW3N55ZVXBV';

Rodar os scripts sql no redshift para aparecer os schemas dos datasses do glue


    Acrescenta o diretorio staging com:
    schema.yml ( acrescenta a configuração do glue, o database e a tabela e o schema)
    imovel.sql ( Fazer select no bucket de acordo com as variaveis passado no schema.yml)

    dbt run ( quando for rodar local )


Rodar os scripts sql no redshift para aparecer a table com os dados


DBT AWS
    Copiar o profiles.yml para gerar a imagem
    cd /Users/resale/.dbt
    cp -r profiles.yml /Users/resale/Desktop/Projetos/Data_lake_Enginner/docker/dbt/profiles.yml
    export $ENVIRONMENT = production
    export $AWS_REGION = us-east-2

    make push-to-ecr
    Subir task_definition.yml no cloudFormation 
    Criar uma dag no Airflow apontando para imagem do dbt



    Subir o 7.emr
    Make push-to-ecr


API
	Alterar a table do redshift ( criada pelo DBT )
	Subir a lambda para o S3
	roda 0 8.api

9.0 ( Máquina para rodar o dbt )



DMS = monitora o BD
DBT = Pega dados da tabela do glue e cria uma tabela no Redshift



Criação da API
Api Gatewarey - Api Rest
Criar recurso - Ativar CORS
Criar um método GET e vincular a ARN da lambda
Implantar API e crio um novo estágio
Dentro do Get pego a URL de teste