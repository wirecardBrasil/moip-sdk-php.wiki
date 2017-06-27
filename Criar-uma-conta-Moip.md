### Criando uma conta Moip
O recurso de criação de conta usa **autenticação OAuth** (inserir link aqui), todos os atributos usados no exemplo abaixo são obrigatórios.
```php
try {
    $street = 'Rua de teste';
    $number = 123;
    $district = 'Bairro';
    $city = 'Sao Paulo';
    $state = 'SP';
    $zip = '01234567';
    $complement = 'Apt. 23';
    $country = 'BRA';
    $area_code = 11;
    $phone_number = 66778899;
    $country_code = 55;
    $identity_document = '4737283560';
    $issuer = 'SSP';
    $issue_date = '2015-06-23';
    $account = $this->moip->accounts()
        ->setName('Fulano')
        ->setLastName('De Tal')
        ->setEmail('fulano@email2.com')
        ->setIdentityDocument($identity_document, $issuer, $issue_date)
        ->setBirthDate('1988-12-30')
        ->setTaxDocument('16262131000')
        ->setType('MERCHANT')
        ->setPhone($area_code, $phone_number, $country_code)
        ->addAddress($street, $number, $district, $city, $state, $zip, $complement, $country)
        ->create();
    print_r($account);
} catch (Exception $e) {
    printf($e->__toString());
}
```