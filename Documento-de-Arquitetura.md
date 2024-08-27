# 1 Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![aula01 drawio (2)](https://github.com/Polarzinho23/controle-de-chave/assets/163913547/b075023e-8932-44e8-a114-4743045483dd)

## 2.1 Atores de Casos de Uso
|Ator|	Descrição|
|-------|---------|
|Usuário|	É o perfil comum de acesso ao sistema : aluno e terceirizados|
|Servidor|	Docentes e Técnicos Administrativos.|
|Vigilante|	Perfil responsável por gerenciar posse das chaves|
## 2.2 Descrições de Casos de Uso
|Caso de Uso|	Descrição|
|------------|------------|
|UC01 - Autorizar posse da Chave|	O Vigilante ira autorizar a posse da chave para o usuário.|
|UC02 - Manter Chave|	Consultar, autorizar e Registrar a posse da chave.|
|UC03 - Cadastrar posse da Chave |	Cadastrar a entrega da chave do usuário|
|UC04 - Retirar posse da chave|	Cadastrar a devolução da chave do usuário.|
|UC05 - Consultar a posse da chave |	Saber com que a chave esta .|
|UC06 - Transferir posse da chave |	Transferir a posse da chave do usuário para outro usuário.|
|UC07 - Solicitar Autorização|	Solicitar autorização de posse da chave para o Servidor.|

# 3. Visão Lógica
## 3.1 Classes
![Diagrama de classe drawio](https://github.com/user-attachments/assets/b6f580d6-7971-42a8-894b-28d439a37bf7)

# 3.2 Colaboração entre Classes
O objetivo deste tópico é aprensentar as pincipais colaborações entre as classes para executar suas funcões dentro do sistema


![possechave](https://github.com/user-attachments/assets/98c842e7-a3c4-4265-a55a-5402051955d4)

# 3.2.2 Lógica das Responsabilidades.
**Classe**: Posse.
**Responsabilidade**: cadastrar() - Cadastrar a Posse de uma chave para um usuário.
- Verificar se o usuário(matricula) existe.
- Criar objeto usuário.
- Verificar se a Chave(código) existe.
- Criar Objeto Chave.
- Verificar se a chave esta disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha.
- Add data de entrega da chave.
- Mudar a Chave para indisponível.


**Responsabilidade**: devolver() - Retirar a posse da chave de um usuário.
- Verificar se a chave(código) existe.
- Add data devolução da chave.
- Mudar a Chave para disponível.

**Responsabilidade**: pesquisar() - Pesquisar a posse da chave de um usuário.
- Verificar se a Chave(código) existe.
- Exibir os dados do Usuário que esta com a Chave.
-Caso contrario, se o usuario for informado, Verificar se esse usuario existe.
-Exibir os dados da Chave que esta de posse da chave


**Responsabilidade**: emAberto() - Listar todas as Chaves não devolvidas.
- Filtrar as posses que não tem data e devolução registradas.
- Retornar as chaves que estão em aberto.


**Responsabilidade**: notificacao() - Gerar uma notificação para todos os usuário que não devolveram as chaves.
- Enviar uma mensagem ao usuário para a devolução da(s) chave(s).


**Responsabilidade**: Transferir() - transferir posse de uma chave de um usuário para outro usuário
- Verificar se o Usuário(matricula) existe.
- Validar a transferencia da chave do usuario1 para o usuario2. 
