O padrão de injeção do construtor no Magento permite que você gerencie de forma flexível suas dependências de classe. No entanto, a injeção do construtor também significa que uma reação em cadeia da instanciação do objeto geralmente é o resultado quando você cria um objeto. (O objeto original possui dependências que possuem dependências e esses objetos têm dependências, e assim por diante).

Se o construtor de uma classe é particularmente intensivo em recursos, isso pode levar a um impacto de desempenho desnecessário quando outra classe depende disso, se o objeto caro não acabar sendo necessário durante uma solicitação específica. (Você pode exibir um gráfico de dependência de tais objetos, permitindo o perfil.)

Como exemplo, considere as seguintes duas classes:

```php
class SlowLoading
{
    public function __construct()
    {
        // ... Do something resource intensive
    }

    public function getValue()
    {
        return 'SlowLoading value';
    }
}

class FastLoading
{
    protected $slowLoading;

    public function __construct(
        SlowLoading $slowLoading
    ){
        $this->slowLoading = slowLoading;
    }

    public function getFastValue()
    {
        return 'FastLoading value';
    }

    public function getSlowValue()
    {
        return $this->slowLoading->getValue();
    }
}
```

Suponha que a classe `SlowLoading` tenha um impacto de desempenho não trivial quando instanciado (talvez devido a uma consulta de banco de dados complexa ou a uma chamada a uma API da Web de terceiros). Devido à injeção de dependência no construtor do `FastLoading`, esse impacto é incorrido se o `FastLoading` for instanciado. Note, no entanto, que a instância do `SlowLoading` é usada apenas no método `getSlowValue`, o que significa que o custo do recurso é desnecessário se esse método nunca for chamado no objeto `FastLoading`.


### Proxies são códigos gerados automaticamente

Magento tem uma solução para esta situação: proxies. Proxies estendem outras classes para se tornar versões preguiçosas delas. Ou seja, uma instância real da classe que um proxy se estende, é criado somente depois que um dos métodos da classe é realmente chamado. Um proxy implementa a mesma interface que a classe original e, portanto, pode ser usado como uma dependência em qualquer lugar que a classe original possa. Ao contrário de seu pai, um proxy tem apenas uma dependência: o gerenciador de objetos.

Proxies são código gerado e, portanto, não precisa ser escrito manualmente. (Consulte a geração de código para obter mais informações.) Basta referenciar uma classe no formulário `Original\Class\Name\Proxy` e a classe é gerada se ela não existir.

Usando o exemplo anterior, um proxy pode ser passado para os argumentos do construtor em vez da classe original, usando a configuração DI da seguinte maneira:

```xml
<type name="FastLoading">
    <arguments>
        <argument name="slowLoading" xsi:type="object">SlowLoading\Proxy</argument>
    </arguments>
</type>
```

Com o proxy usado no lugar do `SlowLoading`, a classe `SlowLoading` não será instanciada e, portanto, as operações do construtor de recursos intensivos não realizadas - até o objeto SlowLoading ser usado (ou seja, se o método getSlowValue for chamado).

Como a configuração DI é usada para injetar um proxy, os proxies podem ser descartados para substituir suas classes correspondentes - ou substituições de proxy removidas - sem tocar no código do aplicativo.

Como um exemplo prático de um proxy, você pode ver a classe `StoreManager` e, em seguida, ver a classe de proxy gerada `StoreManager`.


Fonte:


![Magento](http://devdocs.magento.com/i/m-logo.svg) ![](http://devdocs.magento.com/i/devdocs-logo.svg) 
<br>[Proxies](http://devdocs.magento.com/guides/v2.2/extension-dev-guide/proxies.html)