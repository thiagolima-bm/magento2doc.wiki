### Visão geral da geração de código
O aplicativo Magento gera código para criar classes inexistentes. Por exemplo, veja o `Magento\Customer\Model\Resource\AddressRepository` construtor. Um trecho segue:

```php
...
    public function __construct(
        \Magento\Customer\Model\AddressFactory $addressFactory,
...
```

O primeiro parâmetro do construtor tem um tipo de  `Magento\Customer\Model\AddressFactory`. No entanto, esta classe não existe no `Magento\Customer\Model` na base de código Magento 2. O aplicativo Magento gera essa classe porque seu nome usa uma convenção reconhecida (neste caso, porque o nome termina com o Factory).

Ao contrário de alguns outros idiomas ou bibliotecas, você pode observar o código gerado no sistema de arquivos para ver o que realmente acontece e ainda depurar o código.

### Quando o código é gerado?
Desde que o aplicativo Magento não esteja configurado para o modo de produção, o código é gerado quando o aplicativo Magento não consegue encontrar uma classe ao executar o código.

Em particular,

- Uma classe Factory cria instâncias de um tipo. Consulte Instanciar objetos com fábricas para obter mais informações. As fábricas são direcionadas diretamente no código do aplicativo.

- Você pode designar um Proxy para ser gerado para um tipo para garantir que o tipo não seja instanciado até que seja necessário. Consulte Proxies para obter mais informações. Proxies são direcionados diretamente na configuração DI.

- As classes Interceptor são geradas automaticamente para facilitar o sistema de plugin da Magento. Uma classe de interceptor estende um tipo e é retornada pelo Gerenciador de Objetos para permitir que várias classes de plugin injetem lógica em diferentes métodos. Os interceptores trabalham nos bastidores e não são direcionados diretamente no código do aplicativo.

Você também pode usar o compilador de código para gerar código a qualquer momento. No Magento 2, "compilar" seu aplicativo significa executar a geração de código para qualquer classe elegível encontrada pelo scanner de configuração/código, além de realizar várias otimizações de injeção de dependência diferentes.

### Por que você deve regenerar o código?
Suponha que uma classe Cliente ou Proxy para uma classe Cliente seja gerada e a classe Cliente tenha novos métodos adicionados a ela. Como um Cliente ou Proxy existe no sistema de arquivos, ele não é regenerado. No entanto, a implementação do Cliente ou do Proxy está incompleta agora porque não possui os novos métodos. Nesse caso, você deve regenerar a classe Cliente ou Proxy.

Se a própria implementação do gerador de código for alterada, você deve regenerar todas as classes. Isso é raro, no entanto.

### Vantagens de gerar código
A geração de código é necessária no Magento 2. O código gerador garante o seguinte:

- O código está correto. Você não precisa se preocupar que o código gerado esteja delegando no método errado ou esquecendo um ponto-e-vírgula, e você não precisa escrever testes para o código gerado.
- A geração de código escreve o código do boilerplate para permitir que você escreva um código mais desafiador e interessante.
- Implementação consistente.

Todas as fábricas geradas funcionam da mesma maneira. Depois de saber como funciona uma fábrica, você sabe como eles funcionam.
