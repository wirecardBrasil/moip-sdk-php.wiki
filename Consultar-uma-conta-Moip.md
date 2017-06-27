### Consultando uma conta Moip

No exemplo abaixo retornaremos os dados de uma conta já criada, repare que passamos o id da mesma através da variável ```$account_id```.

**```Este recurso usa autenticação OAuth.```**

```php
try {
	$account_id = '9999';
	$account = $moip->accounts()->get($account_id);
	print_r($account);
} catch (Exception $e) {
	printf($e->__toString());
}
```