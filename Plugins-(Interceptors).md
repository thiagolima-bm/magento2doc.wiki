Um plugin ou interceptador é uma classe que modifica o comportamento dos métodos de uma classe pública, interceptando a chamada do método e executando o código antes, depois ou entre aquele método público. Isso permite que você possa substituir ou estender o comportamento original de métodos públicos de uma classe ou interface.

Extensões que desejam interceptar e mudar o comportamento de um método público podem criar uma class Plugin que sao referenciadas como um plugin.

Esta abordagem interceptação reduz conflitos entre extensões que modificam o comportamento da mesma classe ou método. A implementação da sua class Plugin muda o comportamento de uma função de uma classe, mas não muda a classe em si, porque eles podem ser chamados sequencialmente de acordo com uma ordem de configuração. Estes interceptadores não conflitam uns com os outros  

### Limitacoes

Plugins não podem ser usados em quaisquer dos seguintes:

- Objetos que sao instanciados antes do Magento\Framework\Interception sao bootstraped
- Métodos finais (final method)
- Classes finais (final class)
- Qualquer classe que contenha ao menos um médoto final público (final public method)
- Métodos que não sao publicos
- Métodos estáticos
- __construct
- Tipos virtuais (virtual type)

### Declarando um Plugin
Um plugin para uma classe objeto é declarado no arquivo di.xml em seu módulo

```xml
<config>
    <type name="{ObservedType}">
      <plugin name="{pluginName}" type="{PluginClassName}" sortOrder="1" />
    </type>
</config>
```

Você precisa especificar estes elementos:

- **type name**: Uma classe ou interface que o plugin observa.
- **plugin name**: Um nome de plugin arbitrário que identifica um plugin. Também usado para mesclar as configurações para o Plugin.
- **plugin type**: O nome da classe de um Plugin ou o seu tipo virtual (virtual type). Use a seguinte convenção de nomeação quando você especificar este elemento:  `\Vendor\Module\Plugin\<ModelName>Plugin`
- **plugin sortOrder**: A ordem na qual o plugin que chama o mesmo método é executado
- **plugin disabled**: Para desabilitar um plugin, marque este elemento como true. O valor padrão é false.
  - Use está propriedade para desabilitar plugins de terceiros ou do core no arquivo di.xml do seu módulo

### Definindo um plugin
Um plugin é usado para estender ou modificar o comportamento de um método publico. Aplicando o código antes, depois ou entre o método que é observado.

O primeiro arquivo para os métodos antes, depois e entre é um objeto que fornece acesso a todos os métodos públicos da classe observada. 

### Método anterior (before method)

Os métodos anteriores executam com prioridade em um método observado. Estes métodos precisam ter o mesmo nome que o método observado com a palavra ‘before’ como prefixo.

Você pode usar métodos anteriores para modificar os argumentos de método observado retornando um argumento modificado. Se há múltiplos argumentos, os métodos devem retornar um array com estes argumentos. Retornar nulo indicará que os argumentos para o método observado não deve ser modificado.

A seguir está um exemplo de um médoto anterior modficando o argumento $name antes passado no método observado setName.

```php

namespace My\Module\Plugin;

use \Magento\Catalog\Model\Product;

class ProductPlugin
{
    public function beforeSetName(Product $subject, $name)
    {
        return ['(' . $name . ')'];
    }
}
```

### Método posterior (after methods)

Métodos posteriores sao executados após a execução do médoto da classe observada. Estes métodos devem ter o mesmo nome do método observado com a palavra ‘after’ como prefixo.

Estes métodos podem ser usados para modificar os resultados de um método observado e é obrigatório ter um valor de retorno.

A seguir, um exemplo de um método posterior modificando o retorno do valor $result da chamada de método observado.

```php

namespace My\Module\Plugin;

use Magento\Catalog\Model\Product;

class ProductPlugin
{
    public function afterGetName(Product $subject, $result)
    {
        return '|' . $result . '|';
    }
}
```

### Método acerca (around methods)

Métodos acerca sao definidos de maneira que o código é executado antes e depois do método observado. Isto permite que você possa reescrever completamente um método. Métodos acerca precisam ter o mesmo nome do método observado com a palavra ‘around’ como prefixo. Antes da lista dos argumentos do método original, métodos acerca recebem um `callable` the permitirão a chamada do próximo método em cadeia. Quando o `callable` é chamado, o próximo função do plugin ou observador é chamado.

> Se um método acerca não chamar o `callable`, ele evitará a execução de todos os próximos plugins na cadeia e do método original.

A seguir um exemplo de um método acerca, adicionando o comportamento antes e depois de um método observado

```php
namespace My\Module\Plugin;

use \Magento\Catalog\Model\Product;

class ProductPlugin
{
    public function aroundSave(Product $subject, callable $proceed)
    {
        $this->doSmthBeforeProductIsSaved();
        $returnValue = $proceed();
        if ($returnValue) {
            $this->postProductToFacebook();
        }
        return $returnValue;
    }
}

```
