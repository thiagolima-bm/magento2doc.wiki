### O que é uma interface pública?

Uma interface pública é um conjunto de códigos que os desenvolvedores podem chamar, implementar ou criar como um plug-in. O Magento garante que esse código não será alterado em lançamentos subsequentes sem uma alteração de versão importante.

As interfaces públicas para um módulo são marcadas com a anotação `@api`.


### O que é uma API?
Uma interface de programação de aplicativos (API) é um conjunto de interfaces e suas implementações que um módulo fornece a outros módulos.

### Tipos de API
Os seguintes itens são considerados tipos de APIs:

Estrutura do diretório
- Estrutura de arquivos de configuração
- Eventos
- API do cliente
- Provider API (SPI)

A estrutura do diretório e a estrutura do arquivo de configuração são tipos de APIs porque os desenvolvedores de extensão os usam. Os desenvolvedores escrevem configurações e colocam seus arquivos estáticos em pastas especificadas; então, se a estrutura do arquivo de configuração ou a estrutura do diretório mudarem nas versões subseqüentes, os módulos e as extensões podem quebrar.
