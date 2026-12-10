# Transito Inteligente - Semáforo inteligente que analisa ocorrências de trânsito, resume e trás soluções

Link da aplicação: https://brenons2607.github.io/smart-t/

## Informações gerais

* **Disciplina:** : TII Sistemas Inteligentes
* **Ano/Semestre:** 2026/2

## Alunos integrantes da equipe

* Breno Nascimento da Silva
* Samuel Duarte de Sousa Santos
  

## Professores responsáveis

* Sandro Jerônimo de Almeida


## Resumo

Nosso projeto tem como objetivo aprimorar o tránsito no Brasil, com o intuito de otimizar o tempo gasto em engarrafamentos, priorizando a segurança do usuário e dos demais agentes de transíto.

## Problema

Atualmente, o Brasil enfrenta sérios problemas relacionados ao trânsito urbano. Uma
demonstração disso é um levantamento realizado pela Confederação Nacional da Indústria
(CNI), que revelou que 36% dos brasileiros que vivem em grandes cidades passam mais de
uma hora por dia no trânsito.

## Solução proposta

A solução proposta para o projeto Trânsito Inteligente consiste no desenvolvimento de uma aplicação de software que utiliza Inteligência Artificial generativa para analisar informações relacionadas ao trânsito.

A aplicação permite que o usuário envie dados em diferentes formatos, como textos, imagens e áudios. Por meio da integração com a API do Google Gemini, o sistema interpreta essas informações e apresenta respostas, descrições e análises que podem auxiliar na identificação de problemas e na compreensão de situações do trânsito.

O projeto é classificado principalmente como uma aplicação web, desenvolvida com HTML, CSS e JavaScript, integrada a um serviço externo de Inteligência Artificial. Não se trata de um sistema embarcado, dispositivo ou circuito eletrônico, pois não depende de hardware específico para seu funcionamento

## Arquitetura da solução

O Trânsito Inteligente é uma aplicação web desenvolvida com HTML, CSS e JavaScript, integrada à API do Google Gemini.

O usuário pode enviar textos, imagens ou áudios para análise. O JavaScript prepara os dados e os envia à API, que processa as informações e retorna os resultados, exibidos na interface. O sistema também possui métricas para avaliar os dados e um histórico das análises.

O fluxo de funcionamento é: Usuário → Interface Web → JavaScript → API Gemini → Resultados.

A solução é exclusivamente de software, sem utilização de hardware ou banco de dados externo.

## Tecnologias utilizadas

* **Linguagens:** JavaScript e HTML
* **Ferramentas:** Vscode, github, Gemini como I.A e chave API

## Instruções de utilização

Para a utilização da aplicação Web, são necessários inicialmente o navegador atualizado e uma chave API do google gemini. Para configurar basta baixar o repositório para o computador, abrir o arquivo .html, abrir em uma IDE com o vscode e executar a aplicação por meio da extensão "Live Server" e aplicar sua chave API no campo indicado.

Utilização:

a)Acesse a tela de análise de ocorrências

b)Escolha o tipo de entrada, seja texto, áudio ou imagem

c)Marque a opção de consentimento para o envio de dados para API

d)Clique em Analisar

## Estrutura do repositório

* **`/Codigo`** — Código fonte da aplicação web 
* **`/Divulgacao`** — Apresentação por slide e aplicação publicada no github apps e Canvas do projeto Trânsito Inteligente, apresentando o modelo de negócio, a proposta de valor, o público-alvo, os problemas identificados e a solução proposta.
* **`/Documentaocao`** - Contextualização da problema tratato, além de todos requisitos e ferramentas utilizadas

## Uso de Inteligência Artificial de forma auxíliar:

Função Base64: auxílio na compreensão e implementação da conversão de arquivos de imagem e áudio para Base64. Contexto do Gemini: apoio no aprimoramento e organização das instruções/contexto enviadas à API, definindo como a I.A deveria analisar e devolver uma resposta. CSS e interface visual: Utilizamos para criar a parte estética e pra organização dos elementos.


