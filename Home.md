# Caderno Pyton
Este é um exemplo de código em python:
 
`print("Olá mundo")`

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version` 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:

`python`

Para sair do prompt do python digitar:

`exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação

`(TAB)`

## 2 - Exercicios de programação
2.1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números 
Resposta:[https://github.com/GLzinhu/Caderno-digital/commit/eca7b81c029c051282df009192639668ce6072ec#diff-84890176493004608d9b9bc88bb5ef86e4931b415d91fbeca57e0fb710140717](https://github.com/GLzinhu/Caderno-digital/commit/eca7b81c029c051282df009192639668ce6072ec#diff-84890176493004608d9b9bc88bb5ef86e4931b415d91fbeca57e0fb710140717)

2.2 - Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade[https://github.com/GLzinhu/Caderno-digital/blob/main/idade.py](https://github.com/GLzinhu/Caderno-digital/blob/main/idade.py)

# 3 - Game RENPY
Questões:

3.1 - O que é RENPY?

R:O Ren'Py Visual Novel Engine é uma ferramenta ([motor de jogo]de construção de jogos que facilita a criação de [visual novels], um subgênero de jogos de aventura, onde o jogador assume o lugar do personagem principal, cuja, interações se dão mais por escolhas narrativas.

3.2 - Como feito para instalar e criar um novo jogo no RENPY?

R:Pesquisar o site renpy no google e fazer downlond do aplicativo, para criar o jogo é necessário a criação de um novo projeto escolhendo as opções de estilização do site, após isso é preciso colocar a pasta na qual contem os códigos do jogo no vs code para poder programa-lo assim definindo os personagens, imagens, musicas, cenário e falas.

3.3 - Qual o comando para criar um novo personagem?

R: define e = `Character("SquidGame")`

3.4 - Como exibir a fala do personagem?

R: e `"Hey, então você é o novo participante?"`

# 4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:Primeiro temos que decidir a pergunta a ser feita, depois disso determinar as respostas, uma para sim e outra para não, após isso colocar aas ações a serem feitas depois da decisão tomada. A seguir um exemplo do codigo. menu:

``"Não vou matar aula.":``
    ``jump aula1``

``"Sim,vamos vai ser legal.":``
    ``jump aula2``
label aula1:

``b "Eu não faço essse tipo de coisa."``

``jump marry``
label aula2:

``b "Para onde iremos ir? O que vamos fazer?."``

``jump marry``
label marry:

`b "De qualquer modo é melhor ir para a aula"`

# 5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].
`nome=input ("Qual o seu nome?")`
`print ('Seja bem vindo/a ' + nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.
`f=input ("Qaul a temperatura em °F?")`
`x=float (f)`
`print (x)`
`c= 5 * ((f-32) / 9)`
`print (c)`

C = 5 * ((F-32) / 9).

5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante

