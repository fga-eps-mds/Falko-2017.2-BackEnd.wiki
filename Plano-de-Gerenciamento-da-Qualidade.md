## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|27/09/2017|0.1| Adicionando Plano de Medição |Álax Alves|
|27/09/2017|0.2| Consertando Links |Lucas Martins|
|27/09/2017|1.0| Revisando o Documento |Lucas Martins|


## Sumário

1. [Lista de Abreviaturas e Siglas](#11-lista-de-abreviaturas-e-siglas)
1. [Contexto](#12-contexto)
1. [Objetivos](#13-objetivos)
1. [Metodologia](#14-metodologia)
1. [Plano de Projeto](#21-plano-de-projeto)
   1. [Introdução](#211-introdu%C3%A7%C3%A3o)
   1. [Cronograma](#212-cronograma)
   1. [Organização](#213-organiza%C3%A7%C3%A3o)
        1. [Time GQM](#2131-time-gqm)
        1. [Time de Projeto](#2132-time-de-projeto)
   1. [Treinamento e Promoção](#214-treinamento-e-promo%C3%A7%C3%A3o)
1. [Definição](#31-defini%C3%A7%C3%A3o)
   1. [Descrição](#312-descri%C3%A7%C3%A3o)
       1. [Objetivos de Medição](#3121-objetivos-de-medi%C3%A7%C3%A3o)
       1. [Entrevistas GQM](#3122-entrevistas-gqm)
       1. [Questões e hipóteses](#3123-quest%C3%B5es-e-hip%C3%B3teses)
          1. [Objetivo de Medição 1](#31231-objetivo-de-medi%C3%A7%C3%A3o-1)
          1. [Objetivo de Medição 2](#31232-objetivo-de-medi%C3%A7%C3%A3o-2)
       1. [Definir Métricas](#3124-definir-m%C3%A9tricas)
          1. [Objetivo de Medição 1](#31241-objetivo-de-medi%C3%A7%C3%A3o-1)
          1. [Objetivo de Medição 2](#31242-objetivo-de-medi%C3%A7%C3%A3o-2)
       1. [Diagrama GQM](#3125-diagrama-gqm)
   1. [[O1] - Garantir a Manutenibilidade do Código](#321-o1---garantir-a-manutenibilidade-do-c%C3%B3digo)
   1. [[O2] - Otimizar o Gerenciamento de Recursos](#322-o2---otimizar-o-gerenciamento-de-recursos)

# 1.1. Lista de Abreviaturas e Siglas

* GQM - Goal Question Metric
* GPP - Gestão de Portfólios e Projetos de Software
* MDS - Métodos de Desenvolvimento de Software
* RUP - Rational Unified Process
* XP - eXtreme Programming

# 1.2. Contexto
<p align="justify">
 Esta wiki descreve o trabalho desenvolvido durante a disciplina de Medição e Análise no curso de Engenharia de <i>Software</i> que tem o intuito de explicitar a importância da área de qualidade e possibilitar, dentro da disciplina, o contato com a prática, além da teoria na Medição. Para aplicar as medições, foi selecionado um projeto de software  em desenvolvimento nas disciplinas GPP e MDS, Falko.
</p>
<p align="justify">O projeto a ser analisado propõe a implementação de um sistema para automatizar atividades dentro da área  de gestão de projetos de software, permitindo a centralização de artefatos gerados para gerência e facilitando a análise e tomada de decisões dentro de projetos. O desenvolvimento do Falko foi dividido em duas releases, até a primeira a metodologia utilizada é uma abordagem tradicional adaptada do RUP. Após essa primeira parte,  utilizarão métodos ágeis do Scrum e XP.
</p>
<p align="justify">O projeto de medição será implementado durante a segunda parte, na utilização da metodologia ágil, com o intuito de assegurar que os integrantes de GPP e MDS consigam entregar artefatos de qualidade coerentes com o que é proposto pelas respectivas disciplinas.
</p>

# 1.3. Objetivos
<p align="justify">Durante as disciplinas de GPP e MDS o time de gerenciamento é responsável por diversas áreas:
</p>

* Gerenciamento de Aquisições;
* Gerenciamento de Custos;
* Gerenciamento de Comunicação;
* Gerenciamento de Configuração de Software;
* Gerenciamento de Escopo;
* Gerenciamento de Qualidade;
* Gerenciamento de Recursos Humanos;
* Gerenciamento de Requisitos;
* Gerenciamento de Riscos;
* Gerenciamento de Tempo.

<p align="justify">
 Com o intuito de descentralizar a responsabilidade e conseguir trazer um foco maior na qualidade, propõe-se este projeto que ocorrerá em paralelo, para selecionar métricas, realizar medições e analisar resultados, recomendando ao grupo das outras disciplinas ações para gerenciamento de qualidade do seu projeto. 
</p>

# 1.4. Metodologia
<p align="justify">
 
O método utilizado para o desenvolvimento deste trabalho é o Goal Question Metric (GQM)	 que possibilita a utilização de métricas orientadas a objetivo, assim permitindo a coleta de métricas apenas para fins claramente explicitados (Van Solingen, 1999, p. 21-22). Este é dividido em quatro fases: planejamento, definição, coleta de dados e análise de dados. Na disciplina, o trabalho ficou dividido em duas entregas, na primeira, serão focadas as fases de planejamento e definição e na segunda a coleta e análise de dados.
</p>

<p align="justify">
A primeira fase do GQM, a fase de Planejamento, tem como intuito a coleta de informações para formar uma introdução completa e preparar e motivar membros do projeto a realizarem o programa de medição  (Van Solingen, 1999, p. 42). O artefato gerado durante esta fase é o plano de projeto, e as atividades realizadas estão descritas na Tabela abaixo.
</p>

| Atividade | Descrição |
| ----------- | :-------------------------------------------: |
| Estabelecimento do time GQM | Escolha dos membros do time responsável pelo programa de medição. |
| Selecionar área de melhoria | Selecionar uma área de melhoria de produto ou processo. |
| Selecionar projeto para aplicação e estabelecer o time do projeto | Selecionar um projeto e um time que estejam dispostos a participar da medição. |
| Criar o plano de projeto | Criar uma proposta de medição na qual o programa será baseado. |
| Treino e promoção | O time do projeto deve ser orientado quanto à proposta do programa de medição e a metodologia GQM. |

# 2.1. Plano de Projeto

# 2.1.1. Introdução

<p align="justify">O programa de medição proposto terá como objetivo produzir medições que auxiliem os alunos das disciplinas de GPP e MDS desenvolverem seu projeto com eficiência e qualidade. O projeto a ser trabalhado, Falko, pode ser acompanhado nas seguintes páginas:
</p>

* [Falko-2017.2-BackEnd](https://github.com/fga-gpp-mds/Falko-2017.2-BackEnd)
* [Falko-2017.2-FrontEnd](https://github.com/fga-gpp-mds/Falko-2017.2-FrontEnd)

# 2.1.2. Cronograma
O grupo deve atentar-se as seguintes datas:

19/09/2017 - Entrega 1 (E1): Onde serão entregues as realizações das fases de planejamento e definição

28/11/2017 - Entrega 2 (E2): Onde serão entregues as realizações das fases de coleta e análise de dados

Lista de artefatos que devem ser entregues ao longo do projeto, com suas datas de entrega sinalizadas:
* Plano de Projeto (E1)
* Plano GQM (E1)
* Plano de Medição (E1)
* Plano de Análise (E1)
* Base de métricas (E2)
* Folha de Análise (E2)
* Resultados de medição (E2)


# 2.1.3. Organização

## 2.1.3.1. Time GQM
### Integrantes
|           Time GQM      |
|:-------------------------------:|
| Fabíola Malta Fleury |
| Lucas de Araújo Martins |
| Matheus Richard Torres Gomes de Melo |
| Matheus Vítor Joranhezon |
| Thalisson Barreto de Melo Silva |

## 2.1.3.2. Time de Projeto
### Integrantes
|           Nome do Integrante      |   Disciplina sendo cursada     |
|:-------------------------------:|:-------------------------------:|
| Aláx de Carvalho Alves | GPP |
| Lucas Araújo Martins | GPP |
| Matheus de Sousa Bernardo | GPP |
| Matheus Richard Torres Gomes de Melo | GPP |
| Thalisson Barreto de Melo Silva | GPP |
| Adrianne Alves da Silva | MDS |
| Daniel Ashton Oda | MDS |
| Leonardo dos Santos Silva Barreiros | MDS |
| Mateus de Oliveira Barbosa | MDS |
| Matheus Roberto Alves da Silva | MDS |
| Pedro Kelvin de Castro M Batista | MDS |
| Vinícius de Castro Cantuária | MDS |

### Processo de desenvolvimento 

<p align="justify">
O processo de desenvolvimento utilizado pelo time de projeto é baseado nos métodos ágeis, sendo uma adaptação do Scrum e do XP. 

<p align="justify">
O desenvolvimento é realizado em sprints, possuindo os eventos: reunião de planejamento da sprint, reunião diária, reunião de revisão da sprint e retrospectiva da sprint. Uma sprint possui o tempo de realização de uma semana e é utilizada para desenvolvimento do incremento (produto) de acordo com as tarefas que foram selecionadas na reunião de planejamento. As reuniões diárias são promovidas para analisar o desenvolvimento e descobrir se há algum impedimento, para que este seja retirado o quanto antes. A revisão e retrospectiva são reuniões de final de sprint para análise do que foi entregue e de como decorreu a sprint. Possui como principais artefatos: backlog do produto, backlog da sprint e o incremento. O backlog do produto e backlog da sprint são a forma de documentar os requisitos (em formato de histórias de usuário) e o incremento é a evolução do produto que é entregue ao final de cada sprint.

<p align="justify">Os papéis envolvidos são: time de desenvolvimento, product owner e scrum master. O product owner é responsável por organizar o backlog do produto e priorizar histórias de usuário, contribuindo com a visão do cliente em relação ao processo. O scrum master tem como papel garantir que o scrum esteja sendo aplicado de forma correta, ajudando o time a maximizar sua produtividade. O time de desenvolvimento é responsável pela entrega do produto e deve gerenciar e organizar o seu próprio trabalho (SCHWABWER, 2013). 


São também realizados testes de aceitação e testes unitários automatizados e programação em pares, seguindo o proposto pelo XP.
</p>

# 2.1.4. Treinamento e Promoção

<p align="justify"> 
Durante a coleta de dados sobre o time de projeto, foi observado que os integrantes que cursam a disciplina GPP possuem algum conhecimento em medição (já cursaram ou estão cursando a disciplina Medição e Análise) enquanto os integrantes de MDS não possuem conhecimentos sobre medição.
 
<p align="justify">Sendo assim, propõe-se um treino sobre a importância da utilização de métricas no desenvolvimento de software e sobre a metodologia GQM para os integrantes de MDS, antes da realização de outras etapas. Dessa forma, estarão alinhados sobre o projeto de medição e terão mais facilidade em contribuir para ele.
 
<p align="justify">Também será realizada entrevista após o treino inicial, e depois da escolha das métricas, será realizado outro treino para explicá-las, sobre como o time pode contribuir para a coleta e como a analise será importante.

<p align="justify">
&nbsp; Durante a fase de Definição, são realizadas todas as definições formais do programa de medição. Os principais artefatos gerados durante esta fase é o plano de medição, o plano GQM e o plano de análise (Van Solingen, 1999, p. 49). As atividades exercidas podem ser observadas na tabela a seguir.
</p>

| Atividade | Descrição |
| ----------- | :-------------------------------------------: |
| Definir objetivos de medição | Por meio da análise da área de melhoria, selecionar objetivos de medição. |
| Conduzir entrevistas GQM | Conduzir entrevista com o time de projeto sobre o programa de medição. |
| Definir questões e hipóteses | A partir dos resultados das entrevistas, definir as questões e hipóteses. |
| Revisar questões e hipóteses | Revisar as questões e hipóteses estabelecidas. |
| Definir métricas | A partir das questões e hipóteses, definir as métricas. |
| Produzir plano GQM | Utilizando os objetivos de medição, questões e hipóteses e métricas, construir o plano GQM. |
| Produzir plano de medição | Detalhar as métricas estabelecidas no plano de medição. |
| Produzir plano de análise | Estabelecer a análise para os resultados das medições. |
| Revisar planos | Revisar os três planos construídos (plano GQM, plano de medição e plano de análise).

## 3.1 Definição
### 3.1.2. Descrição
#### 3.1.2.1. Objetivos de Medição

* <b>[O1] Objetivo de Medição</b> - Manutenibilidade de código

<table style="width:100%">
  <tr>
    <td>Analisar</td>
    <td>o código</td> 
  </tr>
  <tr>
    <td>para o propósito de</td>
    <td>melhorar</td> 
  </tr>
  <tr>
    <td>com respeito a</td>
    <td>manutenibilidade</td> 
  </tr>
  <tr>
    <td>sob o ponto de vista</td>
    <td>dos desenvolvedores</td> 
  </tr>
  <tr>
    <td>no contexto</td>
    <td>do projeto Falko (GPP/MDS)</td> 
  </tr>
</table>

* <b>[O2] Objetivo de Medição</b> - Gerenciamento de Recursos

<table style="width:100%">
  <tr>
    <td>Analisar</td>
    <td>recursos</td> 
  </tr>
  <tr>
    <td>para o propósito de</td>
    <td>melhorar</td> 
  </tr>
  <tr>
    <td>com respeito a</td>
    <td>produtividade</td> 
  </tr>
  <tr>
    <td>sob o ponto de vista</td>
    <td>dos gerentes de projeto</td> 
  </tr>
  <tr>
    <td>no contexto</td>
    <td>do projeto Falko (GPP/MDS)</td> 
  </tr>
</table>

#### 3.1.2.2. Entrevistas GQM

As entrevistas foram conduzidas focadas nas quatro seções do _Abstraction sheet_ que foi construído após o término das entrevistas de todos os membros do time de projeto.

* Quais são as métricas possíveis para atingir um objetivo(manutenibilidade e gerenciamento de recursos)?
* Das métricas que foram sugeridas, quais seus conhecimentos em relação a elas?
* Quais os fatores (de ambiente) você espera que influenciem as métricas?
* Quais os fatores (de ambiente) você espera que serão influenciados pelas métricas? 
* Quais tipos de dependências entre as métricas e fatores de influência serão assumidos?

##### _Abstraction sheet_ do Objetivo 01

![Objective 01 Abstraction Sheet](https://raw.githubusercontent.com/wiki/FGA-MED/FalkonPunch_2017-2/img/obj01_AbstractionSheet.png)

##### _Abstraction sheet_ do Objetivo 02

![Objective 02 Abstraction Sheet](https://raw.githubusercontent.com/wiki/FGA-MED/FalkonPunch_2017-2/img/obj02_AbstractionSheet.png)

#### 3.1.2.3. Questões e hipóteses

Após definidos os objetivos, elaborou-se questões derivadas do contexto e necessidades da equipe.

##### 3.1.2.3.1. Objetivo de Medição 1

* **O1Q1:** Qual é a porcentagem de cobertura de testes?
    * Tem como objetivo equalizar a quantidade de testes feitos, de maneira a mostrar ao cliente que o código está realizando aquilo que deve.
* **O1Q2:** O código está seguindo boas práticas de programação?
    * Tem como objetivo garantir que o código seja escrito de maneira legível, assim como verificação da lógica de programação.
* **O1Q3:** O código é complexo?
    * Tem como objetivo verificar a dificuldade em se modificar o código.

##### 3.1.2.3.2. Objetivo de Medição 2

* **O2Q1:** O conhecimento do time está nivelado? 
    * Tem o objetivo de verificar a discrepância de conhecimento entre os membros do time.
* **O2Q2:**  O time está seguindo o planejamento da sprint estabelecido?
    * Tem o objetivo de averiguar se o time está cumprindo os prazos estabelecidos para suas entregas.
* **O2Q3:**  Quão produtiva é a equipe?
    * Tem o objetivo de verificar se o trabalho está sendo feito de forma contínua, ou apenas em espaços curtos próximos ao fim do prazo.

#### 3.1.2.4. Definir Métricas

##### 3.1.2.4.1. Objetivo de Medição 1

<table>
  <tr>
    <th>Objetivo</th>
    <th>Questão</th>
    <th>Métricas</th>
  </tr>
  <tr>
    <td rowspan="6">Manutenibilidade de código</td>
    <td>Qual é a porcentagem da cobertura de testes?</td>
    <td>Número de linhas testadas divididas pelo número de linhas de código.</td>
  </tr>
  <tr>
    <td rowspan="3">O código está seguindo boas práticas de programação?</td>
    <td>Número de erros com a folha de estilo.</td>
  </tr>
  <tr>
    <td>Duplicação de código.</td>
  </tr>
  <tr>
    <td>Número de linhas por método.</td>
  </tr>
  <tr>
    <td rowspan="2">O código é complexo?</td>
    <td>Churn vs Complexidade.</td>
  </tr>
  <tr>
    <td>Duplicação de código.</td>
  </tr>
</table>

##### 3.1.2.4.2. Objetivo de Medição 2

<table>
  <tr>
    <th>Objetivo</th>
    <th>Questão</th>
    <th>Métricas</th>
  </tr>
  <tr>
    <td rowspan="5">Gerenciamento de Recursos</td>
    <td>O conhecimento do time está nivelado?</td>
    <td>Diferença entre níveis dos membros no quadro de conhecimento.</td>
  </tr>
  <tr>
    <td>O time está seguindo o planejamento da sprint?</td>
    <td>Burndown da Sprint.</td>
  </tr>
  <tr>
    <td rowspan="3">Quão produtiva é a equipe?</td>
    <td>Velocity.</td>
  </tr>
  <tr>
    <td>Burndown da Sprint.</td>
  </tr>
  <tr>
    <td>Earned value management (EVM).</td>
  </tr>
</table>

#### 3.1.2.5. Diagrama GQM
![Diagrama do objetivo de medição 01](https://raw.githubusercontent.com/wiki/FGA-MED/FalkonPunch_2017-2/img/GQM_Obj1.png)

![Diagrama do objetivo de medição 02](https://raw.githubusercontent.com/wiki/FGA-MED/FalkonPunch_2017-2/img/GQM_Obj2.png)

### 3.2.1. [O1] - Garantir a Manutenibilidade do Código

<br><br><br>
<table class="tg">
  <tr>
    <th class="tg-e3zv">Métrica</th>
    <th class="tg-9hbo">Porcentagem de código testado</th>
  </tr>
  <tr>
    <td class="tg-031e">Objetivo de Medição</td>
    <td class="tg-yw4l">Garantir a qualidade e a manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Descrição</td>
    <td class="tg-yw4l">Calcula a razão entre as linhas de código testadas e as linhas totais do software.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Fórmula</td>
    <td class="tg-yw4l">C = Lts/Ltt, <br><br>Onde Lts representa as linhas de código testadas, e Ltt representa as linhas totais. Esta razão resulta em C, que representa a cobertura total de testes.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Escala</td>
    <td class="tg-yw4l">Racional</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Coleta</td>
    <td class="tg-yw4l">Responsável: Fabíola.<br><br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: simplecov.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Procedimento</td>
    <td class="tg-yw4l">Submissão do código fonte à ferramenta de análise de cobertura de testes.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Análise</td>
    <td class="tg-yw4l">Release 1:<br>O valor da cobertura total de testes deve ser maior ou igual a 0.3.<br><br>Release 2:<br>O valor da cobertura total de testes deve ser maior ou igual a 0.9.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Providência</td>
    <td class="tg-yw4l">Caso a cobertura total de testes não satisfaça o intervalo determinado, serão necessários esforços de refatoração e elaboração de testes.</td>
  </tr>
</table>
<br><br><br>

<table>
  <tr>
    <th>Métrica</th>
    <th>Duplicação de Código</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Garantir a manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>É a verificação da presença de código duplicado ao longo do código fonte.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>A ferramenta calcula a duplicação de código por meio de AST’s (abstract syntax trees) que possui nós, cada um com um tipo e um conjunto de valores. Ao calcular a duplicação, todos os nós são comparados. Nós com o mesmo tipo, mas valores diferentes, são considerados “similares”, já os nós que possuem o mesmo tipo e os mesmos valores são considerados “duplicados”.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Racional</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Matheus Joranhezon<br><br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: rubocop (codeclimate)</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>Submissão do código fonte à ferramenta de análise de duplicação de código.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>A duplicação de código implica em uma menor manutenibilidade [3], portanto duplicações e similaridades devem ser eliminadas, exceto em casos onde sejam estritamente necessárias.</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Deve se aplicar esforços de refatoração nas duplicações e similaridades identificadas.</td>
  </tr>
</table>
<br><br><br>

<table>
  <tr>
    <th>Métrica</th>
    <th>Número de Linhas por Método</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Garantir a manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Consiste no número de linhas de código presente em um determinado método do código fonte.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>Contagem de todas as linhas de código presentes em um dado método.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Absoluta</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Responsável: Matheus Richard.<br><br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: codeclimate</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>Submissão do código fonte à ferramenta de análise de tamanho dos métodos.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>A análise do número de linhas por método irá tomar como base os intervalos padrão da ferramenta, os quais indicam que este valor deve ser inferior ou igual a 30 [4].</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Deve se aplicar esforços de refatoração nos métodos identificados, dividindo-os em métodos menores.</td>
  </tr>
</table>
<br><br><br>
<table>
    <tr>
        <th>Métricas</th>
        <th>Complexidade Ciclomática</th>
    </tr>
    <tr>
        <td>Objetivo de Medição</td>
        <td>Garantir a manutenibilidade e a legibilidade do código fonte.</td>
    </tr>
    <tr>
        <td>Descrição</td>
        <td>É a contagem dos caminhos linearmente independentes ao longo do código fonte, ou seja, o número de decisões que um determinado bloco de código deve realizar [1].</td>
    </tr>
    <tr>
        <td>Fórmula</td>
        <td>CC = A-N+2 Onde CC representa a Complexidade Ciclomática, e é calculado com base em um grafo de fluxo, onde A representa o número de arestas e N o número de nós.</td></tr><tr><td>Escala</td>
        <td>Racional</td>
    </tr>
    <tr>
        <td>Coleta</td>
        <td>Responsável: Lucas Martins.<br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: rubocop (codeclimate)</td>
    </tr>
    <tr>
        <td>Procedimento</td>
        <td>Submissão do código fonte à ferramenta de análise de complexidade ciclomática.</td>
    </tr>
    <tr>
        <td>Análise</td>
        <td>A análise da complexidade ciclomática irá tomar como base os intervalos padrão da ferramenta, os quais indicam que este valor deve ser inferior ou igual a 6 [4].</td>
        </tr>
    <tr>
        <td>Providência</td>
        <td>Caso a complexidade ciclomática ultrapasse os valores aceitáveis, serão alocados esforços de refatoração dos blocos de código indicados como demasiadamente complexos.</td></tr>
</table>

<br><br><br>

<table>
  <tr>
    <th>Métrica</th>
    <th>Churn</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Garantir a manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>É a contagem das alterações feitas em cada um dos arquivos do projeto.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>Cada arquivo possuirá sua contagem de número de alterações de acordo com os commits.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Absoluta</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Matheus Joranhezon<br><br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: codeclimate</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>Submissão do código fonte à ferramenta de análise de churn.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>A análise do churn dará-se juntamente com a análise da complexidade, por meio de gráfico, que sinaliza tanto a complexidade quanto o acesso por arquivo.</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Dependendo do quadrante que o arquivo se apresente no gráfico, recomenda-se sua refatoração.</td>
  </tr>
</table>
<br><br><br>


<table>
  <tr>
    <th>Métrica</th>
    <th>Número de erros com a folha de estilo</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Garantir a manutenibilidade do código fonte.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>Consiste no número de descumprimentos que o código apresenta em relação à folha de estilo.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>Contagem de todos erros presentes no projeto.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Absoluta</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Fabíola<br><br>Periodicidade do Evento: Ao final de cada sprint.<br><br>Ferramenta: rubycop</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>Submissão do código fonte à ferramenta de análise estática de lint.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>A análise do número de erros será:<br>
         Ideal - nenhum erro;
         Bom - < 30 erros;<br>
         Ruim - > 30 e <150;<br>
         Péssimo - >150;</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Deve se aplicar esforços de refatoração nos erros indicados.</td>
  </tr>
</table>
<br><br><br>

### 3.2.2. [O2] - Otimizar o Gerenciamento de Recursos

<table>
  <tr>
    <th>Métrica</th>
    <th>Diferença entre níveis dos membros no quadro de conhecimento</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Gerenciamento de Recursos.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>O quadro de conhecimentos consiste em uma matriz onde cada linha representa um membro da equipe, e cada coluna a uma tecnologia utilizada no projeto. Cada membro atribui um dos valores, presentes em uma escala predefinida, a cada tecnologia em sua respectiva célula. Ao longo do tempo são elaboradas diferentes versões deste quadro, indicando o estado do conhecimento da equipe ao longo do tempo.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Ordinal</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Responsável: Thalisson Barreto.<br><br>Periodicidade do Evento: Ao final de cada sprint.</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>No início do projeto e ao final de cada sprint uma nova versão do quadro de conhecimentos é gerada, e nela os membros da equipe indicam qual é o seu nível de conhecimento sobre cada uma das tecnologias presentes no quadro.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>A análise é feita com base na escala a seguir:<br><br>Ótimo: Indica que o membro da equipe domina aquela tecnologia em questão.<br><br>Bom: Indica que o membro da equipe possui um conhecimento elevado sobre a tecnologia em questão.<br><br>Regular: Indica que o membro da equipe possui um conhecimento médio sobre a tecnologia em questão.<br><br>Ruim: Indica que o membro da equipe possui pouco conhecimento sobre a tecnologia em questão.<br><br>Péssimo: Indica que o membro da equipe não possui qualquer conhecimento sobre a tecnologia em questão.<br><br>Esta escala permite visualizar sobre quais tecnologias os membros da equipe possuem mais conhecimento, e sobre quais eles possuem menos conhecimento. Além disso, pode-se analisar o nível de alinhamento do conhecimento da equipe.</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>O quadro de conhecimentos proporciona várias possibilidades de providência:<br>- Caso o nível de conhecimento da equipe esteja alto, tarefas mais complexas podem ser alocadas em um menor período de tempo. <br><br>- Caso o nível de conhecimento da equipe esteja baixo, tarefas mais simples devem ser alocadas. <br><br>- Caso o nível de conhecimento da equipe esteja baixo, um maior tempo deve ser disponibilizado para a equipe realizar determinadas tarefas.<br><br>- Caso o nível de conhecimento da equipe esteja baixo, treinamentos devem ser realizados para que o conhecimento da equipe seja aprimorado.<br><br>- Caso o conhecimento da equipe esteja desnivelado, práticas como pareamentos podem ser implantadas para incentivar a propagação do conhecimento.</td>
  </tr>
</table>
<br><br><br>

<table>
  <tr>
    <th>Métrica</th>
    <th>Earned value management (EVM)</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Gerenciamento de Recursos.</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>A métrica em questão é uma técnica para medir performance e progresso do projeto, combinando custos, escopo e tempo.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>É expressado em um gráfico com os eixos do tempo x custo. São traçadas três retas: custo real, valor agregado e valor planejado.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Racional</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Responsável: Time de gerenciamento.<br><br>Periodicidade do Evento: Ao final de cada sprint.</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>O valor deve ser calculado para cada sprint e também para o total do projeto.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>Esta métrica possibilita visualizar a cada entrega da equipe, se está de acordo com o custo e o tempo planejado para tal.</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Caso o valor agregado esteja muito abaixo do valor planejado, é sinal de que a equipe está produzindo menos do que o esperado.</td>
  </tr>
</table>

<br><br><br>
<table>
  <tr>
    <th>Métrica</th>
    <th>Burndown</th>
  </tr>
  <tr>
    <td>Objetivo de Medição</td>
    <td>Gerenciamento de Recursos</td>
  </tr>
  <tr>
    <td>Descrição</td>
    <td>O burndown é um gráfico que representa o trabalho entregue em determinado período de tempo. A partir desse gráfico é possível identificar como está a rotina de trabalho da equipe, assim como sua rapidez para terminar as atividades propostas.</td>
  </tr>
  <tr>
    <td>Fórmula</td>
    <td>O burndown utiliza um sistema de pontos que faltam entregar na sprint versus o tempo. A partir dessa medida obtém-se uma reta que indica a progressão de trabalho do time no decorrer da sprint.</td>
  </tr>
  <tr>
    <td>Escala</td>
    <td>Racional</td>
  </tr>
  <tr>
    <td>Coleta</td>
    <td>Responsável: Matheus Richard.<br><br>Periodicidade do Evento: Ao final de cada sprint.</td>
  </tr>
  <tr>
    <td>Procedimento</td>
    <td>Utilização do gráfico burndown do github.</td>
  </tr>
  <tr>
    <td>Análise</td>
    <td>Existem 3 cenários possíveis ao se analisar o burndown.<br><br>Primeiro, os integrantes da equipe terminam as atividades propostas em um tempo muito menor do que o esperado, o que pode significar falha de gerenciamento ou que os membros da equipe de desenvolvimento foram subestimados. <br><br>Segundo, o gráfico mantêm-se constante, de maneira que indica que a equipe está seguindo com a metodologia e que houveram boas decisões de gerenciamento.<br><br>Terceiro, todo o trabalho é queimado em apenas um dia, no fim da sprint, ou até mesmo não é queimado. Isso pode significar que a equipe de desenvolvimento não foi capaz de fazer as atividades por falta de conhecimento, implicando em decisões de gerenciamento falhas, ou que o time de desenvolvimento não está levando o projeto a sério.</td>
  </tr>
  <tr>
    <td>Providência</td>
    <td>Primeiro caso: a sprint deverá ser terminada mais cedo do que o esperado, de maneira que ocorra urgentemente o planejamento de outra sprint.<br><br>Segundo caso: mantém-se a mesma gestão da sprint anterior em relação aos pontos. <br><br>Terceiro caso: espera-se treinamentos de tecnologias e pareamentos visando a disseminação de conhecimento. Além disso, as histórias para sprint seguinte devem ser mais fáceis que a anterior.</td>
  </tr>
</table>
<br><br><br>
<table><tr><th>Métricas</th><th>Velocity</th></tr><tr><td>Objetivo de Medição</td><td>Gerenciamento de Recursos</td></tr><tr><td>Descrição</td><td>O velocity é uma estimativa da quantidade de trabalho que uma equipe consegue realizar dentro do período de uma sprint.</td></tr><tr><td>Fórmula</td><td>[(SPn+SPn-1)/n]Onde SP é o número de pontos para uma determinada interação e n é a própria interação</td></tr><tr><td>Escala</td><td>Racional</td></tr><tr><td>Coleta</td><td>Responsável: Thalisson Melo.<br>Periodicidade do Evento: Ao final de cada sprint.</td></tr><tr><td>Procedimento</td><td>Verificação dos pontos definidos para a sprint e os pontos realizados pela equipe.</td></tr><tr><td>Análise</td><td>Existem 3 cenários possíveis para analisar velocity:<br><br>- Primeiro caso: A equipe pode realizar todos os pontos determinados para a sprint e nenhum mais, nesse caso o velocity coincide com os pontos realizados pela equipe na sprint.<br><br>- Segundo caso: A equipe pode realizar todos os pontos determinados para a sprint e pontos a mais, nesse caso os pontos realizados na sprint pela equipe estão acima do velocity.<br><br>- Terceiro caso: A equipe pode não realizar todos os pontos determinados para a sprint, nesse caso os pontos realizados na sprint pela equipe estão abaixo do velocity.</td></tr><tr><td>Providência</td><td>Verificar os pontos definidos para a sprint e os pontos realizados pela equipe.</td></tr></table>


# Referências

[1] https://docs.codeclimate.com/v1.0/docs/cyclomatic-complexity

[2] https://docs.codeclimate.com/v1.0/docs/duplication-concept

[3] MCCONNELL, S. **Code Complete** http://aroma.vn/web/wp-content/uploads/2016/11/code-complete-2nd-edition-v413hav.pdf

[4] https://docs.codeclimate.com/v1.0/docs/rubocop

[5] SUTHERLAND, **Scrum: The art of doing twice the work in half the time**