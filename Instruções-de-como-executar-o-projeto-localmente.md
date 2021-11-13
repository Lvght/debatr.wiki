As etapas para executar o projeto são estas:

- Definir as variáveis de ambiente.
- Subir o banco de dados.
- Executar o projeto.

# Definindo as variáveis de ambiente

Para executar o projeto localmente, você deve definir algumas variáveis de ambiente. Caso esteja no Linux, pode simplesmente executar o script abaixo:

```bash
export AWS_BUCKET_NAME="debatr-sb-media"
export AWS_SECRET_ACCESS_KEY="XXX"
export AWS_ACCESS_KEY_ID="XXX"
export GMAIL_ADDRESS="XXX"
export GMAIL_PASSWORD="XXX"
export DEBATR_SECRET="SECURE_PASSWORD"
export DEBATR_DATABASE_URL="jdbc:postgresql://localhost:5432/debatr"
export DEBATR_DATABASE_USER="postgres"
export DEBATR_DATABASE_PASSWORD="password"
export DEBATR_SPRING_USERNAME="username"
export DEBATR_SPRING_PASSWORD="SECURE_PASSWORD"
```

Algumas variáveis listadas acima podem incorrer em riscos de segurança ou mesmo de cobranças indevidas caso expostas publicamente, por isso foram ocultadas com o valor "XXX". Contudo, devem ser substituídas por valores adequados.

## Obtendo chaves da Amazon

Como mencionado, estas chaves devem ser mantidas o tempo todo em segredo e, como o próprio console da AWS recomenda, serem substituídas periodicamente.

Esteja ciente que o uso do AWS S3 pode incorrer em cobranças no seu cartão de crédito. A Amazon oferece uma cota gratuita para a maioria de seus serviços, incluindo o S3. **Leia com cautela a [política de preços do S3](https://aws.amazon.com/pt/s3/pricing/)**.

Para obter as variáveis necessárias para a execução do projeto:

1. Acesse o [painel de usuário IAM](https://console.aws.amazon.com/iamv2/home?#/users) de sua conta AWS e clique em **Adicionar usuários**.
1. Dê um nome ao seu usuário. Marque apenas a opção **Chave de acesso: acesso programático**. Avance para a próxima etapa.
1. Clique em **Anexar políticas existentes de forma direta**, pesquise e selecione a política `AmazonS3FullAccess`. Avance para a próxima etapa.
1. Pule as tags e avance para a próxima etapa.
1. Certifique-se de ter selecionado corretamente a política de acesso do usuário IAM. Após tê-lo feito, clique em **Criar usuário**.
1. Copie o valor de **ID da chave de acesso** e defina-o como a variável de ambiente `AWS_ACCESS_KEY_ID`.
1. Copie o valor de **Chave de acesso secreta** e defina-o como a variável de ambiente `AWS_SECRET_ACCESS_KEY`.

Isto criará o usuário que o sistema precisa para acessar os recursos do S3. Agora é preciso criar um Bucket.

1. Acesse o [painel de gerenciamento do AWS S3](https://s3.console.aws.amazon.com/s3/home?region=us-east-1).
1. Clique em **Criar bucket**.
1. Dê um nome ao seu bucket. Este nome deve ser definido como a variável de ambiente `AWS_BUCKET_NAME`.
1. Recomendo escolher a região `América do Sul (São Paulo) sa-east-1`. Note que o valor cobrado pelo armazenamento do S3 varia de acordo com a região. Consulte a política de preços da AWS.
1. Desabilite a opção **Bloquear *todo* o acesso público** (isto será reativado em um commit futuro, mas para isso precisamos dar suporte ao uso de URLs pré-assinadas).
1. Marque o aviso **Reconheço que as configurações atuais podem fazer com que este bucket e os objetos dentro dele se tornem públicos**.
1. Mantenha o restante como padrão e clique em **Criar bucket**.
1. Você será redirecionado para a página com todos os seus buckets. Clique no nome do bucket que você acabou de criar.
1. Abra a aba **Permissões**.
1. Em **Política do Bucket**, clique em **Editar**.
1. No editor de texto, cole o JSON abaixo, substituindo `MY-BUCKET` pelo nome do bucket escolhido anteriormente.
1. Clique em **Salvar alterações**.

```json
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"PublicRead",
      "Effect":"Allow",
      "Principal": "*",
      "Action":["s3:GetObject","s3:GetObjectVersion"],
      "Resource":["arn:aws:s3:::MY-BUCKET/*"]
    }
  ]
}
```

# Criando o banco de dados

Dentro da raiz do projeto, execute 

```
docker-compose up -d
```

Uma particularidade do Postgres é que o banco de dados não será criado sob demanda. Portanto, você deve fazer isso manualmente.

Descubra o nome do seu container rodando o comando

```
[user@host]$ docker ps

CONTAINER ID   IMAGE             COMMAND                  CREATED        STATUS       PORTS                    NAMES
011414f38f39   postgres:latest   "docker-entrypoint.s…"   15 hours ago   Up 2 hours   0.0.0.0:5432->5432/tcp   debatr_database_1
```

O nome do seu container é o que está na coluna `NAMES`. Agora, execute:

```
docker exec -it NOME_DO_CONTAINER psql -U posgres 
```

Isto abrirá o Postgres no container. Agora, crie o banco de dados.

```sql
create database debatr;
```

# Execute o projeto

Feitas todas as etapas acima, basta executar o projeto usando o `mvn`.

```
mvn spring-boot:run
```