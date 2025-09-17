# Documentação de Execução das Tarefas SciELO

## Criação das tarefas

1. Acesse o menu Tasks > Periodic Tasks
1. Edite ou crie a tarefa "task_create_tasks". Não tem parâmetros.
1. Execute-a.
1. Recarregue a página.
1. Como resultado apagará tarefas desatualizadas e criará as substitutas.

## 1. Tarefas Principais - Coleta e Carga

Execute as tarefas na ordem sequencial abaixo para realizar a importação completa dos dados:

### 1.1 Inicialização

**Nome:** bigbang.tasks.task_start  
**Tarefa:** bigbang.tasks.task_start  
**Descrição:** Start  
**Parâmetros:** Nenhum parâmetro adicional

### 1.2 Journal

#### Coleta de Journals

**Nome:** Coleta de journals da fonte AM  
**Tarefa:** journal.tasks.load_journal_from_article_meta  
**Descrição:** Coleta de journals da fonte AM  
**Parâmetros:**
- load_data: True

#### Carga de Journals

**Nome:** Carga de dados de journals obtidos do AM e Core  
**Tarefa:** journal.tasks.load_journal_from_article_meta  
**Descrição:** Carga de dados de journals obtidos do AM e Core  
**Parâmetros:**
- load_data: False

**Nome:** load_journal_from_classic_website  
**Tarefa:** journal.tasks.load_journal_from_classic_website  
**Descrição:** Load journals from Classic Website  
**Parâmetros:**
- username: identificador do usuário
- user_id: None

**Nome:** fetch_and_process_journal_logos_in_collection  
**Tarefa:** journal.tasks.fetch_and_process_journal_logos_in_collection  
**Descrição:** Fetch and process journal logos for all collections  
**Parâmetros:**
- collection_acron3: None
- user_id: None
- username: identificador do usuário

**Nome:** load_license_of_use_in_journal  
**Tarefa:** journal.tasks.load_license_of_use_in_journal  
**Descrição:** Load licenses of use in journals  
**Parâmetros:**
- issn_scielo: None
- collection_acron3: None
- user_id: None
- username: identificador do usuário

### 1.3 Issue

**Nome:** load_issue  
**Tarefa:** issue.tasks.load_issue  
**Descrição:** Load issue records  
**Parâmetros:**
- user_id: None
- username: identificador do usuário

**Nome:** load_issue_from_article_meta  
**Tarefa:** issue.tasks.load_issue_from_article_meta  
**Descrição:** Load issues from ArticleMeta  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- collection: None
- limit: 100

### 1.4 Article

#### Coleta de Articles

**Nome:** task_select_articles_to_load_from_api  
**Tarefa:** article.tasks.task_select_articles_to_load_from_api  
**Descrição:** Load articles from multiple collections via API  
**Parâmetros:**
- username: identificador do usuário
- user_id: None
- collection_acron_list: ["scl", "arg", "mex", "esp", "col", "chl"]
- from_date: "2024-01-01"
- until_date: "2024-12-31"
- limit: 10
- timeout: 10
- force_update: False
- auto_solve_pid_conflict: False
- opac_url: None

**Nome:** task_select_articles_from_collection_endpoint  
**Tarefa:** article.tasks.task_select_articles_to_load_from_collection_endpoint  
**Descrição:** Load articles from collection endpoint  
**Parâmetros:**
- username: identificador do usuário
- user_id: None
- collection_acron: "scl"
- from_date: "2024-01-01"
- until_date: "2024-12-31"
- limit: 10
- timeout: 10
- force_update: False
- auto_solve_pid_conflict: False
- opac_url: None

**Nome:** task_select_articles_to_load_from_article_source  
**Tarefa:** article.tasks.task_select_articles_to_load_from_article_source  
**Descrição:** Process pending ArticleSources  
**Parâmetros:**
- username: identificador do usuário
- user_id: None
- from_date: "2024-01-01"
- until_date: "2024-12-31"
- force_update: False
- auto_solve_pid_conflict: False

**Nome:** task_select_articles_to_load_from_pid_provider  
**Tarefa:** article.tasks.task_select_articles_to_load_from_pid_provider  
**Descrição:** Load articles from PidProviderXML  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- collection_acron_list: []
- journal_acron_list: []
- from_pub_year: None
- until_pub_year: None
- from_updated_date: None
- until_updated_date: None
- proc_status_list: []
- export_to_articlemeta: False
- force_update: False

