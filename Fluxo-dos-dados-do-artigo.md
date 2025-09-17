# CONTEÚDO DESATUALIZADO - FIXME


## Fluxo do XML artigo a partir do PidProvider
```mermaid
graph TD
    %% Starting Point - PidProviderXML Records
    START[🚀 Starting Point PidProviderXML created proc_status = TODO]
    
    %% Main Article Loading Task
    LOAD_TASK[📊 task_load_articles • Query: proc_status=TODO • Iterate through records • Process each XML]
    
    %% Core XML Processing
    XML_LOAD[⚙️ xmlsps.load_article • Parse XML content • Extract metadata • Create Article object • Validate data]
    
    %% Decision Point
    VALIDATION{🔍 Article.valid?}
    
    %% Success Path
    ARTICLE_CREATED[✅ Article Created • Structured data • All fields populated • valid = True]
    
    UPDATE_STATUS[📝 Update PidProviderXML proc_status = DONE]
    
    %% Failure Path
    ARTICLE_INVALID[❌ Article Invalid • Parsing errors • Missing data • valid = False]
    
    ERROR_LOG[📋 Log Exception UnexpectedEvent.create]
    
    %% Automatic Cascade - Cleanup Task
    CLEANUP_TASK[🗑️ task_mark_articles_as_deleted • Find articles with pp_xml=None • Mark as DATA_STATUS_DELETED • Clean orphaned records]
    
    %% Parallel Processing Tasks
    FORMAT_COORDINATOR[📄 task_convert_xml_to_other_formats • Query: sps_pkg_name not null • Dispatch individual tasks]
    
    FORMAT_INDIVIDUAL[🔧 convert_xml_to_other_formats • Check existing ArticleFormat • Generate if missing/force_update • Create multiple formats]
    
    DATA_COORDINATOR[📝 task_articles_complete_data • Iterate all Articles • Dispatch completion tasks]
    
    DATA_INDIVIDUAL[🔍 article_complete_data • Check missing sps_pkg_name • Generate from pid_v3 • Update record]
    
    %% Generated Outputs
    ARTICLE_FORMAT[📚 ArticleFormat • PDF version • HTML version • Other formats]
    
    COMPLETED_ARTICLE[📋 Enhanced Article • Complete metadata • All formats available • Ready for publication]
    
    %% Database States
    PID_TODO[(🗄️ PidProviderXML proc_status = TODO)]
    PID_DONE[(🗄️ PidProviderXML proc_status = DONE)]
    ARTICLE_DB[(🗄️ Article Structured data)]
    
    %% Flow Connections
    START --> PID_TODO
    PID_TODO --> LOAD_TASK
    LOAD_TASK --> XML_LOAD
    XML_LOAD --> VALIDATION
    
    %% Success Flow
    VALIDATION -->|Yes| ARTICLE_CREATED
    ARTICLE_CREATED --> ARTICLE_DB
    ARTICLE_CREATED --> UPDATE_STATUS
    UPDATE_STATUS --> PID_DONE
    
    %% Failure Flow
    VALIDATION -->|No| ARTICLE_INVALID
    ARTICLE_INVALID --> ERROR_LOG
    ARTICLE_INVALID --> ARTICLE_DB
    
    %% Automatic Cascade
    LOAD_TASK --> CLEANUP_TASK
    
    %% Parallel Processing Branches
    ARTICLE_DB --> FORMAT_COORDINATOR
    FORMAT_COORDINATOR --> FORMAT_INDIVIDUAL
    FORMAT_INDIVIDUAL --> ARTICLE_FORMAT
    
    ARTICLE_DB --> DATA_COORDINATOR
    DATA_COORDINATOR --> DATA_INDIVIDUAL
    DATA_INDIVIDUAL --> COMPLETED_ARTICLE
    
    %% Final Integration
    ARTICLE_FORMAT --> COMPLETED_ARTICLE
    
    %% Error Recovery Loops
    ERROR_LOG -.-> |Retry Logic| LOAD_TASK
    PID_TODO -.-> |items_to_load_article_with_valid_false| LOAD_TASK
    
    %% Status Conditions
    PID_TODO -.-> |proc_status=TODO| LOAD_TASK
    ARTICLE_DB -.-> |sps_pkg_name≠null| FORMAT_COORDINATOR
    ARTICLE_DB -.-> |pid_v3 exists & sps_pkg_name=null| DATA_COORDINATOR
    ARTICLE_DB -.-> |pp_xml=None| CLEANUP_TASK
    
    %% Styling
    classDef startPoint fill:#e3f2fd,stroke:#0277bd,stroke-width:3px
    classDef mainTask fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef processing fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef decision fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef success fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef failure fill:#ffebee,stroke:#d32f2f,stroke-width:2px
    classDef database fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef parallel fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    classDef output fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    
    class START startPoint
    class LOAD_TASK,CLEANUP_TASK mainTask
    class XML_LOAD processing
    class VALIDATION decision
    class ARTICLE_CREATED,UPDATE_STATUS success
    class ARTICLE_INVALID,ERROR_LOG failure
    class PID_TODO,PID_DONE,ARTICLE_DB database
    class FORMAT_COORDINATOR,FORMAT_INDIVIDUAL,DATA_COORDINATOR,DATA_INDIVIDUAL parallel
    class ARTICLE_FORMAT,COMPLETED_ARTICLE output
```


