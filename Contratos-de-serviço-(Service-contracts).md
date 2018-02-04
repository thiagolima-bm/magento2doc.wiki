Magento é um sistema modula que permite que desenvolvedores terceiros customizem e reescrevam partes do core do framework. Esta flexibilidade, porém, vem com um preço.

A logica de negócio tende a vazar através das camadas do sistema Magento, que se manifesta como código duplicado e inconsistente.

Lojistas podem ficar relutantes a fazer upgrade do magento por causa de extensões customizadas compradas talvez não serem compatíveis com as versões mais atualizadas do Magento. Também, desenvolvedores podem achar difícil rastrear e reportar as dependências que estas estensões possuem com outras extensões.

Para direcionar esses problemas, o Magento introduz os **contratos de serviço**

### O que é um contrato de serviço?
Um contrato de serviço é um conjunto de interfaces PHP que são definidas para um módulo. Um contrato de serviço inclui interface de dados, que preserva a integridade, e interfaces de serviço que escondem os detalhes da lógica de negócio dos requisitores do serviço como controles, web services e outros módulos.

Se os desenvolvedores definirem as interfaces de dados e de serviços de acordo com um conjunto de padrões de desenho, o resultado é bem definido, uma API permanente que outros módulos e extensões de terceiros podem implementar através de modelos e recursos de modelo do Magento.

![Contrato de serviço](https://github.com/thiagolima-bm/magento2doc/blob/master/images/contrato-servico.jpg)

### Benefícios dos contratos de serviço
Os contratos de serviço intensificam a modularidade do Magento. 
Eles permitem que o Magento e desenvolvedores terceiros reportem as dependencias de sistema através dos arquivos  `composer.json` e, conseguentemente, garantem a compatibilidade entre as versões do Magento. Esta compatibilidade assegura que os Lojistas podem facilmente atualizar o Magento.

Estes contratos asseguram uma API permanente e bem definida que outros módulos e extensões de terceiros podem implementar. Estes contratos também tornam mais fácil configurar serviços como as APIs web.

Entidades de dados são um benefício a parte dos contratos de serviço. As tabelas das base de dados que normalmente suportam estas entidades podem ser complicadas. Por exemplo, alguns atributos podem estar gravados em uma tabela EAV, entao um conjunto de tabelas MySQL podem definir uma única entidade de dados. Entidade de dados com um contrato de serviço revelam um modelo de dados mais simples que o modelo de dados implicito em um esquema de dados relacional. Eventualmente vocÊ estará apto a usar diferente tecnologias de armazenamento para diferentes coleções de dados. Por exemplo, você poderia usar um banco de dados NoSQL para substituir as tabelas de produtos.

### Usando a tag @api
A compatibilidade de versões pode ser indicada pelo uso da tag `@api`. Para mais informações, veja em [Compatibilidade de versões(Backward compatibility)](https://github.com/thiagolima-bm/magento2doc/wiki/Compatibilidade-de-vers%C3%B5es-(Backward-compatibility)).

