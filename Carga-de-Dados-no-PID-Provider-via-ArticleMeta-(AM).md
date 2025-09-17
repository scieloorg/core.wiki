
# CONTEÚDO DESATUALIZADO - FIXME


## Procedimento para Carga de Dados no PID Provider via ArticleMeta (AM)

**Nota:** O ideal é os dados ingressarem ao Core pelo sistema Upload (migração ou alimentação direta).
No entanto, esta estratégia é para adiantar a entrada dos dados das coleções na nova plataforma.

### **Execução da Coleta**

**1. Disparar a task coordenadora:**
```python
provide_pid_for_am_xmls.apply_async(kwargs={
    'user_id': user.id,
    'username': user.username,
    'collections': ['arg', 'bol', 'chl', 'col'],  # opcional - usa todas as 18 se omitido
    'force_update': False,
    'limit': 1000  # artigos por requisição
})
```

### **O que a task faz automaticamente:**

**1. Processamento multi-coleção:**
- Itera 18 coleções nacionais: arg, bol, chl, col, cri, cub, ecu, esp, mex, prt, pry, psi, rve, spa, sza, ury, ven, wid
- Para cada coleção, consulta `CollectionPidRequest` para obter última data coletada
- Dispara `task_provide_pid_for_am_collection` individualmente

**2. Coleta por coleção:**
- Usa `AMHarvesting` para iterar API do ArticleMeta
- Acessa: `https://articlemeta.scielo.org/api/v1/article/`
- Processa metadados: `pid_v2`, `collection_acron`, `processing_date`

**3. Processamento individual:**
- Para cada artigo, constrói URI: `collection={acron}&code={pid_v2}&format=xmlrsps`
- Dispara `task_provide_pid_for_xml_uri` para download e validação
- Cria registros `PidProviderXML` com `proc_status = TODO`

### **Parâmetros opcionais:**
- `collections`: lista específica de coleções a processar
- `limit`: artigos por requisição API (padrão: baseado no AMHarvesting)
- `stop`: limite total de artigos por coleção

### **Monitoramento:**
- Acompanhe `CollectionPidRequest` para progresso por coleção
- Verifique `PidRequest` para erros de coleta
- Confirme criação de registros `PidProviderXML`

### **Resultado:**
Registros `PidProviderXML` populados com XMLs do ArticleMeta de múltiplas coleções, prontos para processamento pela `task_load_articles`.

---Este diagrama ilustra o fluxo complexo e paralelo da coleta ArticleMeta, destacando:

## **🔶 Características Específicas do AM:**

### **1. Processamento Multi-Nacional**
- 18 coleções processadas simultaneamente
- Cada país tem seu próprio pipeline independente
- Controle de progresso individual por coleção

### **2. Hierarquia de Tasks Aninhadas**
```
provide_pid_for_am_xmls
├── task_provide_pid_for_am_collection (x18)
    ├── provide_pid_for_am_article (xN por coleção)
        └── task_provide_pid_for_xml_uri (processamento final)
```

### **3. API ArticleMeta Específica**
- Harvesting baseado em `AMHarvesting` class
- URLs com parâmetros: `collection`, `code` (pid_v2), `format=xmlrsps`
- Timeout maior (30s) devido à complexidade do sistema legado

### **4. Metadados Diferentes**
- Baseado em `pid_v2` (não pid_v3 como OPAC)
- `processing_date` como origem temporal
- `collection_acron` para identificar país/região

### **5. Paralelização Agressiva**
- 18 coleções simultâneas
- Centenas de artigos por coleção
- Milhares de tasks concorrentes

### **6. Robustez para Sistema Legado**
- Tratamento especial para timeouts
- Logs detalhados para debugging
- Retry específico para falhas AM

O resultado são milhares de registros `PidProviderXML` cobrindo décadas de produção científica latino-americana, prontos para processamento unificado.

