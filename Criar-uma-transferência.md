### Criando uma transferência
No exemplo abaixo criaremos uma transferência. Informamos o montante através da variável **```$amount```** e os dados da conta e da pessoa dona da conta através das outras variáveis.
```php
try {
    $amount = 500;
    $bank_number = '001';
    $agency_number = '1111';
    $agency_check_number = '2';
    $account_number = '9999';
    $account_check_number = '8';
    $holder_name = 'Nome do Portador';
    $tax_document = '22222222222';
    $transfer = $this->moip->transfers()
        ->setTransfers($amount, $bank_number, $agency_number, $agency_check_number, $account_number, $account_check_number)
        ->setHolder($holder_name, $tax_document)
        ->execute();
} catch (Exception $e) {
    printf($e->__toString());
}
```
