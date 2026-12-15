---
tags: [ feature, ferias ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-177, CON-178, CON-184, CON-192 ]
---

# Ferias

Solicitacao, aprovacao e historico de ferias. Pra alguns vinculos (ex: PJ, autonomo) os textos trocam "ferias" por "recesso" via `switchTermsByRelationship`; a regra da tela e a mesma.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/gestao/ferias` | admin | rota: `vacations.edit`; menu: `vacations.view` | `vacations` | `src/Vacation` |
| spa-colab-self | `/minhas-ferias` (alias `/meus-recessos`) | colaborador | `permissionName: vacations` | `vacations` | `src/Vacation` |
| spa-colab-supervisor | `/area-da-lideranca/ferias` | lideranca (`role: manager`) | `vacations`; iniciar ferias exige `vacation.supervisor.request` | `vacations` | `src/Team/containers/Vacation` |

### O que muda sem acesso

- **spa-admin**: a rota exige `vacations.edit` e a tela ainda confere a permissao de view; sem elas, vai pro dashboard. Quem tem so view ve o item no menu mas nao abre a tela. Area bloqueada: `/painel`.
- **spa-colab-self** e **spa-colab-supervisor**: area bloqueada redireciona pra `/painel`.
- **spa-colab-supervisor**: sem `vacation.supervisor.request` o botao "Iniciar novas ferias" nao aparece. Quem so lidera como gestor secundario nao ve a aba no menu.

## Comum a todas as visoes

Organisms em `@convenia/src/organisms/Vacation`.

### Etapas da solicitacao

1. Aprovacao do Gestor (`supervisorApproval`)
2. Aprovacao do RH (`hrApproval`)
3. Contabilidade (`accounting`)
4. Assinatura (`signature`)

A API informa em `availableSteps` quais etapas existem em cada solicitacao; as outras nao aparecem.

### Detalhe por status

`:solicitationId` abre um modal diferente pra cada status:

| Status | Conteudo |
|---|---|
| em aprovacao | etapas, dados da solicitacao, saldo e historico da pessoa |
| `approved` | aprovacoes, documentos e dados da solicitacao |
| `taking` | o mesmo, com data de retorno, dias ja descansados e dias pendentes |
| `canceled` | quem recusou ou cancelou e a justificativa |

- Dados da solicitacao: total de dias, abono pecuniario, antecipacao da 1a parcela do 13o e justificativa.
- Solicitacao inexistente: toast "Nao foi possivel carregar a solicitacao." e o modal fecha.
- Com Assinatura Convenia ligada pra ferias (modulo de assinaturas disponivel e a configuracao ativa), os documentos sao assinados na plataforma. Sem ela, sao anexados como arquivo.

### Formulario de solicitacao

- Periodo escolhido no calendario. As regras (saldo, minimo de dias, sobra de saldo, inicio perto de feriado ou descanso) vem da API e aparecem como mensagens de validacao.
- Regra marcada como flexivel vira aviso: aparece uma confirmacao listando os requisitos nao seguidos e a pessoa pode seguir. Regra nao flexivel impede o envio.
- Periodo que se sobrepoe a outra solicitacao: modal "Ja existe uma solicitacao de ferias no periodo selecionado!".
- Abono so aparece se a configuracao da pessoa permite. A quantidade de dias de abono so aparece quando a politica e de dias livres.
- Antecipar a 1a parcela do 13o nao aparece pra estagio e PJ.

## spa-admin

### `/gestao/ferias`

- Abas "Visao geral" e "Historico". A aba fica na query `aba` e o filtro na query `filtro`.
- Visao geral: filtros Todos, A Vencer, Pendentes, Aprovadas, Em ferias e Canceladas (com contagem, menos Todos e Canceladas), busca por nome, cargo ou departamento, e troca entre lista e calendario.
- Lista: periodo solicitado, total de dias, data limite pra aprovacao e status. Pagina por scroll.
- Calendario: linha do tempo por pessoa, com botao pra voltar pra hoje.
- Clique em item a vencer abre o historico da pessoa; nos outros abre a solicitacao. Ferias coletivas pendentes abrem o assistente na etapa de participantes; as outras abrem o detalhe coletivo.
- Aba Historico: filtros Todos, Aprovadas, Recusadas, Ferias coletivas e Canceladas, com a mesma busca.
- Se o modulo de assinaturas existe mas esta desligado pra ferias, quem pode editar a configuracao de assinaturas ve um aviso com link pra configurar.

### Iniciar ferias

- "Iniciar novas ferias" (desktop) abre `/gestao/ferias/selecionar`: individuais ou coletivas. No mobile vai direto pra `/gestao/ferias/solicitar`.
- `/gestao/ferias/solicitar/:employeeId?`: so colaboradores ativos. Sem saldo: "Nao ha saldo de dias disponiveis para solicitar." e o resto do formulario some. Mostra quem tem ausencia no mesmo periodo. Permite enviar pro contador, se a configuracao permite e ha contador cadastrado.

### Conduzir a solicitacao

- O admin pode agir em todas as etapas, inclusive na do gestor.
- Aprovacao do RH: ao aprovar, pode escolher os contadores que recebem o processo.
- Contabilidade: anexa os documentos e seleciona os que precisam de assinatura.
- Menu do modal: "Notificar gestor" (so na etapa do gestor), "Enviar a contabilidade" (so na etapa da contabilidade) e "Excluir solicitacao".
- Menu da linha: historico; "Enviar a contabilidade" em contabilidade ou aprovada; "Excluir solicitacao" se aprovada; "Cancelar solicitacao" nos outros casos.
- Em aprovada e em ferias, pode incluir e excluir documentos.

### `/gestao/ferias/colaborador/:employeeId`

- Historico por periodo aquisitivo, com saldo. Aqui o historico e editavel: adicionar ou editar periodo de ferias, adicionar, editar ou excluir periodo aquisitivo, e limpar todo o historico (confirmacao, sem volta).
- Sem saldo nao da pra adicionar periodo de ferias.
- Com ferias vencendo ou vencidas e e-mail cadastrado, permite notificar a pessoa (desktop).

### Ferias coletivas

- So desktop. No mobile, `/gestao/ferias/coletivas/...` mostra um aviso com "Ir para ferias".
- Etapas: `periodo` (nome, departamentos, periodo, descontar feriados, justificativa), `participantes` (selecao com filtro por cargo, departamento, vinculo e primeiro ano de casa) e `progresso`.
- Sem participantes elegiveis nao da pra finalizar. "Exportar conferencia" baixa uma planilha.
- Participantes com informacao faltante abrem um modal, com "Seguir sem esses colaboradores".
- Ao chegar em 100% o progresso volta pra lista de ferias.
- `/gestao/ferias/coletivas/:collectiveVacationId`: detalhe com participantes, editar (se permitido), enviar pra contabilidade e excluir. Excluir so aparece se pendente ou se ainda nao comecou.

## spa-colab-self

- `/minhas-ferias`: card lateral da pessoa, solicitacoes em andamento, resumo de saldo e historico. Uma solicitacao aprovada sai da lista do topo quando o periodo termina.
- Resumo muda conforme o saldo:
  - ferias vencidas: avisa quantos dias estao em atraso;
  - com saldo: mostra os dias e a data limite (sem data limite pra vinculos autonomos);
  - sem saldo, mas a empresa permite adiantar: o botao vira "Programar ferias";
  - sem poder solicitar: "Voce ainda nao possui saldo de ferias" e orienta a falar com o RH.
- O botao de solicitar so aparece se a API diz que a pessoa pode solicitar e tem ferias.
- `/minhas-ferias/:solicitationId`: acompanha as etapas. A pessoa so age na etapa de assinatura e pode cancelar a solicitacao em andamento; o RH e avisado e o saldo volta.
- Na assinatura com Assinatura Convenia, o botao so habilita se a pessoa e signataria com assinatura pendente.

## spa-colab-supervisor

- `/area-da-lideranca/ferias`: mesmos filtros, busca, lista e calendario da Visao geral do admin, so com liderados. Nao tem aba Historico.
- `/area-da-lideranca/ferias/solicitar`: solicita ferias pra um liderado. Nao tem escolha de ferias coletivas. Sem liderados disponiveis: toast e o modal fecha.
- `/area-da-lideranca/ferias/:solicitationId`: so aprova ou recusa a etapa do gestor, e so se a pessoa logada for o gestor aprovador daquela solicitacao. Nas outras etapas e leitura.
- `/area-da-lideranca/ferias/colaborador/:employeeId`: historico somente leitura.
- `/area-da-lideranca/ferias/coletivas/:collectiveVacationId`: detalhe coletivo somente leitura.
- Na lista, solicitacao que ja passou da etapa do gestor so oferece o historico. Antes disso o menu tambem tem "Cancelar solicitacao".

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Quem aparece | toda a empresa | a propria pessoa | liderados |
| Solicitar | pra qualquer colaborador ativo | pra si | pra liderado, com `vacation.supervisor.request` |
| Aprovar | todas as etapas | nao | so etapa do gestor, se for o aprovador |
| Assinar ou anexar na etapa de assinatura | sim | sim | nao |
| Enviar pra contabilidade | sim | nao | nao |
| Cancelar | sim | a propria, em andamento | do liderado, antes da etapa do RH |
| Editar historico e periodo aquisitivo | sim | nao | nao |
| Ferias coletivas | cria e gerencia | nao | so consulta |
| Aba Historico | sim | card de historico na tela | nao |

## Referencias cruzadas

- [[Features/features]]
- [[Features/relatorios]]
- [[Features/equipe]]
