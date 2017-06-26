### Consultando um cliente
No exemplo abaixo retornaremos os dados de um cliente já cadastrado, repare que passamos o id do mesmo através da variável ```$customer_id```.
```php
try {
    $customer_id = '99';
    $customer = $moip->customers()->get($customer_id);
    print_r($customer);
} catch (Exception $e) {
    printf($e->__toString());
}
```