Para quem já conhece os resource models no magento 1, não houve mudança significativa no magento 2.

Sua classe terá que extender `Magento\Framework\Model\ResourceModel\Db\AbstractDb` e implementar o método `_construct()` como segue:

```php
namespace Vendor\Module\Model\ResourceModel;

use Magento\Framework\Model\ResourceModel\Db\AbstractDb;

class [Model] extends AbstractDb
{

    /**
     * Initialize resource model
     *
     * @return void
     */
    protected function _construct()
    {
        $this->_init('tabela_principal', 'id_identificador');
    }
}
```

Bem simples, né? ;)