#### Carga de Articles

**Nome:** load_preprint  
**Tarefa:** article.tasks.load_preprint  
**Descrição:** Load preprints from OAI-PMH server  
**Parâmetros:**
- username: identificador do usuário
- oai_pmh_preprint_uri: "https://preprints.scielo.org/index.php/scielo/oai"

**Nome:** task_load_article_from_xml_endpoint  
**Tarefa:** article.tasks.task_load_article_from_xml_endpoint  
**Descrição:** Load article from XML endpoint  
**Parâmetros:**
- username: identificador do usuário
- user_id: None
- xml_url: None
- source_date: None
- force_update: False
- auto_solve_pid_conflict: False

**Nome:** task_load_article_from_pp_xml  
**Tarefa:** article.tasks.task_load_article_from_pp_xml  
**Descrição:** Load article from PidProviderXML  
**Parâmetros:**
- pp_xml_id: None
- user_id: None
- username: identificador do usuário
- export_to_articlemeta: False
- force_update: False

## 2. Tarefas de Export para ArticleMeta

Execute após a conclusão das tarefas de coleta e carga:

### Export de Journals

**Nome:** task_export_journals_to_articlemeta  
**Tarefa:** journal.tasks.task_export_journals_to_articlemeta  
**Descrição:** Export journals in batch to ArticleMeta  
**Parâmetros:**
- collections: []
- from_date: None
- until_date: None
- days_to_go_back: None
- force_update: True
- user_id: None
- username: identificador do usuário

**Nome:** task_export_journal_to_articlemeta  
**Tarefa:** journal.tasks.task_export_journal_to_articlemeta  
**Descrição:** Export individual journal to ArticleMeta  
**Parâmetros:**
- issn: None
- force_update: True
- user_id: None
- username: identificador do usuário

### Export de Issues

**Nome:** task_export_issues_to_articlemeta  
**Tarefa:** issue.tasks.task_export_issues_to_articlemeta  
**Descrição:** Export issues in batch to ArticleMeta  
**Parâmetros:**
- collections: []
- issn: None
- volume: None
- number: None
- force_update: True
- user_id: None
- username: identificador do usuário

**Nome:** task_export_issue_to_articlemeta  
**Tarefa:** issue.tasks.task_export_issue_to_articlemeta  
**Descrição:** Export individual issue to ArticleMeta  
**Parâmetros:**
- issue_code: None
- force_update: True
- user_id: None
- username: identificador do usuário

### Export de Articles

**Nome:** task_select_articles_to_export_to_articlemeta  
**Tarefa:** article.tasks.task_select_articles_to_export_to_articlemeta  
**Descrição:** Export articles in batch to ArticleMeta  
**Parâmetros:**
- collection_acron_list: []
- issn: None
- number: None
- volume: None
- year_of_publication: None
- from_date: "2024-01-01"
- until_date: "2024-12-31"
- days_to_go_back: None
- force_update: True
- user_id: None
- username: identificador do usuário

**Nome:** task_export_article_to_articlemeta  
**Tarefa:** article.tasks.task_export_article_to_articlemeta  
**Descrição:** Export article to ArticleMeta  
**Parâmetros:**
- article_id: None
- pid_v3: None
- force_update: True
- user_id: None
- username: identificador do usuário

## 3. Tarefas de Correção e Manutenção

Execute conforme necessário para manter a integridade dos dados:

### Atualização de Dados

**Nome:** task_select_articles_to_complete_data  
**Tarefa:** article.tasks.task_select_articles_to_complete_data  
**Descrição:** Complete missing data for articles  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- collection_acron_list: []
- journal_acron_list: []
- from_pub_year: None
- until_pub_year: None
- force_update: False
- from_updated_date: None
- until_updated_date: None
- data_status_list: []
- valid: None
- pp_xml__isnull: True
- sps_pkg_name__isnull: True
- article_license__isnull: True

**Nome:** task_complete_article_data  
**Tarefa:** article.tasks.task_complete_article_data  
**Descrição:** Complete data for article  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- item_id: None
- force_update: False

**Nome:** task_select_emails_to_normalize  
**Tarefa:** article.tasks.task_select_emails_to_normalize  
**Descrição:** Normalize emails in ResearcherIdentifier  
**Parâmetros:** Nenhum parâmetro adicional

