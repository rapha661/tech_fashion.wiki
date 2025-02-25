# Modelo de Negócio - E-commerce de Fast Fashion

## 🔹 Introdução
Este projeto documenta os processos de negócio de um modelo de e-commerce de fast fashion baseado na Shein. A modelagem foi realizada para representar o fluxo de trabalho de cada processo essencial.

## 🔹 Estrutura dos Processos
Os processos foram divididos em cinco categorias principais:

1. **Cadastro e Login** – Garante que os usuários possam se registrar e acessar a plataforma.  
2. **Aquisição e Gestão de Produtos** – Relação com fornecedores, compra de produtos e controle de qualidade.  
3. **Processo de Compra** – Engloba a navegação do cliente, adição de produtos ao carrinho e finalização do pedido.  
4. **Logística e Entrega** – Abrange separação no estoque, envio, rastreamento e confirmação da entrega.  
5. **Pós-Venda** – Gestão de trocas, reembolsos e análise de feedback dos clientes.

Cada um desses processos pode ser documentado em páginas individuais nesta Wiki ou em uma única página, conforme sua preferência.

---

## Processos de Negócio

### 🔹 Cadastro e Login
Este processo cobre o registro de novos usuários e o login no sistema.

#### **Tabela de Detalhamento**

| Nome da Tarefa              | Dados de Entrada                  | Dados de Saída                      | Detalhamento da Tarefa                                                                             |
|-----------------------------|-----------------------------------|-------------------------------------|-----------------------------------------------------------------------------------------------------|
| Início do Cadastro          | Nome, E-mail, Senha, Telefone     | Dados preenchidos no sistema        | O cliente acessa o site e inicia o cadastro preenchendo o formulário com suas informações pessoais. |
| Validação dos Dados         | Nome, E-mail, Senha, Telefone     | Cadastro Aprovado ou Rejeitado      | O sistema verifica se os dados estão corretos e se o e-mail já está cadastrado.                     |
| Confirmação de Cadastro     | Código de Verificação (enviado por e-mail) | Conta Ativada           | O cliente recebe um e-mail com um código de verificação e deve confirmá-lo para ativar a conta.    |
| Login do Cliente            | E-mail e Senha                    | Acesso ao sistema                   | O cliente insere suas credenciais para acessar a conta.                                             |
| Recuperação de Senha (opcional) | E-mail ou Telefone            | Nova senha gerada                   | Caso o cliente tenha esquecido a senha, um código de redefinição é enviado para e-mail ou telefone. |

**Diagrama:** 
 