## Fluxo dos dados do artigo a partir do OPAC e do AM
```mermaid
graph TD
    %% Fontes de Dados
    OPAC[🌐 SciELO OPAC counter_dict API]
    AM[🗃️ ArticleMeta Legacy Collections]
    
    %% Tasks PID Provider - Coleta
    OPAC_TASK[📥 provide_pid_for_opac_xmls • Paginated collection • Extract metadata • Build XML URIs]
    AM_MAIN[📥 provide_pid_for_am_xmls • 18 collections • Date control]
    AM_COLLECTION[📥 task_provide_pid_for_am_collection • AMHarvesting • Per collection]
    AM_ARTICLE[📥 provide_pid_for_am_article • Individual articles • pid_v2 based]
    
    %% Task Unificadora
    XML_PROCESSOR[⚙️ task_provide_pid_for_xml_uri • Download XML • Validate content • Unified processing]
    
    %% Função Core
    CORE_FUNC[🔧 provide_pid_for_opac_and_am_xml • XML parsing • PID generation • Data validation]
    
    %% Banco de Dados - PID Provider
    PID_XML[(🗄️ PidProviderXML • XML content • Metadata • proc_status: TODO)]
    PID_REQUEST[(🗄️ PidRequest • Error tracking • Retry queue)]
    COLLECTION_REQ[(🗄️ CollectionPidRequest • Progress tracking • Date control)]
    
    %% Tasks Article - Processamento
    LOAD_ARTICLES[📊 task_load_articles • Query proc_status=TODO • xmlsps.load_article • Validation]
    
    %% Banco Article
    ARTICLE[(🗄️ Article • Structured data • valid flag • sps_pkg_name)]
    
    %% Tasks Article - Pós-processamento
    MARK_DELETED[🗑️ task_mark_articles_as_deleted • Clean orphaned articles • pp_xml = None]
    CONVERT_FORMATS[📄 task_convert_xml_to_other_formats • Generate multiple formats • PDF, HTML, etc.]
    COMPLETE_DATA[📝 task_articles_complete_data • Fill missing fields • sps_pkg_name from pid_v3]
    
    %% Modelos Relacionados
    ARTICLE_FORMAT[(🗄️ ArticleFormat • Multiple formats • Generated content)]
    
    %% Recovery
    RETRY[🔄 retry_to_provide_pid_for_failed_uris • Process failed items • Error recovery]
    
    %% Fluxo Principal
    OPAC --> OPAC_TASK
    AM --> AM_MAIN
    AM_MAIN --> AM_COLLECTION
    AM_COLLECTION --> AM_ARTICLE
    
    OPAC_TASK --> XML_PROCESSOR
    AM_ARTICLE --> XML_PROCESSOR
    
    XML_PROCESSOR --> CORE_FUNC
    CORE_FUNC --> PID_XML
    CORE_FUNC --> PID_REQUEST
    OPAC_TASK -.-> COLLECTION_REQ
    AM_MAIN -.-> COLLECTION_REQ
    
    %% Processamento Article
    PID_XML --> LOAD_ARTICLES
    LOAD_ARTICLES --> ARTICLE
    LOAD_ARTICLES --> |Update status| PID_XML
    
    %% Pós-processamento em cascata
    LOAD_ARTICLES --> MARK_DELETED
    ARTICLE --> CONVERT_FORMATS
    CONVERT_FORMATS --> ARTICLE_FORMAT
    ARTICLE --> COMPLETE_DATA
    
    %% Recovery loop
    PID_REQUEST --> RETRY
    RETRY --> XML_PROCESSOR
    
    %% Estados e Condições
    PID_XML -.-> |proc_status=TODO| LOAD_ARTICLES
    PID_XML -.-> |proc_status=DONE| MARK_DELETED
    ARTICLE -.-> |valid=True| CONVERT_FORMATS
    ARTICLE -.-> |pp_xml=None| MARK_DELETED
    
    %% Styling
    classDef sourceData fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef pidTasks fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef articleTasks fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef database fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef core fill:#ffebee,stroke:#b71c1c,stroke-width:3px
    classDef recovery fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class OPAC,AM sourceData
    class OPAC_TASK,AM_MAIN,AM_COLLECTION,AM_ARTICLE,XML_PROCESSOR pidTasks
    class LOAD_ARTICLES,MARK_DELETED,CONVERT_FORMATS,COMPLETE_DATA articleTasks
    class PID_XML,PID_REQUEST,COLLECTION_REQ,ARTICLE,ARTICLE_FORMAT database
    class CORE_FUNC core
    class RETRY recovery
```