Uma das grandes novidades do Magento 2 são as Interfaces. Se você for analisar qualquer componente do core, verá que são muitas, dividadas em 2 grupos: dados e serviços.

Exemplos de Inteface de serviços:

- `Magento\Catalog\Api\CategoryListInterface`
- `Magento\Catalog\Api\CategoryRepositoryInterface`
- `Magento\Catalog\Api\CategoryManagementInterface`

Exemplos de Interfaces de dados

- `Magento\Catalog\Api\Data\CategoryInterface`
- `Magento\Catalog\Api\Data\ProductInterface`

A principal diferença entre elas é que as interfaces de dados representam as entidades e as de serviço são responsáveis pela manipulação destes dados, exemplo:

Na interface `Magento\Catalog\Api\CategoryListInterface` você encontrará o médoto `getList`

```php
   /**
     * Get category list
     *
     * @param \Magento\Framework\Api\SearchCriteriaInterface $searchCriteria
     * @return \Magento\Catalog\Api\Data\CategorySearchResultsInterface
     * @since 101.1.0
     */
    public function getList(\Magento\Framework\Api\SearchCriteriaInterface $searchCriteria);
```
Este método será responsável por retornar uma lista de categorias, o tão usado `getCollection` do Magento 1.

A maior diferença é que agora (como você deve ter notado) é necessário enviar um parametro do tipo `Magento\Framework\Api\SearchCriteriaInterface`.


Já a interface `Magento\Catalog\Api\CategoryRepositoryInterface` é responsável pela persistência de dados. Basicamente ela vai ser comunicar com o banco de dados e fazer as operações `CRUD` ou `INSERT`, `UPDATE`, `SELECT` e `DELETE` 

```php
namespace Magento\Catalog\Api;

/**
 * @api
 * @since 100.0.2
 */
interface CategoryRepositoryInterface
{
   /**
     * Create category service
     *
     * @param \Magento\Catalog\Api\Data\CategoryInterface $category
     * @return \Magento\Catalog\Api\Data\CategoryInterface
     * @throws \Magento\Framework\Exception\CouldNotSaveException
     */
    public function save(\Magento\Catalog\Api\Data\CategoryInterface $category);

    /**
     * Get info about category by category id
     *
     * @param int $categoryId
     * @param int $storeId
     * @return \Magento\Catalog\Api\Data\CategoryInterface
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function get($categoryId, $storeId = null);

    /**
     * Delete category by identifier
     *
     * @param \Magento\Catalog\Api\Data\CategoryInterface $category category which will deleted
     * @return bool Will returned True if deleted
     * @throws \Magento\Framework\Exception\InputException
     * @throws \Magento\Framework\Exception\StateException
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function delete(\Magento\Catalog\Api\Data\CategoryInterface $category);

    /**
     * Delete category by identifier
     *
     * @param int $categoryId
     * @return bool Will returned True if deleted
     * @throws \Magento\Framework\Exception\InputException
     * @throws \Magento\Framework\Exception\StateException
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function deleteByIdentifier($categoryId);
```

As interfaces com sufixo `ManagementInterface` também são responsáveis por operações no banco de dados que não dizem respeito ao `CRUD` 

Exemplo `Magento\Catalog\Api\CategoryManagementInterface`:

```php
interface CategoryManagementInterface
{
    /**
     * Retrieve list of categories
     *
     * @param int $rootCategoryId
     * @param int $depth
     * @throws \Magento\Framework\Exception\NoSuchEntityException If ID is not found
     * @return \Magento\Catalog\Api\Data\CategoryTreeInterface containing Tree objects
     */
    public function getTree($rootCategoryId = null, $depth = null);

    /**
     * Move category
     *
     * @param int $categoryId
     * @param int $parentId
     * @param int $afterId
     * @return bool
     * @throws \Magento\Framework\Exception\LocalizedException
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function move($categoryId, $parentId, $afterId = null);

    /**
     * Provide the number of category count
     *
     * @return int
     */
    public function getCount();
}

```

As interfaces de dados representam os dados do modelo em si. Diferentemente do Magento 1 que era muito comum utilizar os modelos diretamente, no Magento 2 raramente você usará algum modelo diretamente.

vamos olhar uma parte da interface ` Magento\Catalog\Api\Data\ProductInterface`

```php

/**
 * @api
 * @since 100.0.2
 */
interface ProductInterface extends \Magento\Framework\Api\CustomAttributesDataInterface
{
    /**#@+
     * Constants defined for keys of  data array
     */
    const SKU = 'sku';

    const NAME = 'name';

    const PRICE = 'price';

    const WEIGHT = 'weight';

    const STATUS = 'status';

    const VISIBILITY = 'visibility';

    const ATTRIBUTE_SET_ID = 'attribute_set_id';

    const TYPE_ID = 'type_id';

    const CREATED_AT = 'created_at';

    const UPDATED_AT = 'updated_at';

    /**#@-*/

    /**
     * Product id
     *
     * @return int|null
     */
    public function getId();

    /**
     * Set product id
     *
     * @param int $id
     * @return $this
     */
    public function setId($id);

    /**
     * Product sku
     *
     * @return string
     */
    public function getSku();

    /**
     * Set product sku
     *
     * @param string $sku
     * @return $this
     */
    public function setSku($sku);

    /**
     * Product name
     *
     * @return string|null
     */
    public function getName();

    /**
     * Set product name
     *
     * @param string $name
     * @return $this
     */
    public function setName($name);
    
    .
    .
    .

```

Dominar o conceito das interfaces é um essencial para o desenvolvimento de componentes no Magento 2.

Até mais!
  