```mermaid
graph TD
    %% Starting Point
    START[🚀 Início da Coleta AM provide_pid_for_am_xmls]
    
    %% Load Collections
    LOAD_COLLECTIONS[📚 Carregar Collections _load_collections Se Collection count == 0]
    
    %% Define Collections
    DEFINE_COLLECTIONS[🌍 Definir Coleções 18 países: arg, bol, chl, col, cri, cub, ecu, esp, mex, prt, pry, psi, rve, spa, sza, ury, ven, wid]
    
    %% Collection Loop
    COLLECTION_LOOP[🔄 Para cada coleção Processamento paralelo]
    
    %% Get Begin Date
    GET_BEGIN_DATE[📅 Obter Data Início _get_begin_date CollectionPidRequest end_date ou 1997-01-01]
    
    %% Dispatch Collection Task
    DISPATCH_COLLECTION[📤 Dispatch por Coleção task_provide_pid_for_am_collection async]
    
    %% Collection Processing
    COLLECTION_TASK[⚙️ task_provide_pid_for_am_collection Processar coleção individual]
    
    %% AM Harvesting Setup
    AM_HARVESTING[🔧 Setup AMHarvesting collection_acron from_date limit stop]
    
    %% URI Generation Loop
    URI_LOOP[🔄 Para cada URI harvester uris]
    
    %% API Call
    AM_API_CALL[🌐 Chamar API ArticleMeta fetch_data uri json timeout 30]
    
    %% Response Check
    AM_RESPONSE_OK{✅ Resposta OK?}
    AM_LOG_ERROR[❌ Log Error AM UnexpectedEvent create]
    
    %% Extract Items
    EXTRACT_ITEMS[📊 Extrair Items harvester get_items response Converter para list]
    
    %% Item Processing Loop
    ITEM_LOOP[🔄 Para cada item Metadados do artigo]
    
    %% Dispatch Article Task
    DISPATCH_ARTICLE[📤 Dispatch Artigo provide_pid_for_am_article async]
    
    %% Article Processing
    ARTICLE_TASK[⚙️ provide_pid_for_am_article Processar artigo individual]
    
    %% Build AM URI
    BUILD_AM_URI[🏗️ Construir URI AM collection_acron = item collection_acron pid_v2 = item pid_v2 origin_date = item processing_date URI = api/v1/article collection acron code pid_v2 format xmlrsps]
    
    %% URI Processing Check
    URI_BUILD_OK{✅ URI OK?}
    URI_LOG_ERROR[❌ Log URI Error UnexpectedEvent create]
    
    %% Final Dispatch
    FINAL_DISPATCH[📤 Dispatch Final task_provide_pid_for_xml_uri async]
    
    %% Core Processing
    CORE_TASK[🔧 task_provide_pid_for_xml_uri Download XML from AM Validate content Process metadata]
    
    %% Core Function
    CORE_FUNCTION[⚙️ provide_pid_for_opac_and_am_xml Parse XML Generate PID Create PidProviderXML]
    
    %% Success Path
    CREATE_PPXML[💾 Criar PidProviderXML XML content from AM pid_v2 based proc_status = TODO AM origin info]
    
    %% Error Path
    PROCESS_ERROR{❌ Erro no processamento?}
    CREATE_PID_REQUEST[📝 Criar PidRequest AM error details URI for retry AM specific context]
    
    %% Update Progress
    UPDATE_AM_PROGRESS[📈 Atualizar Progresso AM CollectionPidRequest por coleção processada]
    
    %% End State
    END_AM_SUCCESS[✅ Coleta AM Concluída Multiple collections PidProviderXML records ready]
    
    %% Database States
    COLLECTION_DB[(🗄️ Collection 18 países)]
    COLLECTION_REQ_AM[(🗄️ CollectionPidRequest Progress per collection)]
    PID_PROVIDER_XML_AM[(🗄️ PidProviderXML AM origin proc_status = TODO)]
    PID_REQUEST_AM[(🗄️ PidRequest AM error recovery)]
    
    %% Parallel Processing Indicator
    PARALLEL_NOTE[💫 Processamento Paralelo 18 coleções simultaneamente Centenas de artigos por coleção]
    
    %% Flow Connections
    START --> LOAD_COLLECTIONS
    LOAD_COLLECTIONS --> COLLECTION_DB
    LOAD_COLLECTIONS --> DEFINE_COLLECTIONS
    DEFINE_COLLECTIONS --> COLLECTION_LOOP
    
    COLLECTION_LOOP --> GET_BEGIN_DATE
    GET_BEGIN_DATE --> COLLECTION_REQ_AM
    COLLECTION_REQ_AM --> DISPATCH_COLLECTION
    DISPATCH_COLLECTION --> COLLECTION_TASK
    
    COLLECTION_TASK --> AM_HARVESTING
    AM_HARVESTING --> URI_LOOP
    URI_LOOP --> AM_API_CALL
    AM_API_CALL --> AM_RESPONSE_OK
    
    AM_RESPONSE_OK -->|No| AM_LOG_ERROR
    AM_RESPONSE_OK -->|Yes| EXTRACT_ITEMS
    EXTRACT_ITEMS --> ITEM_LOOP
    ITEM_LOOP --> DISPATCH_ARTICLE
    
    DISPATCH_ARTICLE --> ARTICLE_TASK
    ARTICLE_TASK --> BUILD_AM_URI
    BUILD_AM_URI --> URI_BUILD_OK
    
    URI_BUILD_OK -->|No| URI_LOG_ERROR
    URI_BUILD_OK -->|Yes| FINAL_DISPATCH
    FINAL_DISPATCH --> CORE_TASK
    CORE_TASK --> CORE_FUNCTION
    
    CORE_FUNCTION --> PROCESS_ERROR
    PROCESS_ERROR -->|No| CREATE_PPXML
    PROCESS_ERROR -->|Yes| CREATE_PID_REQUEST
    
    CREATE_PPXML --> PID_PROVIDER_XML_AM
    CREATE_PID_REQUEST --> PID_REQUEST_AM
    
    %% Progress and completion
    ITEM_LOOP --> UPDATE_AM_PROGRESS
    UPDATE_AM_PROGRESS --> COLLECTION_REQ_AM
    COLLECTION_LOOP --> END_AM_SUCCESS
    PID_PROVIDER_XML_AM -.-> END_AM_SUCCESS
    
    %% Error flows
    AM_LOG_ERROR -.-> URI_LOOP
    URI_LOG_ERROR -.-> ITEM_LOOP
    
    %% Parallel indicator
    DISPATCH_COLLECTION -.-> PARALLEL_NOTE
    PARALLEL_NOTE -.-> COLLECTION_TASK
    
    %% Styling
    classDef startEnd fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    classDef decision fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef process fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef amSpecific fill:#fff8e1,stroke:#ff8f00,stroke-width:2px
    classDef database fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef error fill:#ffebee,stroke:#d32f2f,stroke-width:2px
    classDef loop fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    classDef dispatch fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef parallel fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    
    class START,END_AM_SUCCESS startEnd
    class AM_RESPONSE_OK,URI_BUILD_OK,PROCESS_ERROR decision
    class GET_BEGIN_DATE,EXTRACT_ITEMS,BUILD_AM_URI,CORE_FUNCTION,CREATE_PPXML,UPDATE_AM_PROGRESS process
    class LOAD_COLLECTIONS,DEFINE_COLLECTIONS,AM_HARVESTING,AM_API_CALL,COLLECTION_TASK,ARTICLE_TASK,CORE_TASK amSpecific
    class COLLECTION_DB,COLLECTION_REQ_AM,PID_PROVIDER_XML_AM,PID_REQUEST_AM database
    class AM_LOG_ERROR,URI_LOG_ERROR,CREATE_PID_REQUEST error
    class COLLECTION_LOOP,URI_LOOP,ITEM_LOOP loop
    class DISPATCH_COLLECTION,DISPATCH_ARTICLE,FINAL_DISPATCH dispatch
    class PARALLEL_NOTE parallel
```