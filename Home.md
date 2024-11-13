| Identificação | 1. Gerenciar Usuários |
| ---------------- | ------------------------------ |
| *Função* | Permitir que o usuário master gerencie usuários e permissões no sistema |
| *Atores* | Usuário Master |
| *Pré-Condição* | Estar logado como usuário master |
| *Pós-Condição* | Usuários e permissões atualizados no sistema |
| *Fluxo Principal* | 1p. Usuário master acessa a seção de gerenciamento de usuários <br>2p. Sistema apresenta lista de usuários e opções de permissão <br>3p. Usuário master adiciona, edita ou remove usuários e define permissões <br>4p. Sistema salva as mudanças feitas pelo usuário master |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Usuário master tenta atribuir uma permissão não permitida <br>2e. Sistema exibe mensagem de erro e retorna ao passo 3p |


| Identificação | 2. Registrar Ações em Log |
| ---------------- | ------------------------------ |
| *Função* | Registrar as ações realizadas pelo controlador para auditoria |
| *Atores* | Controlador |
| *Pré-Condição* | Controlador realiza qualquer ação no sistema |
| *Pós-Condição* | Ação registrada em log auditável |
| *Fluxo Principal* | 1p. Controlador realiza uma ação no sistema <br>2p. Sistema registra a ação com data e hora em log auditável |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |


| Identificação | 3. Configurar Elevadores |
| ---------------- | ------------------------------ |
| *Função* | Configurar elevadores, incluindo divisão de andares e áreas VIP |
| *Atores* | Usuário Master|
| *Pré-Condição* | Estar logado como usuário master |
| *Pós-Condição* | Configurações salvas e aplicadas aos elevadores |
| *Fluxo Principal* |1p. Usuário master acessa a configuração de elevadores <br>2p. Usuário master define divisão de andares e configura áreas VIP <br>3p. Sistema aplica as configurações aos elevadores |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Configuração inválida é detectada <br>2e. Sistema solicita correção da configuração |


| Identificação |4. Chamar Elevador |
| ---------------- | ------------------------------ |
| *Função* | Permitir que o hóspede chame o elevador a partir do painel externo |
| *Atores* | Usuário do Elevador (Hóspede) |
| *Pré-Condição* | Estar na área de botoeira externa |
| *Pós-Condição* | Elevador é chamado para o andar do usuário|
| *Fluxo Principal* |1p. Usuário pressiona o botão de chamada do elevador <br>2p. Sistema identifica o andar do usuário e direciona um elevador para o local <br>3p. Elevador chega ao andar do usuário e abre as portas |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Todos os elevadores estão ocupados <br>2e. Sistema exibe um tempo estimado de espera |


| Identificação |5. Reconhecer Usuário VIP|
| ---------------- | ------------------------------ |
| *Função* | Permitir acesso aos andares VIP usando reconhecimento facial|
| *Atores* | Usuário do Elevador (Hóspede) |
| *Pré-Condição* | Usuário está no elevador e o sistema de reconhecimento facial está ativo |
| *Pós-Condição* | Acesso concedido ao andar VIP|
| *Fluxo Principal* |1p. Usuário solicita acesso a um andar VIP <br>2p. Sistema realiza o reconhecimento facial do usuário <br>3p. Se o usuário for identificado como VIP, acesso ao andar é liberado |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Reconhecimento facial falha <br>2e. Sistema solicita nova tentativa ou recusa o acesso |


| Identificação |6. Indicar Posição e Direção|
| ---------------- | ------------------------------ |
| *Função* | Exibir andar atual e direção do elevador|
| *Atores* | Sistema |
| *Pré-Condição* | Elevador está em operação |
| *Pós-Condição* | Andar atual e direção são exibidos ao usuário|
| *Fluxo Principal* |1p. Elevador se move para o andar solicitado <br>2p. Sistema atualiza display interno e externo com a posição e direção do elevador |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |


| Identificação |7. Acessar Informações de Login|
| ---------------- | ------------------------------ |
| *Função* |Mostrar data e hora do último login dos usuários controladores |
| *Atores* | Controlador|
| *Pré-Condição* | Estar logado como controlador|
| *Pós-Condição* | Informação de login visualizada|
| *Fluxo Principal* |1p. Controlador acessa a seção de informações do sistema <br>2p. Sistema exibe a data e hora do último login do usuário controlador |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |


| Identificação |8. Monitorar Carga do Elevador|
| ---------------- | ------------------------------ |
| *Função* |Detectar e alertar quando a carga do elevador excede o limite|
| *Atores* | Elevador|
| *Pré-Condição* | Elevador em operação|
| *Pós-Condição* | Sistema alerta sobre excesso de carga e interrompe a operação do elevador|
| *Fluxo Principal* |1p. Sistema monitora continuamente o peso no elevador <br>2p. Se o peso exceder o limite, sistema emite um aviso e para o elevador no andar mais próximo <br>3p. Operação do elevador é retomada quando o peso volta ao normal |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |


| Identificação |9. Atender Emergência (Incêndio)|
| ---------------- | ------------------------------ |
| *Função* |Redirecionar todos os elevadores para o térreo em caso de incêndio|
| *Atores* | Sistema de Emergência|
| *Pré-Condição* | Alarme de incêndio está ativo|
| *Pós-Condição* | Todos os elevadores estão no térreo com as portas abertas|
| *Fluxo Principal* |1p. Alarme de incêndio é ativado <br>2p. Sistema redireciona todos os elevadores para o térreo <br>3p. Elevadores chegam ao térreo e abrem as portas |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |


| Identificação |10. Atender Outras Emergências|
| ---------------- | ------------------------------ |
| *Função* |Parar o elevador no andar mais próximo em outras emergências|
| *Atores* | Sistema |
| *Pré-Condição* | Detectada situação de emergência não relacionada a incêndio |
| *Pós-Condição* | Elevador para no andar mais próximo e abre as portas|
| *Fluxo Principal* |1p. Sistema detecta emergência <br>2p. Elevador para no andar mais próximo e abre as portas para evacuação|
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |



| Identificação |11. Visualizar Status do Elevador|
| ---------------- | ------------------------------ |
| *Função* |Permitir que o controlador visualize a posição e direção dos elevadores|
| *Atores* | Controlador|
| *Pré-Condição* | Estar logado como controlador|
| *Pós-Condição* | Informações do status dos elevadores visualizadas|
| *Fluxo Principal* |1p. Controlador acessa o painel de status <br>2p. Sistema exibe a posição atual e direção de cada elevador|
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | - |