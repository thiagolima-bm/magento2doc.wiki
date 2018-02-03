Esta seção é destinada ao cache.
* [Como recuperar sessoes](#como-recuperar-o-id-do-cliente)

## Como recuperar sessoes

Para melhorar a perfomance as sessoes do php não são carregadas onde o cache está ativado. Assim, você não consegue carregar o id do usuário utilizando a classe `Magento\Customer\Model\Session`.

Para fazê-lo será necessário forçar o carregamento das sessões ex:
```
use Magento\Framework\Session\SaveHandler;
use Magento\Framework\Session\SessionManager as Session;
use Magento\Framework\App\Http\Context;
use Magento\Customer\Model\Context as CustomerContext;

class Customer implements CustomerInterface
{
    .
    .
    .
    
    /**
     * Retorna o customer id
     *
     * @return int|null
     */
    public function getCustomerId()
    {
        $customerId = null;

        if ($this->customerSession->getCustomerId()) {
            $customerId = $this->customerSession->getCustomerId();
        }

        if (null === $customerId) {
            if ($this->httpContext->getValue(CustomerContext::CONTEXT_AUTH)) {
                if (!$this->generalSession->isSessionExists()) {
                    $this->generalSession->start();
                }

                $visitorData = $this->generalSession->getData('visitor_data');
                if (isset($visitorData['customer_id'])) {
                    $customerId = $visitorData['customer_id'];
                }
            }
        }

        return $customerId;
    }
}
```
