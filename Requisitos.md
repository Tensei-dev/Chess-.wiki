# Histórias

As histórias de desenvolvimento a seguir representam as funcionalidades planejadas e implementadas durante a construção do sistema. Cada história descreve um objetivo específico do projeto, focado na evolução incremental da aplicação. Todas as histórias previstas foram desenvolvidas e entregues com sucesso, resultando na implementação completa do sistema conforme o planejamento inicial.

### Setup do Projeto

Como desenvolvedor,
eu quero configurar a estrutura inicial do projeto,
para que o ambiente de desenvolvimento esteja preparado para implementar as funcionalidades do sistema de xadrez.

Critérios de Aceitação:

Estrutura de pastas do projeto organizada.

Dependências principais instaladas (Node.js, Express, PostgreSQL, Chess.js).

Backend inicial configurado e executável.

Frontend inicial configurado para comunicação com o backend.

### API Básica de Backend

Como sistema,
eu quero possuir uma API backend básica,
para que o frontend possa enviar e receber informações relacionadas ao estado da partida de xadrez.

Critérios de Aceitação:

API desenvolvida utilizando Express.

Criação de rota para iniciar uma nova partida.

Criação de rota para buscar o estado atual do jogo.

Criação de rota para envio de movimentos.

Respostas da API em formato JSON.

### Esquema Inicial de Banco de Dados

Como sistema,
eu quero possuir um banco de dados estruturado,
para armazenar as partidas e os movimentos realizados durante o jogo.

Critérios de Aceitação:

Banco de dados PostgreSQL configurado.

Tabela para armazenar partidas criada.

Tabela para armazenar movimentos criada.

Relacionamento entre partidas e movimentos definido.

Persistência de dados funcionando corretamente.

### Interface do Tabuleiro

Como jogador,
eu quero visualizar e interagir com um tabuleiro de xadrez na interface,
para poder selecionar peças e realizar jogadas durante a partida.

Critérios de Aceitação:

Tabuleiro de xadrez exibido na interface.

Peças posicionadas corretamente no início da partida.

Possibilidade de selecionar peças com clique.

Possibilidade de escolher a casa de destino da jogada.

Interface atualiza após cada movimento.

### Validação das Jogadas

Como sistema,
eu quero validar todos os movimentos realizados no jogo,
para garantir que apenas jogadas permitidas pelas regras do xadrez sejam executadas.

Critérios de Aceitação:

Integração com a biblioteca Chess.js.

Movimentos inválidos são rejeitados pelo sistema.

Movimentos válidos são aplicados ao estado do jogo.

O frontend recebe o estado atualizado do tabuleiro após a validação.

### Gerenciamento do Estado do Jogo

Como sistema,
eu quero manter e atualizar o estado atual da partida,
para garantir que o tabuleiro exibido represente corretamente a situação real do jogo.

Critérios de Aceitação:

Estado do tabuleiro armazenado no backend.

Utilização da representação FEN para armazenar o estado do jogo.

Atualização do estado após cada jogada.

Sincronização entre frontend e backend.

### Detecção do Fim de Jogo

Como sistema,
eu quero detectar automaticamente quando uma partida termina,
para informar ao jogador o resultado da partida.

Critérios de Aceitação:

Sistema detecta situações de checkmate.

Sistema detecta situações de empate.

Status da partida atualizado no banco de dados.

Usuário informado quando o jogo termina.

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