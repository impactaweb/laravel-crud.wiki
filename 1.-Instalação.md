# Instalação
1. No composer.json do seu projeto adcione este seguinte bloco:
```json
   "repositories": [
        {
            "type": "vcs",
            "url": "git@github.com:impactaweb/laravel-crud.git"
        }
    ],
    "require": {
        ...
        "impactaweb/laravel-crud": "dev-master",
        ...
    },
```

2. Agora execute o comando de instalação:
```
composer install
```
3. O composer irá acusar um error pedindo token do pacote:

```bash
Package operations: 1 install, 0 updates, 0 removals
  - Installing impactaweb/laravel-crud (dev-master b66c26a): Downloading (connecting.Downloading (failed)    Failed to download impactaweb/laravel-crud from dist: The "https://api.github.com/repos/impactaweb/laravel-crud/zipball/b66c26af76477b63226716bc6233576813a52a77" file could not be downloaded (HTTP/1.1 404 Not Found)
    Now trying to download from source
  - Installing impactaweb/laravel-crud (dev-master b66c26a): The authenticity of host 'github.com (18.228.52.138)' can't be established.
RSA key fingerprint is SHA256:nThbg6kXUpJWGl7E1IGOCspRomTxdCARLviKw6E5SY8.
Are you sure you want to continue connecting (yes/no)? yes
Cloning failed using an ssh key for authentication, enter your GitHub credentials to access private repos
Head to https://github.com/settings/tokens/new?scopes=repo&description=Composer+on+homestead+2020-02-11+1705
to retrieve a token. It will be stored in "/home/vagrant/.composer/auth.json" for future use by Composer.
Token (hidden):
```
4. Copie o link para gerar o token que apareceu no terminal
```shell
https://github.com/settings/tokens/new?scopes=repo...
```
Este link irá abrir o repositório da lib, clique em <strong>gerar token</strong>
<br/>

5. Cole o token no terminal e aperte enter
6. Pronto lib instalada!
7. Agora em config/app.php referencie o provider da lib:
```php
...
/*
 * Package Service Providers...
 */
...
 Impactaweb\Crud\CrudServiceProvider::class
...
```
8. Rode o comando para referir os arquivos staticos da lib:
```shell
php artisan vendor:publish --tag=public --force
```
9. Agora referencie o javascript e css da lib no seu blade:
```blade
<link rel="stylesheet" media="screen" href="{{ asset('/vendor/impactaweb/crud/form/form.css') }}" />
...
<script rel="text/javascript" src="{{ asset('/vendor/impactaweb/crud/form/form.js') }}"></script>
```

### Pronto já pode começar a usar a lib

Obs: caso lib não seja instalada, tente roda um composer update e verifique se foi instalada
 