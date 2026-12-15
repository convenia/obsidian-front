---
tags: [ feature, pdi ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-173, CON-177, CON-178, CON-185, CON-186, CON-194 ]
---

# PDI

Plano de Desenvolvimento Individual (IDP no codigo). Um PDI tem competencias (skills) e cada competencia tem planos de acao (activities).

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/desenvolvimento/pdi` | admin | menu: `community.individual_development_plans.view`; rota: `permissions: []` | `individual_development_plans` | `src/IDP` |
| spa-colab-self | `/meu-desenvolvimento/pdi` | colaborador | `permissionName: individual_development_plans` + chave de colaborador `individualDevelopmentPlan` | `individual_development_plans` | `src/IDP` |
| spa-colab-supervisor | `/area-da-lideranca/pdi` | lideranca (`role: manager`) | nenhuma chave de gestor na rota | `individual_development_plans` | `src/Team/containers/IDP` |

### O que muda sem acesso

- **spa-admin**: sem a permissao de view o item some do menu, mas a rota nao exige a permissao. Area bloqueada: ver as regras gerais em [[Features/features]].
- **spa-colab-self**: area bloqueada redireciona pra `/painel`. Sem a chave `individualDevelopmentPlan` o item some do menu e, pela URL da listagem, aparece o toast "Usuario nao possui permissao necessaria." e a pessoa volta pro `Painel`. Essa checagem fica na listagem, nao no detalhe.
- **spa-colab-supervisor**: area bloqueada redireciona pra `/area-da-lideranca`. Quem so lidera como gestor secundario nao ve a aba no menu.

## Comum a todas as visoes

Organisms em `@convenia/idp-organisms`: `IdpsTable` (PDIs de uma pessoa) e `IdpDetails` (um PDI).

### Lista de PDIs de uma pessoa

- Colunas no desktop: Nome do PDI, Previsao de Entrega, Progresso, Status. No mobile vira lista de cards com nome, data e status.
- Busca "Procure pelo nome do PDI" e filtro lateral com Progresso (Nao iniciado, Em andamento, Concluido) e Previsao de entrega (periodo). O botao de filtro mostra quantos filtros estao ativos; "Limpar Filtros" fica desabilitado sem filtro.
- Busca e filtro rodam no front, sem requisicao. O que nao casa continua na lista, apagado, depois dos resultados, e o clique nele nao faz nada.
- Cores do progresso: neutro em 0, alerta de 1 a 79, sucesso a partir de 80, erro se pausado.
- Clicar na linha abre o detalhe.
- Previsao de entrega vencida ganha icone de atencao, menos quando o PDI ou o plano de acao esta concluido.

### Detalhe do PDI

- Cabecalho com nome, descricao, resultado final, inicio, previsao, conclusao e progresso (descricao e resultado final so no desktop).
- Competencias em cards que abrem e fecham, com quantidade de planos de acao e progresso (concluidos sobre total, arredondado).
- Plano de acao: nome, previsao de entrega, data de conclusao, anexos. Clicar na linha abre o detalhe com descricao, resultado final, links, anexos, quem criou e quem editou.
- Plano de acao sem previsao mostra "Sem previsao." e nao pode ser marcado como concluido.
- Aviso no topo: se algum plano nao tem previsao, pede pra adicionar; se o PDI esta pausado, mostra quem pausou, quando e o motivo.
- Filtro do detalhe: status dos planos (Pendentes, Concluidas, Em atraso), ordem por criacao e previsao de entrega. Com PDI em 100% o filtro de status some.
- Anexo abre em preview, com navegacao entre arquivos e download.

## spa-admin

Somente leitura do PDI das pessoas, com gestao de templates.

- `/desenvolvimento/pdi`: tabela de colaboradores (`IdpEmployeesTable`). Clicar na linha vai pra `/desenvolvimento/pdi/:employeeId`.
- `/desenvolvimento/pdi/:employeeId`: PDIs da pessoa. A unica acao da linha e baixar o PDF (tooltip "Baixar PDI"). Nao existe "Criar Novo Pdi", editar nem excluir.
- `/desenvolvimento/pdi/:employeeId/detalhes/:idpId`: sem criar, editar ou excluir competencia e plano de acao, checkbox desabilitado e anexos sem remover. A unica acao do cabecalho e "Salvar como template".
- Pessoa nao encontrada: toast "Nao foi possivel encontrar o PDI." e volta pra lista de colaboradores. Falha ao listar: "Falha ao buscar pelos PDIs.".
- O salario no card lateral da pessoa depende de `employees.salary.view`.
- Mostra sempre o nome completo.

### Tabela de colaboradores e templates (spa-admin e spa-colab-supervisor)

- Colunas: Colaborador, Pessoa Gestora, PDI Atual (o ultimo da lista), PDIS Concluidos (concluidos/total), Progresso Total. No mobile ficam Colaborador e Progresso Total.
- Busca por colaborador ou pessoa gestora. Filtro por progresso e ordenacao (A-Z, Z-A, Progresso). A tabela mostra 10 linhas e carrega mais 10 por scroll, sem nova requisicao.
- "Templates PDI" (so desktop) abre "Configurar Templates PDI": adicionar, editar e excluir. Excluir um template nao altera PDIs ja criados com ele.
- Template: nome (max. 67, unico ignorando caixa e espacos), descricao (max. 220), resultado final (opcional, max. 220), compartilhamento (obrigatorio, opcoes vindas da API) e ao menos uma competencia. Sem competencia: toast de erro e o modal continua aberto.
- Cada template mostra com quem foi compartilhado: so voce, liderados, liderancas, toda a empresa, ou liderancas e liderados.

## spa-colab-self

- `/meu-desenvolvimento/pdi` redireciona pra `/meu-desenvolvimento/pdi/lista`.
- A pessoa cria, edita, exclui e baixa os proprios PDIs. No menu da linha, "Baixar PDI" so aparece com progresso acima de 0 e "Editar" some se o PDI esta pausado.
- Detalhe em `/meu-desenvolvimento/pdi/:idpId`. PDI inexistente: toast "Nao foi possivel encontrar o PDI." e volta pra lista.
- No cabecalho do detalhe (desktop): pausar (so com progresso abaixo de 100) e editar.
- Sempre ve o proprio salario no card lateral.
- Nao tem templates pra gerenciar, mas pode criar um PDI a partir de um template compartilhado.

### Criar e editar (spa-colab-self e spa-colab-supervisor)

- "Criar Novo Pdi" abre a escolha do tipo: Personalizado, Evolucao ou mudanca de cargo, ou um template. "Continuar" so habilita com uma opcao marcada.
- Personalizado e template: nome (max. 67, unico entre os PDIs da pessoa), descricao, data inicial, previsao de entrega e resultado final opcional. Com 100% de progresso, a edicao tambem pede data de conclusao.
- Evolucao ou mudanca de cargo: cargo, senioridade e nivel (os dois ultimos so quando cadastrados), datas e ao menos uma competencia.
- Depois de criar, aparece "Boas praticas para criacao de PDIs"; ao fechar, vai pro detalhe do PDI novo.
- Competencia: nome (max. 220). Excluir a competencia exclui os planos de acao dela.
- Plano de acao: nome (max. 67), descricao (max. 220), previsao dentro do periodo do PDI, links, resultado final e ate 10 anexos (txt, jpg, jpeg, gif, bmp, png, pdf; limite `sizeLimit: 8`). Link sem `http` recebe `https://`.
- No mobile nao ha botoes pra criar PDI, competencia ou plano de acao.

### Pausar e retomar (spa-colab-self e spa-colab-supervisor)

- Pausar pede confirmacao e uma justificativa; "Outra" exige texto (max. 220).
- PDI pausado mostra a etiqueta "Pausado" e desabilita criar, editar, excluir e concluir em competencias e planos.
- "Retomar PDI" pede confirmacao e depois a revisao dos dados do PDI.

### Inteligencia artificial (spa-colab-self e spa-colab-supervisor)

- So aparece se a empresa permite interagir com IA (`interact-with-ia/employee`). Sem isso nao ha botao nem modal de IA.
- PDI sem competencias (desktop): modal "Gostaria de ajuda para criar seu PDI?".
- PDI de evolucao ou mudanca de cargo com competencias e sem planos (desktop): modal "Gostaria de ajuda pra preencher seu PDI?".
- Em competencia e plano de acao, "Preencher com IA" gera sugestoes; depois o botao vira "Mostrar sugestao N".

## spa-colab-supervisor

- `/area-da-lideranca/pdi`: tabela dos liderados e templates, iguais aos da secao spa-admin.
- `/area-da-lideranca/pdi/:employeeId`: PDIs do liderado, com criar, editar, excluir e baixar.
- `/area-da-lideranca/pdi/:employeeId/detalhes/:idpId`: mesma edicao da propria pessoa. No cabecalho, o menu de pontos (desktop) tem Editar, "Salvar como template" e "Pausar PDI" (este so abaixo de 100%).
- PDI ou pessoa nao encontrada: toast e volta pra `/area-da-lideranca/pdi`.
- O salario no card lateral depende da chave de gestor `salary`.
- Mostra o nome de tela da pessoa e, na falta dele, o nome completo.
- O PDI tambem aparece dentro da documentacao de uma 1:1, com "Alternar PDI": ver [[Features/reunioes-1-1]].

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Entrada | tabela de colaboradores | lista dos proprios PDIs | tabela de liderados |
| Criar, editar, excluir | nao | sim | sim |
| Concluir plano de acao | nao | sim | sim |
| Pausar e retomar | nao | sim | sim |
| Baixar PDF | botao na linha, sempre visivel | menu da linha, com progresso acima de 0 | menu da linha, com progresso acima de 0 |
| Gerenciar templates | sim | nao | sim |
| Salvar PDI como template | sim | nao | sim |
| Opcao "Evolucao ou mudanca de cargo" | nao se aplica | area `job_seniority` liberada + `idp.evolution-or-change-job.view` | area `job_seniority` liberada + chave `individualDevelopmentPlans` |
| IA | nao | se a empresa permite | se a empresa permite |
| Salario no card da pessoa | `employees.salary.view` | sempre | chave `salary` |

## Referencias cruzadas

- [[Features/features]]
- [[Features/reunioes-1-1]]
- [[Playbook/visao-profile]]
