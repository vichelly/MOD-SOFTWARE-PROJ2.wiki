| Identificação | 1. Gerenciar Usuários |
| ---------------- | ------------------------------ |
| *Função* | Permitir que o usuário master gerencie usuários e permissões no sistema |
| *Atores* | Usuário Master |
| *Pré-Condição* | Estar logado como usuário master |
| *Pós-Condição* | Usuários e permissões atualizados no sistema |
| *Fluxo Principal* | 1p. Usuário master acessa a seção de gerenciamento de usuários <br>
2p. Sistema apresenta lista de usuários e opções de permissão<br>
3p. Usuário master adiciona, edita ou remove usuários e define permissões<br>
4p. Sistema salva as mudanças feitas pelo usuário master |
| *Fluxo Alternativo* | - |
| *Fluxo de Exceção* | 1e. Usuário master tenta atribuir uma permissão não permitida<br>
2e. Sistema exibe mensagem de erro e retorna ao passo 3p |