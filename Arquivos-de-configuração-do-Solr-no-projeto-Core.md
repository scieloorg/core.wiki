# Local no projeto dos arquivos de configuração do projeto:

https://github.com/scieloorg/core/tree/main/index/data

O arquivo de configuração estão dentro de cada índice na pasta: https://github.com/scieloorg/core/tree/main/index/data/core/conf

Ao realizar qualquer alteração de modelo que seja indexado no Solr é necessário que seja atualizado o arquivo de configuração de campos para que não haja erro no momento de indexação do conteúdo.


Exemplo da definição de campos no Solr:
![Screenshot 2024-02-05 at 07 41 00](https://github.com/scieloorg/core/assets/86991526/396558c6-df7d-4c6c-bf13-ecd694a0995c)

Esses arquivos devem ser copiados para a pasta que está sendo definida como pasta de índices, veja no arquivo de definição do Solr no local.yml por exemplo: 
![Screenshot 2024-02-05 at 07 42 20](https://github.com/scieloorg/core/assets/86991526/e4dd211f-86ad-407e-a456-4c66ca578477)


