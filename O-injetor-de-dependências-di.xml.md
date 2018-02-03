Neste tópico, abordaremos um tema muito importe, o injetor de dependências. O arquivo di.xml configura quais dependências serão injetadas pelo gerenciador de objetos (object manager em inglês). Cada módulo pode ter um injetor de dependencias global e em áreas específicas (front ou backend). O Magento carrega a configuração na seguinte ordem:

- Inicial: app/etc/di.xml)
- Global: /etc/di.xml)
- Local: /etc//di.xml
Exemplo:

http://blog.meumagento.com.br/sobre-o-arquivo-di-xml-o-injetor-de-dependencias/