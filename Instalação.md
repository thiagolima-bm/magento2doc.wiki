Você pode instalar o Magento 2 de três formas: fazendo o download no site, utilizando o composer ou clonando o repositório do Github. Este último método, é indicado apenas para quem quer ser contribuidor.

A lista de pre requisitos para instalar o magento você pode ver aqui no site do magento http://devdocs.magento.com/guides/v2.1/install-gde/system-requirements-tech.html

* Download

    1. Faça o download da versão mais atualizada em: https://magento.com/tech-resources/download
    2. Extraia os arquivos na raiz do seu diretório web
    3. Instale o magento utilizado o passo a passo ou utilize a linha de comando ou faça o upgrade da aplicação e dos componentes utilizando o composer e a linha de comando

* Composer

    1. `composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition .`
    2. `cd project-community-edition`
    3. `php bin/magento setup:install --base-url=http://urldasualoja.com.br/ \
--db-host=localhost --db-name=magentodb --db-user=magentouser --db-password=magentopass@  \
--admin-firstname=Magento --admin-lastname=User --admin-email=nome@host.com.br \
--admin-user=admin --admin-password=algumpassordlegal --language=pt_BR \
--currency=BRL --timezone=America/Sao_Paulo --use-rewrites=1` 
   
* Github*

    1. Clone o Magento 2 no repositório do github
    2. Utilize o composer para atualizar as dependências de pacotes
    3. Instale o magento utilizado o passo a passo ou utilize a linha de comando
    4. Faça o upgrade da aplicação e dos componentes utilizando o composer e a linha de comando

***Este modo é sugestivamente utilizado para quem quer ser contribuidor. Caso não seja o seu perfil, você pode ignorar este método.**

Para obter os pacotes do Magento Open Source ou Magento Commerce, você precisa acessar o repositório repo.magento.com, onde os pacotes do composer estao guardados. Para se autenticar você precisa obter uma chave de acesso.

* Caso seu composer não tenha a o repositório do magento, você pode adicioná-lo manualmente:
`composer config repositories.magento composer https://repo.magento.com/packages.json`
Passos para obter suas chaves de acesso: