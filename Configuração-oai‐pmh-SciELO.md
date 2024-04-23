## Instalação
Siga os passos abaixo para configurar o ambiente OAI-PMH da SciELO em sua máquina local.


## Preparação do Ambiente
1. Crie uma nova pasta denominada oai-pmh_scielo utilizando o terminal:
```console
mkdir oai-pmh_scielo
```
2. Navegue para dentro da pasta recém-criada:
```console
cd oai-pmh_scielo
```
3. Clone o repositório do projeto OAI-PMH da SciELO no diretório atual:
```console
git clone https://github.com/scieloorg/oaipmh
```

## Configuração para Desenvolvimento
Antes de prosseguir, certifique-se de que o container core-solr-1, responsável pelo Solr, esteja rodando:

1. Verifique o estado do container core-solr-1 executando:
```console
docker ps
```
Você deverá ver o container core-solr-1 listado entre os containers ativos.

### Configurações no Projeto OAI-PMH
2. No diretório do projeto oaipmh, abra o arquivo local.yml e realize as seguintes alterações:
*     Comente ou remova as linhas referentes a depends_on e links na seção do serviço oai.
*     Na seção environment, ajuste a variável solr_url para o endereço IP da sua máquina local.
*     Comente o container solr.
3. Acesse o arquivo de configuração config/xoai.xml e localize a seção # Base solr index. Altere o valor para localhost para refletir a configuração do seu ambiente local.

### Iniciando o Projeto
4. Com as configurações ajustadas, inicie o serviço OAI-PMH com o seguinte comando:
```console
docker-compose -f local.yml up --build
```
Esse comando irá construir e levantar o container necessário para o serviço OAI-PMH.

## Acesso ao Serviço
Após iniciar o serviço, você pode acessar o OAI-PMH navegando até http://0.0.0.0:8092 no seu navegador web. Isso irá direcioná-lo à interface do OAI-PMH, onde você pode começar a interagir com o serviço.


