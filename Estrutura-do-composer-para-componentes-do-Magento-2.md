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

Nos módulos, o arquivo composer.json pode estar localizado em dois lugares:

