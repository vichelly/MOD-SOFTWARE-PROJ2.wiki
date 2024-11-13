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