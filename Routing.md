No sistema Magento, um URL possui o seguinte formato:

`<area front name>/<VendorName>/<ModuleName>/<controller name>/<action name>`

`<area front name>` indica que está na "frente" da URL. (O nome da área é usado internamente para se referir à área em arquivos de configuração. O Magento fornece áreas como `frontend` para a loja e `adminhtml` para a área de administração.)

Para atribuir um URL a um controlador e ação correspondente, use a classe do roteador.

O roteador possui um algoritmo para encontrar um controlador correspondente, determinado por solicitação.

Então, de acordo com uma regra de rota, o controlador é atribuído ao URL. Use o arquivo `route.xml` para revisar ou alterar as regras da rota.

### Roteadores

A informação dos roteadores para os módulos é descrita no parâmetro `routerList` do tipo `Magento\Framework\App\RouterList` em seu `di.xml`.

Cada área possui seu próprio conjunto de roteadores. O modelo `Magento\Framework\App\RouterList` é injetado no `FrontController`.

Talvez seja necessário personalizar os roteadores para alterar a lógica padrão de processamento das solicitações ou os roteadores Magento nativos (como roteador CMS, roteador padrão, etc.). No entanto, você não deve personalizar os roteadores que são usados nos módulos principais do Magento.


### Rotas

As configurações das rotas são armazenadas em `routes.xml` na área de escopos.

Somente os roteiros padrão e backend usam rotas. Normalmente, a configuração para uma rota está no seguinte formato:

```xml
<config>
    <router id="%routerId%">
        <route id="%routeId%" frontName="%frontName%">
            <module name="%moduleName%" before="%moduleName%"/>
        </route>
    </router>
</config>
```

> % routeId% deve ter pelo menos três caracteres de comprimento e pode consistir nos seguintes caracteres: A-Z, a-z, 0-9, _. <br>% frontName% deve ter pelo menos três caracteres de comprimento e pode consistir nos seguintes caracteres: A-Z, a-z, 0-9, _, -.

Para recuperar a configuração para rota para uma área pelo roteador especificado, use o `Magento\App\Framework\Route\Config`.

Para substituir a ação do controlador em uma rota personalizada, adicione a classe de controle personalizada antes do controlador original.

O controlador personalizado e a ação devem compartilhar os mesmos nomes com os originais.

O sistema processa o controlador personalizado antes do original, enquanto uma rota continua a ser a mesma.

Se você deve redefinir uma rota e design, encaminhe o processo de solicitação para outra rota:

```php
$this->_forward('other/controller/action')
```

Para remover a ação do controlador, encaminhe para noroute, por exemplo, em `app/code/Company/SomeExtension/Controller/Account/Create.php`:

```php
namespace Company\SomeExtension\Controller\Account;

class Create extends \Magento\Framework\App\Action\Action
{
    public function execute()
    {
        $this->_forward('noroute');
    }
}
```

### Processamento do roteamento

O roteamento é processado da seguinte maneira:

- Os módulos fornecem informações sobre seus roteadores através do parâmetro routerList do tipo `Magento\Framework\App\RouterList` em `di.xml`.
- O FrontController obtém roteadores ativos e verifica se um pedido pode ser processado.
- Se uma solicitação não puder ser processada por qualquer roteador, o roteador padrão é usado.
- Se uma solicitação pode ser processada por um roteador, o roteador encontra uma rota com o correspondente frontName e examina os módulos correspondentes. Se um módulo tiver nomes correspondentes de controlador e ação, um roteador instancia esse controlador.

O método `dispatch()` da classe `Magento\Framework\App\Action\Action` solicita uma instância e retorna sua resposta.

Para esta classe, o `Magento\Framework\App\ActionInterface` processa os pedidos através de suas ações. Além disso, as seguintes classes participam no processamento dos pedidos:

- A classe `Magento\Framework\App\State` fornece informações sobre o estado do aplicativo, ou seja, modo atual, data de instalação e assim por diante.
- A classe `Magento\Framework\App\Arealist` serve para configurar as áreas de aplicação através do arquivo `di.xml`
- A classe `Magento\App\Area\FrontNameResolverInterface` resolve os nomes de frente da área dinâmica

### Roteador padrão
Se um pedido não puder ser processado por qualquer roteador, o roteador padrão `Magento\Framework\App\Router\DefaultRouter` lista os manipuladores para processar essa solicitação. A classe `Magento\App\Router\NoRouteHandlerList` contém a lista de manipuladores.

Fonte:

![Magento](http://devdocs.magento.com/i/m-logo.svg) ![](http://devdocs.magento.com/i/magento-logo.svg) ![](http://devdocs.magento.com/i/devdocs-logo.svg) 

[Routing](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/routing.html)