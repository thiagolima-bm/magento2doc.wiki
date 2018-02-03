Magento confia no `Magento\Framework\DB\LoggerInterface` para gravar os logs e tem duas implementações:
`Magento\Framework\DB\Logger\Quiet` (por padrão não grava nada) e `Magento\Framework\DB\Logger\File` (realmente grava as coisas).

Para habilitar os logs, mude a prefencia de: `Magento\Framework\DB\LoggerInterface` para `Magento\Framework\DB\Logger\File` em `app/etc/di.xml`

Procure por Magento\Framework\DB\LoggerInterface no arquivo – ele deve ter a  preferência para Quiet, que você precisa mudar

```xml
<preference for="Magento\Framework\DB\LoggerInterface" type="Magento\Framework\DB\Logger\File"/>
```
Veja também o construtor da classe Magento\Framework\DB\Logger\File e veja o que pode ser configurado e quais sao os valores padrões. Você pode configurar os valores necessários no mesmo arquivo di.xml. Por exemplo:

```xml
<type name="Magento\Framework\DB\Logger\File">
    <arguments>
        <argument name="logAllQueries" xsi:type="boolean">true</argument>
        <argument name="debugFile" xsi:type="string">my.log</argument>
    </arguments>
</type>
```