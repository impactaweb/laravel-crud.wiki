Caso queira alterar a validação dentro do controller:

```php
public function edit($idCrud)
{
    $this->validation = MinhaValidacao:class;
}

# Ou se não quiser criar arquivo coloque isso no seu controller:

public function update(Request $request)
{
    # Valide aqui do seu jeito
    minhaValidacao
   #  fim da validacao
    return $this->salvarRedirecionar($request->all(), []);
}
```