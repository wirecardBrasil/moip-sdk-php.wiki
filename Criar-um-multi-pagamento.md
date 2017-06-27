### Criando um multi-pagamento
A criação de um multi-pagamento é idêntica à criação de um pagamento comum, com a diferença de que o objeto de pedido deve ser do tipo **```Multiorders```** e o método para criar um multipagamento deve ser o **```multipayments```**. Abaixo temos um exemplo de multi-pagamento com cartão de crédito, para mais informações de uso e detalhes dos outros métodos consulte a [página de pagamentos](https://github.com/moip/moip-sdk-php/wiki/Criar-um-pagamento).
```php
try {
    $payment = $multiorder->multipayments()
        ->setCreditCard(12, 21, '4073020000000002', '123', $customer)
        ->setInstallmentCount(3)
        ->setStatementDescriptor('teste de pag')
        ->execute();
} catch (Exception $e) {
    printf($e->__toString());
}
```