# Introdução
Esse documento tem como objetivo explicitar os sistemas de pontuação de _User Stories_ utilizados no Falko.

# Pontuação por Tamanho de Camiseta
Esse sistema foi utilizado inicialmente devido à inexperiência e heterogeneidade do conhecimento na equipe. Isso se deve principalmente ao fato de parte da equipe ter trabalhado apenas no front-end ou back-end da aplicação na primeira release. Esta circunstância dificultou a eleição de uma atividade base para a definição de um ponto.  

Assim, a pontuação foi realizada da seguinte forma:
* **PP:** Histórias muito pequenas/simples.
* **P:** Histórias pequenas/simples.
* **M:** Histórias de tamanho médio.
* **G:** Histórias grandes.
* **GG:** Histórias muito complexas.

# Pontuação por Fibonacci
Após duas sprints, a equipe de GPP percebeu que o time possuía maturidade suficiente para escolher uma história base para a pontuação. Assim, à partir da Sprint 03 foi definido um novo sistema de pontos baseado na sequência de Fibonacci (com alguns números adaptados para facilitar a votação).

A pontuação foi realizada no seguinte parâmetro-base:

**Um CRUD completo (com back-end e front-end) equivale à 5 pontos**.

Assim, o tamanho de uma história pôde ser estimada levando em consideração esse peso. A escala completa contém os seguintes números:

**Escala de Pontuação:** 1, 2, 3, 5, 8, 13, 20, 40

Apesar da equipe ter definido os valores 20 e 40 na escala (adaptada) de _Fibonacci_, histórias classificadas com essas notas serão quebradas em histórias menores, possíveis de serem realizadas em uma sprint.

# Conversão das Escalas
Analisando os pesos definidos em tamanhos de camisa nas primeiras sprints, e suas respectivas notas na nova escala, a equipe pôde fazer a devida conversão, utilizando os seguintes pesos:

* **PP:** 1 ponto na nova escala.
* **P:** 2 pontos na nova escala.
* **M:** 5 pontos na nova escala.
* **G:** 8 pontos na nova escala.
* **GG:** 13 pontos na nova escala.
