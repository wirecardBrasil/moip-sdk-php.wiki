### Consultando um cliente
No exemplo abaixo retornaremos os dados de um cliente já cadastrado, repare que passamos o id do mesmo através da variável ```$customer_id```.

A variável ```$moip``` no exemplo é um objeto do tipo **```Moip```** que garante a autenticação básica, como você pode conferir na seção [Como Começar](https://github.com/moip/moip-sdk-php/wiki/Como-Come%C3%A7ar).
```php
try {
    $customer_id = '99';
    $customer = $moip->customers()->get($customer_id);
    print_r($customer);
} catch (Exception $e) {
    printf($e->__toString());
}
```