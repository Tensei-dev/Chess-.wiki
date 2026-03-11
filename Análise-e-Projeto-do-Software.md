O projeto é uma aplicação  web para jogo de xadrez, composta por três principais camadas: o Frontend, o Backend e o Banco de dados.

O Frontend do sistema é a parte responsável pela interface com o usuário, ele está localizado na pasta _javascrpit/xadrez_ e utiliza uma metodologia clássica de desenvolvimento web, sendo os arquivos index.html e style.css os responsáveis pela interface e o arquivo app.js responsável pela comunicação com a API no backend. Entre as principais funções dessa camada temos a renderização do tabuleiro de xadrez, a captura das ações do jogador, o envio de requisições para o backend e a atualização do estado do jogo na tela.

O Backend tem sob sua responsabilidade a lógica de negócio do jogo e a comunicação com o banco de dados, localizado na pasta _chess_backend_, segue o padrão de arquitetura Controller-Service-Repository, muito comum de  APIs Node.js.
* Controller: arquivo game.controller.js lida com as requisições feitas pelo frontend e envia as respostas ao cliente;
* Service: arquivo game.service.js responsável pelas regras do jogo (validação de movimentos, xeque-mate etc);
* Repository: game.repository.js e db.js fazem o gerenciamento das consultas ao banco de dados.

Por fim, o banco de dados é o responsável pelo armazenamento das partidas e do estado de jogo, localizado em _database/schema.sql_ e define como os dados de usuários e partidas serão estruturados no disco.

Entre os princípios de projetos utilizados durante o desenvolvimento do sistema, podemos considerar a separação de conceitos como o mais nítido no projeto pois como citado anteriormente, cada parte do sistema tem sua própria responsabilidade, isso é ótimo para facilitar a substituição de tecnologias, por exemplo, realizar a alteração do banco de dados sem precisar mexer nas regras do jogo. Um trecho que exemplifica bem esse principio é no game.controller.js, repare como ele não sabe como o xadrez funciona e apenas delega: 

`const result = await service.makeMove(
      req.params.id,
      req.body
    );
    if (!result)
      return res.status(400).json({
        error: "Invalid move"
      });
    res.json(result);`
