---
lang: pt-br
permalink: /github-copilot/devops/open-source/2026/12/03/testing-onboarding-docs-with-github-copilot-evals.html
layout: post
title: "Quero que o repositório tente seguir a própria documentação de onboarding"
seo_title: "Testando Documentação de Onboarding com GitHub Copilot Evals"
description: "Usei o GitHub Copilot Evals para testar se um contribuidor consegue seguir o guia de setup, achar um comando quebrado e ver a doc passar após o reparo."
image: https://raw.githubusercontent.com/samueltauil/docs-as-test/main/docs/images/vally-compare.png
date: 2026-12-03
categories: [github-copilot, devops, open-source]
tags: [github-copilot, copilot-cli, evals, documentation, developer-tools, open-source]
---

Quando comecei a aprender Julia, contribuir com a documentação foi uma das formas mais rápidas que encontrei de entender um projeto antes de mexer em código mais complexo. Usei a mesma abordagem quando comecei a contribuir com o [pacote Julia KomaMRI](https://github.com/JuliaHealth/KomaMRI). Ler um guia me ajudou a me orientar; melhorá-lo me fez acompanhar como o projeto funcionava. Será que eu conseguiria dar a esse mesmo caminho da primeira contribuição um teste repetível?

Essa pergunta virou o [docs-as-test](https://github.com/samueltauil/docs-as-test), uma pequena demo construída em torno de um projeto Node.js minúsculo chamado Welcome Board. Ela verifica se um novo contribuidor consegue seguir o guia de setup, colocar o projeto para rodar e chegar até os testes sem precisar adivinhar nada.

## O guia é a primeira contribuição

Em muitos projetos open-source, a documentação é um lugar acolhedor para começar. Você aprende o vocabulário, se situa e entende como os mantenedores esperam que o projeto funcione. Às vezes a primeira edição é a correção de um typo. Às vezes é uma correção útil nas instruções de setup. De qualquer forma, você já está aprendendo o projeto.

O incômodo é que o código muda mais rápido que os guias de setup. Um comando é renomeado, um pré-requisito muda ou um passo fica desatualizado. As instruções ainda podem soar perfeitamente bem enquanto levam um novo contribuidor a um beco sem saída.

Não houve nenhum protótipo fracassado por trás disso. Eu queria um exemplo controlado, com um guia de setup e uma fonte deliberada de drift. O app de exemplo se chama Welcome Board, o que parece apropriadamente animado para um projeto que testa se as suas instruções de boas-vindas ainda funcionam.

## Um comando fica obsoleto

O guia em `CONTRIBUTING.md` pede que o contribuidor execute estes comandos em ordem:

```sh
npm install
npm run db:setup
npm test
```

O projeto tem um custom agent `new-hire` em `.github/agents/new-hire.agent.md`. Ele lê o guia e executa os comandos documentados exatamente como estão, um de cada vez. Ele não inspeciona outros arquivos para deduzir o setup, não conserta um comando que falhou e não edita o projeto. Se algo falha, ele reporta o que aconteceu e para.

Esse limite importa para o exercício. Se o agent encontra um comando quebrado e silenciosamente substitui por algo que por acaso funciona, o que aprendemos é que ele sabe improvisar, não que o guia está atualizado. O eval pede que ele se comporte como um contribuidor que está seguindo as instruções que recebeu.

## Transforme o guia em uma verificação repetível

A definição do eval fica em `evals/onboarding/eval.yaml`. Ela coloca o guia, os arquivos de pacote, o código-fonte, os scripts, os testes e o custom agent em um workspace descartável. A tarefa é simples: delegar para o `new-hire`, configurar o projeto e rodar os testes seguindo o `CONTRIBUTING.md`.

Quatro graders olham para evidências diferentes. Um verifica se o agent usou o `new-hire`; outro verifica se ele rodou `npm test`; um command grader executa os testes do projeto; e um LLM judge revisa a trajetória registrada e o workspace com base na rubric de seguir a documentação. Os quatro precisam passar. Os três primeiros são verificações determinísticas. O LLM judge pode variar entre execuções, então eu leio as evidências dele em vez de tratar um único veredito como a história toda.

Neste projeto, o [GitHub Copilot Evals](https://github.com/github/evals) fornece o workflow de eval em um host do Copilot. O [Vally](https://microsoft.github.io/vally/), o runner open-source usado por baixo, prepara os arquivos, executa a tarefa, registra a trajetória e pontua os graders. O eval é algo que eu criei para esta demo; o Evals não é um recurso automático de auditoria de documentação.

O mesmo eval pode ser executado de um terminal com o Vally:

```sh
vally eval --eval-spec evals/onboarding/eval.yaml --workers 1 --max-retries 0
```

Eu o executo uma vez com o guia e o projeto em sincronia. O baseline registrado passa nos quatro graders.

![Dashboard do Vally mostrando a execução baseline de onboarding com os quatro graders passando](https://raw.githubusercontent.com/samueltauil/docs-as-test/main/docs/images/vally-baseline.png)

Então faço uma pequena mudança no `package.json`: renomeio o script `db:setup` para `db:seed`, sem tocar no guia. As instruções continuam dizendo `npm run db:setup`, então o comando falha. O agent reporta a falha em vez de procurar uma substituição. Na execução de drift registrada, a verificação de delegação passa, enquanto as verificações de execução de testes, resultado dos testes e seguir a documentação falham.

![Dashboard do Vally mostrando a execução de drift: a delegação do agent passa enquanto os outros três graders falham](https://raw.githubusercontent.com/samueltauil/docs-as-test/main/docs/images/vally-drift.png)

Para reparar a demo, mudo apenas o `CONTRIBUTING.md` para dizer `npm run db:seed` e rodo o mesmo eval de novo. Os quatro graders passam. O agent, a rubric e os scripts do projeto ficam intocados; o que precisava de conserto era o guia.

![Dashboard do Vally mostrando a execução de onboarding reparada com os quatro graders passando](https://raw.githubusercontent.com/samueltauil/docs-as-test/main/docs/images/vally-repair.png)

O Vally pode salvar as execuções e compará-las lado a lado. Nesta comparação registrada, a execução de drift tem 0% de taxa de aprovação e a execução reparada tem 100%. Esses números descrevem estas execuções, não todos os caminhos de onboarding possíveis. O judge também pode variar, e é por isso que vale a pena olhar o trace e as evidências dos graders.

![Comparação do Vally entre as execuções registradas de drift e reparo, mostrando os resultados dos graders e as taxas de aprovação](https://raw.githubusercontent.com/samueltauil/docs-as-test/main/docs/images/vally-compare.png)

## Um ensaio antes de o novato chegar

Eu penso no eval como um ensaio. O repositório entrega ao novato o guia e o projeto como existem hoje, e depois verifica se o caminho documentado ainda leva a um setup funcionando. Quando um comando sofre drift, o ensaio pega o problema antes que alguém precise parar e perguntar o que o guia quis dizer.

Escrever docs foi como encontrei meu caminho para dentro do KomaMRI. Gosto que este eval me deixe verificar se a próxima pessoa consegue usar esse mesmo tipo de porta de entrada.

O projeto está em [samueltauil/docs-as-test](https://github.com/samueltauil/docs-as-test). Se a documentação é como alguém entra em um projeto, quero que o repositório tente esses passos antes dela.
