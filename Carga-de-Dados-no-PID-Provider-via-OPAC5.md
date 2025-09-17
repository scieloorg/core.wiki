# CONTEÚDO DESATUALIZADO - FIXME

## Procedimento para Carga de Dados no PID Provider via OPAC

**Nota:** A carga dos dados do artigo de scielo.br no core é essencial para garantir os pids v3 já atribuídos


### **Execução da Coleta**

**1. Disparar a task principal:**
```python
provide_pid_for_opac_xmls.apply_async(kwargs={
    'user_id': user.id,
    'username': user.username,
    'begin_date': '2024-01-01',  # opcional - usa última coleta se omitido
    'end_date': '2024-12-31',    # opcional - usa data atual se omitido
    'concurrent': True           # processamento paralelo
})
```

### **O que a task faz automaticamente:**

**1. Controle de período:**
- Consulta `CollectionPidRequest` para obter última data coletada
- Define intervalo de coleta baseado no histórico

**2. Coleta paginada:**
- Acessa API: `https://www.scielo.br/api/v1/counter_dict`
- Processa em lotes de 100 artigos por página
- Extrai metadados: `pid_v3`, `journal_acronym`, `publication_date`, etc.

**3. Processamento individual:**
- Para cada artigo, constrói URI: `https://www.scielo.br/j/{acron}/a/{pid_v3}/?format=xml`
- Dispara `task_provide_pid_for_xml_uri` para download e validação
- Cria registros `PidProviderXML` com `proc_status = TODO`

### **Parâmetros opcionais:**
- `limit`: artigos por página (padrão: 100)
- `pages`: limite de páginas a processar
- `force_update`: reprocessar registros existentes

### **Monitoramento**
- Acompanhe `CollectionPidRequest` para progresso por data
- Verifique `PidRequest` para erros de coleta
- Confirme criação de registros `PidProviderXML`

### **Resultado**
Registros `PidProviderXML` populados com XMLs do OPAC, prontos para processamento pela `task_load_articles`.


