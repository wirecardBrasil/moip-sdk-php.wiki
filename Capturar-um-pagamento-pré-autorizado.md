### Capturando um pagamento pré-autorizado
Para capturar um pagamento pré-autorizado você pode invocar o método **```capture```** do objeto de pagamento que você deseja capturar, representado pela variável ```$payment```.
```php
try {
    $payment = $payment->capture();
    print_r($payment);
} catch (Exception $e) {
    printf($e->__toString());
}
```