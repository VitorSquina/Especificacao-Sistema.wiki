Welcome to the Especificação-Sistema wiki!


 1.1 Resumo do Projeto (Descrição textual)
  * VISÃO GERAL<br>
     O sistema VtrSolution tem como principal objetivo tornar visível todos os processos que estão sendo gerados no estabelecimento
     com o intuito de tornar o processo mais intuitivo e de fácil acesso para melhor compreensão e administração abrangendo todos os setores do 
     estabelecimento 💻👨‍💻👩‍💻<br>

  * Clientes<br>
     O sistema ira atender gerentes ou proprietários de micro a grandes empresas que desejem ter um controle maior sobre os setores de sua empresa.🏭🏭

  * Objetivo
    Facilitar o controle e gerenciamento da empresa;🎛️<br>
    Apresentar maior visibilidade aos setores da empresa;👀<br>
    Gerar e manipular relatórios sobre o estoque e a venda do estabelecimento; 📃📄<br>

  * Funções<br>
   Gerar relatorios;📄<br>
   Administrar estoque;📦<br>
   Gerenciar a quantidade de produtos que entram no estabelecimento;📋<br>
   Controlar os produtos que saem do estoque;📤<br>
   Controlar a parte financeira com integração com sitef e gerenciamento de crediarios;💵<br>
   
# <p align="center">UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ</p>
# 
<p align="center"> ESCOLA POLITÉCNICA</p> <br> <p align ="center"> Título: "SISTEMA DE GERENCIA DE ESTABELECIMENTOS- SGDE"


<br>
<br>



-> EQUIPE <br>
-> ENGENHEIRO = VITOR MATHEUS SQUINA<br>
-> DESENVOLVEDOR = VITOR MATHEUS SQUINA<br>
## 
XAXIM 10/10/2023

# 1.INTRODUÇÃO

##  1.1 Resumo do Projeto (Descrição textual)

Visão Geral do "SISTEMA DE GERENCIAMENTO DE VENDA - SGDV":

# Visão Geral do "SISTEMA DE GERENCIAMENTO DE VENDA - SGDV"

O **SISTEMA DE GERENCIAMENTO DE VENDA - SGDV** é uma plataforma projetada para centralizar e otimizar o controle do processo de venda e o gerenciamento de estoque em estabelecimentos comerciais. Seu objetivo primordial é simplificar e aprimorar significativamente o processo de gerenciamento e administração de negócios, proporcionando uma solução integrada e eficiente.

## Características Principais

1. **Controle do Processo de Venda:**
   O SGDV oferece uma abordagem abrangente para o controle do processo de venda, desde a criação de pedidos até a conclusão da transação. A interação entre as classes `Venda`, `ItemVenda`, `Cliente` e `SistemaGerenciaVenda` garante uma experiência fluida para os clientes, simplificando a realização de pedidos, pagamentos e organização da entrega.

2. **Gerenciamento de Estoque:**
   Uma funcionalidade essencial do SGDV é o gerenciamento de estoque, assegurando que os estabelecimentos comerciais mantenham níveis adequados de produtos. A classe `Estoque`, juntamente com `Produto`, permite o monitoramento em tempo real dos níveis de estoque, prevenindo a falta de produtos e garantindo a disponibilidade necessária.

## Objetivos do Sistema

1. **Facilitar o Gerenciamento Administrativo:**
   O SGDV é projetado para simplificar as operações administrativas, oferecendo uma visão unificada das transações de venda e do estado do estoque. A classe `GerenciadorVendas` desempenha um papel crucial ao consolidar dados e fornecer informações valiosas para a administração, facilitando tomadas de decisão informadas.

2. **Otimizar Processos de Pedidos:**
   Ao facilitar a criação de pedidos e organizar a entrega de produtos, o sistema busca otimizar os processos operacionais. A classe `SistemaGerenciaVenda` coordena eficientemente as operações relacionadas a pedidos, promovendo uma interação eficaz entre clientes, produtos e vendas.

3. **Promover Eficiência no Atendimento ao Cliente:**
   Um dos principais focos do SGDV é melhorar a eficiência no atendimento ao cliente. Isso é alcançado através da simplificação do processo de compra, garantindo uma experiência positiva desde a seleção dos produtos até a entrega final.

Em resumo, o **SISTEMA DE GERENCIAMENTO DE VENDA - SGDV** representa uma ferramenta essencial para estabelecimentos comerciais, proporcionando controle abrangente sobre as operações de venda e garantindo um gerenciamento eficiente de estoque. Ao alinhar-se aos objetivos de facilitar a administração e promover a eficiência, o SGDV contribui significativamente para o sucesso e aprimoramento contínuo de estabelecimentos comerciais.

## 
## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
Uma combinação de DELPHI, e FIREBIRDY  para desenvolver um sistema viável e de rápido processamento. Hardware necessário: Um microcomputador equipado com i5 10gen com 16gb de memoria ram e 1 terabity de ssd.
*DELPHI*

IDE. Visual Studio Code; DELPHI para desenvolvimento de interfaces de usuário interativas desenvolvimento de telas gerenciamento de dados

*FIREBIRDY*

IDE. EMS; usando para gerenciamento de banco de dados

Desenvolvedor Full Stack, Analista de Banco de Dados, Engenheiro-Arquiteto de Software, Analista de Testes, gerente de suporte 
## 
## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
## 

### Operação em Computadores:
### GRANDE PARTE DOS REQUISITOS DE HARDWARE VARIAM CONFORME AS NESCESSIDADES DO CLIENTE PODENDO SER INFERIORES OU SUPERIORES AS CITAS ABAIXO

Hardware: Processador Intel Core i3 10gen, 8 GB de RAM, disco rígido de 256 GB. Sistema Operacional: Windows 11,10,8,7

## 
## 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)

-> PDV - Ponto de venda (caixa)<br>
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

R1.1  Armazenar dados sobre o produto, (marca, preço, linha, sublinha, fornecedor) <br>
R1.2  Permitir edições sobre os dados do produto (R1.1).<br>
R1.3  Armazenar informações sobre as vendas e transações no caixa.<br>
R1.4  Calcular todos as vendas no caixa e alimentar planilhas.<br>
R1.5  Gerar informações referentes as vendas em datas ou períodos específicos.<br>
R1.6  Movimentar estoque dos produtos conforme as vendas no caixa.<br>
R1.7  Gerar informações de estoques de produtos específicos ou de produtos em um geral.<br>
R1.8  Gerar promoções com data de inicio e de fim pré-determinadas, na qual os produtos tem seus valores alterados.<br>
R1.9  Gerar informações referentes as vendas dos itens dentro de uma promoção durante o período da promoção. <br> 
R1.10  Gerar cupom fiscal. <br>

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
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
                Os clientes terão acesso ao estabelecimento podendo entrar e sair do estabelecimento, selecionar os itens que pretende comprar e em seguida levar até o caixa para poder efetivar a compra, o cliente pode ser qualquer pessoa que estejam interessadas a comprar no estabelecimento.<br>
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                OPERADOR DE CAIXA
            </td>
            <td style="width: 25%; border: 2px solid black;">
                O operador de caixa vai ter o acesso ao sistema de venda onde poderá informar os itens que serão vendidos selecionar o método de pagamento que seria informado e efetivado pelo usuário, o operador também poderá realizar suprimentos e sangrias no caixa todos os dados do caixa serão enviadas para o retaguarda.<br>
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                GERENTE DE SISTEMA
            </td>
            <td style="width: 25%; border: 2px solid black;">
                O gerente ou responsável por partes especificas do sistema poderão, analisar as vendas , a quantidade de itens em estoque, criar promoções.<br>
            </td>
        </tr>
    </tbody>
</table>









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
### 2.1.1 O sistema possui a entrada de cadastro de itens e inclusão de estoques, que serão movimentadas pelas vendas no caixa. <br>

saída do sistema seriam  os cupons fiscais que podem ser emitidos no sistema.<br>

###
### 2.1.2 Requisitos para interfaces gráficas de usuário
A DEFINIR 
## 
## 2.2 Requisitos funcionais
## 
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
Descrição:<br>
<br>

o Sitema de gerenciamento funciona apartir da entrada do cliente no estabelecimento, que vai Adicionar os itens para a compra e em seguida se locomover até o caixa para iniciar o pagamento, o caixa por sua vez ira escanear os itens e informar o valor total da venda para o cliente que vai efetivar o pagamento com isso efetivar a compra, após a venda ser finalizada ele é enviada para o gerente, que vai ser responsavel por gerenciar  as vendas juntamente com os pagamentos e gerenciar o estoque dos itens do estabelecimento, além de criar promoções e as gerenciar
<br>
<br>
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/diagramas%20de%20casos%20de%20uso%20UML.png?raw=true)
<br>
@startuml
actor Cliente as C<br>
actor Caixa as CX<br>
actor Gerente as G<br>

rectangle "Sistema de Venda" {<br>
  usecase "Acessar Estabelecimento" as UC1<br>
  usecase "Iniciar Compra" as UC2<br>
  usecase "Adicionar Itens ao Carrinho" as UC3<br>
  usecase "Iniciar Pagamento" as UC4<br>
  usecase "Escanear os Itens" as UC5<br>
  usecase "Informar total da venda" as UC6<br>
  usecase "Efetivar o pagamento" as UC7<br>
  usecase "Efetivar a compra" as UC8<br>
  usecase "Gerenciar vendas" as UC9<br>
  usecase "Gerenciar pagamentos" as UC10<br>
  usecase "Gerenciar estoques" as UC11<br>
  usecase "Cria Promoções" as UC12<br>
  usecase "Gerencia Promoções" as UC13<br>
}

C --> UC1<br>
UC1 ..> UC2  : <<include>>
<br>
UC2 ..> UC3 : <<include>> <br>
UC3 ..> UC4 : <<include>> <br>
UC4 ..> CX : <<include>> <br>
CX --> UC5 : <<extend>> <br>
UC5 ..> UC6 : <<include>> <br>
UC6 ..> UC7 : <<extend>> <br>
C --> UC7 : <<extend>> <br>
UC7 ..> UC8 : <<include>> <br>

G --> UC9 : <<extend>> <br>
UC9 ..> UC10 : <<include>> <br>
UC10 ..> UC11 : <<include>> <br>
G --> UC12 : <<include>> <br>

UC12 --> UC13 : <<include>> <br>
UC12 --> UC6 : <<extend>> <br>
@enduml


<br>





### 
### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades) 


### 2.2.2.1 Caso de Uso expandido "
<thead style="width: 25%; border: 2px solid black;">
  <th style="width: 25%; border: 2px solid black;">
    Caso de Uso: Registrar e efetivar a compra <br>
    Atores: Cliente e Operador de Caixa;<br>
   Propósito: Registrar os itens para a compra;<br>
   Descrição: o cliente vai levar os itens ao caixa que serão registrados pelo operador de caixa totalizando o valor da venda e após o pagamento gerar o cupom fiscal e finalizar a operação:<br>

   Referência(as funções básicas):  R1.1.R1.2,R1.3,R1.4,R1.6.R1.10<br>
    <br> 
    <br>
    Sequências Típicas de Eventos:
  </th>
  </thead>
  <table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
      <thead style="width: 25%; border: 2px solid black;">
          <th style="width: 25%; border: 2px solid black;">
              Ação do Ator
          </th>
          <th style="width: 25%; border: 2px solid black;">
              Resposta do Sistema
          </th>
      </thead>
      <tbody style="width: 25%; border: 2px solid black;">
          <tr>
              <td style="width: 25%; border: 2px solid black;">
                  1 - Chegar estabelecimento e selecionar os itens de compra
              </td>
              <td style="width: 25%; border: 2px solid black;">
              _                             
              </td>
          </tr>
          <tr>
            <td style="width: 25%; border: 2px solid black;">
              2 - chegar ao caixa para efetuar a compra entrando em contato com o operador de caixa
            </td>
            <td style="width: 25%; border: 2px solid black;">
              3 - Informar valor do pedido
            </td>
         </tr>
         <tr>
            <td style="width: 25%; border: 2px solid black;">
              4 - Pagar a compra
            </td>
            <td style="width: 25%; border: 2px solid black;">
              5 - Gerar cupom fiscal            </td>
        </tr>
        <tr>
            <td colspan="2" class="bold-title">
              Exceções:
            </td>
        </tr>
        <tr>
              <td style="width: 25%; border: 2px solid black;">
                  6 - No passo 2 e 4 o cliente desiste da compra
              </td>
              <td style="width: 25%; border: 2px solid black;">
              _                             
              </td>
          </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              7 - No passo 4 não consegue pagar
            </td>
            <td style="width: 25%; border: 2px solid black;">
              _                             
            </td>
        </tr>
     </table>
<br>
<thead style="border: 2px solid black;">
  <th style="border: 2px solid black;">
    Caso de Uso: Gerenciar vendas e estoque <br>
    Atores: Gerente de sistema e operador de caixa;<br>
    Propósito: Enviar os dados para o GERENTE;<br>
    Descrição: O operador vai finalizar o período de vendas do dia e enviar os dados ao sistema<br>
    Referência(as funções básicas): R1.3, R1.5, R1.6, R1.7<br>
    <br> 
    <br>
    Sequências Típicas de Eventos:
  </th>
</thead>
<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
  <thead style="border: 2px solid black;">
    <th style="border: 2px solid black;">
      Ação do Ator
    </th>
    <th style="border: 2px solid black;">
      Resposta do Sistema
    </th>
  </thead>
  <tbody style="border: 2px solid black;">
    <tr>
      <td style="border: 2px solid black;">
        1 - O operador de caixas vai abrir o período de vendas 
      </td>
      <td style="border: 2px solid black;">
        _
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        2 - o Operador vai efetivar as vendas dentro do período de vendas
      </td>
      <td style="border: 2px solid black;">
        3 - o Operador vai realizar o fechamento do dia encerrando as vendas
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        4 - enviar os dados das vendas ao sistema 
      </td>
      <td style="border: 2px solid black;">
        5- comunicar com o gerente de sistemas 
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        6- analisar as vendas e os pagamentos
      </td>
      <td style="border: 2px solid black;">
        7 - Gerar relatórios
      </td>
    </tr>
    <tr>
      <td class="bold-title" colspan="2">
        Exceções:
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        8 - No passo 3 o operador esquece de realizar o fechamento de vendas
      </td>
      <td style="border: 2px solid black;">
        _
      </td>
    </tr>
    
  </tbody>
</table>

<thead style="border: 2px solid black;">
  <th style="border: 2px solid black;">
     Caso de Uso: Gerenciar e criar promoções <br>
    Atores: Gerente de sistema ;<br>
    Propósito: Criar e gerenciar promoções;<br>
    Descrição: O Gerente vai conseguir criar promoções e gerenciar as vendas durante a promoção<br>
    Referência(as funções básicas): R1.8, R1.9<br>
    
    Sequências Típicas de Eventos:
  </th>
</thead>
<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
  <thead style="border: 2px solid black;">
    <th style="border: 2px solid black;">
      Ação do Ator
    </th>
    <th style="border: 2px solid black;">
      Resposta do Sistema
    </th>
  </thead>
  <tbody style="border: 2px solid black;">
    <tr>
      <td style="border: 2px solid black;">
        1 - Acessar o sistema
      </td>
      <td style="border: 2px solid black;">
        _
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        2 - Iniciar promoção
      </td>
      <td style="border: 2px solid black;">
        _ 
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        3 - Incluir itens e preços na promoção
      </td>
      <td style="border: 2px solid black;">
        _
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        4- Definir data de inicio e de termino da promoção
      </td>
      <td style="border: 2px solid black;">
        5- Alterar os valores dos produtos no caixa.
      </td>
    </tr>
    <tr>
      <td class="bold-title" colspan="2">
        Exceções:
      </td>
    </tr>
    <tr>
      <td style="border: 2px solid black;">
        6 - No passo 4 da promoção o gerente selecionar uma data de termino menor doque a data de inicio
      </td>
      <td style="border: 2px solid black;">
        7 - Gerar mensagem "DATA DE TERMINO SUPERIOR A DATA DE INICIO" assim não gerando a promoção
      </td>
    </tr>
   
  </tbody>
</table>


### 
### 2.2.2.2 Modelagem UML do Caso de Uso expandido 
*Caso de Uso expandido Registrar e efetivar a compra 2.2.2.1*<br>
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/atividades%201.png?raw=true)
> @startuml <br>
> !theme cloudscape-design <br>
> <style> <br>
> activityDiagram { <br>
> FontName arial<br>
> FontSize 18<br>
> diamond {<br>
> BackgroundColor #007FFF<br>
> FontColor White<br>
> FontName arial<br>
> FontSize 25<br>
> }<br>
> arrow {<br>
> FontColor #FF0000 <br>
> FontName arial<br>
> FontSize 15<br>
> }<br>
> partition {<br>
> FontSize 25<br>
> RoundCorner 10<br>
> BackgroundColor #F8F8FF<br>
> }<br>
> note {<br>
> FontColor #000000<br>
> LineColor #20B2AA<br>
> BackgroundColor transparent<br>
> }<br>
> }<br>
> document {<br>
> LineColor #000000<br>
> RoundCorner 30<br>
> }<br>
> </style><br>
> ' --- Diagrama de Atividades ---<br>
> |Cliente(ator)|<br>
> start<br>
> partition SCL-SCMP{<br>
> :1 - Chegar no caixa para o atendimento;<br>
> :2 - Escanear os itens ;<br>
> |Cliente(ator)|<br>
> <br>
> |Sistema|<br>
> :3 - Informar valor do pedido;<br>
> |Cliente(ator)|<br>
> :4 - Pagar o pedido;<br>
> if (consegue pagar?) then ([Sim])<br>
> |Sistema|<br>
> :5 - Fornecer cupom da venda;<br>
> else ([Não])<br>
> |Cliente(ator)|<br>
> stop<br>
> note right: Cliente desiste da compra<br>
> endif<br>
><br> 
> }<br>
> |Cliente(ator)|<br>
> stop<br>
> @enduml<br>

*Caso de Uso expandido Gerenciar vendas e estoque 2.2.2.1*<br>
<br>
<br>
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/atividades%202.png?raw=true)
<br>
>@startuml<br>
>!theme cloudscape-design<br>
>style><br>
>activityDiagram {<br>
>    FontName arial<br>
>    FontSize 18<br>
>}<br>
>partition {<br>
>    FontSize 25<br>
>    RoundCorner 10<br>
>    BackgroundColor #F8F8FF<br>
>}<br>
>note {<br>
>    FontColor #000000<br>
>    LineColor #20B2AA<br>
>    BackgroundColor transparent<br>
>}<br>
>@</style><br>
>' --- Diagrama de Atividades ---<br>
>|Operador de caixa(ator)|<br>
>start<br>
>partition SCL-SCMP {<br>
>    :1 - Inicia o periodo de vendas;<br>
>    :2 - Realiza as vendas;<br>
>    |Operador de caixa(ator)|<br>
>    if (Existem vendas?) then (Sim)<br>
>        |Sistema|<br>
>        :3 - Dar baixa no estoque;<br>
>        :4 - Enviar dados da venda;<br>
>    else (Não)<br>
>        |Operador de caixa(ator)|<br>
>        stop<br>
>        note right: Não envia informação para o sistema<br>
>    endif<br>
>    |Gerente|<br>
>    :5 - Analisar as vendas;<br>
>    :6 - Analisar estoques;<br>
>    |Gerente|<br>
>    if (É necessário ajustar o estoque?) then (Sim)<br>
>        |Sistema|<br>
>        :7 - Atualiza dados de estoque;<br>
>        stop<br>
>    else (Não)<br>
>        |Gerente|<br>
>        stop<br>
>        note right: Não envia informação para o sistema<br>
>    endif<br>
>}
>|Operador de caixa(ator)|
>stop
>@enduml


