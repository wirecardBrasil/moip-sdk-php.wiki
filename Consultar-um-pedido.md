### Consultando um pedido
No exemplo abaixo retornaremos os dados de um pedido já criado, repare que passamos o id do mesmo através da variável ```$order_id```.


A variável ```$moip``` no exemplo é um objeto do tipo **```Moip```** que garante a autenticação básica, como você pode conferir na seção [Como Começar](https://github.com/moip/moip-sdk-php/wiki/Como-Come%C3%A7ar).
```php
try {
    $order_id = '9999';
    $order = $moip->orders()->get($order_id);
    print_r($order);
} catch (Exception $e) {
    printf($e->__toString());
}
```