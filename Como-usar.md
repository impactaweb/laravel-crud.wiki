### Como criar um crud completo
1. rode o comando de criação de crud passando o nome que as classes vão ter em comum e o namespace da model que será usada para o crud
```shell
php artisan crud:create Produto --modelna=App/Models/Produto
```
<strong>Produto</strong> é o nome em comum que o controller, formulario e request terão
ex do resultado : 
<br />
ProdutoController.php <br />
ProdutoForm.php <br />
ProdutoRequest.php <br />
<br />
<strong>--modelna=App/Models/Produto</strong> é o namespace da model
2. Ao executar o comando será perguntado em qual padrão de pasta cada arquivo ficarão:
