---
tags: [ feature, avaliacao-de-desempenho ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-177, CON-178, CON-182, CON-183 ]
---

# Avaliacao de desempenho

Ciclos de avaliacao: o RH cria no spa-admin, as pessoas respondem no spa-colab e a lideranca acompanha os liderados.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/desenvolvimento/avaliacao-de-performance` | admin | tela e menu: `community.evaluation.view`; rota: `permissions: []` | `evaluations` | `src/PerformanceEvaluation` |
| spa-colab-self | `/meu-desenvolvimento/minhas-avaliacoes` | colaborador | `permissionName: evaluations` | `evaluations` | `src/Performance` |
| spa-colab-supervisor | `/area-da-lideranca/avaliacoes` | lideranca (`role: manager`) | nenhuma chave de gestor na rota | `evaluations` | `src/Team/containers/PerformanceEvaluation` |

### O que muda sem acesso

- **spa-admin**: o container principal confere a permissao. Sem ela: toast "Usuario nao possui permissao necessaria." e vai pro dashboard. Area bloqueada: ver [[Features/features]].
- **spa-colab-self**: area bloqueada redireciona pra `/painel`.
- **spa-colab-supervisor**: area bloqueada volta pra `/area-da-lideranca`. Quem so lidera como gestor secundario nao ve a aba no menu.

## Comum a todas as visoes

Organisms em `@convenia/src/organisms/Performance/Evaluation`.

- Tipos de avaliacao: Autoavaliacao, Lideranca para liderado, Liderado para lideranca e Pares.
- Resultado de uma pessoa (`EmployeeEvaluationResults`): grafico e respostas agrupadas por tipo de avaliacao. Tipo sem dados nao aparece.
- Se o ciclo passou por calibracao, um aviso informa.
- O que cada um ve nas respostas depende das opcoes de ocultar definidas na criacao do ciclo.

### Status do ciclo

Rascunho, Programada, Indicacao, Aprovacao, Em andamento, Calibracao e Concluida. Indicacao e Aprovacao so existem quando o ciclo permite que gestores indiquem avaliadores pares.

## spa-admin

### Visao geral

- `/visao-geral`: colaboradores com busca por nome, cargo ou pessoa gestora. A linha abre `/colaborador/:id`.
- `/colaborador/:id` tem as abas "Desempenho" (ultima avaliacao com resultado) e "Avaliacoes" (lista; cada uma abre `/avaliacao/:evaluationId`). O salario no card depende de `employees.salary.view`.

### Ciclos de avaliacao

- `/ciclos-de-avaliacao`: abas com contagem pra Todas e cada status. Lista com nome, periodo, taxa de respostas e status. Busca por nome.
- Sem nenhum ciclo: estado vazio com "Criar nova avaliacao".
- Clicar num rascunho volta pro formulario na etapa em que parou; nos outros abre a visualizacao.

| Acao | Rascunho | Programada | Indicacao | Aprovacao | Em andamento | Calibracao | Concluida |
|---|---|---|---|---|---|---|---|
| Editar | sim | sim | sim | sim | sim | nao | nao |
| Duplicar | sim | sim | sim | sim | sim | sim | sim |
| Visualizar formulario | nao | sim | sim | sim | sim | sim | sim |
| Excluir | sim | sim | sim | sim | nao | sim | sim |
| Notificar | nao | nao | gestores | nao | avaliadores | nao | nao |
| Alterar periodo | nao | nao | nao | nao | sim | nao | nao |
| Finalizar | nao | nao | nao | nao | sim | sim | nao |
| Divulgar resultados | nao | nao | nao | nao | nao | sim | sim |
| Reabrir | nao | nao | nao | nao | nao | sim, com condicao | sim, com condicao |

- Compartilhar avaliacao aparece em todos os status, se existem outras empresas do grupo pra compartilhar.
- Reabrir so aparece se o resultado ainda nao foi divulgado pra nenhum colaborador.
- "Iniciar calibracao" so aparece em andamento e se o ciclo permite calibracao. Depois de iniciada, nao entram novas respostas.
- Indicacao tem "Avancar para aprovacao". Aprovacao tem "Retomar indicacoes" e "Aprovar indicacoes"; ao aprovar, o ciclo fica Programada ate a data de inicio.
- Duplicar cria um rascunho com as mesmas informacoes.
- Divulgar em Calibracao vai so pra liderancas; em Concluida pode incluir os liderados.
- Finalizar um ciclo em calibracao encerra a calibracao.

### Formulario

- `/formulario/:evaluationId?` so no desktop. Etapas: Informacoes Gerais, Pessoas Avaliadas, Configuracoes, Formulario e Peso.
- Informacoes gerais: nome (unico), periodo, horario de disparo, descricao, pessoas avaliadoras, regras de pares (automatico ou nao, quem conta como par, limite de 1 a 20), o que ocultar, tipo de formulario e calibracao.
- O formulario pode ser igual pra todos ou separado por departamento, por time ou por cargo. Trocar o tipo apaga as perguntas, com confirmacao.
- Pessoas avaliadas: filtros por cargo, centro de custo, departamento, vinculo e tempo minimo de casa. A lista e processada em segundo plano e a pessoa pode sair da tela. Alerta quando o ciclo tem pares e a pessoa nao tem nenhum par.
- Configuracoes: escala, faixas de performance (Alta performance, Mantenedor, Baixa performance) e Matriz 9Box.
- Perguntas podem vir de um template. Trocar o template apaga as perguntas, com confirmacao. Pergunta do tipo Texto nao conta na nota.
- Criar competencia nova so com `settings.performance.edit`.
- Com o ciclo em andamento, so a data de encerramento e as pessoas avaliadas continuam editaveis; perguntas e pesos ficam bloqueados.

### Visualizacao de um ciclo

- Abas: Resultados consolidados, 9Box (so desktop), Resultados individuais e Informacoes gerais. Com o ciclo programado as abas nao aparecem, so as informacoes.
- "Exportar Avaliacao" (desktop) aparece em andamento, em calibracao ou concluida, com ao menos uma avaliacao iniciada. O arquivo sai em `/avulso/processando-relatorio-avaliacao/:jobBatchId`.
- O botao de finalizar ou reabrir no cabecalho some depois que o resultado foi divulgado pra algum colaborador.
- Resultados individuais: em Indicacao e Aprovacao a acao da linha gerencia os avaliadores; em Concluida divulga o resultado pra pessoa; nos outros status fica desabilitada.
- 9Box em grade ou lista. Sem configuracao ou sem pergunta ligada aos eixos, aparece a explicacao do motivo.
- Na 9Box, clicar numa pessoa abre "Evolucao": historico de performance, historico 9Box, informacoes gerais e calibracoes.
- Calibrar nota exige `evaluation.calibration.edit` e o ciclo em Calibracao. Salario no modal depende de `employees.salary.view`; senioridade, da area `job_seniority`.

## spa-colab-self

- Abas "Disponiveis" e "Historico".
- `/disponiveis`: ciclos em que a pessoa tem algo pra responder, com progresso por tipo. A linha abre `/avaliadores/:companyId/:evaluationId`, com quem ela precisa avaliar e o status de cada um (Concluida ou Nao respondida).
- Clicar numa pessoa abre o formulario em outra aba: `/avaliacao-de-desempenho/:companyId/:evaluationId/:evaluationPersonId`.
- Cada resposta e salva na hora. "Limpar" apaga todas, com confirmacao.
- Enviar pede confirmacao. Depois de enviado, ou se o ciclo nao esta em andamento, o formulario nao abre mais: "A avaliacao ja foi enviada!".
- `/historico`: avaliacoes com resultado pra pessoa. `/historico/:companyId/:evaluationId` mostra o proprio resultado, sem a etiqueta de performance.

## spa-colab-supervisor

- `/area-da-lideranca/avaliacoes` redireciona pra `/colaboradores`. Abas "Colaboradores" e "Visao geral".
- `/colaboradores`: liderados. A linha abre `/colaborador/:id/:companyId`, com as abas da ultima avaliacao e "Avaliacoes".
- Em "Avaliacoes" do liderado, a acao da linha divulga o resultado pra pessoa, com confirmacao. Fica desabilitada se ja foi divulgado ou se o ciclo esta em calibracao.
- `/visao-geral`: ciclos com liderados, busca por nome. "Divulgar resultados" envia pra todos os liderados do ciclo; fica desabilitada sem colaboradores ou em calibracao.
- `/avaliacao/:evaluationId/:companyId`: abas "Resultados individuais" e "Nine Box".
- Resultados individuais: com o ciclo em Indicacao, a acao da linha abre a indicacao de avaliadores pares (incluir, ativar, excluir); nos outros status divulga o resultado pra pessoa, e fica desabilitada se ja foi divulgado.
- `/avaliacao/:evaluationId/:companyId/nine-box/{grid,list}`: igual ao 9Box do admin. "Evolucao" abre sem a opcao de calibrar. Salario depende da chave `salary` na empresa do liderado.
- `/avaliacao/:evaluationId/:companyId/colaborador/:employeeId`: resultado do liderado no ciclo, com navegacao entre pessoas.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Criar e gerenciar ciclos | sim | nao | nao |
| Responder avaliacao | nao | sim | nao (responde em `/meu-desenvolvimento/minhas-avaliacoes`) |
| Quem aparece nos resultados | toda a empresa | a propria pessoa | liderados |
| Indicar avaliadores pares | em Indicacao e Aprovacao | nao | so em Indicacao |
| Aprovar indicacoes | sim | nao | nao |
| Divulgar resultado | liderancas e colaboradores | nao | liderados |
| Calibrar nota | com `evaluation.calibration.edit` | nao | nao |
| 9Box | sim, so desktop | nao | sim |
| Exportar | sim | nao | nao |

## Referencias cruzadas

- [[Features/features]]
- [[Features/reunioes-1-1]]
- [[Features/pdi]]
- [[Features/equipe]]
- Mapa do scanner: [convenia/obsidian#2](https://github.com/convenia/obsidian/pull/2) (`feature-avaliacao-de-desempenho.md`)
