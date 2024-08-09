Regras de Negócio

## 1- Autenticação de Usuários:

* Usuários devem poder se registrar com um e-mail e senha.
* Após o registro, o usuário pode fazer login usando suas credenciais.
* Um token JWT é gerado e utilizado para autenticar sessões de usuário.
* O logout deve invalidar a sessão do usuário e redirecioná-lo para a tela de login.
* As rotas protegidas devem verificar se o token de autenticação é válido antes de conceder acesso.


## 2- Gerenciamento de Produtos:

* O sistema deve permitir a adição, atualização e exclusão de produtos.
* Cada produto deve ter um nome e preço associados.
* Os produtos são exibidos em uma lista onde cada produto pode ser editado ou excluído.


## 3- Gerenciamento de Clientes (Customers):

* Os usuários podem adicionar, atualizar e excluir clientes.
* Cada cliente deve ter um nome e e-mail associados.
* As informações dos clientes são exibidas em uma lista onde cada cliente pode ser editado ou excluído.


## 4- Gerenciamento de Fornecedores:

* Fornecedores podem ser gerenciados com funcionalidades semelhantes aos produtos e clientes.
* Os usuários podem adicionar, atualizar e excluir fornecedores.


## 5- Minha Conta:

* Os usuários podem acessar uma seção "Minha Conta" para atualizar informações pessoais como nome completo, telefone e senha.
* O e-mail do usuário deve ser exibido, mas não pode ser alterado.
* A senha pode ser atualizada, e o telefone deve ser formatado com uma máscara de número internacional.