```mermaid
graph TD
    %% Starting Point
    START[🚀 Início da Coleta provide_pid_for_opac_xmls]
    
    %% Date Control
    DATE_CHECK{📅 begin_date informado?}
    GET_LAST_DATE[📋 Buscar última coleta CollectionPidRequest end_date]
    USE_PROVIDED[📌 Usar data informada]
    
    %% API Setup
    API_SETUP[🔧 Configurar API • collection = 'scl' • limit = 100 • page = 1]
    
    %% Main Loop
    LOOP_START[🔄 Loop Principal Processar páginas]
    
    %% API Call
    API_CALL[🌐 Chamar API SciELO counter_dict?end_date=end&begin_date=begin&limit=limit&page=page]
    
    %% Response Processing
    RESPONSE_OK{✅ Resposta OK?}
    LOG_ERROR[❌ Log Error UnexpectedEvent.create]
    
    %% Extract Data
    EXTRACT_DATA[📊 Extrair Dados • documents dictionary • pages total • metadata per article]
    
    %% Process Each Article
    ARTICLE_LOOP[🔄 Para cada artigo pid_v3, article_data]
    
    %% Build Metadata
    BUILD_META[🏗️ Construir Metadados • acron = journal_acronym • xml_uri = /j/acron/a/pid_v3/?format=xml • origin_date = update/create • year = publication_date]
    
    %% Processing Choice
    CONCURRENT{⚡ Concurrent?}
    
    %% Direct Processing
    DIRECT_PROCESS[⚙️ Processamento Direto provide_pid_for_opac_and_am_xml]
    
    %% Async Processing
    ASYNC_DISPATCH[📤 Dispatch Assíncrono task_provide_pid_for_xml_uri.apply_async]
    
    %% Core Processing Function
    CORE_PROCESS[🔧 task_provide_pid_for_xml_uri • Download XML from uri • Validate content • Extract metadata]
    
    %% Final Processing
    FINAL_PROCESS[⚙️ provide_pid_for_opac_and_am_xml • Parse XML • Generate PID if needed • Create PidProviderXML]
    
    %% Database Operations
    CREATE_PPXML[💾 Criar PidProviderXML • XML content • Metadata v3, collection, journal • proc_status = TODO • origin info]
    
    UPDATE_PROGRESS[📈 Atualizar Progresso CollectionPidRequest end_date = current_date]
    
    %% Error Handling
    PROCESS_ERROR{❌ Erro no processamento?}
    CREATE_PID_REQUEST[📝 Criar PidRequest • Error details • URI for retry • Status for recovery]
    
    %% Loop Control
    PAGE_INCREMENT[➕ page += 1]
    PAGE_CHECK{🔄 page <= pages?}
    
    %% End State
    END_SUCCESS[✅ Coleta Concluída PidProviderXML records ready for article processing]
    
    %% Database States
    COLLECTION_REQ[(🗄️ CollectionPidRequest Date tracking)]
    PID_PROVIDER_XML[(🗄️ PidProviderXML proc_status = TODO)]
    PID_REQUEST_ERROR[(🗄️ PidRequest Error recovery)]
    
    %% Flow Connections
    START --> DATE_CHECK
    DATE_CHECK -->|No| GET_LAST_DATE
    DATE_CHECK -->|Yes| USE_PROVIDED
    GET_LAST_DATE --> COLLECTION_REQ
    COLLECTION_REQ --> API_SETUP
    USE_PROVIDED --> API_SETUP
    
    API_SETUP --> LOOP_START
    LOOP_START --> API_CALL
    API_CALL --> RESPONSE_OK
    
    RESPONSE_OK -->|No| LOG_ERROR
    LOG_ERROR --> PAGE_INCREMENT
    RESPONSE_OK -->|Yes| EXTRACT_DATA
    
    EXTRACT_DATA --> ARTICLE_LOOP
    ARTICLE_LOOP --> BUILD_META
    BUILD_META --> CONCURRENT
    
    CONCURRENT -->|No| DIRECT_PROCESS
    CONCURRENT -->|Yes| ASYNC_DISPATCH
    
    DIRECT_PROCESS --> FINAL_PROCESS
    ASYNC_DISPATCH --> CORE_PROCESS
    CORE_PROCESS --> FINAL_PROCESS
    
    FINAL_PROCESS --> PROCESS_ERROR
    PROCESS_ERROR -->|No| CREATE_PPXML
    PROCESS_ERROR -->|Yes| CREATE_PID_REQUEST
    
    CREATE_PPXML --> PID_PROVIDER_XML
    CREATE_PID_REQUEST --> PID_REQUEST_ERROR
    
    %% Loop continuation
    PAGE_INCREMENT --> PAGE_CHECK
    PAGE_CHECK -->|Yes| LOOP_START
    PAGE_CHECK -->|No| UPDATE_PROGRESS
    
    UPDATE_PROGRESS --> COLLECTION_REQ
    UPDATE_PROGRESS --> END_SUCCESS
    
    %% Error flows
    BUILD_META -.-> LOG_ERROR
    CORE_PROCESS -.-> CREATE_PID_REQUEST
    
    %% Success indicators
    PID_PROVIDER_XML -.-> END_SUCCESS
    
    %% Styling
    classDef startEnd fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    classDef decision fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef process fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef api fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef database fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef error fill:#ffebee,stroke:#d32f2f,stroke-width:2px
    classDef loop fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    classDef async fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    
    class START,END_SUCCESS startEnd
    class DATE_CHECK,RESPONSE_OK,CONCURRENT,PROCESS_ERROR,PAGE_CHECK decision
    class GET_LAST_DATE,USE_PROVIDED,BUILD_META,DIRECT_PROCESS,FINAL_PROCESS,CREATE_PPXML,UPDATE_PROGRESS process
    class API_SETUP,API_CALL,EXTRACT_DATA api
    class COLLECTION_REQ,PID_PROVIDER_XML,PID_REQUEST_ERROR database
    class LOG_ERROR,CREATE_PID_REQUEST error
    class LOOP_START,ARTICLE_LOOP,PAGE_INCREMENT loop
    class ASYNC_DISPATCH,CORE_PROCESS async
```