As classes modelo são umas das classes mais básicas e mais importantes de todas :) 

Esta classe tão especial extende a classe <a href="https://github.com/magento/magento2/blob/2.2-develop/lib/internal/Magento/Framework/Model/AbstractModel.php">`Magento\Framework\Model\AbstractModel`</a> e implementa a interface <a href="https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DInterface">`Vendor\Module\Api\Data\[Model]Interface`</a>

```php
namespace Vendor\Module\Model;

use Magento\Framework\Model\AbstractModel;
use Vendor\Module\Api\Data\\[Model]Interface;

class [Model] extends AbstractModel implements [Model]Interface
{
...
}
```

Assim como a interface `Vendor\Module\Api\Data\[Model]Interface` a classe `Vendor\Module\Model\[Model]` basicamente conterá _`getters`_ e _`setters`_


Veja como fica a classe completa:

```php
namespace Vendor\Module\Model;

use Magento\Framework\Model\AbstractModel;
use Magento\Framework\Model\Context;
use Magento\Framework\Registry;
use Magento\Framework\Api\DataObjectHelper;
use Vendor\Module\Api\Data\[Model]Interface;
use Vendor\Module\Model\ResourceModel\[Model] as ResourceModel;
use Vendor\Module\Model\ResourceModel\Report\Collection as ResourceCollection;
use Vendor\Module\Api\Data\[Model]InterfaceFactory;

class [Model] extends AbstractModel implements [Model]Interface
{
    /**
     *  table field
     */
    const NAME = 'name';

    /**
     *  id table field
     */
    const MODEL_ID = 'model_id';

    /**
     * @var [Model]InterfaceFactory
     */
    private $modelDataFactory;

    /**
     * @var DataObjectHelper
     */
    private $dataObjectHelper;
    
    /**
     * Report constructor.
     * @param Context $context
     * @param Registry $registry
     * @param ResourceModel $resource
     * @param [Model]InterfaceFactory $reportDataFactory
     * @param DataObjectHelper $dataObjectHelper
     * @param ResourceCollection $resourceCollection
     * @param array $data
     */
    public function __construct(
        Context $context,
        Registry $registry,
        ResourceModel $resource,
        [Model]InterfaceFactory $modelDataFactory,
        DataObjectHelper $dataObjectHelper,
        ResourceCollection $resourceCollection,
        array $data = []
    ) {
        $this->modelDataFactory = $modelDataFactory;
        $this->dataObjectHelper = $dataObjectHelper;
        parent::__construct(
            $context,
            $registry,
            $resource,
            $resourceCollection,
            $data
        );
    }

    /**
     * @return void
     */
    protected function _construct()
    {
        $this->_init(ResourceModel::class);
    }

    /**
     * Set id
     *
     * @param string $modelId
     * @return \Vendor\Module\Api\Data\[Model]Interface
     */
    public function setId($modelId)
    {
        return $this->setData(self::MODEL_ID, $modelId);
    }

    /**
     * Get name
     *
     * @return string
     */
    public function getId()
    {
        return $this->getData(self::MODEL_ID);
    }

    /**
     * Set name
     *
     * @param string $name
     * @return \Vendor\Module\Api\Data\[Model]Interface
     */
    public function setName($name)
    {
        return $this->setData(self::NAME, $name);
    }

    /**
     * Get name
     *
     * @return string
     */
    public function getName()
    {
        return $this->getData(self::NAME);
    }
}
```

Podemos notar pelo método `_construct()` certa herança do Magento 1.