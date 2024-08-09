## 1- Sistema de Login e Registro:

* Tela de login com campos de e-mail e senha.
* Tela de registro com campos para e-mail, senha e confirmação de senha.
* Mensagens de erro para tentativas de login falhadas ou credenciais inválidas.
* Mensagem de sucesso ao registrar um novo usuário.


## 2- Dashboard:

* Após o login bem-sucedido, o usuário é redirecionado para um dashboard.
* O dashboard apresenta um menu lateral com opções para "Clientes", "Fornecedores", e "Produtos".
* Existe uma barra superior (Topbar) com o logo da aplicação, o avatar do usuário e um menu suspenso com opções de "Minha Conta" e "Sair".


## 3- Gerenciamento de Produtos:

* Tela para visualização de produtos cadastrados.
* Funcionalidades de adicionar, editar e excluir produtos.
* Validação de entradas e confirmação antes de excluir produtos.


## 4- Gerenciamento de Clientes e Fornecedores:

* Telas separadas para clientes e fornecedores com funcionalidades de adição, edição e exclusão.
* Listas exibindo todos os clientes e fornecedores cadastrados.


## 5- Minha Conta:

* Tela para atualizar informações pessoais do usuário, incluindo nome completo, telefone e senha.
* Exibição do e-mail do usuário, com a restrição de não poder ser alterado.


## 6- Navegação Protegida:

* Implementação de rotas protegidas usando a verificação do token JWT.
* Redirecionamento automático para a tela de login se o usuário tentar acessar uma rota protegida sem estar autenticado.