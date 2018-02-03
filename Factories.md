Factories são classes de serviço que instanciam classes não injetáveis, isto é, classes que representam uma entidade do banco de dados. Elas criam uma camada de abstração entre o gerenciador de objetos e o código do negócio.

### Relação com o gerenciador de objetos
A classe `Magento\Framework\ObjectManager` é responsável por instanciar objetos no Magento. Mas, no Magento é proibido depender e/ou usar diretamente o gerenciador de objetos no seu código.
As factories são uma exceção a esta regra porque eles requerem o gerenciador de objetos para instanciar modelos específicos.

O exemplo a seguir ilustra a relação entre um simples factory e o gerenciador de objetos:

```php
namespace Magento\Framework\App\Config;

class BaseFactory
{
  /**
   * @var \Magento\Framework\ObjectManagerInterface
   */
  private $_objectManager;

  /**
   * @param \Magento\Framework\ObjectManagerInterface $objectManager
   */
  public function __construct(\Magento\Framework\ObjectManagerInterface $objectManager)
  {
    $this->_objectManager = $objectManager;
  }
  /**
   * Create config model
   * @param string|\Magento\Framework\Simplexml\Element $sourceData
   * @return \Magento\Framework\App\Config\Base
   */
  public function create($sourceData = null)
  {
    return $this->_objectManager->create(\Magento\Framework\App\Config\Base::class, ['sourceData' => $sourceData]);
  }
}
```
### Escrevendo factories
A não ser que você precise de um comportamento específico para suas classes factory, você não precisa defini-las explicitamente porque elas sao classes auto geradas. Quando você referência uma classe factory em um construtor, o gerenciador de objetos do Magento gera a classe factory se ela não existir.

As classes factory seguem a seguinte convenção de nomeação:

Factory onde é o nome que a classe factory instancia.

Por exemplo a classe gerada automaticamente `Magento\Cms\Model\BlockFactory` é uma factory que instancia a classe `Magento\Cms\Model\Block`.

### Usando factories
Você pode obter uma instancia singleton de uma factory para um modelo específico usando a injeção de dependências.
O seguinte exemplo mostra como uma classe obtendo uma instancia de BlockFactory através do construtor:

```php
function __construct ( \Magento\Cms\Model\BlockFactory $blockFactory) {
    $this->blockFactory = $blockFactory;
}
```
Chamando o método create() em uma factory lhe fornece uma instancia da sua classe específica:

Para classes que requerem parâmetros, o código create() gerado automaticamente aceita um array de parâmetros que ele passa ao gerenciador de objetos para criar suas classes alvo

O exemplo abaixo mostra o construtor de um objeto Magento\Search\Model\Autocomplete\Item passando em um array de parâmetros para um Factory

```php
$resultItem = $this->itemFactory->create([
  'title' => $item->getQueryText(),
  'num_results' => $item->getNumResults(),
]);
```

### Interfaces
Factories são inteligentes para resolver dependências e permitem que você obtenha a instância correta de uma interface definida no di.xml do seu módulo.
Por exemplo, no modulo CatalogInventory, o arquivo di.xml contem o seguinte:

`<preference for="Magento\CatalogInventory\Api\Data\StockItemInterface" type="Magento\CatalogInventory\Model\Stock\Item" />`

Isto instrui o Magento a usar a classe Item invés da classe StockItemInterface. Quando uma classe em um módulo inclui a factory StockItemInterfaceFactory como uma dependência, o Magento gera a factory que é capaz de criar específico objecto Item.

Fonte: 
[Magento DevDocs](http://devdocs.magento.com/guides/v2.2/extension-dev-guide/factories.html)