### Conversão de Formatos

**Nome:** task_convert_xml_to_other_formats_for_articles  
**Tarefa:** article.tasks.task_convert_xml_to_other_formats_for_articles  
**Descrição:** Convert XML articles to other formats (PDF, HTML, EPUB)  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- from_date: None
- force_update: False

**Nome:** convert_xml_to_other_formats  
**Tarefa:** article.tasks.convert_xml_to_other_formats  
**Descrição:** Convert XML to other formats for article  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- item_id: None
- force_update: False

### Limpeza e Manutenção

**Nome:** task_mark_articles_as_deleted_without_pp_xml  
**Tarefa:** article.tasks.task_mark_articles_as_deleted_without_pp_xml  
**Descrição:** Mark orphan articles (without PidProviderXML) as deleted  
**Parâmetros:**
- user_id: None
- username: identificador do usuário

**Nome:** task_remove_duplicate_articles  
**Tarefa:** article.tasks.task_remove_duplicate_articles  
**Descrição:** Remove duplicate articles by pid_v3  
**Parâmetros:**
- user_id: None
- username: identificador do usuário
- pid_v3: None

## Glossário de Parâmetros

### Parâmetros de Identificação
- **username**: identificador do usuário executando a tarefa
- **user_id**: ID numérico do usuário (geralmente None para uso automático)

### Parâmetros de Coleções e Periódicos
- **collection_acron**: acrônimo de uma coleção (ex: "scl" para Brasil)
- **collection_acron_list**: lista de acrônimos (ex: ["scl", "arg", "mex"])
- **collection_acron3**: acrônimo de 3 caracteres da coleção
- **journal_acron_list**: lista de acrônimos de periódicos
- **issn**: International Standard Serial Number do periódico
- **issn_scielo**: ISSN usado no SciELO

### Parâmetros de Tempo
- **from_date**: data inicial no formato "YYYY-MM-DD"
- **until_date**: data final no formato "YYYY-MM-DD"
- **from_pub_year**: ano inicial de publicação
- **until_pub_year**: ano final de publicação
- **from_updated_date**: data inicial de atualização
- **until_updated_date**: data final de atualização
- **days_to_go_back**: número de dias retroativos para processar
- **source_date**: data da fonte de dados

### Parâmetros de Controle
- **force_update**: True para forçar atualização mesmo se já existir
- **auto_solve_pid_conflict**: True para resolver conflitos de PID automaticamente
- **load_data**: True para carregar dados, False para apenas processar
- **export_to_articlemeta**: True para exportar automaticamente
- **limit**: número máximo de registros por execução
- **timeout**: tempo limite em segundos

### Parâmetros de Artigos
- **article_id**: identificador único do artigo
- **pid_v3**: PID versão 3 do artigo
- **pp_xml_id**: identificador do XML no PidProvider
- **item_id**: identificador genérico do item
- **xml_url**: URL do arquivo XML
- **volume**: volume do fascículo
- **number**: número do fascículo
- **year_of_publication**: ano de publicação
- **issue_code**: código do fascículo

### Parâmetros de Status e Validação
- **proc_status_list**: lista de status de processamento
- **data_status_list**: lista de status de dados
- **valid**: validação (True/False/None)
- **pp_xml__isnull**: True para artigos sem XML
- **sps_pkg_name__isnull**: True para artigos sem pacote SPS
- **article_license__isnull**: True para artigos sem licença

### Parâmetros de URLs
- **opac_url**: URL do OPAC
- **oai_pmh_preprint_uri**: URI do servidor OAI-PMH de preprints

## Ordem de Execução Recomendada

1. **Inicialização**: Execute primeiro a tarefa de BigBang Start
2. **Journals**: Execute todas as tarefas de coleta e carga de journals
3. **Issues**: Execute as tarefas de carga de issues
4. **Articles**: Execute as tarefas de coleta e carga de articles
5. **Export**: Somente após conclusão das etapas anteriores
6. **Correção**: Execute periodicamente ou quando necessário

## Monitoramento

- Acompanhe o progresso através do painel administrativo do Django
- Verifique erros na tabela UnexpectedEvent
- Monitore eventos de artigos na tabela ArticleEvent
- Use force_update=True para reprocessar registros com problemas



