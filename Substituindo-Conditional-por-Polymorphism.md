Várias vezes nos deparamos com um caso onde temos vários condicionais a serem avaliados para executar uma determinada ação. Para evitar usar switch neste caso, podemos usar polimorfirmo como será mostrado no exemplo a seguir.

Suponhamos que você precise executar uma diferente ação para um determinado tipo de status do pedido.

exemplo com switch:

```php
...
    switch($order->getStatus()) {
        case 'statusA':
            $this->processStatusA();
        break;
        case 'statusB':
            $this->processStatusB();
        break;
        case 'statusC':
            $this->processStatusC();
        break;
    }
...
``` 

### Como solucionar utilizando Polimorfismo:

Vamos criar uma classe abstrata reponsável por executar a função quando houver uma mudança de status

```php
<?php
namespace Some\Module\Model\OrderStatus;

use Magento\Sales\Api\Data\OrderInterface;
use Some\Module\Exception\NoOrderSpecifiedException;

abstract class Behaviour
{
    /**
     * @var OrderInterface
     */
    private $order;

    /**
     * @param OrderInterface $order
     * @return $this
     */
    public function setOrder($order)
    {
        $this->order = $order;
        return $this;
    }

    /**
     * @return OrderInterface
     * @throws NoOrderSpecifiedException
     */
    public function getOrder()
    {
        if (!$this->order) {
            throw new NoOrderSpecifiedException(__("Please specify an order"));
        }
        return $this->order;
    }

    /**
     * @throws NoOrderSpecifiedException
     */
    abstract public function execute();
}
```
Classe responsável por executar uma ação conforme o "Status A"

```php
namespace Some\Module\Model\Status;

class StatusABehavior extends Behaviour
{
    public function execute()
    {
        ... faz alguma coisa importante ...
    }
}
```
Classe responsável por executar uma ação conforme o "Status B"
```php
namespace Some\Module\Model\Status;

class StatusBBehavior extends Behaviour
{
    public function execute()
    {
        ... faz outra coisa importante ...
    }
}
```

Criar uma classe **_****BehaviourManager****_** responsável por controlar os compoartamentos

```php
namespace Some\Module\Model\Status;

use Some\Module\Api\Data\CustomStatusInterface as CustomStatus;

class BehaviourManager
{
    /**
     * @var array
     */
    private $behaviourTypes = [];

    /**
     * BehaviourManager constructor.
     * @param StatusABehaviorFactory $statusABehaviorFactory
     * @param StatusBBehaviorFactory $statusBBehaviorFactory
     */
    public function __construct(
        StatusABehaviorFactory $statusABehaviorFactory,
        StatusBBehaviorFactory $statusBBehaviorFactory
    ) {
        $this->behaviourTypes = [
            CustomStatus::STATUS_A => $statusABehaviorFactory,
            CustomStatus::STATUS_B => $statusBBehaviorFactory
        ];
    }

    /**
     * @param $status
     */
    public function execute($status)
    {
        if (isset($this->behaviourTypes[$status])) {
            /** @var Behaviour $model */
            $model = $this->behaviourTypes[$status]->create();
            $model->execute();
        }
    }
}
```

E para fechar, uma interface para conter o valor dos status customizados.


```php
namespace Some\Module\Api\Data;

interface CustomStatusInterface
{
    const STATUS_A = 'status_a';
    const STATUS_B = 'status_b';
}
```

Com essa estrutura, você só precisa injetar a classe _**BehaviourManager**_ no seu observer, plugin ou for mais conveniente na sua aplicação.

```php
<?php

namespace Some\Module\SomePlace;
...
use Some\Module\Model\OrderStatus\BehaviourManager;
...

class SomeClassCool 
{
    /**
     * @param OrderInterface
     * @param string $status
     */
    public function updateStatus($order)
    {
        try {
            ...
            $this->behaviourManager->execute($status);
        } catch (\Exception $e) {
           ...
        }
    }
}

```
