No Magento, uma URL tem o seguinte formato: 
`<area front name>/<VendorName>/<ModuleName>/<controller name>/<action name>`
`<area front name>` indica que é uma URL do front que podem ser frontend ou adminhtml
De acordo com a regra de roteamento, um controller é selecionado para a URL. O arquivo responsável por essas regras é o `routes.xml`.

### Rotas
As configurações das rotas sao armazenadas em **routes.xml** de acordo com sua área de escopo.
Somente as rotas frontend e admhtml usam rotas. Normalmente, a configuração para uma rota tem o seguinte formato:

```xml
<config>
    <router id="%routerId%">
        <route id="%routeId%" frontName="%frontName%">
            <module name="%moduleName%" before="%moduleName%"/>
        </route>
    </router>
</config>

```

%routeId% precisa ter pelo menos três caracteres e consistem dos seguintes tipos de caracteres: A-Z, a-z, 0-9, _.
%frontName% precisa ter pelo menos três caracteres e consistem dos seguintes tipos de caracteres: A-Z, a-z, 0-9, _, -.

Para recuperar a configuração para uma rota para um especificado roteador, use o 
`Magento\App\Framework\Route\Config`


Para substituir uma action de um controle por um outro customizado, adicionar a classe do controle customizado antes da classe original.
O controle customizado e a action precisam compartilhar os mesmos nomes e métodos do original.
O sistema processa o controle customizado antes do original, enquanto a rota continua a mesma.
Se você precisa modificar uma rota e o design, redirecione a rota original para alguma outra: 

`$this->_forward('other/controller/action')`

Se você precisa remover uma action de um controle, redirecione-o para noroute.

`$this->_forward('noroute');`


### Processo de roteamento
O roteamento é processado da seguinte maneira:

- Modulos fornecem informações dos seus roteamentos através do parâmetro (`routerList`) do tipo de lista de roteamento (`Magento\Framework\App\RouterList`) no injetor de dependências (`di.xml`)
- O FrontController recebe os roteamentos ativos e checa se a requisição pode ser processada
- Se a requisição não pode ser processada por nenhum roteador, o roteador padrão é utilizado.
- Se a requisição pode ser processada por um roteador, o roteador encontra a rota que coincide o `frontName` e olha através dos módulos correspondentes. Se um módulo tem o controle e a action correspondente, o roteador instancia o controle.


O método `dispatch()` da classe `Magento\Framework\App\ActionInterface` processa a requisicao através das suas actions. E, também as seguintes classes participam do processo da requisição:

- A classe  `Magento\Framework\App\State` fornece o estado da aplicação, que é, modo atual, data de instalacao e etc.
- A classe  `Magento\Framework\App\Arealist` serve para configurar as áreas de aplicação através do arquivo di.xml
- A classe  `Magento\App\Area\FrontNameResolverInterface` resolve os nomes dinamicos da área front.


### Roteador padrão   
Se uma requisição não puder ser processada por nenhum roteador, o roteador padrão  `Magento\App\Framework\Router\DefaultRouter` lida com o processamento de tal requisição.

A classe `Magento\App\Router\NoRouteHandlerList` contem a lista de handlers.

