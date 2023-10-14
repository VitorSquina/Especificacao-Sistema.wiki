# <p align="center">UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ</p>
# 
<p align="center"> ESCOLA POLITÉCNICA</p> <br> <p align ="center"> Título: "SISTEMA DE GERENCIA DE ESTABELECIMENTOS- SGDE"


<br>
<br>



-> EQUIPE <br>
-> ENGENHEIRO = VITOR MATHEUS SQUINA<br>
-> DESENVOLVEDOR = VITOR MATHEUS SQUINA<br>
## 
XAXIM 10/10/2005

# 1.INTRODUÇÃO

##  1.1 Resumo do Projeto (Descrição textual)
O "SISTEMA DE GERENCIA DE ESTABELECIMENTOS- SGDE" se refere ao controle do processo de compra e venda, emissão de notas fiscais gerenciamento de estoque controle fiscal de clientes de funcionários de valores de saída e de entrada, gerenciamento de ponto de venda (PDV) estatísticas e relatórios gerais

objetivo desse sistema é facilitar o processo de gerenciamento e administração de estabelecimentos.
## 
## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
Uma combinação de DELPHI, FIREBIRDY e JAVASCRIPT(WEB) para desenvolver um sistema viável e de rápido processamento. Hardware necessário: Um computador que poderá ser usado como servidor terminal e ponto de venda ao mesmo tempo, dependendo das demandas e necessidades do usuário, o Hardware ideal varia conforme as necessidades do usuário, mais num gerar um microcomputador equipado com 8gb de memoria ram, sdd de 256 GB e um processador i3 10gen seria o ideal para atingir a grande maioria dos usuarios;

*DELPHI*

IDE. Visual Studio Code; DELPHI para desenvolvimento de interfaces de usuário interativas desenvolvimento de telas gerenciamento de dados

*JAVASCRIPT*

IDE. Visual Studio Code; Javascript para desenvolvimento web e estruturação de telas interativas para o usuario

*FIREBIRDY*

IDE. EMS; usando para gerenciamento de banco de dados

Desenvolvedor Full Stack, Desenvolvedor Mobile, Desenvolvedor de Banco de Dados, Engenheiro-Arquiteto de Software, Analista de Testes, gerente de suporte 
## 
## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
## 

### Operação em Computadores:
### TODOS OS REQUISITOS DE HARDWARE VARIAM CONFORME AS NESCESSIDADES DO CLIENTE PODENDO SER INFERIORES OU SUPERIORES AS CITAS ABAIXO

Hardware: Processador Intel Core i3 10gen, 8 GB de RAM, disco rígido de 256 GB. Sistema Operacional: Windows 11,10,8,7 

Operação para Dispositivos Móveis:
Hardware: Processador mediateck, 2 GB de RAM, armazenamento interno de 64 GB. Sistema Operacional: Android Banco de Dados: a definir. Linguagens de Programação: javaScript;

Operação para Servidores Web:
Hardware: Servidores em nuvem. Sistema Operacional: WINDOWS: banco: FireBirdy. Linguagens de Programação: Banco de Dados: fireBirdy. Linguagens de Programação: DELPHI, JAVASCRIPT; A plataforma de operação deve ser suficiente para atender o numero de terminais e pontos de vendas do estabelecimento
## 
## 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)

-> PDV - Ponto de venda (caixa)<br>
-> SERVIDOR - Maquina que é responsável por gerenciar os dados de toda a empresa<br>
-> PINPAD/POS - Maquininha de cartão<br>
-> Sangria = Procedimento de retirar dinheiro do caixa<br>
-> Suprimento = Procedimento de inserir dinheiro no caixa<br>
## 
## 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Modo de operação baseado em interface gráfica de usuário (GUI): o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas.

Modo de operação baseado em aplicativos móveis: o sistema é acessado por meio de um aplicativo móvel instalado em um dispositivo móvel. os usuários interagem com o sistema por meio da interface do aplicativo. Exemplo: o aplicativo móvel da controle de estoque de venda e de conferencia de preços 
### 
### 1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)

A DEFINIR<BR>
### 
## 
## 1.6 Funções do produto 
No geral, o sistema deve fazer:<br>

TERMINAL<br>
   R1.0 Abrir o sistema e logar com usuário e senha;<br>
   R1.1 Selecionar a tela que o usuário ira usar, lembrando que os usuários tem perdições diferentes que são gerenciadas pelo administrador;<br>
   R1.2 *TELA DE ENTRADA DE NOTAS*;<br>
   R1.3 Utilizar as funções para dar entrada na nota; <br>
   R1.4 Acompanhar o estoque do itens; <br>
   R1.5 *Cadastro de itens*; <br>
   R1.7 Cadastrar os itens com preço código etc; <br>
   R1.8 gerenciar as entradas e saídas do sistema; <br>
   R1.9 acompanhar o estoque e validar a necessidades de compra de itens; <br> 
   R1.10 Controlar o consumo de matéria prima; <br>
   R1.11 Conhecer o número de clientes atendidos; <br>
   R1.12 cadastrar e ter relatórios de clientes; <br>
   R1.13 Administrar as contas a receber e contas a pagar; <br>
   R1.14 Emissão de boletos; <br>
   R1.15 Gerar e administrar notas fiscais; <br>

PDV

   R2.1 Registrar os itens a serem vendidos;<br>
   R2.2 informar a forma de pagamento;<br>
   R2.3 Gerar o cupom e validar na sefaz;<br:
   R2.4 Consultar preços dos itens;<br>
   R2.5 Gerar vales;<br>
   R2.6 Realizar Sangrias;<br>
   R2.7 Realizar suprimentos;<br>
   R2.8 Gerar relatórios de vendas; <br>
   R2.9 Enviar os dados para o retaguarda para controle;<br>

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)

*Clientes:*<br>
Os clientes terão acesso ao estabelecimento podendo entrar e sair do estabelecimento, selecionar os itens que pretende comprar e em seguida levar até o caixa para poder efetivar a compra, o cliente pode ser qualquer pessoa que estejam interessadas a comprar no estabelecimento.<br>

*OPERADOR DE CAIXA*<br>
O operador de caixa vai ter o acesso ao sistema de venda onde poderá informar os itens que serão vendidos selecionar o método de pagamento que sera informado e efetivado pelo usuário, o operador também poderá realizar suprimentos e sangrias no caixa todos os dados do caixa serão enviadas para o retaguarda.>br>

*GERENTE DE SISTEMA*<br>
O gerente ou responsável por partes especificas do sistema poderão, dar entrada em notas movimentando estoque, analisar as vendas e compras, a quantidade de itens em estoque, criar promoções, gerar notas de vendas para outras empresas, gerenciar os usuários limitando os acessos.<br>
## 
## 1.8 Restrições (Lei Geral de proteção de dados, etc...)
A DEFINIR <br>
## 
## 1.9 Hipóteses de trabalho (Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e de subsistemas
A DEFINIR <br>
## 
# 2 Requisitos específicos
## 2.1 Interfaces externas
## 
### 2.1.1 O sistema possui a entrada de notas de onde o sistema consegue alimentar os cadastros de itens e alimentar os estoques conseguindo assim gerar relatórios e administrar o sistema de forma mais precisa. <br>

saída do sistema seriam as notas e cupons fiscais que podem ser emitidos no sistema.<br>

###
### 2.1.2 Requisitos para interfaces gráficas de usuário
A DEFINIR 
## 
## 2.2 Requisitos funcionais
## 
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/imagem_2023-10-14_093205425.png?raw=true)
<br>
@startuml
left to right direction
actor Cliente as c


