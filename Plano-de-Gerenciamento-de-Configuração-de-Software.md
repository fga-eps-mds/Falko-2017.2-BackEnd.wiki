## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|25/09/2017|0.1| Adicionando Introdução, Item de configuração, Ferramentas, Gerenciamento de repositórios de código e documentação,Monitoramento e Controle e Referências |Álax Alves|
|26/09/2017|1.0| Revisão do Documento | Matheus Richard |

## Sumário

1. [Introdução](#1---introdu%C3%A7%C3%A3o)
1. [Item de configuração](#2---item-de-configura%C3%A7%C3%A3o)
1. [Ferramentas](#3---ferramentas)
    1. [Docker](#31---docker)
    1. [Travis CI](#32---travis-ci)
    1. [Git / GitHub](#33---git--github)
1. [Gerenciamento de repositórios de código](#4---gerenciamento-de-reposit%C3%B3rios-de-c%C3%B3digo)
    1. [Política de Commits](#41---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#42---pol%C3%ADtica-de-branches)
    1. [Utilização das Branches](#43---utiliza%C3%A7%C3%A3o-das-branches)
    1. [Política de Aprovação](#44---pol%C3%ADtica-de-aprova%C3%A7%C3%A3o)
    1. [Uso das Issues](#45---uso-das-issues)
1. [Gerenciamento repositórios de documentação](#5---gerenciamento-reposit%C3%B3rios-de-documenta%C3%A7%C3%A3o)
    1. [Política de Commits](#51---pol%C3%ADtica-de-commits)
    1. [Política de Branches](#52---pol%C3%ADtica-de-branches)
    1. [Versionamento do Documento](#53---versionamento-do-documento)
1. [Monitoramento e Controle](#6---monitoramento-e-controle)
1. [Referências](#7---refer%C3%AAncias)

## 1 - Introdução

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo.

## 2 - Item de configuração

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração.
Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

* **Documentos**: Arquivos em texto contendo planejamentos, relatórios de reunião, descrição do produto e projeto e outros semelhantes.
* **Código**: É um dos artefatos resultantes da execução deste projeto, sendo composto por conjunto de arquivos texto, que conterão código de uma ou mais linguagens de programação, HTML ou CSS.

## 3 - Ferramentas

### 3.1 - Docker 

<div align="center" >
  <a href="https://www.docker.com/"><img src="https://i0.wp.com/acrelinux.org/wp-content/uploads/2017/08/3266499913-0-caetsu-DOC_avatar.png?resize=128%2C128" width=128 height=128></img></a>
</div>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Utilizado para automatizar a configuração do ambiente de desenvolvimento, garantir que os desenvolvedores trabalhem em ambientes padronizados e eliminar problemas de compatibilidade

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O Docker possibilita o empacotamento de uma aplicação ou ambiente inteiro dentro de um container, e a partir desse momento o ambiente inteiro torna-se portável para qualquer outro Host que contenha o Docker instalado. Isso reduz drasticamente o tempo de deploy de alguma infraestrutura ou até mesmo aplicação, pois não há necessidade de ajustes de ambiente para o correto funcionamento do serviço, o ambiente é sempre o mesmo, configure-o uma vez e replique-o quantas vezes quiser.

### 3.2 - Travis CI

<div align="center" >
  <a href="https://www.travis-ci.org/"><img src="https://travis-ci.org/images/logos/TravisCI-Mascot-1.png" width=128 height=128></img></a>
</div>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A ferramenta web **Travis CI** será utilizada no projeto para integração contínua nos repositórios do GitHub, e será configurada em todas as <i>branches</i> de ambos os repositórios de desenvolvimento.


### 3.3 - Git / GitHub

<div align="center" >
  <a href="https://github.com"><img src="https://cdn1.iconfinder.com/data/icons/logotypes/32/github-128.png" width=128 height=128></img></a>
</div>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O Git será a ferramenta utilizada para controle de versões e gerenciamento do código produzido e da própria documentação inerente ao código, a qual será armazenada na estrutura de uma Wiki.
Para hospedagem do código fonte, documentações e outros itens do projeto será utilizado um repositório no Github.

## 4 - Gerenciamento de repositórios de código

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Serão mantidos dois repositórios principais no Github: 
* O [BackEnd](https://github.com/fga-gpp-mds/Falko-2017.2-BackEnd) mantido junto a organização da Faculdade Gama no Github para projetos desenvolvidos pelas disciplinas de Gestão de Portfólio e Projetos de Software e Métodos de Desenvolvimento de Software, onde está disponível o código fonte da API do sistema. Serão mantidos, também, arquivos de configuração de ambientes de desenvolvimento e integração, arquivos de prototipagem e a documentação em geral.
* O [FrontEnd](https://github.com/fga-gpp-mds/Falko-2017.2-FrontEnd) também mantido junto a organização da Faculdade Gama no Github para projetos desenvolvidos pelas disciplinas de Gestão de Portfólio e Projetos de Software e Métodos de Desenvolvimento de Software. Esse repositório contém o aplicação em Vue.js que consome a API.

### 4.1 - Política de Commits

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no gerúndio indicando o propósito do commit, iniciado por letra maiúscula e sem ponto final.
- Ao commitar utilizar-se da linha de comando ```$ git commit -s```

Exemplo de mensagem de commit:
```Updating readme.md```


### 4.2 - Política de Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A branch <i>master</i> será sempre atualizada a partir da branch devel deste repositório. As branchs de desenvolvimento das funcionalidades deverão ser criadas sempre a partir da branch <i>devel</i>. Uma vez que as funcionalidades estejam concluídas deve ser aberto o Pull Request para a branch <i>devel</i>.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A integração contínua será configurada nas em todas as <i>branches</i>, e os Pull Requests só serão integrados à devel e master uma vez que as <i>builds</i> estejam passando.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nos pontos de entrega, será aberto um "Pull Request" da branch <i>devel</i> para a branch <i>master</i> do repositório oficial. Desta forma visa-se garantir a estabilidade da branch master do repositório oficial, que será utilizada para deploy automatizado da aplicação.

### 4.3 - Utilização das Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sempre que uma equipe de desenvolvimento for começar a trabalhar em algum Caso de Uso ou História de Usuário, deve-se criar a <i>branch</i> a partir da <i>master</i>, com o padrão definido abaixo:

#### Padrão para Casos de Uso:
- Nome da branch iniciada com UCX, onde X é o número de identificação do Caso de Uso. Em seguida o nome do Caso de Uso, com palavras em minúsculo e separadas por underline.
- Ex: UC01_manter_usuario

#### Padrão para Histórias de Usuário:
- Nome da branch iniciada com USX, onde X é o número de identificação da História de Usuário. Em seguida o nome da História de Usuário, com palavras em minúsculo e separadas por underline. Para Histórias Técnicas deve-se aplicar o mesmo padrão, porém substituindo USX por TSX, sendo X o número de identificação da História Técnica.

- Ex: US10_avaliar_jogo
- Ex: TS3_refatorar_classe_jogo

### 4.4 - Política de aprovação

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para que o "Pull Request" das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a <i>build</i> da Integração Contínua deve estar "passando" para tal funcionalidade.

### 4.5 - Uso das Issues

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Durante a segunda release, deverão ser utilizadas issues para mapear as demandas das Histórias de Usuário, de modo que cada issue deve ser identificada com <i>labels</i> que facilitem o seu mapeamento com as Histórias. Haverão <i>labels</i> para cada história desenvolvida, e além destas haverão as seguintes label padrão:

* Bug;
* Documentation;
* Software Configuration Management;
* Extras;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Desta forma, por exemplo, caso uma issue esteja mapeando um bug relacionado à História **Manter Usuário**, deve adicionar à ela as tags **Bug** e **Manter Usuário**.

## 5 - Gerenciamento repositórios de documentação

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A documentação do projeto ficará armazenada no repositório do projeto, chamado de [Falko-2017.2-BackEnd/wiki](https://github.com/fga-gpp-mds/Falko-2017.2-BackEnd/wiki).

### 5.1 - Política de Commits

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no gerúndio indicando o propósito do commit, iniciado por letra maiúscula e sem ponto final.
- Ao commitar utilizar-se da linha de comando ```$ git commit -m```

### 5.2 - Política de Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A <i>branch master</i> será sempre utilizada para manter os documentos. Não há restrições quanto a criação novas <i>branches</i> para propósitos de edição, adição ou exclusão de artefatos. Deve-se saber que contribuidores externos sem permissão de escrita no repositório, devem submeter um <i>merge request</i> a partir de um repositório <i>fork</i>.

### 5.3 - Versionamento do documento

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Deve-se manter uma tabela de histórico no topo de cada documento elaborado, esta tabela possibilitará descobrir quais alterações foram feitas no documento e quem foi o autor destas. A tabela de histórico deve ser no seguinte padrão baseado nos templates de RSC (2001):

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|DIA/MÊS/ANO que foi realizada a alteração|Versionamento do documento, seguindo o padrão **0.X**,**1.X**, **2.X**, **...**, **N.X** no qual muda-se de versão quando há alterações substanciais no artefato desde sua versão N.0|Descreve qual seção foi modificada ou qual alteração foi feita no artefato|Nome do autor/responsável pela alteração|

## 6 - Monitoramento e controle

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A equipe de gerenciamento do projeto deverá manter sobre revisão constante todos os artefatos produzidos para verificar se estão de acordo com o que foi estabelecido neste planejamento. Caso alguma política tenha sido violada, ou o não seguimento dos padrões aqui estabelecidos, o responsável será notificado e deverá corrigir imediatamente para manter a padronização nos itens de configuração.

## 7 - Referências

itSMF.  International:    IT  Service  Management,  an  introduction.  London:  Van  Haren Publishing, 2002.
RSC. Rational Software Corporation. Templates em HTML. 2001. Acessado em: 24 de Março de 2017. Disponível em: http://www.funpar.ufpr.br:8080/rup/webtmpl/index.htm.
