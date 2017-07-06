O Moip Connect usa autenticação OAuth 2.0 que é um pouco diferente do Basic Auth que estávamos usando para os outros recursos da SDK, mas ainda assim simples, como você verá no exemplo abaixo. 
Para usar esse tipo de autenticação é necessário criar um **Aplicativo Moip** que você pode conferir como criar [aqui](https://documentao-moip.readme.io/v2.0/reference#oauth-moip-connect). Assim que criar um **Aplicativo Moip** você receberá um token de acesso, o qual deve ser passado como parâmetro da autenticação, no exemplo usamos a variável  **```$access_token```** para armazenar esse token.

```php

require 'vendor/autoload.php';

use Moip\Moip;
use Moip\Auth\OAuth;

$access_token = '33031e2aad484051b89030487e59d133_v2';
$moip = new Moip(new OAuth($access_token), Moip::ENDPOINT_SANDBOX);
```