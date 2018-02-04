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

### Tipos de argumento

`object`

**Formato do nó:**

`<argument xsi:type="object">{typeName}</argument>`

`<argument xsi:type="object" shared="{shared}">{typeName}</argument>`

Cria uma instância de tipo _typeName_ e passa-o como um argumento. Você pode passar qualquer nome de classe, nome de interface ou um tipo virtual como _typeName_.

Setting the shared property defines the lifestyle of a created instance. See object lifestyle configuration.

***
`string`

**Formato do nó:**

`<argument xsi:type="string">{strValue}</argument>`

`<argument xsi:type="string" translate="true">{strValue}</argument>`

O Magento interpreta qualquer valor para este nó de argumento como uma string.

***

`boolean`

**Formato do nó:**

`<argument xsi:type="boolean">{boolValue}</argument>`

Magento converte qualquer valor para este nó de argumento em booleano. Veja a tabela abaixo:

Tipo de entrada | Dados | Valor booleano
--- | --- | ---
Boolean	| true	| true
Boolean	| false	| false
String	| “true”* | true
String	| “false”* | false
String	| “1” | true
String	| “0” | false
Integer	| 1 | true
Integer	| 0 | false

*Esses String literais são _case-sensitive_

***

`number`

**Formato do nó:**

`<argument xsi:type="number">{numericValue}</argument>`

Valores aceitáveis para este tipo incluem:: inteiros, flutuantes, ou [numeric strings](http://us3.php.net/is_numeric).

***

`init_parameter`

**Formato do nó:**

`<argument xsi:type="init_parameter">{Constant::NAME}</argument>`

Este é o argumento de inicialização da aplicação global representado por `Constant::NAME`.


Fontes:

[Magento DevDocs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/build/di-xml-file.html)