## Bem-vindo(a) à wiki da SDK de PHP do Moip!
 
A SDK PHP permite que você integre sua aplicação PHP às soluções de pagamento Moip da maneira mais simples possível.
Nesta wiki você encontrará exemplos e dicas de como usar os recursos já disponíveis na versão atual da SDK.
 
## Sobre a estrutura de API do Moip
 
As novas APIs do Moip foram implementadas com base na arquitetura _RESTful_. Para nomear os recursos usamos nomes (Pedidos, Pagamentos, Clientes e outros) e suportamos diversas chamadas HTTP verbs para cada recurso. Desta forma, o mesmo recurso, por exemplo, **`v2/customers/`** pode ser usado tanto para criar um novo Cliente, através do método **`POST`**, quanto para consultar uma lista de clientes com o método **`GET`**.
Esta API usa _JSON_ como media-type padrão. Usamos em toda nossa API o padrão _UTF-8_. Com o conceito de hypermedia _HATEOAS_ você pode usar as estruturas de links entre os recursos para automatizar sua aplicação tornando ainda mais ágil a sua integração com as soluções de pagamento Moip.
 
Achou complicado? Não se preocupe, já temos vários desses recursos já implementados em __**PHP**__ para você!