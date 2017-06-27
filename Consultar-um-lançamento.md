### Consultando lançamentos
No exemplo abaixo retornaremos os dados de lançamento, note que passamos o id da mesma através da variável ```$entry_id```.
```php
try {
    $entry_id = 'ENT-2OUENUXXZ942';
    $entry = $moip->entries()->get($entry_id);
    print_r($entry);
} catch (Exception $e) {
    printf($e->__toString());
}
```