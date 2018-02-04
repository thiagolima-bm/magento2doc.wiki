O Magento é uma aplicação feita de módulos, temas e pacotes de idiomas. Este tópico lista os tipos de componentes como é a sua estrutura básica.

- Os **módulos** interagem com outras partes da aplicacao para alcancar uma particular funcao de negócio ou fornecer uma funcionalidade. Um módulo pode conter uma interface de usuário para exibir a informacao ou interagir com o usuário. Eles podem tambem conter interfaces de aplicacoes que outro módulo do Magento pode usar.
- Os **temas** fornecem um toque personalizado para cada instalacao do Magento mudando visualmente a frente da loja ou o painel adminsitrativo.
- Os **pacotes de idioma** ajudam na internacionalizacao fornecendo traduções para as palavras que aparem na frente da loja ou o painel adminsitrativo.

### Composer
O magento 2 utiliza o composer, um gerenciador de dependências PHP. O composer le o arquivo composer.json na raiz da instalação do Magento e faz o download das dependências de terceiros que estão listados no arquivo.

![Composer Magento 2](https://github.com/thiagolima-bm/magento2doc/blob/master/images/composer-magento.png)

O gerenciador de componentes usa o arquivo composer.json para fazer as seguintes ações:

- Atualizar, desinstalar, habilitar ou desabilitar uma extensão se o composer foi utilizado para a instalação da mesma. A extensão precisa ter um arquivo composer.json.
- Pode habilitar ou desabilitar uma extensão não instalada utilizando o composer (ex: código customizado), se ela tiver um arquivo composer.json

É recomendado que você inclua o arquivo composer.json na raiz do diretório dos seus componentes, mesmo que você não pretenda distribuí-la para outros lojistas que utilizam Magento. O magento utiliza o seu próprio arquivo composer, localizado em: /vendor/composer invés do composer instalado globalmente.

### Módulos
Nos módulos, o arquivo composer.json pode estar localizado em dois lugares:

- app/code/vendor-name/module-name/composer.json
- vendor/vendor-name/module-name/composer.json

**Nome**: vendor-name/package-name

**Tipo**: magento2-module

O arquivo `composer.json` para uma extensão declara as dependências externas que são necessárias para funcionar.

Exemplo do json do módulo de catálogo `vendor/magento/module-catalog/composer.json`

```json
{
    "name": "magento/module-catalog",
    "description": "N/A",
    "require": {
        "php": "7.0.2|7.0.4|~7.0.6|~7.1.0",
        "magento/module-store": "100.2.*",
        "magento/module-eav": "101.0.*",
        "magento/module-cms": "102.0.*",
        "magento/module-indexer": "100.2.*",
        "magento/module-customer": "101.0.*",
        "magento/module-theme": "100.2.*",
        "magento/module-checkout": "100.2.*",
        "magento/module-backend": "100.2.*",
        "magento/module-widget": "101.0.*",
        "magento/module-wishlist": "101.0.*",
        "magento/module-tax": "100.2.*",
        "magento/module-msrp": "100.2.*",
        "magento/module-catalog-inventory": "100.2.*",
        "magento/module-directory": "100.2.*",
        "magento/module-catalog-rule": "101.0.*",
        "magento/module-product-alert": "100.2.*",
        "magento/module-url-rewrite": "101.0.*",
        "magento/module-catalog-url-rewrite": "100.2.*",
        "magento/module-page-cache": "100.2.*",
        "magento/module-quote": "101.0.*",
        "magento/module-config": "101.0.*",
        "magento/module-media-storage": "100.2.*",
        "magento/framework": "101.0.*",
        "magento/module-ui": "101.0.*"
    },
    "suggest": {
        "magento/module-cookie": "100.2.*",
        "magento/module-sales": "101.0.*",
        "magento/module-catalog-sample-data": "Sample Data version:100.2.*"
    },
    "type": "magento2-module",
    "version": "102.0.2",
    "license": [
        "OSL-3.0",
        "AFL-3.0"
    ],
    "autoload": {
        "files": [
            "registration.php"
        ],
        "psr-4": {
            "Magento\\Catalog\\": ""
        }
    }
}

```

### Temas
Nos temas, o arquivo composer.json também pode estar localizado em dois lugares:

- app/design/frontend/vendor-name/theme-name/composer.json
- app/design/adminhtml/vendor-name/theme-name/composer.json

**Nome**: vendor-name/package-name

**Tipo**: magento2-theme

O arquivo `composer.json` para um tema contém as dependências do tema pai que são necessárias serem herdadas.
Exemplo do json do tema luma `vendor/magento/theme-frontend-luma/composer.json`
```
{
    "name": "magento/theme-frontend-luma",
    "description": "N/A",
    "require": {
        "php": "7.0.2|7.0.4|~7.0.6|~7.1.0",
        "magento/theme-frontend-blank": "100.2.*",
        "magento/framework": "101.0.*"
    },
    "type": "magento2-theme",
    "version": "100.2.2",
    "license": [
        "OSL-3.0",
        "AFL-3.0"
    ],
    "autoload": {
        "files": [
            "registration.php"
        ]
    }
}

```

### Idioma
Já nos pacotes de idioma, o arquivo está localizado em:

- app/i18n/vendor-name/language-code/composer.json

**Nome**: vendor-name/package-name

**Tipo**: magento2-language

Para pacotes de tradução, você precisa usar o código ISO correto para a língua no arquivo `composer.json`

Exemplo do json do tema luma `vendor/magento/theme-frontend-luma/composer.json`

```
{
    "name": "magento/theme-frontend-luma",
    "description": "N/A",
    "require": {
        "php": "7.0.2|7.0.4|~7.0.6|~7.1.0",
        "magento/theme-frontend-blank": "100.2.*",
        "magento/framework": "101.0.*"
    },
    "type": "magento2-theme",
    "version": "100.2.2",
    "license": [
        "OSL-3.0",
        "AFL-3.0"
    ],
    "autoload": {
        "files": [
            "registration.php"
        ]
    }
}
```

### Tipos de pacote
**magento2-module** para módulos

**magento2-theme** para temas

**magento2-language** para pacote de traduções

**magento2-component** para extensões em geral que não se enquadram em nenhum dos outros tipos.

### Convencao de nomenclatura
Desde que o namespace de um pacote do composer é global em um repositório, ex packagist.org, use o seguinte formato quando for nomear seu pacote:

**vendor-name/package-name**

Usando a convenção de nomenclatura ajuda a distinguir pacotes de diferentes fornecedores com um baixo risco de sobreposição.

vendor-name: Todas as letras no vendor name precisam estar em caixa baixa. Por exemplo, o formato do vendor name para extensoes disponibilizadas pelo Magento é `magento`.

### package-name
Todas as letras no _package-name_ precisam estar em caixa baixa.

Se o nome contém mais que uma palavra, a recomendação do Composer é serpará-las com traços. Ex: `module-catalog-inventory`

A convensão para os nomes de pacotes do Magento é a seguinte:

magento/<type-prefix>-<suffix>[-<suffix>]...

Onde:
type-prefix é um dos tipos de extensões do Magento:

module- para módulos
theme- para temas
language- para traduções
product- para metapackages como Magento Open Source ou Magento Commerce
o sufixo é um identificador único para extensões deste tipo.


### Versionamento

Todos os componentes têm os seguintes tipos de versões:

Versão de marketing, que é a versão em que os lojistas vem no admin do Magento. Sua versão inicial pode ser 1.0.0 ou 2.0.0 por exemplo. Você pode definir sua própria política de versionamento quando iniciar uma versão.
Versão do composer, a versão de cada módulo, tema, traduções, componentes de terceiros e dependências.
Usando o código do Magento como referência, a versão de marketing 2.0.0 do Magento CE inclui versões de componentes 100.0.1, 100.0.2, etc. Esses tipos de versionamento evitam confusões entre versões de marketing e versões dos componentes.

Fontes:

[Magento DevDocs](
http://devdocs.magento.com/guides/v2.1/extension-dev-guide/build/composer-integration.html)
