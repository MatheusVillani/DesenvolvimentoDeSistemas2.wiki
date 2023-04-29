# Diagrama de sequencia

### 1. Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
### 2. Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
#
![diagrama](https://user-images.githubusercontent.com/111436125/235320355-5a2ecfbe-f3d1-4ec8-8180-3858f7776433.jpg)

#

### 3. Descreva como os padrões foram aplicados e o motivo de sua utilização.
**A modelagem mostra a ação de projetar móvel**

Discutindo como deveríamos fazer o diagrama de sequencia, concluímos que seria necessário a utilização do **Controlador** já que precisaríamos controlar a sequência de eventos e interações que ocorrem entre os objetos envolvidos no diagrama.

Percebemos também a necessidade de um **Criador** já que caso não utilizássemos esse padrão nosso diagrama poderia ficar com uma **Coesão Baixa**, logo com a criação do objeto "ProjecaoMovel" a modelagem ficou com uma **Maior Coesão** onde facilitou na compreensão do projeto.

Além disso com a criação da "ImagemFinal", percebemos a utilização de um **Acoplamento Baixo**, tendo em mente que o "ControladorProjecao" envia uma mensagem para "ProjecaoMovel" geraImagem; "ProjecaoMovel" é responsável por criar "ImagemFinal". Dessa forma não temos um objeto sendo passado como parâmetro, reduzindo os impactos caso ocorra alguma modificação.




