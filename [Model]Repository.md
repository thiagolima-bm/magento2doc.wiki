A classe `[Model]Repository` é responsável pelas seguintes operações:

* carregar um modelo `get($modelId)`
* carregar a lista de modelos `getList($searchCriteria)`
* criar ou editar um modelo `save($model)`
* excluir um modelo `delete($model)`

Estes são os métodos trivais que toda classe repositório deveria implementar. A classe também deve extender inteface `Vendor\Module\Api\[Model]RepositoryInterface`  

```php
namespace Vendor\Module\Model;

use Vendor\Module\Api\[Model]RepositoryInterface;

class [Model]Repository implements [Model]RepositoryInterface
{
...
}
```

No construtor, vamos precisar injetar as seguintes classes:

* Vendor\Module\Model\\[Model]Factory
* Vendor\Module\Model\ResourceModel\[Model]
* Vendor\Module\Api\Data\\[Model]SearchResultsInterfaceFactory
* Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface

Ficando desta forma:

```php
namespace Vendor\Module\Model;

use Vendor\Module\Model\[Model]Factory;
use Vendor\Module\Model\ResourceModel\[Model] as Resource[Model];
use Vendor\Module\Api\Data\[Model]SearchResultsInterfaceFactory;
use Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface;

class [Model]Repository implements [Model]RepositoryInterface
{
    /**
     * [Model]Repository constructor.
     * @param [Model]Factory $modelFactory
     * @param Resource[Model] $resourceModel
     * @param [Model]ResultsInterfaceFactory $searchResultsFactory
     * @param CollectionProcessorInterface $collectionProcessor
     */
    public function __construct(
        [Model]Factory $modelFactory,
        Resource[Model] $resourceModel,
        [Model]ResultsInterfaceFactory $searchResultsFactory,
        CollectionProcessorInterface $collectionProcessor
    ) {
        $this->modelFactory = $modelFactory;
        $this->resourceModel = $resourceModel;
        $this->searchResultsFactory = $searchResultsFactory;
        $this->collectionProcessor = $collectionProcessor;
    }
}
```

Os demais métodos são bem auto explicativos, veja como ficará a classe completa:

```php
namespace Vendor\Module\Model;

use Vendor\Module\Api\Data\[Model]Interface;
use Vendor\Module\Model\[Model];
use Vendor\Module\Model\[Model]Factory;
use Vendor\Module\Model\ResourceModel\[Model] as Resource[Model];
use Vendor\Module\Api\Data\[Model]SearchResultsInterfaceFactory;
use Magento\Framework\Api\SearchCriteria\CollectionProcessorInterface;
use Magento\Framework\Exception\CouldNotDeleteException;
use Magento\Framework\Exception\CouldNotSaveException;
use Magento\Framework\Exception\NoSuchEntityException;

class [Model]Repository implements [Model]RepositoryInterface
{
    /**
     * [Model]Repository constructor.
     * @param [Model]Factory $modelFactory
     * @param Resource[Model] $resourceModel
     * @param [Model]ResultsInterfaceFactory $searchResultsFactory
     * @param CollectionProcessorInterface $collectionProcessor
     */
    public function __construct(
        [Model]Factory $modelFactory,
        Resource[Model] $resourceModel,
        [Model]ResultsInterfaceFactory $searchResultsFactory,
        CollectionProcessorInterface $collectionProcessor
    ) {
        $this->modelFactory = $modelFactory;
        $this->resourceModel = $resourceModel;
        $this->searchResultsFactory = $searchResultsFactory;
        $this->collectionProcessor = $collectionProcessor;
    }

    /**
     * Find entities by criteria
     *
     * @param \Magento\Framework\Api\SearchCriteriaInterface $searchCriteria
     * @return \Vendor\Module\Api\Data\[Model]SearchResultInterface
     */
    public function getList(\Magento\Framework\Api\SearchCriteriaInterface $searchCriteria)
    {
        /** @var \Vendor\Module\Api\Data\[Model]SearchResultInterface $searchResult */
        $searchResult = $this->searchResultFactory->create();
        $this->collectionProcessor->process($searchCriteria, $searchResult);
        $searchResult->setSearchCriteria($searchCriteria);
        return $searchResult;
    }

    /**
     * Save Model
     *
     * @param [Model]Interface $model
     * @return [Model]Interface
     * @throws CouldNotSaveException
     */
    public function save([Model]Interface $model)
    {
        try {
            $this->resourceModel->save($model);
        } catch (\Exception $exception) {
            throw new CouldNotSaveException(__($exception->getMessage()));
        }

        return $model;
    }

    /**
     * Delete model
     *
     * @param [Model]Interface $model
     * @return bool
     * @throws CouldNotDeleteException
     */
    public function delete([Model]Interface $model)
    {
        try {
            $this->resourceModel->delete($model);
        } catch (\Exception $exception) {
            throw new CouldNotDeleteException(__($exception->getMessage()));
        }
        return true;
    }

    /**
     * Delete model by ID.
     *
     * @param int $modelId
     * @return bool true on success
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     * @throws \Magento\Framework\Exception\LocalizedException
     */
    public function deleteById($modelId)
    {
        return $this->delete($this->get($modelId));
    }

    /**
     * @param int $modelId
     * @return [Model]Interface
     * @throws NoSuchEntityException
     */
    public function get($modelId)
    {
        /** @var Model $model */
        $model = $this->modelFactory->create();
        $this->resourceModel->load($model, $modelId);
        if (!$model->getId()) {
            throw new NoSuchEntityException(__('Model with id "%1" does not exist.', $modelId));
        }
        return $model;
    }
```

Caso você tenha alguma dúvida sobre a implementação de algumas das seguintes classes, basta clicar no link para ver a implementação completa:

* [[Model]Interface](https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DInterface)
* [[Model]Factory](https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DFactory)
* [Resource[Model]](https://github.com/thiagolima-bm/magento2doc/wiki/Resource%5BModel%5D)
* [[Model]RepositoryInterface](https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DRepositoryInterface)