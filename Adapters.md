### Visão geral
As classes de adaptador seguem o padrão do adaptador e envolvem as classes de bibliotecas de terceiros. Essas classes permitem que você use a funcionalidade de bibliotecas de terceiros em seu código, convertendo as interfaces de classe de terceiros em uma interface que é esperada pelo seu código nativo.

### Quando usar
Você sempre deve usar classes de adaptador ao invés de diretamente usando classes de bibliotecas de terceiros. Isso reduz o impacto de mudança em seu código quando a API muda em uma biblioteca de terceiros.

Recomendamos o uso de classes de adaptador para [injeção de dependência](https://github.com/thiagolima-bm/magento2doc/wiki/Inje%C3%A7%C3%A3o-de-dependencias) para obter acesso à funcionalidade fornecida por classes de terceiros.

### Como escrever
Uma abordagem comum no desenvolvimento de um adaptador é criar uma interface denominada `AdapterInterface` para descrever a funcionalidade que a classe de terceiros fornece. Esta classe normalmente é encontrada em um diretório chamado `Adapter`. As classes que implementam esta interface de adaptador usam a classe de terceiros diretamente para fornecer funcionalidades indiretas.

Esta abordagem permite atualizar ou substituir diferentes implementações fornecidas por outras classes de terceiros sem a necessidade de atualizar o código que usa seu adaptador.

### Exemplos de adaptadores em Magento

**`Magento/Framework/Code/Minifier`**

A funcionalidade minifier fornecida pela biblioteca `Magento/Framework/Code` envolve o uso de bibliotecas de terceiros para a compactação de código.

A `AdapterInterface`: para esta classe contém uma função `minify($content)` que define a classe de implementação CSSmin e JShrink.

As bibliotecas jshrink (tedivm/jshrink) e cssmin(tubalmartin/cssmin) registradas no arquivo `composer.json` fornecem as funcionalidades para as classes de implementação.

**`Magento/Framework/Image`**

A biblioteca `Magento/Framework/Image` usa adaptadores para acessar a funcionalidade fornecida pelas bibliotecas de terceiros GD (php-gd2) e ImageMagick (php-imagick).

A classe `AdapterInterface` define a funcionalidade disponível e as classes do adaptador `Gd2` e `ImageMagick` fornecem a implementação concreta usando as bibliotecas de terceiros.

### Exemplos de código
O código abaixo descreve uma interface para um adaptador que analisa o markdown.

```php
/**
 * Interface for markdown library adapters
 */
namespace MyCompany\MyModule\Markdown\Parser\Adapter;

interface AdapterInterface
{
    /**
     * Converts markdown text into another format
     *
     * @param string $text
     * @return string
     */
    public function parse($text);
}
```

O código abaixo é uma classe de implementação do `AdapterInterface` que usa a biblioteca `php-markdown` para converter markdown em HTML.

```php
namespace MyCompany\MyModule\Markdown\Parser\Adapter\PhpMarkdown;

use \Michelf\Markdown;
use MyCompany\MyModule\Markdown\Parser\Adapter\AdapterInterface;

/**
 * Adapter for php-markdown library
 */
class PhpMarkdown implements AdapterInterface
{
    /**
     * Convert markdown into HTML
     *
     * @param string $text
     * @return string
     */
    public function parse($text)
    {
        return Markdown::defaultTransform($text);
    }
}

Para configurar o `ObjectManager` para usar a implementação do PhpMarkdown quando a classe AdapterInterface for solicitada como uma dependência, adicione o seguinte código no seu arquivo `di.xml`.

```xml
<preference for="MyCompany\MyModule\Markdown\Parser\Adapter\AdapterInterface" type="MyCompany\MyModule\Markdown\Parser\Adapter\PhpMarkdown\PhpMarkdown" />
```

O código abaixo é uma classe de implementação alternativa do `AdapterInterface` que usa a biblioteca `Ciconia` para analisar markdown em HTML. Este código difere das implementações anteriores em que uma instância da classe `Ciconia` é uma dependência do construtor.

```php
namespace MyCompany\MyModule\Markdown\Parser\Adapter\Ciconia;
use Ciconia\Ciconia;
use MyCompany\MyModule\Markdown\Parser\Adapter\AdapterInterface;

/**
 * Adapter for the Ciconia library
 */
class CiconiaParser implements AdapterInterface
{
    /**
     * @var Ciconia
     */
     protected $parser;

    /**
     * @param Ciconia
     */
    public function __construct(Ciconia $parser)
    {
        $this->parser = $parser;
    }

    /**
     * Convert markdown into HTML
     *
     * @param string $text
     * @return string
     */
    public function parse($text)
    {
        return $this->parser->render($text);
    }
}
```

As seguintes entradas de injeção de dependência pertencem ao arquivo `di.xml`. Eles descrevem para o `ObjectManager` como criar adaptadores e as classes de terceiros.

```xml
<virtualType name="defaultCiconia" type="Ciconia\Ciconia" shared="false">
   <arguments>
       <argument name="renderer" xsi:type="null"/>
   </arguments>
</virtualType>
<type name="MyCompany\MyModule\Markdown\Parser\Adapter\Ciconia\CiconiaParser">
   <arguments>
       <argument name="parser" xsi:type="object">defaultCiconia</argument>
   </arguments>
</type>
```


Fonte:

![Magento](http://devdocs.magento.com/i/m-logo.svg) ![](http://devdocs.magento.com/i/magento-logo.svg) ![](http://devdocs.magento.com/i/devdocs-logo.svg) 

[Adpters](http://devdocs.magento.com/guides/v2.0/extension-dev-guide/adapters.html)