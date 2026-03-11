# Histórias

# Requisitos Não Funcionais

Os requisitos não funcionais definem características de qualidade, restrições técnicas e padrões que o sistema deve atender durante sua operação. Diferentemente dos requisitos funcionais, que descrevem as funcionalidades do sistema, os requisitos não funcionais estabelecem critérios relacionados ao desempenho, usabilidade, confiabilidade, segurança e infraestrutura da aplicação.

No contexto deste projeto, os requisitos não funcionais foram definidos com o objetivo de garantir uma aplicação estável, eficiente e de fácil utilização.

## Desempenho

O sistema deve garantir uma resposta rápida às ações do usuário, proporcionando uma experiência de jogo fluida e sem atrasos perceptíveis. A validação de movimentos realizada pelo backend deve ocorrer em tempo inferior a 1 segundo após a solicitação do usuário. Além disso, o sistema deve ser capaz de atualizar o estado do tabuleiro imediatamente após a execução de uma jogada, garantindo que a interface reflita corretamente a situação atual da partida.

## Usabilidade

A interface do sistema deve ser intuitiva e de fácil compreensão para o usuário. O jogador deve conseguir interagir com o tabuleiro através de cliques nas peças e nas casas de destino, sem necessidade de comandos adicionais ou configurações complexas. O layout do tabuleiro e das peças deve seguir padrões reconhecidos do jogo de xadrez para facilitar a identificação das peças e movimentos.

## Confiabilidade

O sistema deve garantir a consistência e integridade das partidas em andamento. Para isso, todas as jogadas são validadas utilizando a biblioteca Chess.js, que implementa as regras oficiais do xadrez. Dessa forma, o sistema impede a execução de movimentos inválidos, garantindo que o estado da partida permaneça correto durante toda a execução do jogo.

## Persistência de Dados

O sistema deve armazenar as informações das partidas em um banco de dados PostgreSQL, garantindo que o estado do jogo e o histórico de movimentos sejam registrados corretamente. As tabelas do banco devem manter informações como estado atual do tabuleiro (representado pelo formato FEN) e a sequência de jogadas realizadas durante a partida.

## Portabilidade

A aplicação deve ser executável em diferentes ambientes que possuam suporte às tecnologias utilizadas no projeto. Para isso, o sistema foi desenvolvido utilizando Node.js no backend e tecnologias web padrão no frontend, permitindo que a aplicação seja executada em qualquer sistema operacional que possua suporte a essas ferramentas.

## Compatibilidade

A aplicação deve funcionar corretamente em navegadores modernos que suportem JavaScript, HTML5 e CSS3, como Google Chrome, Microsoft Edge e Mozilla Firefox. Isso garante que a interface do sistema seja acessível a partir de diferentes plataformas sem necessidade de instalação de softwares adicionais.

## Segurança

O backend do sistema deve validar todas as requisições recebidas do frontend, garantindo que apenas movimentos válidos possam alterar o estado do jogo. Essa validação é realizada utilizando a lógica implementada na biblioteca Chess.js, impedindo manipulações indevidas do estado da partida.

## Escalabilidade

Embora o sistema tenha sido projetado para execução local, sua arquitetura baseada em API REST com Node.js e Express permite futuras expansões, como suporte a múltiplos jogadores, partidas online ou integração com outros serviços. A separação entre frontend, backend e banco de dados facilita a manutenção e evolução do sistema.