![diagrama_cadastro_login](https://github.com/user-attachments/assets/21d2b5cf-a53a-49b8-8c41-d054c6d6403c)

---

### 🔹 Aquisição e Gestão de Produtos
Processo responsável pela seleção de fornecedores, compra de produtos e controle de qualidade.

#### **Tabela de Detalhamento**

| Nome da Tarefa               | Dados de Entrada                                | Dados de Saída                             | Detalhamento da Tarefa                                                                                    |
|------------------------------|-------------------------------------------------|--------------------------------------------|------------------------------------------------------------------------------------------------------------|
| Pesquisa de Tendências       | Análise de mercado, demanda                     | Lista de produtos sugeridos                | A equipe de compras pesquisa tendências e demandas do mercado para decidir quais produtos adquirir.        |
| Seleção de Fornecedores      | Catálogo de fornecedores                        | Lista de fornecedores aprovados            | Avaliam qualidade, preço, prazo de entrega, entre outros critérios, para aprovar ou reprovar fornecedores. |
| Negociação de Preços e Prazos| Produtos desejados, condições comerciais        | Contrato fechado                           | Empresa e fornecedor negociam valores, prazos de entrega e condições de pagamento.                         |
| Realização do Pedido         | Produtos e quantidades definidas               | Pedido enviado ao fornecedor               | O pedido formal é enviado ao fornecedor para produção e envio.                                            |
| Controle de Qualidade        | Produtos recebidos                              | Produtos aprovados ou rejeitados           | Após o recebimento, é feita uma inspeção para verificar se estão dentro dos padrões exigidos.              |
| Armazenamento no Estoque     | Produtos aprovados                              | Produtos cadastrados e disponíveis para venda | Os produtos aprovados são registrados no sistema e armazenados para venda.                               |

**Diagrama:** 

![diagrama_aquisicao_logistica](https://github.com/user-attachments/assets/bb6770ca-7658-4610-b1e3-d0d9fbdf63ec)

---

### 🔹 Processo de Compra
Fluxo que envolve a navegação no site, adição de produtos ao carrinho e checkout.

#### **Tabela de Detalhamento**

| Nome da Tarefa        | Dados de Entrada                 | Dados de Saída                    | Detalhamento da Tarefa                                                                              |
|-----------------------|----------------------------------|-----------------------------------|------------------------------------------------------------------------------------------------------|
| Navegação no Site     | Cliente acessa o site            | Página de produtos carregada       | O cliente navega pelas categorias e busca os produtos desejados.                                     |
| Seleção de Produtos   | Escolha do cliente               | Produtos adicionados ao carrinho   | O cliente seleciona os itens que deseja e os adiciona ao carrinho de compras.                        |
| Checkout              | Produtos no carrinho             | Pedido criado                      | O cliente revisa os itens, insere dados de pagamento e inicia a finalização da compra.               |
| Pagamento             | Dados de cartão/pix/boleto       | Pagamento aprovado ou rejeitado    | O sistema processa a transação financeira e valida o pagamento.                                      |
| Confirmação do Pedido | Pedido processado                | Número do pedido e status atualizado | O cliente recebe a confirmação da compra e os detalhes do pedido (código de rastreio, etc.).        |

**Diagrama:**  

![diagrama_compra](https://github.com/user-attachments/assets/430eb66b-6778-4a2e-a2c7-ed8a6541a6ac)

---

### 🔹 Logística e Entrega
Trata do envio do pedido, rastreamento e confirmação da entrega ao cliente.

#### **Tabela de Detalhamento**

| Nome da Tarefa             | Dados de Entrada            | Dados de Saída                       | Detalhamento da Tarefa                                                                           |
|----------------------------|-----------------------------|--------------------------------------|-------------------------------------------------------------------------------------------------|
| Separação dos Produtos     | Pedido confirmado          | Produtos separados para embalagem    | Os itens são localizados no estoque e organizados para envio.                                    |
| Embalagem dos Produtos     | Produtos separados         | Produtos embalados e etiquetados     | Os itens são embalados com cuidado para evitar danos no transporte.                              |
| Envio para Transportadora  | Produtos embalados         | Produto em trânsito                  | A transportadora recebe os itens e inicia o processo de envio até o cliente.                     |
| Rastreamento do Pedido     | Código de rastreio         | Status de entrega atualizado         | O cliente recebe atualizações sobre a localização do pedido durante o transporte.               |
| Entrega ao Cliente         | Produto em trânsito        | Produto entregue                     | O pedido é entregue no endereço informado.                                                       |
| Confirmação de Entrega     | Cliente recebe o produto   | Entrega confirmada                   | O sistema registra que o pedido foi recebido com sucesso.                                        |

**Diagrama:**  

![diagrama_compra](https://github.com/user-attachments/assets/ee3af1f4-e22e-45df-bdbc-351978cc9f76)

---

### 🔹 Pós-Venda
Gerenciamento de trocas, reembolsos e análise do feedback dos clientes para melhoria contínua.

#### **Tabela de Detalhamento**

| Nome da Tarefa                       | Dados de Entrada           | Dados de Saída                              | Detalhamento da Tarefa                                                                             |
|--------------------------------------|----------------------------|---------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Solicitação de Troca/Devolução       | Produto recebido          | Pedido de troca ou reembolso               | O cliente não está satisfeito e solicita a devolução ou troca do produto (tamanho, defeito etc.).   |
| Análise do Pedido                    | Solicitação do cliente    | Pedido aprovado ou rejeitado               | O sistema verifica se a solicitação atende aos critérios (prazo, condições de uso, política etc.).  |
| Processamento de Troca/Reembolso     | Pedido aprovado           | Produto substituído ou reembolso efetuado   | É feita a troca (postagem de um novo produto) ou o processamento do reembolso.                     |
| Feedback do Cliente                  | Experiência do cliente    | Avaliação e melhorias contínuas             | O cliente avalia a experiência, e a loja mapeia pontos de melhoria para aperfeiçoar seus serviços.  |

**Diagrama:**  

![diagrama_pos_venda](https://github.com/user-attachments/assets/02b148f6-6acc-48fd-ad5e-83cf217b3f53)

---

## Conclusão
Com esses processos documentados, é possível ter uma visão clara do **fluxo de trabalho** do e-commerce de fast fashion, identificando cada etapa, seus responsáveis e os pontos críticos de decisão.