rectangle SistemaDeVenda {<br>
  usecase "Efetuar as compra" as uc1<br>
  usecase "Escanear os itens" as uc2<br>
  usecase "Calcular a venda" as uc3<br>
  usecase "Formar o Pagamento" as uc4<br>
  usecase "Empacotar os Itens" as uc5<br>
  usecase "Acessar o Estabelecimento" as uc6<br>
}<br>
<br>
uc6 - uc1<br>
c -> uc6<br>
<br>
<br>
uc1 .. uc2<br>
<br>
uc3 - uc2<br>
uc3 -> uc4<br>
c .. uc4<br>
<br>
uc2 --> caixa<br>
uc3 --> caixa<br>
uc4 --> caixa<br>
uc5 --> empacotador<br>
uc4 -> uc5<br>
<br>
caixa --> uc5<br>
@enduml<br>


<br>
Descrição:<br>
<br>
Sistema Básico do processo de vendas de um mercado:<br>
<br>
Primeiro o cliente adentra o estabelecimento e seleciona os itens que interesse de compra, após isso ele se direciona até o caixa onde ocorre o procedimento de:<br>

Escanear os itens - Caixa<br>
calcular a censa - Caixa<br>[2.2.2.1 Caso de Uso expandido "Solicitar Lanche":](https://github.com/radamesp7/UnoEngenharia-I-2023/wiki#2221-caso-de-uso-expandido-solicitar-lanche)
Informar forma de pagamento e ser computado no sistema - Cliente, Caixa<br>
Empacotar os itens - Empacotador<br>

NÃO CONSEGUI COLOCAR IMAGEM
### 
### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
### 
### 2.2.2.1 Caso de Uso expandido "Solicitar Lanche"
### 
### 2.2.2.2 Modelagem UML do Caso de Uso expandido 
### 
## 2.3 Requisitos não funcionais
## 
### 2.3.1 Requisitos de desempenho
### 
### 2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)]
### 
### 2.3.3 Restrições ao desenho
### 
### 2.3.4 Atributos de Qualidade
### 
## 2.4 Objetos/Classes
## 
### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)]
### 
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso)
### 
### 2.4.3 Contratos (das Operações do DSS)
### 
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos)
### 
# 3 Análise de UCP




<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Usuários
        </th>
        <th style="width: 25%; border: 2px solid black;">
            Descrição
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Clientes:
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Os usuários finais que acessam o sistema para fazer pedidos de lanches. Os clientes terão acesso a funcionalidades específicas do sistema, como visualizar o cardápio, fazer pedidos, acompanhar o status dos pedidos e fazer pagamentos. Os clientes podem usar o sistema com frequência variável, dependendo de sua preferência e necessidade de fazer pedidos de lanches. Podem variar em nível de instrução, desde usuários com nível básico, até usuários com nível de instrução mais elevado. Conhecimento básico sobre o processo de fazer pedidos de lanches, como selecionar itens, personalizar pedidos e acompanhar o status dos pedidos.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Atendentes/Cozinheiro/as
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Os funcionários responsáveis por receber os pedidos dos clientes e gerenciar o processo de preparação e entrega dos lanches. Os atendentes terão acesso a funcionalidades adicionais, como confirmar pedidos, atualizar o status dos pedidos e gerenciar o estoque. Os atendentes usarão o sistema de forma contínua durante o horário de trabalho para gerenciar os pedidos e o fluxo de trabalho. Nível de instrução médio ou equivalente. Bom conhecimento do processo de negócio de atendimento de pedidos de lanches e sejam proficientes em informática para realizar suas tarefas diárias.
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Caixa(Gerentes)
            </td>
            <td style="width: 25%; border: 2px solid black;">
                Os responsáveis pela supervisão e administração do sistema, gerenciando o estoque, preços, relatórios e outras tarefas relacionadas. Os gerentes terão permissões mais amplas, podendo acessar todas as funcionalidades do sistema, incluindo a administração de usuários, relatórios e configurações gerais. Os gerentes usarão o sistema regularmente para monitorar as operações, gerar relatórios e tomar decisões relacionadas ao negócio.  Nível de instrução mais elevado, como graduação ou experiência profissional relevante. Proficiência no processo de negócio e proficiência em informática. Amplo conhecimento do processo de negócio, incluindo operações, finanças e relatórios. Devem ter boa proficiência em informática para gerenciar efetivamente o sistema e suas configurações.
            </td>
        </tr>
    </tbody>
</table>


