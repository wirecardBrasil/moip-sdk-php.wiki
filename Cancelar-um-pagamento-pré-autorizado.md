### Cancelando um pagamento pré-autorizado
Assim como na captura, para o cancelamento de um pagamento pré-autorizado você pode invocar o método **```avoid```** do objeto de pagamento que você deseja capturar, representado abaixo pela variável ```$payment```. Para recuperar um pagamento já adicionado ou adicionar um novo consulte as seções [[Consultar um pagamento]] e [[Criar um pagamento]].
```php
try {
    $payment = $payment->avoid();
    print_r($payment);
} catch (Exception $e) {
    printf($e->__toString());
}
```