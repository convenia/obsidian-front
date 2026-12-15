---
tags: [ feature, reunioes-1-1 ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-177, CON-178, CON-183, CON-186, CON-194 ]
---

# Reunioes 1:1

Agendamento e documentacao das conversas entre duas pessoas. A pessoa que cria a reuniao e a dona (`ownerEmployeeId`) e conduz a documentacao.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/desenvolvimento/performance` | admin | `community.one-on-one.view` | `one_on_one` | `src/OneOnOne` |
| spa-colab-self | `/meu-desenvolvimento/reunioes-1-1` | colaborador | chave de colaborador `oneOnOne` | `one_on_one` | `src/OneOnOne` |
| spa-colab-supervisor | `/area-da-lideranca/reuniao-1-1` | lideranca (`role: manager`) | chave de gestor `oneOnOne` | `one_on_one` | `src/Team/containers/OneOnOne` |

### O que muda sem acesso

- **spa-admin**: sem a permissao a rota redireciona pro dashboard. Se a API recusar a listagem: toast "Usuario nao possui permissao" e vai pra `/painel`.
- **spa-colab-self**: area bloqueada ou sem a chave, volta pra `/meu-desenvolvimento`.
- **spa-colab-supervisor**: area bloqueada ou sem a chave, volta pra `/area-da-lideranca`.

### Quem ve o conteudo da documentacao

- **spa-admin**: depende da configuracao da empresa que libera o historico de 1:1 pro RH. Sem ela, a lista de reunioes aparece sem a coluna "Conteudo Visivel", sem acoes e sem clique. Com ela, so abre a reuniao concluida.
- **spa-colab-supervisor**: ve as proprias reunioes. As reunioes do liderado com liderancas anteriores dependem da permissao `view.one.on.one.historic`, que tambem libera o filtro por pessoa gestora.
- Reuniao feita antes da liberacao continua restrita: "Conteudo nao disponivel", nas duas visoes.
- Com a reuniao em andamento ou pausada, um aviso diz quem podera ver o conteudo.

## Comum a todas as visoes

Organisms em `@convenia/src/organisms/Performance/OneOnOne`.

- Status: Agendada, Atrasada, Em andamento, Pausada e Concluida.
- Lista de reunioes de uma pessoa: categoria, data, horario e status, com filtro por status, categoria e data da reuniao.
- Documentacao concluida: pauta, avaliacao da reuniao, tarefas, respostas por secao do template, anotacoes compartilhadas e resumo.
- "Baixar documentacao" so existe com a reuniao concluida e conteudo visivel pra quem esta vendo.

## spa-admin

Consulta das reunioes de toda a empresa e gestao de templates. Nao agenda nem conduz reuniao.

- `/desenvolvimento/performance`: tabela de colaboradores com pessoa gestora, data da ultima 1:1, data da proxima 1:1 e risco de turnover. Mobile: colaborador e risco. O risco da propria pessoa logada nao aparece.
- Filtros: risco de turnover, pessoa gestora, tempo minimo de casa, departamento, time, centro de custo, vinculo, data da ultima e da proxima 1:1.
- `/desenvolvimento/performance/colaborador/:employeeId`: reunioes da pessoa. O salario no card depende de `employees.salary.view`. A unica acao da linha e baixar a documentacao.
- `.../documentacao/:oneOnOneId`: leitura da documentacao. Reuniao nao concluida mostra "Conteudo ainda nao disponivel". Tem "Salvar como template de 1:1".

### Templates 1:1

- Nome (max. 67, unico), descricao (max. 115), publico, e secoes com perguntas (ao menos uma secao).
- Publico: Apenas RH, Pessoas gestoras, Pessoas colaboradoras ou Toda empresa.
- Templates do sistema nao podem ser editados nem excluidos. Templates do RH so podem ser editados ou excluidos no spa-admin.
- Compartilhar o template com outras empresas do grupo existe so no spa-admin.

## spa-colab-self

- `/meu-desenvolvimento/reunioes-1-1`: reunioes da pessoa logada, com card lateral e salario proprio visivel.
- Com quem pode agendar:
  - com `all.company.employees.one.on.one`, escolhe qualquer colaborador da empresa;
  - com `only.supervisor.one.on.one` e sendo lideranca, tambem escolhe a pessoa;
  - nos outros casos a reuniao e com a propria pessoa gestora. Sem gestor vinculado: "Nao existe pessoa gestora atrelada ao seu perfil" e nao da pra criar.
- "Templates 1:1" so aparece pra quem pode escolher a pessoa.
- Reuniao concluida ou em andamento mostra o icone de ver documentacao; nas outras abre o menu de acoes.
- `detalhes/:oneOnOneId`: leitura. `detalhes/:oneOnOneId/em-andamento`: documentacao. `detalhes/:oneOnOneId/editar`: reuniao concluida.
- Sem permissao pra reuniao: toast "Usuario nao possui permissao." e volta pra lista.

### Agendar e conduzir (spa-colab-self e spa-colab-supervisor)

- "Criar nova 1:1" (desktop) oferece "Agendar nova reuniao" ou "Iniciar reuniao" na hora.
- Agendamento: pessoa, categoria, data (de hoje em diante), hora e duracao (30, 45 ou 60 minutos), com recorrencia opcional. O formulario avisa quando o horario esta ocupado na agenda de uma ou das duas pessoas.
- Reuniao com chamada de video abre no Google Meet ou no Microsoft Teams.
- Iniciar pede um template. Trocar o template durante a reuniao apaga as anotacoes, com confirmacao.
- So a pessoa dona inicia, pausa e finaliza. A outra pessoa pode reagendar, abrir a chamada, incluir pauta e excluir.
- Pauta: cada pessoa inclui a sua (max. 1100) e escolhe compartilhar agora ou so quando a reuniao comecar. So quem criou edita ou exclui.
- "Interromper" salva e deixa a reuniao Pausada. "Finalizar" conclui e leva pra tela de edicao.
- Depois de concluida, respostas e anotacoes compartilhadas continuam editaveis.
- Avaliacao da reuniao: nota de 1 a 5 e comentario. A avaliacao feita pela pessoa colaboradora e compartilhada com o RH.
- Resumo por IA so aparece se a empresa permite interagir com IA.

| Acao na linha | Dona da reuniao | Outra pessoa |
|---|---|---|
| Iniciar reuniao | Agendada, Atrasada | nao |
| Abrir chamada de video | Agendada, Atrasada | Agendada, Atrasada, Pausada |
| Retomar reuniao | Pausada, Em andamento | nao |
| Reagendar | Agendada, Pausada, Atrasada | Agendada, Pausada, Atrasada |
| Baixar documentacao | Concluida | Concluida |
| Excluir | sempre | sempre |

## spa-colab-supervisor

- `/area-da-lideranca/reuniao-1-1` redireciona pra `proximas-reunioes`. Abas "Proximas reunioes" e "Colaboradores".
- `proximas-reunioes`: categoria, colaborador, data, horario e status, com busca por colaborador ou categoria, filtros, templates e criacao (desktop).
- `colaboradores`: liderados com data da ultima e da proxima 1:1 e risco de turnover. Nao tem a coluna de pessoa gestora.
- `colaborador/:employeeId/:companyId/reunioes-1-1`: reunioes do liderado. A coluna "Conteudo Visivel" mostra quais podem ser abertas. Em reuniao de outra pessoa dona, a unica acao e baixar a documentacao.
- O salario no card depende da chave `salary` na empresa do liderado.
- Documentacao em andamento tem a aba "Consultar PDI", se a area `individual_development_plans` esta liberada e a pessoa tem PDI. Ver [[Features/pdi]].
- Na avaliacao da reuniao, a lideranca informa tambem o risco de turnover e o motivo, e escolhe se o liderado pode avaliar.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Quem aparece | toda a empresa | a propria pessoa | liderados |
| Agendar e conduzir | nao | sim | sim |
| Ver documentacao | so concluida, com a configuracao da empresa | das proprias reunioes | das proprias e, com permissao, das anteriores do liderado |
| Risco de turnover | ve | nao informa | informa e ve |
| Templates | do RH, com compartilhamento entre empresas | proprios, se pode escolher a pessoa | proprios |
| Aba de PDI na documentacao | nao | nao | sim |

## Referencias cruzadas

- [[Features/features]]
- [[Features/pdi]]
- [[Features/avaliacao-de-desempenho]]
- [[Playbook/visao-profile]]
