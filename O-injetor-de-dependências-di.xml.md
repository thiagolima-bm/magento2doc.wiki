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

***

`const`

**Formato do nó:**

`<argument xsi:type="const">{Constant::NAME}</argument>`

Este é a o valor da constante representado por `Constant::NAME`.

***

`null`

**Formato do nó:**

`<argument xsi:type="null"/>`

Isto indica um valor nulo.

***

`array`

**Formato do nó:**

```xml
<argument xsi:type="array">
  <item name="someKey" xsi:type="<type>">someVal</item>
</argument>
```

Magento contrói um array com elementos correspondentes aos items que os passa como um argumento. O array pode conter um inifinito número de items, e cada item do array pode ser de qualquer tipo de objeto, incluindo o próprio tipo array.

Quando o Magento "mergeia" os arquivos de configuração para um dado escopo, argumentos array com o mesmo nome são "mergeados" em um novo array.

Quando o Magento carrega uma nova configuração mais tardia, por um escopo mais específico ou através de código, então as definições de array na configuração substituirão a configuração carregada invés de "mergear".

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <type name="Magento\Example\Type">
        <arguments>
            <!-- Pass simple string -->
            <argument name="stringParam" xsi:type="string">someStringValue</argument>
            <!-- Pass instance of Magento\Some\Type -->
            <argument name="instanceParam" xsi:type="object">Magento\Some\Type</argument>
            <!-- Pass true -->
            <argument name="boolParam" xsi:type="boolean">1</argument>
            <!-- Pass 1 -->
            <argument name="intParam" xsi:type="number">1</argument>
            <!-- Pass application init argument, named by constant value -->
            <argument name="globalInitParam" xsi:type="init_parameter">Magento\Some\Class::SOME_CONSTANT</argument>
            <!-- Pass constant value -->
            <argument name="constantParam" xsi:type="const">Magento\Some\Class::SOME_CONSTANT</argument>
            <!-- Pass null value -->
            <argument name="optionalParam" xsi:type="null"/>
            <!-- Pass array -->
            <argument name="arrayParam" xsi:type="array">
                <!-- First element is value of constant -->
                <item name="firstElem" xsi:type="const">Magento\Some\Class::SOME_CONSTANT</item>
                <!-- Second element is null -->
                <item name="secondElem" xsi:type="null"/>
                <!-- Third element is a subarray -->
                <item name="thirdElem" xsi:type="array">
                    <!-- Subarray contains scalar value -->
                    <item name="scalarValue" xsi:type="string">ScalarValue</item>
                    <!-- and application init argument -->
                    <item name="globalArgument " xsi:type="init_parameter">Magento\Some\Class::SOME_CONSTANT</item>
                </item>
            </argument>
        </arguments>
    </type>
</config>
```

> ### Merging and Arguments <br> 
> Durante o "merge", argumentos substituem outros argumentos com o mesmo nome se seu tipo for diferente.
Se o tipo do argumento for o mesmo, então o argumento mais novo substitui o anterior.

### Mapeamentos de implementação de abstração
Os gerentes de objeto(object manager) usam mapeamentos de implementação de abstração quando a assinatura do construtor de uma classe solicita um objeto por sua interface. O gerenciador de objetos usa esses mapeamentos para determinar qual é a implementação padrão para essa classe para um escopo específico.

O nó `preference` especifica a implementação padrão:

```xml
<!--  File: app/etc/di.xml -->
<config>
    <preference for="Magento\Core\Model\UrlInterface" type="Magento\Core\Model\Url" />
</config>
```

O mapemento está em: `app/code/core/Magento/Backend/etc/adminhtml/di.xml`, então o gerenciador de objetos injeta a classe de implementação `Magento\Backend\Model\Url`onde quer que haja um pedido para `Magento\Core\Model\UrlInterface` na área admin.


### Herança de configuração de parâmetro

Os parâmetros configurados para um tipo de classe passam sua configuração para suas classes descendentes. Qualquer descendente pode substituir os parâmetros configurados para o seu supertipo; ou seja, a classe pai ou interface:

´´´xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <type name="Magento\Framework\View\Element\Context">
        <arguments>
            <argument name="urlBuilder" xsi:type="object">Magento\Core\Model\Url</argument>
        </arguments>
    </type>
    <type name="Magento\Backend\Block\Context">
        <arguments>
            <argument name="urlBuilder" xsi:type="object">Magento\Backend\Model\Url</argument>
        </arguments>
    </type>
</config>
´´´

No exemplo anterior, `Magento\Backend\Block\Context`  é um descendente do `Magento\Framework\View\Element\Context`.

A primeira entrada configura todas as instâncias do `Magento\Framework\View\Element\Context`, bem como as suas crianças para passar no `Magento\Core\Model\Url` como `$urlBuilder` em seus construtores.

A segunda entrada substitui isso e configura todas as instâncias do `Magento\Backend\Block\Context` para usar `Magento\Backend\Model\Url` como o `$urlBuilder` em vez disso.

### Configuração do ciclo de vida do objeto

O ciclo de vida de um objeto determina o número de instâncias que podem existir desse objeto.

Você pode configurar as dependências no Magento para ter os seguintes ciclos de vida:

- **singleton** (padrão) - Existe uma instância dessa classe. O gerenciador de objetos o cria no primeiro pedido. Solicitar a classe novamente retorna a mesma instância. Descartar ou terminar o contêiner registrado para ele libera a instância.
- **transiente** - O gerenciador de objetos cria uma nova instância da classe para cada solicitação.

A propriedade `shared` determina o ciclo de vida das configurações de `argument` e `type`

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <type name="Magento\Filesystem" shared="false">
        <arguments>
            <argument name="adapter" xsi:type="object" shared="false">Magento\Filesystem\Adapter\Local</argument>
        </arguments>
    </type>
</config>
```

Neste exemplo `Magento\Filesystem` não é compartilhado(`shared`), então todos os clientes recebem instancias separadas de `Magento\Filesystem`. Também, toda instancia de `Magento\Filesystem` receberá instancia de `$adapter`, porque ele também é não compartilhado.


Fontes:
[Magento DevDocs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/build/di-xml-file.html)