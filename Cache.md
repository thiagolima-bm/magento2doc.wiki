Esta seção é destinada ao cache.
* [Como recuperar sessoes](#como-recuperar-sessoes)

## Como recuperar sessoes

Para melhorar a perfomance as sessoes do php não são carregadas onde o cache está ativado. Assim, você não consegue carregar o id do usuário utilizando a classe `Magento\Customer\Model\Session`.

Para fazê-lo será necessário forçar o carregamento das sessões ex:
```php
use Magento\Framework\Session\SaveHandler;
use Magento\Framework\Session\SessionManager as Session;
use Magento\Framework\App\Http\Context;
use Magento\Customer\Model\Context as CustomerContext;

class Customer implements CustomerInterface
{

    /**
     * Customer constructor.
     * @param CustomerRepositoryInterface $customerRepository
     * @param Session $generalSession
     * @param CustomerSession $customerSession
     * @param SaveHandler $saveHandler
     * @param Context $context
     */
    public function __construct(
        CustomerRepositoryInterface $customerRepository,
        Session $generalSession,
        CustomerSession $customerSession,
        SaveHandler $saveHandler,
        Context $context
    ) {
        $this->customerRepository = $customerRepository;
        $this->generalSession = $generalSession;
        $this->customerSession = $customerSession;
        $this->saveHandler = $saveHandler;
        $this->httpContext = $context;
    }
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
Neste trecho de código, você consegue recurerar o apenas o do usuário, mas é possível recuperar qualquer outra sessão utilizando o método getData da classe `Magento\Framework\Session\SessionManager`.