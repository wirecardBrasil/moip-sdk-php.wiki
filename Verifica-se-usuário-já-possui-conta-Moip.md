Tentando fazer uma verificação para saber se um usuário já  possui uma conta na Moip  através do metodo  checkAccountExists() eu me deparei com o erro (Call to undefined method).

`// Método que está dando erro`

`$moip->accounts()->checkAccountExists(CPF);`

Esse é o método apresentado na documentação para integração server-side com APIs Moip v2

Eu tentei encontrar uma solução, porém não obtive resultado nas minhas buscas.

Porém olhando no arquivo  Account.php  no diretório  moip-sdk-php/src/Resource/Account.php eu encontrei o método
checkExistence(CPF) que faz esse papel de verificar se um usuário existe na Moip.

`Método funcionando `

 `$moip->accounts()->checkExistence(CPF);`

Gostaria de saber se tem algum problema usar esse método e o por que temos um método diferente na documentação?