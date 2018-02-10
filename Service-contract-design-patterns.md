Na comunidade de programação, um padrão de design é uma maneira recomendada de escrever código que inclui quando usar ou não usar o padrão. Pense em um padrão de design como uma prática recomendada com condições.

Os padrões de design para contratos de serviços indicam quais os tipos de interfaces a serem definidos e como e onde definir e implementar essas interfaces.

### Tipos e locais de interfaces
Um contrato de serviço deve definir interfaces de dados, que preservam a integridade dos dados e as interfaces de serviço, que esconda a lógica comercial dos solicitantes de serviço.

As interfaces de dados definem funções que retornam informações sobre entidades de dados, retornam resultados de pesquisa e definem regras de validação e resultados de validação de retorno. Você deve definir as interfaces de dados para um contrato de serviço no subdiretório `Api/Data` para um módulo.

As interfaces de serviço incluem gerenciamento, repositório e interfaces de metadados. Você deve definir as interfaces de serviço para um contrato de serviço no subdiretório Api para um módulo.

### Interfaces de dados

Defina interfaces de dados no subdiretório `Api/Data` para um módulo.

Por exemplo, as interfaces de dados para o módulo do **Cliente** estão no subdiretório `app/code/Magento/Customer/Api/Data`.

### Interfaces de resultados de pesquisa de dados

Quando você passa critérios de pesquisa para uma chamada getList (), uma interface de resultados de pesquisa é retornada com os resultados da pesquisa.

Você deve definir uma interface para cada entidade de dados para fins de sugestões de tipo. Ou seja, a função` getItems()` no `CustomerSearchResultsInterface` retorna uma matriz de entidades de dados do `CustomerInterface`. Em `GroupSearchResultsInterface`, a função `getItems()` retorna uma matriz de entidades de dados `GroupInterface`.

### Interfaces de serviço
As interfaces de serviço incluem vários subtipos de interface:

- Interfaces de repositório
- Interfaces de gerenciamento
- Interfaces de metadados

Para nomes de arquivos e padrões de codificação, siga os padrões de codificação PHP definidos.

Posicione as interfaces de serviço no diretório Api de nível superior para um módulo.


### Interfaces de repositório

As interfaces de repositório fornecem acesso a entidades de dados persistentes.

Por exemplo, entidades de dados persistentes para o módulo **Cliente** incluem **Cliente**, **Endereço** e **Grupo**. Consequentemente, as interfaces de repositório para o módulo do **Cliente** são:

- `CustomerRepositoryInterface`
- `AddressRepositoryInterface`
- `GroupRepositoryInterface`

As interfaces do repositório devem fornecer essas funções:

Função | Descrição
-- | --
`save(data entity interface)` | Se um ID não for especificado, cria um registro. <br> Se uma ID for especificada, atualiza a gravação para o ID especificado.
`get(id)` | Executa uma pesquisa de banco de dados por ID. <br> Retorna uma interface de entidade de dados, como `CustomerInterface` ou `AddressInterface`.
`getList(search criteria)` | Executa uma pesquisa para todas as entidades de dados que correspondem aos critérios de pesquisa especificados. <br> Retorna uma interface de resultados de pesquisa que dá acesso ao conjunto de correspondências.
`delete(data entity interface)` | Exclui uma entidade especificada. A entidade contém a chave (ID).
`deleteById(id)` | Exclui uma entidade especificada por chave (ID).

Cada entidade de dados possui uma interface correspondente. Consequentemente, a função `get()` na interface correspondente, por exemplo, pode retornar o tipo exato.

### Interfaces de gerenciamento
As interfaces de gerenciamento fornecem funções de gerenciamento que não estão relacionadas aos repositórios. Por exemplo:

Interface | Descrição
-- | --
`AccountManagementInterface` | Define as funções `createAccount()`, `changePassword()`, `activate()`, e `isEmailAvailable()`.
`AddressManagementInterface` | Define a função `validate()` que valida um endereço.

