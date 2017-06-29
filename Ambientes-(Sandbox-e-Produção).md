O Moip disponibiliza um ambiente para testes (Sandbox) e o ambiente de produção, o qual após haver testado sua integração em sandbox, você deve solicitar a homologação para que seja habilitada a API que você irá utilizar em sua conta de Produção.

Atente-se aos ENDPOINT's e chaves que você insere nas autenticações. Por exemplo:

**Sandbox**

```php
require 'vendor/autoload.php';

use Moip\Moip;
use Moip\Auth\BasicAuth;

$token = '01010101010101010101010101010101';
$key = 'ABABABABABABABABABABABABABABABABABABABAB';

$moip = new Moip(new BasicAuth($token, $key), Moip::ENDPOINT_SANDBOX);
```
No exemplo acima o ENDPOINT usado é o de sandbox, representado pela constante ```Moip::ENDPOINT_SANDBOX```, se fossemos rodar este mesmo código seriam necessários trocar as chaves de acesso e o e o ENDPOINT para os de produção, como veremos abaixo:

**Produção**

```php
require 'vendor/autoload.php';

use Moip\Moip;
use Moip\Auth\BasicAuth;

$token = '02020202020202020202020202020202';
$key = 'CDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCDCD';

$moip = new Moip(new BasicAuth($token, $key), Moip::ENDPOINT_PRODUCTION);
```
