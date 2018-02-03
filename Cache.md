Esta seção é destinada ao cache.

1. Como recuperar o id do cliente

Para melhorar a perfomance as sessoes do php não são carregadas onde o cache está ativado. Assim, você não consegue carregar o id do usuário utilizando a classe `Magento\Customer\Model\Session`.

Para fazê-lo será necessário forçar o carregamento das sessões ex: