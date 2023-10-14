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

## 1.INTRODUÇÃO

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