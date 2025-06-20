```
graph TD
    %% Fontes de Dados
    OPAC[🌐 SciELO OPAC<br/>counter_dict API]
    AM[🗃️ ArticleMeta<br/>Legacy Collections]
    
    %% Tasks PID Provider - Coleta
    OPAC_TASK[📥 provide_pid_for_opac_xmls<br/>• Paginated collection<br/>• Extract metadata<br/>• Build XML URIs]
    AM_MAIN[📥 provide_pid_for_am_xmls<br/>• 18 collections<br/>• Date control]
    AM_COLLECTION[📥 task_provide_pid_for_am_collection<br/>• AMHarvesting<br/>• Per collection]
    AM_ARTICLE[📥 provide_pid_for_am_article<br/>• Individual articles<br/>• pid_v2 based]
    
    %% Task Unificadora
    XML_PROCESSOR[⚙️ task_provide_pid_for_xml_uri<br/>• Download XML<br/>• Validate content<br/>• Unified processing]
    
    %% Função Core
    CORE_FUNC[🔧 provide_pid_for_opac_and_am_xml<br/>• XML parsing<br/>• PID generation<br/>• Data validation]
    
    %% Banco de Dados - PID Provider
    PID_XML[(🗄️ PidProviderXML<br/>• XML content<br/>• Metadata<br/>• proc_status: TODO)]
    PID_REQUEST[(🗄️ PidRequest<br/>• Error tracking<br/>• Retry queue)]
    COLLECTION_REQ[(🗄️ CollectionPidRequest<br/>• Progress tracking<br/>• Date control)]
    
    %% Tasks Article - Processamento
    LOAD_ARTICLES[📊 task_load_articles<br/>• Query proc_status=TODO<br/>• xmlsps.load_article()<br/>• Validation]
    
    %% Banco Article
    ARTICLE[(🗄️ Article<br/>• Structured data<br/>• valid flag<br/>• sps_pkg_name)]
    
    %% Tasks Article - Pós-processamento
    MARK_DELETED[🗑️ task_mark_articles_as_deleted<br/>• Clean orphaned articles<br/>• pp_xml = None]
    CONVERT_FORMATS[📄 task_convert_xml_to_other_formats<br/>• Generate multiple formats<br/>• PDF, HTML, etc.]
    COMPLETE_DATA[📝 task_articles_complete_data<br/>• Fill missing fields<br/>• sps_pkg_name from pid_v3]
    
    %% Modelos Relacionados
    ARTICLE_FORMAT[(🗄️ ArticleFormat<br/>• Multiple formats<br/>• Generated content)]
    
    %% Recovery
    RETRY[🔄 retry_to_provide_pid_for_failed_uris<br/>• Process failed items<br/>• Error recovery]
    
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