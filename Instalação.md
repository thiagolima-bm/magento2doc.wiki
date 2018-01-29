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

    Vá ao Magento Marketplace.
    Clique em Sing in e efetue o login com suas credenciais, se você não tem, crie uma conta.
    Depois de logar, clique em My access Keys como na figura abaixo:

    Get your secure access keys on Magento Marketplace
    Source: http://devdocs.magento.com/guides/v2.0/install-gde/prereq/connect-auth.html
    Se você já tem as chaves, utilize a chave publica como nome de usuário e a chave privada como senha.
    Para criar um novo par de de chaves, clique em Create a New Access Key.Souce: http://devdocs.magento.com/guides/v2.0/install-gde/prereq/connect-auth.html
    Quando solicitado, adicione uma descrição para identificar o par de chaves.
    Clique em Generate New. Utilize a chave publica como nome de usuário e a chave privada como senha.

Configurando o ambiente

Uma das melhores vantagem do magento 2 é poder utilizar a linha de comando para executar tarefas (este tema será abordaremos mais a frente), nesta série sobre Magento 2, a linha de comando será usada exaustivamente, então é bom começar a se habituar com ela 🙂

Para instalar o magento 2, na raiz do projeto, basta executar o seguinte comando:
$ php bin/magento setup:install --base-url=http://my-project.dev/ \--db-host=localhost --db-name=mydbname --db-user=mydbuser --db-password=mypassword  \--admin-firstname=Magento --admin-lastname=User --admin-email=user@example.com \--admin-user=admin --admin-password=adminpassword --language=en_US \--currency=EUR --timezone=Europe/Madrid --use-rewrites=1
1
	
$ php bin/magento setup:install --base-url=http://my-project.dev/ \--db-host=localhost --db-name=mydbname --db-user=mydbuser --db-password=mypassword  \--admin-firstname=Magento --admin-lastname=User --admin-email=user@example.com \--admin-user=admin --admin-password=adminpassword --language=en_US \--currency=EUR --timezone=Europe/Madrid --use-rewrites=1

Não esqueça de trocar os valores para os quais você deseja utilizar ex:
–base-url=http://my-project.dev, onde http://my-project.dev deve ser o a url do seu projeto.


`cd <diretório de instação do Magento>`

`find var vendor pub/static pub/media app/etc -type f -exec chmod u+w {} \;`

`find var vendor pub/static pub/media app/etc -type d -exec chmod u+w {} \;`

`chmod u+x bin/magento`

	
<span style="font-weight: 400;">cd <diretório de instação do Magento></span>
<span style="font-weight: 400;">find var vendor pub/static pub/media app/etc -type f -exec chmod u+w {} \;</span>
<span style="font-weight: 400;">find var vendor pub/static pub/media app/etc -type d -exec chmod u+w {} \;</span>
<span style="font-weight: 400;">chmod u+x bin/magento</span>

Instalando os dados de exemplo (sample data)

Para instalar os dados de exemplo usando a linha de comando, digite o seguinte comando. Caso algum erro seja exibido, cheque as permissões do usuário.
php <diretório de instação do Magento>/bin/magento sampledata:deploy
1
	
php <diretório de instação do Magento>/bin/magento sampledata:deploy

Se você estiver instalando os dados de exemplo depois de instalar o Magento, você precisará executar o seguinte comando para atualizar a base de dados:
php <diretório de instação do Magento>/bin/magento setup:upgrade
1
	
php <diretório de instação do Magento>/bin/magento setup:upgrade

Instalando o composer

Caso você ainda não tenha tido contato com o composer, vá ao diretório onde deseja instalar o magento e digite:
<span style="font-weight: 400;">cd <diretório de instação do Magento>
curl -sS https://getcomposer.org/installer | php mv composer.phar /usr/local/bin/composer</span>
1
2
	
<span style="font-weight: 400;">cd <diretório de instação do Magento>
curl -sS https://getcomposer.org/installer | php mv composer.phar /usr/local/bin/composer</span>

Para informacoes adicionais, veja a documentação em https://getcomposer.org/download/

