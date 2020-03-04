Desenvolvimento das ferramentas de CRUD.

# Instalação

Crie uma nova instalação do Laravel:
```console
foo@bar:~$ cd ~/impacta
foo@bar:~$ laravel new crud
```

Crio uma pasta para o repositório do laravel-crud (criará o caminho `~/impacta/crud/laravel-crud`:
```console
foo@bar:~$ cd crud
foo@bar:~$ git clone git@github.com:impactaweb/laravel-crud.git
```

Adicione o laravel-crud no autoload (arquivo composer.json):
```json
"autoload": {
    "psr-4": {
         "Impactaweb\\Crud\\": "laravel-crud/"
     },
```

Atualize o autoload do composer:
```console
foo@bar:~$ composer install
```

Associe o Service Provider à instalação do Laravel (arquivo `config/app.php`:
```php
'providers' => [
    // (...)
    Impactaweb\Crud\ServiceProvider::class,
    // (...)
]
```