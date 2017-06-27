### Consultando um multi-pedido
No exemplo abaixo retornaremos os dados de um pedido já criado, repare que passamos o id do mesmo através da variável ```$multiorder_id```.
```php
try {
    $multiorder_id = '9999';
    $multiorder = $moip->multiorders()->get($multiorder_id);
    print_r($multiorder);
} catch (Exception $e) {
    printf($e->__toString());
}
```