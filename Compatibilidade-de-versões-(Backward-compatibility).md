# (em edição)
Clientes da plataforma Magento precisam de notificações sobre mudanças significativas para as suas extensões instaladas e customizações quando eles atualizam a instalação do Magento.

Para alcançar isto, todos os módulos de terceiros precisam seguir as seguintes regras:

1. Você precisa especificar a dependência em todas os módulos listados na seção 'require' do arquivo `composer.json` do seu módulo

2. Não especifique a dependencia em pacotes meta (ex 'product-community-edition').

3. Especifique um número de versão MAIOR e/ou MENOR se você usar qualquer uma dos pontos de customizações

4. Especifique um número de versão MAIOR, MENOR e PATCH se você chamar ou customizar um código privado da extensão.

### Interfaces de provedor de serviços
Uma interface PHP no Magento pode ser usada de várias formas pelo core e por desenvolvedores.

Como uma API, uma interface é chamada pelo código PHP.

Como uma Interfaces de provedor de serviços (SPI em inglês). Uma interface pode ser implementada, permitindo ao código oferecer funcionalidade para a plataforma.

Como ambos, por exemplo, um contrato de serviço, nós esperamos todas as chamadas para um módulo serem feitas através da Interface (API), mas nós também suportamos para terceiros para prover implementações alternativas (SPI). APIs e SPIs não são mutualmente exclusivas. Além do mais, nós não as distinguimos separadamente. SPIs sao anotadas da mesma forma que as APIs. Entretanto, as regras de dependencia são diferentes:

- Se um módulo usa (chama) uma API, ele deveria depender na MAIOR versão e o sistema fornece a compatibilidade de versão no escopo da maior versão atual.

**exemplo de dependência de API**

```
{
    ...
    "require": {
        "magento/customer": "~2.0",
    },
    ...
}
```

- Se um módulo implementa um API/SPI, ele deveria ser dependente na MAIOR+MENOR versão, e o sistema fornece a compatibilidade de versão no escopo da menor versão atual. 
**exemplo de dependência SPI**


```
{
    ...
    "require": {
        "magento/customer": "~2.0.0",
    },
    ...
}
```

### Determinando a dependência do módulo
A seguinte tabela lista os casos comuns para pontos de customização/API e dependência de versão para cada caso de uso. Use esta tabela para setar a apropriada dependência de versão em um módulo basedo em como você usa seus pontos de customizações/API.



| API/Customization Point             | Third-party Use Case                        | Version Dependency  |
| ----------------------------------- |:-------------------------------------------:| -------------------:|
| **PHP Interface** (marked with @api)| Inject in a constructor and/or call methods | MAJOR               | 
|                                     | Implement the interface	                    | MINOR               |
| 	                              | Re-define the interface preference in di.xml| MINOR               | 
|                                     | Add a plugin to the interface               | MAJOR               | 
| **PHP Class** (marked with @api)    | Inject in a constructor	                    | MAJOR               |
|                                     | Extend from an abstract class	            | MAJOR               |
|                                     | Add a plugin to the class	            | MAJOR               |
| 	                              | Configure class preference in di.xml	    | MAJOR               |
| 	                              | Configure constructor argument in di.xml	| MAJOR | 
| **JavaScript Interface** (marked with @api) | Inject in a constructor and/or call methods	| MAJOR |
| 	                              | Implement the interface	| MINOR |
| **Javascript class** (marked with @api)|	Inject in a constructor	| MAJOR | 
|                                     | Extend from a class    | MINOR |
|                                     | Override a method	| MINOR |
| 	                              | Subscribe to an event	| MINOR |
| **Virtual Type**                    |	Configure a virtual type in the di.xml file as a class dependency | MAJOR|
| **URL Paths**                       | Link to from custom pages	| MAJOR
| **Console commands and their arguments** |	Called in custom shell scripts	| MAJOR
| **Less variables and mixins**	| Use in LESS declarations	| MAJOR |
| **Message queue topics and data types**	| Consume a topic/message	| MINOR |
| 	                               | Publish an existing topic 	| MAJOR |
| **Layout handles declared by modules**	| Instance blocks added	| MAJOR |
| 	                               | Blocks and containers moved/removed	| MAJOR |
| **Static and dynamic events triggered by a component**	| Subscribing to event | MAJOR |
| **XML configuration type**	| Provide another configuration to the configuration type	| MAJOR |
| 	                               | Extend existing XSD	| MINOR |
| **Structure of System Configuration fields used by module**	| Configure module through System Configuration values	| MAJOR
|                                      |Read system configuration using config path	| MAJOR |
| **Database structure** | Read/write to a table | MAJOR |
|	                               | Add a column to a table	| MINOR |
|	                               | Declare a foreign key on a module table	| MAJOR | 
|	                               | Declare a trigger on a module table	| MAJOR |
|	                               | Read from table or write to table from a temporary table | PATCH |
