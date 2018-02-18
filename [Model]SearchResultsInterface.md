A interface `[Model]SearchResultsInterface` representa os resultados de busca.

Se você der uma olhada na interface [[Model]RepositoryInterface](https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DRepositoryInterface) verá que o método `getList` retorna `[Model]SearchResultsInterface`

```php
    /**
     * Return list of [Model] data objects based on search criteria
     *
     * @param SearchCriteriaInterface $searchCriteria
     * @return [Model]SearchResultsInterface
     */
    public function getList(SearchCriteriaInterface $searchCriteria);
```

O corpo da interface `[Model]SearchResultsInterface` é bem simples e usualmente implementa dois métodos `getItems` e `setItems` como segue:

```php
namespace Vendor\Model\Api\Data;

use Magento\Framework\Api\SearchResultsInterface;

interface [Model]SearchResultsInterface extends SearchResultsInterface
{
    /**
     * Get Report list
     *
     * @return [Model]Interface[]
     */
    public function getItems();

    /**
     * Set Report list
     *
     * @param [ModelInterface[] $items
     * @return $this
     */
    public function setItems(array $items = null);
}
```