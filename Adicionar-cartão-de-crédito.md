### Adicionando um cartão de crédito
No exemplo abaixo adicionaremos um cartão de crédito à um cliente já cadastrado, repare que passamos o id do mesmo através da variável ```$customer_id```.

A variável ```$moip``` no exemplo é um objeto do tipo **```Moip```** que garante a autenticação básica, como você pode conferir na seção [Como Começar](https://github.com/moip/moip-sdk-php/wiki/Como-Come%C3%A7ar).
```php
try {
    $customer_id = '99';
    $credit_card = $moip->customers()->creditCard()
	                ->setExpirationMonth('05')
	                ->setExpirationYear(2021)
	                ->setNumber('5555666677778884')
	                ->setCVC('123')
	                ->setFullName('Jose Portador da Silva')
	                ->setBirthDate('1988-12-30')
	                ->setTaxDocument('CPF', '33333333333')
	                ->setPhone('55','11','66778899')
	                ->create($customer_id);
    print_r($credit_card);
} catch (Exception $e) {
    printf($e->__toString());
}