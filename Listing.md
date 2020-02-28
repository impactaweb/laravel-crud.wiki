# Campo índice da listagem:
Ao instanciar a listagem, informe o nome do campo que será o índice, como no exemplo abaixo:
```php
$listagem = new Listing('id_usuario');
```
# Fonte de dados:
É de onde a listagem irá buscar os registros no banco de dados.
Pode ser uma tabela ou a instância de uma model, exemplos:

```php
$listagem->setSource(DB::table('tb_usuarios'));
// ou via Model:
$listagem->setSource(User::class);
```
Dica: Nessa etapa é possível iniciar a query com alguma condição fixa, exemplo:
```php
$listagem->setSource(User::class)->where('ativo', 1));
```
Dessa forma a busca da listagem sempre iniciará a partir daí.

# Informando as colunas:
O método recebe um array que pode ser de várias formas:
### Simples: apenas informando os nomes dos campos:
```php
$listagem->setColumns(['nome', 'email', 'data_nascimento']);
// Irá imprimir as colunas apenas transformando o nome dos campos 
// com a primeira letra em maiúsculo de cada palavra:
Nome - Email - Data Nascimento
```
### Com mais detalhes: informando o label:
```php
$listagem->setColumns([
    'nome' => 'Nome do Candidato',
    'email' => 'E-mail',
    'data_nascimento' => 'Data de nascimento',
]);
```
### Avançado: com possibilidade de callbacks. No exemplo abaixo iremos imprimir o que estiver no campo "nome" em maiúsculo e o que estiver no campo "data_nascimento" com uma formatação diferente:
```php 
$listagem->setColumns([
    'nome' => [
        'label' => 'Nome do Candidato',
        'callback' => function($nome) {
           return strtoupper($nome);
        }
     ],
    'email' => 'E-mail',
    'data_nascimento' => [
        'label' => 'Data de nascimento',
        'callback' => function($data) {
             return \Carbon\Carbon::parse($data)->format('d/m/Y');
        }
     ],
]);
```
:warning: Se o campo data estiver declarado como protected $dates na Model, irá dar problema, pois o tipo do campo vem diferente. O ideal seria um acessor() nestes casos. Callbacks seriam apenas um quebra galho em situações específicas.

# Ações da listagem:
Por padrão a listagem já vem com as 3 ações básicas configuradas: editar, inserir, excluir.
::warning:: No arquivo de configurações da lib você pode informar as urls padrão para cada ação.

Caso queira, pode personalizar sob demanda:
```php
$listagem->setActions([
   'editar' => [
       'url' => 'edit',
       'method' => 'post', // neste exemplo foge do Resource do laravel
    ]
])
```
Ou se não quiser nenhuma ação na listagem, informe FALSE no segundo parâmetro ao instanciar a classe:
```php
$listagem = new Listing('id_usuario', false);
```
Também é possível setar ações no controlador. O setActions() reseta as ações com as que você inserir:
```php 
# neste exemplo pegamos as ações padrão e adicionamos uma "Teste"
$listagem->setActions(
    $listagem->getActions() + ['Teste' => 
                                 ['url' => '#', 
                                 'method' => 'post']
                              ]
);
```

Estas ações são personalizáveis e muito dependentes do front, a classe em si não faz muito até o momento.
Digamos que está na versão beta e aceitando sugestões.

:exclamation: É necessário ter as rotas definidas e o controller ter os métodos correspondentes, não há nada abstrato até então.

# Por fim, para renderizar a listagem:
```php
$listagem->render();
```
Este método aceita como parâmetro uma view diferente, caso seja necessário fugir do default.

# Problemas comuns
### campos de data em callback
Se por exemplo você tentar formatar um campo de data(ex: created_at) e este estiver declarado como `protected $dates` na Model, irá dar problema. Neste caso é melhor utilizar um acessor() ao invés de formatar direto na listagem, até recomendado.

# UPDATES =========
```php
/**
* por padrão se a listagem receber uma requisição em ajax ela retorna json. 
* Informando FALSE neste método abaixo essa verificação é ignorada e 
* retorna o template como de costume.
*/
$listagem->setCheckAjaxRequest(bool)
```
### checkbox e idCheckbox:

- Para remover a coluna do checkbox informe FALSE no segundo parâmetro do setColumns:
```php
        $listagem->setColumns([
            'cargo' => [
                'label' => 'Vaga'
            ], 
            'valor_inscricao' =>
            [
                'label' => 'Valor',
                'callback' => function($valor) {
                    return 'R$ ' . number_format($valor, 2, ',', '.');
                }
            ]
        ], false);
```

- Para alterar o campo que vai no value do checkbox:
```php
$listagem->setCheckBoxId('outro_campo_da_tabela');
/**
* dica: pode-se omitir por exemplo a coluna ID, deixando vazio o
* parâmetro ao instanciar a listagem:
*/ 
$listagem = new Listing();
# mas mesmo assim informar ao checkbox que vc deseja o campo id_ no checkbox:
$listagem->setCheckBoxId('user_id');
```



