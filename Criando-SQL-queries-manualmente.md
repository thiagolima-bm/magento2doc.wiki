
Para criar queries manualmente é necessário injetar ou carregar dependendo do escopo a classe `Magento\Framework\App\ResourceConnection`

Exemplo:

```php
use Magento\Framework\App\ResourceConnection;

class MinhaClasse
{
    public function __constructor(ResourceConnection $resource)
    {
        $this->connection = $resource->getConnection();
    }
    
    public function executeQuery()
    {
        $tableName = $this->connection->getTableName('cataloginventory_stock_item');
        $this->connection->query(
            /** @lang MYSQL */
            "UPDATE $tableName SET qty=:qty WHERE product_id=:product_id",
            [
                'qty' => $item['qty'],
                'product_id' => $item['product_id'],
            ]
        );
    }
}
```

Se você olhar o método `query` da classe `Magento\Framework\DB\Adapter\AdapterInterface`

```php
   /**
     * Prepares and executes an SQL statement with bound data.
     *
     * @param  mixed  $sql  The SQL statement with placeholders.
     *                      May be a string or \Magento\Framework\DB\Select.
     * @param  mixed  $bind An array of data or data itself to bind to the placeholders.
     * @return \Zend_Db_Statement_Interface
     */
    public function query($sql, $bind = []);
```

Utilizar o _bind_ para as variáveis é a melhor maneira de evitar a injeção de SQL.

Sinta-se livre para usar `SELECT`, `INSERT`, `UPDATE` ou qualquer outra função do MySQL.

<hr>

Se você gostou desse conteúdo, não deixe de compartilhar e dar uma estrelinha para o repositório!

Até mais! 

