Execução das migrações

1. Acessar o container do django

2. Executar no shell da aplicação django:

```console
python manage.py makemigrations --merge
python manage.py migrate
```