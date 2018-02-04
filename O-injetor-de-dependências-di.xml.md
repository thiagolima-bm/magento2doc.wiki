Neste tópico, abordaremos um tema muito importe, o injetor de dependências. O arquivo di.xml configura quais dependências serão injetadas pelo gerenciador de objetos (object manager em inglês). Cada módulo pode ter um injetor de dependencias global e em áreas específicas (front ou backend). O Magento carrega a configuração na seguinte ordem:

- Inicial (app/etc/di.xml)
- Global (<moduleDir>/etc/di.xml)
- Específico (<moduleDir>/etc/<area>/di.xml)

Exemplo:
```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <type name="Magento\Core\Model\Session">
        <arguments>
            <argument name="sessionName" xsi:type="string">adminhtml</argument>
        </arguments>
    </type>
</config>
```

### Tipo virtual (virtualType):
Tipos virtuais permitem você mudar os argumentos de uma específica injeção de dependência, mudando o comportamento de uma classe em particular. Isso te permite usar classes customizadas sem afetar outras classes que têm dependência da classe original

O Exemplo acima cria um tipo virtual para a classe `Magento\Core\Model\Config` e específica system como tipo de argumento para o construtor.

### Construtor de argumentos
Você pode configurar os argumentos do construtor da sua classe em seu arquivo `di.xml`. O gerenciador de objetos injeta esses argumentos na classe durante a sua criação. O nome do argumento configurado no arquivo `di.xml` precisa corresponder ao nome do parâmetro no construtor da classe.

```php
class A
{
    public function __constructor(
        string $system, 
        \Magento\Core\Model\App $config
    ) {
        …
    }
}
```

Fontes:

[Magento DevDocs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/build/di-xml-file.html)