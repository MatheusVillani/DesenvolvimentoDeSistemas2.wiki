# Levantamento de requisitos:

### 1. Utilize os artefatos produzidos até agora para realizar o levantamento dos principais requisitos do sistema proposto;
### 2. Vocês podem realizar uma coleta colaborativa entre os componentes do grupo. Experimente fazer uma rodada sozinhos, levem seus requisitos para a reunião e definam os requisitos de forma colaborativa.
#
**Nosso sistema de projeção e compra de móveis necessita dos seguintes requisitos:**
#### Requisitos Funcionais ####
* O usuário seleciona uma imagem ou tira uma foto a qual deseja projetar o móvel.

* O usuário seleciona o modelo desejado.

* O usuário visualiza o resultado da projeção e escolhe se deseja editar o modelo ou manter.

* O usuário solicita o salvamento da imagem.

* O usuário seleciona se deseja comprar o móvel escolhido.

* A loja deve cadastrar e atualizar os produtos disponíveis.
#
* O sistema carrega a lista de modelos disponíveis.

* O sistema deve possibilitar a edição do modelo.

* O sistema deve permitir a pré-visualização do móvel.

* O sistema deve gravar a imagem modificada.

* O sistema deve registrar o controle do estoque.

* O sistema deve emitir a nota fiscal caso seja realizada uma compra.
#
#### Requisitos Não Funcionais ####
**Segurança**
* O sistema deve ser protegido contra acesso não autorizado.
* O sistema não permitirá cache de cartão para compra.
* A cada mês a senha do usuário será expirada e precisará ser renovada.
* Necessita-se de credenciais seguras para acessar o sistema e suas informações.

**Usabilidade**
* O sistema deve ser acessível em diferentes aparelhos como celular, tablets, computadores etc.
* O sistema deve ser fácil de usar e entender.
* O sistema deve ter inicialmente pequenas instruções de como usa-lo.
* O tempo do carregamento do modelo deve durar no máximo 5 segundos.

**Desempenho**
* O tempo de carregamento de cada aba do sistema deve ser de no máximo 3 segundos.
* O sistema deve ser capaz de suportar um grande número de usuários.
* O sistema deve gerenciar com facilidade uma grande quantia de dados.
* O sistema deve estar disponível 24hrs.
#
# Especificação de requisitos:

### 1. Os requisitos do sistema devem ser formalizados em uma especificação de requisitos;
### 2. O template das especificações suplementares pode ser utilizado para construir a especificação;

| Versão  | Data | Descrição | Autor|
| ------------- | ------------- | ------------ | ------------ |
| Minuta da concepção  | 18/03/2023  | Primeira minuta. A ser refinada, principalmente durante a elaboração. | Matheus Villani, Vitor Akira |

**Introdução**

Especificação suplementar do sistema, visando o entendimento e suas funcionalidades.

**Segurança**
* Os usuários devem confirmar o código que é mandado por e-mail todo mês.
* Só é permitido a criação de uma conta por e-mail, CPF e CNPJ.
* Na compra de qualquer produto é necessário repetir os documentos de registro.

**Usabilidade**

**Fatores Humanos**
* O cliente será capaz de projetar o móvel desejado na foto desejada, dessa forma: 
* Deverá haver a correção das cores de acordo com o daltonismo informado.
* O texto deve ser facilmente visível dependendo de seu aparelho.
* A interface deve ser fácil de usar com menus claros e instruções detalhadas para cada etapa do processo de compra.

**O aplicativo é multiplataforma.**
* É possível acessá-lo em dispositivos Android, IOS e Tablets.

**Confiabilidade**

**Disponibilidade**
* Os servidores e base de dados do aplicativo devem mantê-lo disponível e atualizado frequentemente para que, assim, seja possível realizar buscas e obter dados atualizados.
* O pagamento pelo sistema deve ser seguro e confiável.
* O sistema deve funcionar 24 horas por dia e 7 dias na semana, quando existir o acesso à internet.

**Segurança do armazenamento de dados**
* As informações pessoais como CPF, nome e número do cartão ou endereço são restritos apenas ao próprio usuário.

**Garantia no pagamento**
* Garantia que será cobrado apenas o valor dos móveis escolhidos.
* A nota fiscal de todos os móveis comprados será emitida.
* Ao ocorrer falha no pagamento, o sistema deve sugerir outras formas ou a devolução do produto.

**Desempenho**
* No sistema, após escolhida a foto e o móvel que deseja projetar, a projeção deverá ser exibida em até 5 segundos.
* A adição de algum móvel pelo usuário empresa terá tempo máximo de 3 segundos por móvel.
#
[especificacao_complementar_TG3.docx](https://github.com/MatheusVillani/DesenvolvimentoDeSistemas2/files/11009257/especificacao_complementar_TG3.docx)
#
### 3. Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso.

#
### 4. Crie seções para descrever os requisitos não funcionais;





