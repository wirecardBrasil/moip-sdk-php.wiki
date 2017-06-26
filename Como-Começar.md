## Como Começar

**Obtenha suas chaves de acesso e comece a codificar**

Ao iniciar sua integração com o Moip optando pelo modelo mais simples, você vai usar a autenticação básica Basic Authentication. Este modelo permite realizar qualquer ação na API utilizando sua própria Conta Moip.

Siga o Passo a Passo abaixo para obter suas credenciais:

 1. *Conta Moip*

    Se você ainda não tem uma conta Moip, crie uma conta Moip para vendedores em ambiente sandbox. [Clique aqui](https://cadastro-sandbox.moip.com.br/) para criar a conta, caso ainda não tenha.

 2. *Chaves de Acesso*

    Acesse o menu Minha conta >> Configurações >> Chaves de Acesso para obter suas chaves de autenticação ou se preferir, [clique aqui](https://conta-sandbox.moip.com.br/configurations/api_credentials).

Agora você já pode começar a codificar configurando sua autenticação, você deve inserir o token e a chave de acesso encontrados, como no exemplo abaixo:

```php
require 'vendor/autoload.php';

use Moip\Moip;
use Moip\Auth\BasicAuth;

$token = '01010101010101010101010101010101';
$key = 'ABABABABABABABABABABABABABABABABABABABAB';

$moip = new Moip(new BasicAuth($token, $key), Moip::ENDPOINT_SANDBOX);
```