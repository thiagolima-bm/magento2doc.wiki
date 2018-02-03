### Visão geral
Quando a injeção de dependências é usada, é encorajado que você siga o princípio da inversão de dependência, que é um padrão que estipula o uso de abstrações para reduzir dependências de código. Isto significa que classes de alto nível precisam usar uma interface de baixo nível invés de trabalhar com elas diretamente.

O arquivo `di.xml` mapeia uma dependência de interface para uma implementação de classe preferida.

### Gerenciador de objetos (object manager)
O gerenciador de objetos é uma classe de serviço do Magento que auxilia instanciar objetos no início do processo de bootstrap. Durante a construção da classe, o gerenciador de objetos injeta as dependências apropriadas definidas no arquivo `di.xml`

### Assinatura do construtor de dependências
Magento utiliza a assinatura do construtor de classes, e não a notação de DocBlock para receber informações sobre que dependências passar ao construtor do objeto. Se o seu código segue o princípio da inversão de dependência e utiliza interfaces invés de implementações específicas, você não precisa se preocupar com as definições de classe.

### Compilandos as dependências
Uma ferramenta de compilação de código coleta todas as informações de dependências de uma classe e guarda essa informação em arquivos. Durante a criação da classe, o gerenciador de objetos usa essa informação para criar objetos concretos na aplicação.

Em outras palavras, o compilador ajuda a gerar todas classes de serviço de injeções de dependência não existentes (proxies, factories e interceptos) declarados em código ou em configurações.  

### Tipos de injeções usadas no Magento
Essa seção explica duas formas de tipos de injeção de dependências utilizadas no Magento, usando o seguinte exemplo:
```php
namespace Magento\Backend\Model\Menu;
class Builder
{
   /**
    * @param \Magento\Backend\Model\Menu\Item\Factory $menuItemFactory
    * @param \Magento\Backend\Model\Menu $menu
    */
   public function __construct(
       Magento\Backend\Model\Menu\Item\Factory $menuItemFactory,  // Service dependency
       Magento\Backend\Model\Menu $menu  // Service dependency
   ) {
       $this->_itemFactory = $menuItemFactory;
       $this->_menu = $menu;
   }

   public function processCommand(\Magento\Backend\Model\Menu\Builder\CommandAbstract $command) // API param
   {
       // processCommand Code
   }
}
```

