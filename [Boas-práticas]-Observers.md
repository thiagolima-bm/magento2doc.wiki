Tente manter o seu observador simples e eficiente evitando computações complexas se possível. Isto é especialmente importante quando o seu observador está ouvindo um evento que é frequentemente despachado. Tendo uma complexa computação no seu observador pode deixar a aplicação mais lenta.

### Não inclua regra de negócio
Seu observador não deve conter outra lógica além do que é necessário para ele ser executado. Lógica de negócio deve ser encapsulado em outras classes que o observador pode utilizar.

### Declare seu observador no escopo apropriado
Faça o seu observador específico como ele precisa ser. Isto significa que se seu observador só interessado com eventos do front end, declare-o no arquivo `<module-dir>/etc/frontend/events.xml` invés de declará-lo globalmente.

### Evite eventos cíclicos  
Eventos cíclicos ocorrem quando o seu observador chama um método de um objeto que despacha um evento que dispara uma cadeia de eventos que terminam por despachar o mesmo evento que o inicial que executa seu observador de maneira recursiva. Tenha certeza que o seu observador não está despachando um evento que é imediatamente ouve ou que ouvirá uma cadeira de eventos que segue.

### Não confie na ordem de invocação
Seu observador não deve fazer suposições sobre a ordem em que ele ser invocado ou não deve confiar na execução de outro observador. Observadores que ouvem ao mesmo evento podem ser invocados em qualquer ordem quando o evento é despachado.   

[Boas práticas](https://github.com/thiagolima-bm/magento2doc/wiki/Boas-pr%C3%A1ticas)
