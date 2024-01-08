#### Recriação da base de dados

1. Acessar o container do postgres

2. Executar o seguinte comando:

```console
psql -U USER -d core
```
Sendo **USER** o nome do usuário já configurado no ambiente

3. Listar as bases de dados para visualizá-las, executando o comando:
```console
\l
```

4. Apagar a base de dados, executando:

```console
DROP DATABASE core;
```

5. Criar a base de dados, executando:

```console
CREATE DATABASE core;
```

6. Sair do shell do postgres
```console
\q
```
