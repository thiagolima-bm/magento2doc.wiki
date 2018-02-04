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

Quando você junta um método que aceita argumentos, seu plugin também precisa aceitar estes argumentos e você precisa passá-los adiante quando você invoca o callable `proceed`. Você precisa ser cuidadoso para combinar a assinatura original do método com atenção aos parâmetros padrões e tipagem.

Por exemplo, o seguinte código define um parâmetro do tipo SomeType que é anulável.

```php
namespace My\Module\Model;

class MyUtility
{
    public function save(SomeType $obj = null)
    {
        //do something
    }
}
```

Se você junto este método com um plugin como o seguinte:

```php
namespace My\Module\Plugin;

use My\Module\Model\MyUtility;
use My\Module\Model\SomeType;

class MyUtilityPlugin
{
    public function aroundSave(
        MyUtility $subject,
        callable $proceed,
        SomeType $obj
    ) {
        //do something
    }
}
```

Observe que está faltando o = null. Agora, se o método original fosse chamado com null, PHP poderia lançar um erro fatal porque o seu plugin não aceita nulo.

Também é válido perceber que você é responsável por passar os argumentos do plugin para o callable proceed. Se você não está usando/modificando os argumentos, você pode usar variadics e argumento unpacking para alcancar isto facilmente:

```php
namespace My\Module\Plugin;

use \My\Module\Model\MyUtility;

class MyUtilityPlugin
{
    public function aroundSave(MyUtility $subject, callable $proceed, ...$args)
    {
        //do something
        $proceed(...$args);
    }
}
```

### Priorizando plugins

A propriedade sortOrder para plugins determinam quando seus métodos antes, depois e acerca sao chamados quando vários plugins estão observado o mesmo método.

A regra de priorização para os plugins sao:

- Prioridade de execução do método observado, plugins serão executados da menor para maior ordem (sortOrder) 
  - Durante cada execução de um plugin, o método “anterior” do plugin corrente antes é executado primeiro
  - Após a execução do método anterior, o método acerca do plugin corrente será embrulhado executará próximo plugin ou método observado.
- Seguindo a execução do método observado, os corrente serão executados da menor para a maior ordem.
  - Durante a execução de cada plugin, o plugin corrente primeiro finalizará o método acerca
  - Quando o método acerca estiver completo, o plugin executará seu método “depois” seguindo para o próximo plugin.

Exemplo:

 x | Plugin A | Plugin B | Plugin C
--- | --- | --- | ---
sortOrder | 10 | 20 | 30
before | beforeDispatch() | beforeDispatch() | beforeDispatch()
around |  | aroundDispatch() | aroundDispatch()
after | afterDispatch() | afterDispatch() | afterDispatch()

O fluxo de execução será o seguinte:

- PluginA::beforeDispatch()
- PluginB::beforeDispatch()
- PluginB::aroundDispatch() (Only the first half until callable is called)
  - PluginC::beforeDispatch()
  - PluginC::aroundDispatch() (Only the first half until callable is called)
    - Action::dispatch()
  - PluginC::aroundDispatch() (Only the second half after callable is called)
  - PluginC::afterDispatch()
- PluginB::aroundDispatch() (Only the second half after callable is called)
- PluginB::afterDispatch()
- PluginA::afterDispatch()

### Configuração de herança
Todos os plugins adicionados a interfaces e classes herdadas serão adicionados às classes que implementam ou herdam tais classes e interfaces.

Plugins definidos com escopo global serão aplicados quando o sistema estiver em uma área específica (ex: frontend, adminhtml, etc). A configuração destes plugins globais podem ser estendidas ou sobrescritas através do `di.xml` de cada área.

Por exemplo, o desenvolvedor pode desabilitar um plugin global na área backend, desabilitando-o no `di.xml` específico para a área do adminhtml.


