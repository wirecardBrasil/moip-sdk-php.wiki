### Consultando um pedido
No exemplo abaixo retornaremos os dados de um pedido já criado, repare que passamos o id do mesmo através da variável ```$order_id```.
```php
try {
    $order_id = '9999';
    $order = $moip->orders()->get($order_id);
    print_r($order);
} catch (Exception $e) {
    printf($e->__toString());
}
```