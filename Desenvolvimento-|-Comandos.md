## Comandos

Estes comandos são atalhos no desenvolvimento. Não estarão disponíveis em produção.

Eles devem ser configurados como tasks na área administrativa.


1. Inicialização do sistema
```console
python manage.py runscript start --script-args adm
```

2. Coleta de dados de periódicos
```console
python manage.py runscript harvest_am_journal --script-args adm mex
```

3. Carga inicial de dados de periódicos
```console
python manage.py runscript load_journal_from_am_journal --script-args adm mex
```

4. Atribuição de PID para os artigos da coleção scl
```console
python manage.py runscript provide_pid_for_opac_xmls --script-args adm 1900-01-01 2023-12-21 100 1000
```
sendo:
- 100 quantidade por requisição
- 1000 quantidade de páginas (resultando 100 x 1000 = 100000 registros)

5. Atribuição de PID para os artigos da coleções usando como fonte AM
```console
python manage.py runscript provide_pid_for_am_xmls --script-args adm '["mex", "chl"]' 1000 99999
```
sendo 
- 1000 a quantidade por requisição
- 99999 o mínimo de registros de documentos obtidos após a execução do comando


6. Nova tentativa para as falhas de atribuição de PID para os artigos
```console
python manage.py runscript retry_to_provide_pid_for_failed_uris --script-args adm
```

7. Carga de artigos
```console
python manage.py runscript load_articles --script-args adm
```

## Ordem de execução

1 -> 2 -> 3

1 -> 4 -> 5 -> 7
