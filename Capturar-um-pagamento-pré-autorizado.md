### Capturando um pagamento pré-autorizado
Para capturar um pagamento pré-autorizado você pode invocar o método **```capture```** do objeto de pagamento que você deseja capturar, representado pela variável ```$payment```. Para recuperar um pagamento já adicionado ou adicionar um novo consulte as seções [[Consultar um pagamento]] e [[Criar um pagamento]].
```php
try {
    $payment = $payment->capture();
    print_r($payment);
} catch (Exception $e) {
    printf($e->__toString());
}
```