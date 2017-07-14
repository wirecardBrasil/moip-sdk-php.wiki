### Liberação de custódia
A Custódia é uma ferramenta exclusiva para uso de **```marketplaces```** que possibilita o bloqueio e desbloqueio temporários de transações através de APIs.
O uso desse serviço é recomendado para marketplaces que desejam oferecer mais segurança aos compradores e evitar chargebacks por eventuais falhas de entregas dos vendedores. 

A liberação da custódia é feita através do método **```release```**, invocado a partir da variável  **```$payment```** que representa o objeto de pagamento que será liberado da custódia. Para recuperar um pagamento já adicionado consulte a seção de [[Consultar um pagamento]].

```php
try {
    $escrow = $payment->escrows()->release();
    print_r($escrow);
} catch (Exception $e) {
    printf($e->__toString());
}

```
