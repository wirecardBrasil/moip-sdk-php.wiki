### Consultando um pagamento
No exemplo abaixo retornaremos os dados de um pagamento já criado, repare que passamos o id do mesmo através da variável ```$payment_id``` e o pedido do qual o pagamento pertence através da variável ```$order```, no exemplo ela é um objeto do tipo **```Orders```** que é o pedido do qual o pagamento pertence, você pode conferir como cadastrar um novo pedido ou obter um pedido já cadastrado nas seções [[Criar um pedido]] ou [[Consultar um pedido]]. 
```php
try {
    $payment_id = '99999';
    $payment = $order->payments()->get($payment_id);
    print_r($payment);
} catch (Exception $e) {
    printf($e->__toString());
}
```