### Visão geral
Grandes aplicativos, como o aplicativo Magento, usam um gerenciador de objetos para evitar o código de referência ao compor objetos durante a instanciação.

No framework Magento, a implementação do `ObjectManagerInterface` cumpre os deveres de um gerenciador de objetos.

> O Magento proíbe o uso direto do `ObjectManager` em seu código porque esconde as dependências reais de uma classe. Veja as regras de uso.

### Responsabilidades
O gerenciador de objetos possui as seguintes responsabilidades:

- Criação de objetos em fábricas e proxies.
- Implementando o padrão singleton retornando a mesma instância compartilhada de uma classe quando solicitado.
- Gerenciamento de dependência instanciando a classe preferida quando um construtor solicita sua interface.
- Parâmetros de instanciação automática em construtores de classe.

### Configuração
O arquivo `di.xml` configura o gerenciador de objetos e diz como gerenciar a injeção de dependência.

Este arquivo especifica a classe de implementação preferida que o gerenciador de objetos gera para a interface declarada em um construtor de classe.

O arquivo também especifica se o gerenciador de objetos deve criar um objeto para cada solicitação ou tratar o objeto como um singleton.

### Regras de uso
O framework Magento usa o `ObjectManager` para gerar e injetar as classes declaradas em seu construtor. As classes não devem solicitar o `ObjectManager` propriamente dito como uma dependência do construtor.

Você não chama o gerenciador de objetos diretamente porque a estrutura lida com isso automaticamente. O uso direto da função de criação evita a validação de tipo e o tipo de insinuação que uma classe de fábrica fornece.

A criação de objetos também é uma responsabilidade separada que deve ser movida para uma classe dedicada, como uma fábrica ou proxy. Na maioria dos casos, o framework gera essas classes automaticamente durante a compilação do código.

> Você pode notar na base de código Magento 2 que algumas classes básicas ainda chamam o ObjectManager diretamente. <br> Este código precisa ser portado ou existir para fins de compatibilidade com versões anteriores. <br> Não são endossos tácitos de usar o ObjectManager diretamente.

### Exceções
Você pode depender e usar a classe `ObjectManager` nos seguintes cenários:

- Você pode usar o gerenciador de objetos em métodos mágicos estáticos como `__wakeup()`, `__sleep()`, etc.
  - Um exemplo pode ser encontrado no método `__wakeup()` na classe `Magento/Eav/Model/Entity/Attribute/AbstractAttribute`.
- Você pode usar o ObjectManager para manter a compatibilidade com versões anteriores para um construtor.
- Em um escopo global, como nos jogos de testes de integração, você pode usar o gerenciador de objetos.
- O gerenciador de objetos pode ser uma dependência nas classes usadas para a criação de objetos, e. fábricas ou proxies.


Fonte:

[Magento DevDocs](http://devdocs.magento.com/guides/v2.2/extension-dev-guide/object-manager.html)