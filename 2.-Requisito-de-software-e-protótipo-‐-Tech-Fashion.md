# Requisito de software e protótipo ‐ Tech Fashion

## 1. Modelo de Processo de Software

**Modelo Escolhido:** Modelo Incremental

**Justificativa:**  
O sistema da loja envolve múltiplos módulos integrados, como cadastro/login, compras, logística, pós-venda e gestão de fornecedores. O modelo incremental permite o desenvolvimento por etapas, começando pelas funcionalidades essenciais e evoluindo gradualmente. Cada incremento pode ser testado e validado com stakeholders, o que reduz riscos e facilita ajustes. A especificação dos requisitos funcionais será feita por meio da técnica de Histórias de Usuário, o que facilita a priorização, clareza e comunicação com os envolvidos.

---

## 2. Stakeholders e Impacto no Sistema

| Stakeholder             | Impacto no Sistema                                                      |
|-------------------------|-------------------------------------------------------------------------|
| Cliente                 | Realiza cadastro, compras, rastreio e solicita trocas/reembolsos.       |
| Fornecedor (Dropshipping) | Recebe pedidos e envia diretamente ao cliente.                        |
| Administrador do Sistema | Controla usuários, produtos, fornecedores e oferece suporte.          |

---

## 3. Técnica de Coleta de Requisitos

**Técnica Escolhida:** Histórias de Usuário

**Justificativa:**  
Facilidade e agilidade em levantar os requisitos para ambas as partes.

---

## 4. Requisitos Funcionais

RF01. Cadastro e login de clientes com validação.  
RF02. Visualização e busca de produtos no catálogo.  
RF03. Adição de produtos ao carrinho e finalização de compras.  
RF04. Escolha de forma de pagamento.  
RF05. Receber atualizações de envio do fornecedor.  
RF06. Rastrear pedido em tempo real.  
RF07. Solicitação de troca ou devolução.  
RF08. Aprovação/recusa de trocas e reembolsos pela administração.  
RF09. Gerenciamento de produtos e fornecedores pela administração.
RF10. Avaliação de produtos.  

---

## 5. Requisitos Não Funcionais

| Categoria         | Requisito                                                                 |
|-------------------|---------------------------------------------------------------------------|
| Performance       | Resposta em até 2 segundos para consultas comuns.                         |
| Segurança         | Senhas com hash seguro; comunicação com HTTPS.                           |
| Disponibilidade   | Sistema disponível 99% do tempo.                                          |
| Usabilidade       | Interface mobile, simples e intuitiva para a melhor experiência do cliente |
| Interoperabilidade| Integração com API de pagamento e sistema de logística.                   |
| Operacionais      | Sistema hospedado em nuvem, acessado via navegador.                      |

---

## 6. Regras de Negócio

RN01. A loja não possui estoque próprio; os pedidos são enviados por fornecedores.  
RN02. Cancelamento só é permitido antes do envio pelo fornecedor.  
RN03. Produto indisponível resulta em cancelamento automático do pedido e reembolso automático.  
RN04. Prazo de entrega é informado conforme fornecedor.  
RN05. Troca ou devolução pode ser solicitada em até 7 dias úteis.  
RN06. A loja intermedia comunicação entre cliente e fornecedor.  

---

## 7. Requisitos em Forma de Histórias de Usuário

### Cadastro/Login
- Como cliente, quero me cadastrar no sistema para poder realizar compras.  
- Como cliente, quero recuperar minha senha caso eu a esqueça.  

### Compras
- Como cliente, quero visualizar produtos para decidir o que comprar.  
- Como cliente, quero adicionar produtos ao carrinho para organizá-los antes da compra.  
- Como cliente, quero escolher a forma de pagamento mais conveniente no checkout.  

### Pós-venda
- Como cliente, quero solicitar a troca de um produto defeituoso de forma prática.  
- Como cliente, quero avaliar qual foi a qualidade do processo da minha compra e do meu produto.
- Como loja, quero avaliar pedidos de troca para decidir se aprovo ou não. 
- Como cliente, quero acompanhar o status da entrega do meu pedido.  

### Administração
- Como administrador, quero cadastrar e gerenciar os produtos e fornecedores disponíveis. 
- Como administrador, quero acompanhar todos os fornecedores presentes na loja.
- Como administrador, quero acompanhar todos os pedidos e seu andamento. 

## 8. Protótipos de Telas

Para acessar o protótipo interativo, clique no link abaixo:

🔗 [Visualizar no Figma usuário](https://www.figma.com/proto/leGP22M8E90Or5NsPmodTO/Projeto-Engenharia-Software?node-id=7-2&p=f&t=bZDzdZfeBNgl1cPR-0&scaling=contain&content-scaling=fixed&page-id=0%3A1)

🔗 [Visualizar no Figma administrador](https://www.figma.com/proto/leGP22M8E90Or5NsPmodTO/Projeto-Engenharia-Software?node-id=139-342&p=f&t=bZDzdZfeBNgl1cPR-0&scaling=min-zoom&content-scaling=fixed&page-id=133%3A688&starting-point-node-id=139%3A342)

