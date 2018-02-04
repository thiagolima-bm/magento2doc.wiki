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

### Injeção do construtor
O Magento usa a injeção do construtor para fornecer dependências através do construtor da classe. No exemplo anterior, `$menuItemFactory` e `$menu` sao as dependências fornecidas a classe pelo seu construtor.

Você pode usar a dependência de injeção do construtor para todas as dependências opcionais e obrigatórias de um objeto.

Dependências opcionais sao objetos que sua classe usa para especificos métodos e cenários. Se sua classe não usa sempre essas classes, instanciar elas é caro, considere utilizar um proxy.

### Método de injeção
Método de injeção é quando um objeto específica uma dependência em um dos métodos invés do construtor. No exemplo acima, $command é a dependência passada a classe através do método processCommand.

Quando um objecto precisa utilizar uma dependência, você pode usar o método de injeção.

### Objetos injetáveis e novos
**Injetáveis**: Objetos de serviço que sao singletons obtidos através da injeção de dependências. O gerenciador de objetos usa a configuração do arquivo `di.xml` para criar estes objetos e injetá-los no construtor.

**Novos objetos/nao injetáveis**: Objetos obtidos criando uma classe todas as vezes. Objetos de transição, como aqueles requerem entrada externa do usuário ou banco de dados, ficam nesta categoria. Tentativas de injetar esses objetos produzem um erro que o objeto não pode ser criado ou está incompleto. Por exemplo, você não pode usar um modelo como `app/code/Magento/Catalog/Model/Product.php` como injeção de dependência. Você precisa fornecer um id do produto ou explicitamente solicitar uma nova instancia nova daquele objeto, visto que você não pode especificar isso na assinatura do construtor, o Magento não pode injetar o objeto.

### Regras para uso da injeção de dependências
* Objetos injetáveis podem solicitar dependências nos seus construtores se estes objetos também sao injetáveis, mas tenha certeza que você não está inserindo dependências circulares.
* Se um objeto injetável necessita produzir novos objetos, ele precisa invocar um factory no seu construtor, factories não sao injetáveis.
* Se um objeto injetável precisa realizar ações em novos objetos, ele precisa receber aquele objeto como um argumento de método.
* Você pode criar novos objetos em serviços com o objeto factory ou você pode passá-los como parâmetros de método.
* Novos objetos não devem ter um parâmetro que referencia um objeto injetável e nem devem requisitar um no seu construtor
* Classes não devem solicitar o gerenciador de objetos elas mesmas ser passado como uma dependência no construtor. A única exceção a está regra sao factories customizadas com mais necessidades elaboradas que factories autogeradas.
O gerenciador de objetos pode ser usado em testes de integração para organizar o ambiente de testes.

Próximo tópico: [O injetor de dependências di.xml](https://github.com/thiagolima-bm/magento2doc/wiki/O-injetor-de-depend%C3%AAncias-di.xml)
 

Fonte:

[Magento DevDocs](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/depend-inj.html)
