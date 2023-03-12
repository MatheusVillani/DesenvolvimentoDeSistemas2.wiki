# Modelo de Domínio:
### 1. Realize a modelagem de domínio para o projeto;
### 2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;

![Screenshot_593](https://user-images.githubusercontent.com/111436125/224564409-6af8e598-fffc-4307-a6c3-0971de580d14.png)

### 3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

Cenário: O usuário do aplicativo precisa se tornar um cliente dentro do sistema, iniciando um processo de venda do produto de determinada loja tendo em mente que esse produto possa ter diversas quantias e diversos modelos, além de ser necessário a inclusão de todos os meios de pagamentos disponíveis pelo software e pela loja.

Utilizamos um padrão de analise sobre E-commerce e outro sobre processamento de vendas para usarmos como base. Realizando algumas adições e alterações para o encaixe do projeto, onde durante a analise do modelo e do contexto do nosso projeto foi percebido que seria necessário criarmos tanto a classe “Usuario” quanto a “Cliente”, já que o usuário seria aquele agente que utilizaria o nosso software e o cliente a pessoa que comprasse de lojas seus produtos desejados. 