Execução das migrações

1. Acessar o container do django

2. Executar no shell da aplicação django:

```console
python manage.py makemigrations
python manage.py migrate
```
3. Dependendo do resultado do comando anterior, pode haver novas instruções na tela como, por exemplo, executar `python manage.py makemigrations --merge`.
Se sim, execute todas as instruções que aparecerem na tela.

Por exemplo:
```console
python manage.py makemigrations --merge
python manage.py migrate
```

4. Por fim, por garantia, repita:

```console
python manage.py makemigrations
python manage.py migrate
```
até que a mensagem final seja '**No migrations to apply**'
