A interface `Vendor\Module\Api\Data\[Model]Interface` definirá os métodos que seu modulo disponibilizará para o mundo. No geral, os métodos implementados são os _`getters`_ e _`setters`_.

```php
namespace Vendor\Module\Api\Data;

interface [Model]Interface

    /**
     * Get ID
     *
     * @return int|null
     */
    public function getId();

    /**
     * Get name
     *
     * @return string
     */
    public function getName();

    /**
     * Set ID
     *
     * @param int $modelId
     * @return \Vendor\Module\Api\Data\[Model]Interface
     */
    public function setId($modelId);

    /**
     * Set name
     *
     * @param string $name
     * @return \Vendor\Module\Api\Data\[Model]Interface
     */
    public function setName($name);
}

```

Sinta-se à vontade para implementar os métodos que achar útil.



