# Uso do diagrama de componentes para representar módulos/componentes do sistema.

### 1. Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.
### 2. Atualizar a Wiki do projeto com o novo artefato.

![Screenshot_780](https://github.com/MatheusVillani/DesenvolvimentoDeSistemas2/assets/111436125/5123823b-0b35-44ad-984f-de3237d73b62)

Foi criado o componente banco de dados **(BancoDados)** já que ele seria fundamental tendo em mente que é necessário acessar e manipular diversos dados. Assim vimos que precisaríamos ligar o gerador de móveis **(GeradorMoveis)**, gerenciador de estoque **(GerenciadorEstoque**) e usuários **(User)** porque:

**- GeradorMoveis:** O gerador de móveis pode precisar acessar informações sobre móveis existentes, catálogos, descrições, imagens e disponibilizar seu modelo para realização da projeção.<br>
**- GerenciadorEstoque:** O gerenciador de estoque requer informações atualizadas sobre os níveis de estoque, detalhes do produto, localização e disponibilidade.<br>
**- User:** O user lida com a interação direta do usuário com o sistema. Pode envolver autenticação, registro de informações pessoais, histórico de compras, preferências ou o tipo do usuário.<br>

O componente User precisa diferir se o usuário cadastrado é um administrador de loja **(ADMLoja)** ou um cliente **(Cliente)**, dado que o administrador tem acesso aos dados da loja e seus produtos, sendo concebidos privilégios de administração, já o cliente é apenas um usuário comum que usa as funções do aplicativo.<br>
Decidimos ligar cliente a pedido **(Pedido)** porque ele inicia a relação entre as informações do pedido e os itens selecionados pelo cliente. O carrinho **(Carrinho)** pode ser um componente responsável por armazenar temporariamente os itens selecionados pelo cliente antes de finalizar o pedido. O carrinho também pode fornecer funcionalidades como adicionar, remover ou atualizar itens no pedido.

O gerenciador de estoque **(GerenciadorEstoque)** está ligado ao gerenciamento de vendas **(GerenciamentoVendas)** para garantir a disponibilidade dos produtos durante o processo de vendas. Ele fornece informações sobre o estoque atual, como quantidade disponível, localização dos produtos, status de reposição, entre outros.<br>
Por sua vez, o gerenciamento de vendas está conectado ao componente de pagamento (Pagamento) para viabilizar a conclusão da transação. Após o cliente selecionar os produtos desejados, o gerenciamento de vendas é responsável por calcular o valor total da compra e iniciar o processo de pagamento.