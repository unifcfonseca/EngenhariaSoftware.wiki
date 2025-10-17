## Requisitos Funcionais (RF)
- RF1: O sistema deve permitir o cadastro de Alunos Universitários com dados pessoais (Nome, Endereço, E-mail, Senha, telefone, Universidade) 
- RF2: O sistema deve permitir o cadastro de Professores Universitários com dados pessoais (Nome, Endereço, E-mail, Senha, telefone, Universidade)
- RF3: O sistema deve permitir login de um usuário. 
- RF4: O sistema deve permitir o upload pelos usuários.
- RF5: O sistema deve permitir a edição pelos usuários.
- RF6: O sistema deve permitir a exclusão de vídeos pelos usuários.
- RF7: O sistema deve permitir a pesquisa de videoaulas com filtros de matéria e universidade.
- RF8: O sistema deve permitir a visualização das videoaulas para professores e alunos.
- RF9: O sistema deve permitir a vizualização de estatísticas de aulas na visão do professor.


## Requisitos Não Funcionais (RNF)
- RNF1: O sistema deve filtrar a pesquisa de videoaulas corretamente de acordo com as matérias e universidades.
- RNF2: O sistema deve filtrar as videoaulas em até 2 segundos.
- RNF3: O sistema deve suportar 10.000 acessos simultâneos sem degradação perceptível.
- RNF4: O sistema deve ser compatível com navegadores modernos (Chrome, Edge, Firefox, Safari)
- RNF5: O sistema deve permitir que o usuário encontre um vídeo para o sistema em no máximo 6 passos.
- RNF6: O sistema deve guardar o progresso do usuário em videoaulas em caso de falha por parte do sistema ou do usuário.
- RNF7: Todas as senhas devem ser armazenadas com hash criptográfico.
- RNF8: Todo cadastro do usuário deve ser validado pela universidade respectiva.

## Restrições Técnicas 
- RT1: O sistema deve ser desenvolvido em Python, html e css.
- RT2: O sistema deve utilizar firebase.

## Regras de Negócio
- RN1: O Usuário deve ter vinculo ativo em uma universidade. (RF1, RNF8).

