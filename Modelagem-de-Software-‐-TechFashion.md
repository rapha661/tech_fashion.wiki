# Modelagem de Software - TechFashion

## 1. Diagrama de Contexto (Perspectiva Externa)

O diagrama abaixo apresenta os atores externos que interagem com o sistema TechFashion e os fluxos principais de comunicação entre eles.

![diagrama_caso_uso](https://github.com/user-attachments/assets/f42a2e23-73e3-42dc-9985-02a0514c9697)

---

## 2. Diagrama de Casos de Uso (Perspectiva de Interação)

O diagrama de casos de uso mostra como os atores interagem com o aplicativo mobile TechFashion em suas principais funcionalidades.

![diagrama_contexto_externo](https://github.com/user-attachments/assets/077a594c-f110-4c82-976b-9e26b27983f7)


---

## 3. Especificação dos Casos de Uso

Os casos de uso foram descritos conforme o modelo definido pelo professor, com base em um aplicativo mobile. Veja abaixo as tabelas individuais para cada um:


### UC01 - Cadastro de Cliente

| Campo              | Descrição                                                                                      |
|--------------------|-----------------------------------------------------------------------------------------------|
| **Identificação**  | UC01 - Cadastro de Cliente                                                                     |
| **Função**         | Permite que o cliente crie uma conta no aplicativo para realizar atividades como compras.      |
| **Atores**         | Cliente                                                                                        |
| **Pré-condição**   | O cliente não deve estar cadastrado no aplicativo.                                             |
| **Pós-condição**   | O sistema registra os dados do cliente e o redireciona para a tela de login.                  |
| **Fluxo principal**| 1. O cliente abre o aplicativo e toca em “Criar Conta”.<br>2. Preenche e-mail e senha.<br>3. Preenche os dados pessoais (nome, CPF, etc).<br>4. O sistema valida os dados.<br>5. O cliente é redirecionado à tela inicial. |
| **Fluxo de exceção**| Dados inválidos (ex: e-mail mal formatado ou senha em branco) → o sistema exibe mensagem de erro. |


### UC02 - Login de Cliente

| Campo              | Descrição                                                                                              |
|--------------------|-------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC02 - Login de Cliente                                                                                |
| **Função**         | Permite que o cliente acesse sua conta no aplicativo utilizando suas credenciais.                     |
| **Atores**         | Cliente                                                                                                |
| **Pré-condição**   | O cliente deve estar previamente cadastrado no aplicativo.                                             |
| **Pós-condição**   | O cliente é autenticado e redirecionado para a tela inicial.                                           |
| **Fluxo principal**| 1. O cliente acessa a tela de login.<br>2. Preenche e-mail e senha.<br>3. O sistema valida os dados.<br>4. Cliente autenticado com sucesso.<br>5. Redirecionamento para tela inicial. |
| **Fluxo alternativo** | 2a. Cliente toca em “Esqueci minha senha”.<br>→ Informa e-mail e recebe link de redefinição.        |
| **Fluxo de exceção**| Credenciais inválidas → o sistema exibe erro e solicita nova tentativa.                              |


### UC03 - Recuperação de Senha

| Campo              | Descrição                                                                                                           |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC03 - Recuperação de Senha                                                                                         |
| **Função**         | Permite que o cliente recupere o acesso à conta caso esqueça a senha.                                               |
| **Atores**         | Cliente                                                                                                              |
| **Pré-condição**   | O cliente deve possuir uma conta cadastrada.                                                                        |
| **Pós-condição**   | O sistema atualiza a senha do cliente e permite novo login.                                                         |
| **Fluxo principal**| 1. O cliente toca em “Esqueci minha senha”.<br>2. Informa o e-mail.<br>3. Recebe link de redefinição.<br>4. Define nova senha.<br>5. A senha é atualizada com sucesso. |
| **Fluxo de exceção**| E-mail não cadastrado → sistema exibe erro e impede recuperação.                                                   |


### UC04 - Visualização e Busca de Produtos

| Campo              | Descrição                                                                                                      |
|--------------------|---------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC04 - Visualização e Busca de Produtos                                                                       |
| **Função**         | Permite que o cliente visualize produtos disponíveis e realize buscas no catálogo pelo aplicativo.            |
| **Atores**         | Cliente                                                                                                        |
| **Pré-condição**   | O cliente deve estar logado.                                                                                   |
| **Pós-condição**   | O sistema exibe os produtos de acordo com os critérios de busca.                                               |
| **Fluxo principal**| 1. O cliente acessa o catálogo.<br>2. Visualiza ou pesquisa um produto.<br>3. O app filtra e exibe os resultados. |
| **Fluxo alternativo** | 3a. Cliente não usa busca → sistema exibe todos os produtos disponíveis.                                    |
| **Fluxo de exceção**| Nenhum produto encontrado → sistema exibe mensagem informando a ausência de resultados.                      |


### UC05 - Adição de Produtos ao Carrinho

| Campo              | Descrição                                                                                                                     |
|--------------------|------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC05 - Adição de Produtos ao Carrinho                                                                                        |
| **Função**         | Permite que o cliente adicione produtos ao carrinho dentro do aplicativo.                                                    |
| **Atores**         | Cliente                                                                                                                       |
| **Pré-condição**   | Cliente deve estar logado e navegar no catálogo.                                                                             |
| **Pós-condição**   | O sistema adiciona o produto ao carrinho e atualiza o total de itens.                                                        |
| **Fluxo principal**| 1. Cliente acessa um produto.<br>2. Escolhe tamanho/quantidade.<br>3. Toca em “Adicionar ao carrinho”.<br>4. Sistema confirma a adição. |
| **Fluxo de exceção**| Tamanho ou quantidade selecionada indisponível → o app exibe erro e bloqueia adição.                                        |


### UC06 - Realizar Pagamento

| Campo              | Descrição                                                                                                                           |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC06 - Realizar Pagamento                                                                                                            |
| **Função**         | Permite que o cliente efetue o pagamento dos produtos selecionados.                                                                 |
| **Atores**         | Cliente, Sistema de Pagamento                                                                                                                            |
| **Pré-condição**   | Cliente logado e com itens no carrinho.                                                                                              |
| **Pós-condição**   | O sistema registra o pagamento e gera um pedido com status “aguardando envio”.                                                      |
| **Fluxo principal**| 1. Cliente acessa o carrinho.<br>2. Toca em “Finalizar pedido”.<br>3. Escolhe forma de pagamento.<br>4. Preenche dados.<br>5. Confirma e recebe confirmação. |
| **Fluxo de exceção**| Pagamento recusado ou erro de conexão → sistema exibe erro e orienta nova tentativa.                                                |


### UC07 - Consultar Status do Pedido

| Campo              | Descrição                                                                                               |
|--------------------|----------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC07 - Consultar Status do Pedido                                                                        |
| **Função**         | Permite que o cliente visualize o status do pedido em andamento.                                        |
| **Atores**         | Cliente                                                                                                   |
| **Pré-condição**   | O cliente deve ter um pedido registrado.                                                                 |
| **Pós-condição**   | O sistema exibe o status atual do pedido.                                                                |
| **Fluxo principal**| 1. Cliente acessa “Meus Pedidos”.<br>2. Seleciona pedido.<br>3. Sistema exibe status atualizado.          |
| **Fluxo de exceção**| Pedido não encontrado → sistema exibe erro.                                                              |


### UC08 - Receber Atualizações de Envio

| Campo              | Descrição                                                                                                 |
|--------------------|------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC08 - Receber Atualizações de Envio                                                                       |
| **Função**         | Notifica o cliente sobre atualizações de envio do pedido.                                                 |
| **Atores**         | Cliente, Fornecedor                                                                                       |
| **Pré-condição**   | Pedido enviado com status atualizado pelo fornecedor.                                                     |
| **Pós-condição**   | O cliente é notificado com a atualização do envio.                                                        |
| **Fluxo principal**| 1. Fornecedor atualiza status.<br>2. Sistema envia notificação push.<br>3. Cliente visualiza a notificação. |
| **Fluxo de exceção**| Falha na conexão → cliente não recebe notificação, mas status pode ser consultado manualmente.            |


### UC09 - Rastrear Pedido

| Campo              | Descrição                                                                                                          |
|--------------------|---------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC09 - Rastrear Pedido                                                                                              |
| **Função**         | Permite que o cliente rastreie em tempo real o trajeto do pedido.                                                  |
| **Atores**         | Cliente                                                                                                              |
| **Pré-condição**   | Pedido deve ter sido despachado e possuir código de rastreio.                                                       |
| **Pós-condição**   | O cliente visualiza a situação logística do pedido.                                                                |
| **Fluxo principal**| 1. Cliente acessa o pedido.<br>2. Toca em “Rastrear”.<br>3. Sistema busca informações.<br>4. Exibe localização atual. |
| **Fluxo de exceção**| Código inválido ou falha externa → app exibe erro genérico de rastreamento.                                       |


### UC10 - Solicitar Troca ou Devolução

| Campo              | Descrição                                                                                                                |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC10 - Solicitar Troca ou Devolução                                                                                      |
| **Função**         | Permite que o cliente solicite a troca ou devolução de um produto pelo aplicativo.                                       |
| **Atores**         | Cliente                                                                                                                   |
| **Pré-condição**   | O pedido deve estar entregue e dentro do prazo para trocas/devoluções.                                                    |
| **Pós-condição**   | O sistema registra a solicitação e envia para análise do administrador.                                                   |
| **Fluxo principal**| 1. Cliente acessa “Meus Pedidos”.<br>2. Seleciona um item.<br>3. Toca em “Solicitar troca/devolução”.<br>4. Preenche motivo e envia. |
| **Fluxo de exceção**| Solicitação fora do prazo → sistema exibe mensagem impedindo o envio.                                                    |


### UC11 - Consultar Status de Troca e Reembolso

| Campo              | Descrição                                                                                                     |
|--------------------|----------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC11 - Consultar Status de Troca e Reembolso                                                                 |
| **Função**         | Permite que o cliente acompanhe o andamento de suas solicitações de troca ou reembolso.                      |
| **Atores**         | Cliente                                                                                                        |
| **Pré-condição**   | O cliente deve ter enviado uma solicitação anteriormente.                                                     |
| **Pós-condição**   | O sistema exibe o status atualizado da solicitação.                                                           |
| **Fluxo principal**| 1. Cliente acessa “Minhas Solicitações”.<br>2. Seleciona uma solicitação.<br>3. Sistema exibe status atual.    |
| **Fluxo de exceção**| Solicitação não encontrada → sistema exibe mensagem informando ausência de registros.                        |


### UC12 - Aprovação/Recusa de Trocas e Reembolsos

| Campo              | Descrição                                                                                                                  |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC12 - Aprovação/Recusa de Trocas e Reembolsos                                                                             |
| **Função**         | Permite que o administrador aprove ou recuse solicitações enviadas por clientes.                                           |
| **Atores**         | Administrador                                                                                                               |
| **Pré-condição**   | O administrador deve estar logado e existirem solicitações pendentes.                                                      |
| **Pós-condição**   | O sistema atualiza o status da solicitação e notifica o cliente.                                                           |
| **Fluxo principal**| 1. Administrador acessa a lista de solicitações.<br>2. Visualiza os detalhes.<br>3. Escolhe entre “Aprovar” ou “Recusar”.<br>4. Sistema atualiza o status. |
| **Fluxo de exceção**| Falha ao carregar dados → sistema exibe erro e impede a decisão até nova tentativa.                                       |


### UC13 - Gerenciamento de Produtos e Fornecedores

| Campo              | Descrição                                                                                                                         |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC13 - Gerenciamento de Produtos e Fornecedores                                                                                   |
| **Função**         | Permite que o administrador adicione, edite ou remova produtos e fornecedores via aplicativo administrativo.                      |
| **Atores**         | Administrador, Fornecedor                                                                                                                     |
| **Pré-condição**   | O administrador deve estar autenticado no sistema.                                                                                 |
| **Pós-condição**   | O sistema reflete as alterações realizadas na base de produtos e fornecedores.                                                    |
| **Fluxo principal**| 1. Administrador acessa a seção de gerenciamento.<br>2. Escolhe “Produtos” ou “Fornecedores”.<br>3. Adiciona/edita/exclui registros.<br>4. Salva alterações. |
| **Fluxo de exceção**| Dados inválidos ou campos obrigatórios em branco → sistema exibe mensagem de erro e impede salvamento.                          |


### UC14 - Avaliar Produtos

| Campo              | Descrição                                                                                                                        |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| **Identificação**  | UC14 - Avaliar Produtos                                                                                                           |
| **Função**         | Permite que o cliente avalie produtos adquiridos, atribuindo nota e comentário via aplicativo.                                   |
| **Atores**         | Cliente                                                                                                                           |
| **Pré-condição**   | O cliente deve ter recebido o produto relacionado ao pedido.                                                                     |
| **Pós-condição**   | O sistema armazena a avaliação e a exibe no produto correspondente.                                                              |
| **Fluxo principal**| 1. Cliente acessa “Meus Pedidos”.<br>2. Seleciona produto entregue.<br>3. Toca em “Avaliar Produto”.<br>4. Preenche nota e comentário.<br>5. Confirma envio. |
| **Fluxo de exceção**| Nota não preenchida → sistema exibe erro e impede envio até preenchimento obrigatório.                                          |


---

## 4. Modelo Conceitual (Perspectiva Estrutural)

O modelo conceitual foi elaborado em UML para representar as entidades do sistema, seus atributos e os relacionamentos.

![modelo_conceitual](https://github.com/user-attachments/assets/d3bee188-3768-438b-a7de-4aaf728f9ac8)

---

## 5. Descrição das Classes de Domínio

As principais classes do sistema são:

### Cliente
- Atributos: email, senha, nome, sobrenome, cpf, genero, cep, numeroEnd, dataNascimento, telefone  
- Relacionamentos: realiza pedido e avaliação, solicita troca/devolução

### Produto
- codigo, nome, descricao, preco, foto, nota.
- Relacionamentos: pertence a fornecedor, é avaliado, está nos pedidos.

### Pedido
- numero, status.
- Relacionamentos: contém produtos, pertence a cliente.

### Fornecedor
- razaoSocial, cnpj, cep, telefone.
- Relacionamentos: cadastra produtos.

### Avaliacao
- nota, foto, avaliacao.
- Relacionamentos: é feita por cliente para produto.

### TrocaDevolucao
- codigo, motivo, foto, status.
- Relacionamentos: é solicitada por cliente, analisada pelo administrador.

### Administrador
- usuario, senha.
- Relacionamentos: aprova/desaprova trocas, cadastra produtos/fornecedores.

