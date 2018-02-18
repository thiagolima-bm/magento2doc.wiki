O corpo da interface `Vendor\Module\Api\[Model]RepositoryInterface` vai definir quais métodos nós vamos disponibilizar para terceiros. 

Em geral, esta interface possui 4 métodos: 

* carregar um modelo `get($modelId)`
* carregar a lista de modelos `getList($searchCriteria)`
* criar ou editar um modelo `save($model)`
* excluir um modelo `delete($model)`


```php
namespace Vendor\Module\Api;

use Magento\Framework\Api\SearchCriteriaInterface;
use Magento\Framework\Exception\CouldNotDeleteException;
use Magento\Framework\Exception\CouldNotSaveException;
use Vendor\Module\Api\Data\[Model]Interface;
use Vendor\Module\Api\Data\[Model]SearchResultsInterface;

interface [Model]RepositoryInterface
{
    /**
     * Return data object for specified [Model] id
     *
     * @param int $modelId
     * @return [Model]Interface
     */
    public function get($modelId);

    /**
     * Return list of [Model] data objects based on search criteria
     *
     * @param SearchCriteriaInterface $searchCriteria
     * @return [Model]SearchResultsInterface
     */
    public function getList(SearchCriteriaInterface $searchCriteria);

    /**
     * Save Report
     *
     * @param [Model]Interface $model
     * @return [Model]Interface
     * @throws CouldNotSaveException
     */
    public function save([Model]Interface $model);

    /**
     * Delete [Model]
     *
     * @param [Model]Interface $model
     * @return bool
     * @throws CouldNotDeleteException
     */
    public function delete([Model]Interface $model);


    /**
     * Delete model by ID.
     *
     * @param int $modelId
     * @return bool true on success
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     * @throws \Magento\Framework\Exception\LocalizedException
     */
    public function deleteById($modelId);
}
```