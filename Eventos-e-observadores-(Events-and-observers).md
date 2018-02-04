Trabalhar com eventos e observadores é uma das principais maneiras de estender as funcionalidades do Magento. A implementação dos eventos e observadores no Magento 2 é baseada no padrão _publish-subscribe_. Usando eventos e observadores você pode executar seu código customizado em resposta a algum evento do Magento em específico ou a um evento customizado. 

### Eventos

Eventos sao despachados por módulos quando certas as ações são disparadas. Adicionados aos próprios eventos do Magento, você pode criar seus próprios eventos que podem ser despachados no seu código. Quando um evento é despachado, ele pode passar dados para os observadores configurados para observar aquele evento.

### Despachando eventos

Eventos podem ser despachados usando a classe Magento\Framework\Event\Manager. Esta classe pode ser obtida através da injeção de dependências, definindo a dependência no construtor da sua classe. 
Para despachar um evento, chame a função dispatch the um gerenciador de eventos e forneça-o com o nome do evento que você quer despachar junto com um array de dados que você deseja fornecer aos observadores.

O exemplo seguinte mostra como despachar um evento com e sem um array de dados.

```php
namespace MyCompany\MyModule;

use Magento\Framework\Event\Manager;

class MyClass
{
    /**
     * @var Manager
     */
    private $eventManager;

    public function __construct(Manager $eventManager)
    {
        $this->eventManager = $eventManager;
    }

    public function something()
    {
        $eventData = null;
        // Code...
        $this->eventManager->dispatch('my_module_event_before');
        // More code that sets $eventData...
        $this->eventManager->dispatch('my_module_event_after', ['myEventData' => $eventData]);
    }
}
```

### Criando novos eventos
Eventos customizados podem ser despachados simplesmente passando um único nome de evento ao gerenciador de eventos quando você chama a função dispatch. Seu nome único de evento é referenciado pelo arquivo `events.xml` do seu módulo onde você específica quais observadores irão reagir àquele evento.

`Áreas de evento`
Geralmente a localização do arquivo events.xml será dentro do diretório `<module-root>/etc`. Observadores associados com eventos irão observar estes eventos globalmente. O arquivo `eventos.xml` também pode ser definido dentro dos diretórios `<module-root>/etc/frontend` e `<module-root>/etc/adminhtml` para configurar observadores para somente observar eventos nessas áreas específicas. 


### Observadores

Observadores são certos tipos de classes do Magento que influenciam o comportamento geral, performance ou mudanças nas regras de negócio. Observadores devem implementar `Magento\Framework\Event\ObserverInterface` e implementar a função execute.

### Criando um observador

A seguir está um exemplo básico da estrutura de uma classe observadora:

```php
namespace MyCompany\MyModule\Observer;

use Magento\Framework\Event\ObserverInterface;
use Magento\Framework\Event\Observer;

class MyObserver implements ObserverInterface
{
    public function __construct()
    {
        //Observer initialization code...
        //You can use dependency injection to get any class this observer may need.
    }

    public function execute(Observer $observer)
    {
        //Observer execution code...
    }
}

```

Um dos mais poderosos recursos dos observadores é que eles sao aptos a usar parâmetros passados dentro do evento quando ele foi despachado. Abaixo está um exemplo de um observador recebendo um dado passado quando o evento foi despachado.

```php
namespace MyCompany\MyModule\Observer;

use Magento\Framework\Event\ObserverInterface;
use Magento\Framework\Event\Observer;

class AnotherObserver implements ObserverInterface
{
    public function __construct()
    {
        //Observer initialization code...
        //You can use dependency injection to get any class this observer may need.
    }

    public function execute(Observer $observer)
    {
        $myEventData = $observer->getData('myEventData');
        //Additional observer execution code...
    }
}

```

### Assinando eventos

Observadores podem ser configurados para observar certos eventos no arquivo `events.xml`
O elemento observer do xml tem as seguintes propriedades:

- **name** (obrigatório) - O nome do observador para a definicao do evento
- **instance** (obrigatório) - O nome completo da classe (namespace + nome da classe)
- **disabled** - Determina se este observador está ativo ou não. O valor padrão é falso
- **shared** - Determina o lifestile da classe. O valor padrão é falso  

A seguir um exemplo de como assinalar observadores para observar certos eventos:

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">
    <event name="my_module_event_before">
        <observer name="myObserverName" instance="MyCompany\MyModule\Observer\MyObserver" />
    </event>
    <event name="my_module_event_after">
        <observer name="myObserverName" instance="MyCompany\MyModule\Observer\AnotherObserver" />
    </event>
</config>
```

No exemplo acima, nós assinamos o observador MyObserver ao evento customizado _my_module_event_before_ e `AnotherObserver` ao _my_module_event_after_

O nome de um observador precisa ser único por definição de evento. Isto significa que dois observadores não podem ter o mesmo nome na mesma definição de evento. Neste exemplo, os dois observadores têm o nome `myObserver`. Isto é aceitável porque cada um dos observadores pertencem a diferentes definições.