*Caso de uso expandido: Gerenciar e criar promoções* 
<br>
<br>
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/atividade%203.png?raw=true)
<br>
<br>
>@startuml<br>
>!theme cloudscape-design<br>
><style><br>
>activityDiagram {<br>
>FontName arial<br>
>FontSize 18<br>
>diamond {<br>
>BackgroundColor #007FFF<br>
>FontColor White<br>
>FontName arial<br>
>FontSize 25<br>
>}<br>
>arrow {<br>
>FontColor #FF0000<br>
>FontName arial<br>
>FontSize 15<br>
>}<br>
>partition {<br>
>FontSize 25<br>
>RoundCorner 10<br>
>BackgroundColor #F8F8FF<br>
>}<br>
>note {<br>
>FontColor #000000<br>
>LineColor #20B2AA<br>
>BackgroundColor transparent<br>
>}<br>
></style><br>
>' --- Diagrama de Atividades ---<br>
>|Gerente(ator)|<br>
>start<br>
>partition SCL-SCMP{<br>
>:1 - Abrir a tela de cadastro de promoção;<br>
>:2 - Verificar promoções ativas;<br>
>|Gerente(ator)|<br>
>if (Inserir nova promoção?) then ([Sim])<br>
>|Gerente(ator)|<br>
>:3 - Selecionar produtos para as promoções;<br>
>:4 - Selecionar os valores dos produtos;<br>
>:5 - Selecionar data de inicio e de termino das promoções;<br>
>|Sistema|<br>
>:6 - Atualizar valores de produtos;<br>
>:7 - Enviar produtos para o caixa;<br>
>|Caixa|<br>
>:8 - Recebe atualização de valores dos produtos;<br>
>stop<br>
>else ([Não])<br>
>|Sistema|<br>
>stop<br>
>note right: Retorna a tela de consulta<br>
>endif<br>
>}<br>
>@enduml<br>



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
![](https://github.com/VitorSquina/Especificacao-Sistema/blob/main/modelo%20de%20classes.png?raw=true)
@startuml
class Produto {
  + codigo: int
  + nome: string
  + preco: double
  + quantidade_em_estoque: int
}

class Cliente {
  + id_cliente: int
  + nome: string
  + endereco: string
  + email: string
}

class Venda {
  + codigo_venda: int
  + cliente: Cliente
  + itens_venda: ItemVenda[]
  + data: string
  + total: double
}

class ItemVenda {
  + produto: Produto
  + quantidade: int
}

class Estoque {
  + produtos: Produto[]
  + adicionar_produto(produto: Produto): void
  + remover_produto(produto: Produto): void
  + atualizar_quantidade_em_estoque(produto: Produto, nova_quantidade: int): void
}

class GerenciadorVendas {
  + vendas: Venda[]
  + realizar_venda(venda: Venda): void
  + calcular_total_vendas(): double
}

Produto --* ItemVenda : Contém
Cliente --* Venda : Realiza
Produto -- Estoque : Compõe
Venda -- ItemVenda : Contém
Estoque "1" *-- "0..*" Produto : Gerencia
GerenciadorVendas --* Venda : Gerencia
@enduml
### 
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso)
### 
### 2.4.3 Contratos (das Operações do DSS)
### 
### 2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos)
### 
# 3 Análise de UCP




