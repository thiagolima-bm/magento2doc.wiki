Para criar uma coleção, você vai precisar criar 2 classes principais.

`[Vendor]\[Module]\Model\ResourceModel\[Model]\Collection`

e

`[Vendor]\[Module]\Api\Data\[Model]SearchResultInterface`

Sua coleção deverá extender a classe `Magento\Framework\Model\ResourceModel\Db\VersionControl\Collection` e implementar a interface `[Vendor]\[Module]\Api\Data\[Model]SearchResultInterface`

Ficando assim
 
```php
namespace [Vendor]\[Module]\Model\ResourceModel\[Model];

use Magento\Framework\Model\ResourceModel\Db\VersionControl\Collection as AbstractCollection;
use [Vendor]\[Module]\Api\Data\[Model]SearchResultInterface;

class Collection extends AbstractCollection implements [Model]SearchResultInterface
{
    ...
}
```

A interface `[Vendor]\[Module]\Api\Data\[Model]SearchResultInterface` precisa exetender `Magento\Framework\Api\SearchResultsInterface` e implementar ao menos 2 métodos: `getItems()` e `setItems()` como segue:

```php
use Magento\Framework\Api\SearchResultsInterface;

interface [Vendor]\[Module]\Api\Data\[Model]SearchResultInterface extends SearchResultsInterface
{

    /**
     * Get items.
     *
     * @return \Vendor\Module\Api\Data\[Model]Interface[] Array of collection items.
     */
    public function getItems();

    /**
     * Set items.
     *
     * @param \Vendor\Module\Api\Data\[Model]Interface[] $items
     * @return $this
     */
    public function setItems(array $items = null);
}
```


Também é necessário setar a preferencia pela interface no `di.xml`
```xml
    <preference for="Vendor\Module\Api\Data\[Model]SearchResultInterface" type="Vendor\Module\Model\ResourceModel\[Model]\Collection"/>
```

Todos esses passos são importantes para evitar que você tenha um retrabalho mais a frente. Por exemplo, quando for construir a classe `Vendor\Module\Model\[Model]Repository` no método `getList` todas as implementações estarão definidas e você não precisará recriar regras de negócio, ficando apenas com o trabalho de definir o método.

```php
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
```

Mas não se preocupe com o tema [`[Model]Repository`](https://github.com/thiagolima-bm/magento2doc/wiki/%5BModel%5DRepository) agora, ele será aboardado em outro capítulo.

Desta forma, você permitirá que outros componentes se comuniquem com a sua extensão de forma mais eficiente, permitindo que terceiros criem os parametros de filtragem e possam receber o resultado adequado.
