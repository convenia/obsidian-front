---
tags: [ feature, reembolsos ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-179, CON-180, CON-198 ]
---

# Reembolsos

O colaborador pede o reembolso de despesas; a lideranca (opcional) e o RH aprovam ou recusam cada despesa.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/gestao/reembolsos` | admin | `payroll.reimbursement.approve` | `reimbursements` | `src/Reimbursements` |
| spa-colab-self | `/meus-reembolsos` | colaborador | sem chave propria | `reimbursements` | `src/Reimbursements` |
| spa-colab-supervisor | `/area-da-lideranca/reembolsos` | lideranca (`role: manager`) | `reimbursementAll` ou `reimbursementDirectly` | `reimbursements` | `src/Team/containers/Reimbursement` |

### O que muda sem acesso

- **spa-admin**: sem a permissao redireciona pro dashboard. Area bloqueada: ver [[Features/features]].
- **spa-colab-self**: area bloqueada redireciona pra `/painel`.
- **spa-colab-supervisor**: area bloqueada volta pra `/area-da-lideranca`. Sem as duas chaves, toast "O usuario nao possui a permissao necessaria" e volta pra home da lideranca.

## Comum a todas as visoes

Organisms em `@convenia/src/organisms/Reimbursements`.

### Status

| Status | Texto | Cor |
|---|---|---|
| `draft` | Rascunho | roxo |
| `pending` | Em analise | amarelo |
| `pending_supervisor` | Em analise 1/2 (gestao) | amarelo |
| `pending_admin` | Em analise 2/2 (RH) | amarelo |
| `approved` | Aprovado | verde |
| `refused` | Recusado | vermelho |

### Lista

- Com a aprovacao da gestao ligada, as abas sao: Todos, Em analise da gestao, Em analise do RH, Aprovado e Recusado. Sem ela: Todos, Em analise, Aprovado e Recusado.
- O que liga a aprovacao da gestao muda por visao (tabela no fim).
- Filtros: moeda (BRL, USD, EUR), categorias e periodo. O botao mostra quantos estao ativos.
- O que nao casa com a busca ou o filtro aparece apagado e nao abre.
- O valor exibido e o aprovado quando o status e Aprovado; nos outros e o solicitado.
- Cada aba tem a propria mensagem de lista vazia.

### Detalhes

- Titulo, valor total gasto, data da solicitacao, outras informacoes, responsaveis pela aprovacao e despesas com anexos.
- O total considera so as despesas aprovadas.

### Aprovacao (spa-admin e spa-colab-supervisor)

- Cada despesa e aprovada ou recusada separadamente. Recusar abre um campo de justificativa.
- O botao de salvar libera quando todas as despesas foram decididas.
- Um modal confirma. Se todas foram recusadas ele fala em recusar o reembolso; senao, em aprovar. Depois de confirmar, o status nao pode ser alterado.

## spa-admin

- Indicadores do mes atual: "Em analise da gestao" (so com a aprovacao da gestao ligada), "Em analise do RH" e "Aprovados", cada um com quantidade e valor.
- Busca por nome do colaborador ou titulo.
- O RH decide em qualquer status de analise, mesmo enquanto esta com a gestao.
- Pode excluir em qualquer status, com confirmacao. Excluir apaga as despesas e os anexos.
- Detalhes: painel lateral com os dados do colaborador (desktop) e total com o texto "Total a ser pago".
- Toasts: "Reembolso aprovado com sucesso." e "Reembolso reprovado com sucesso."

## spa-colab-self

- Mostra so as proprias solicitacoes. Busca por titulo.
- "Solicitar reembolso" abre o formulario:
  - Titulo (obrigatorio, ate 67 caracteres), moeda (obrigatoria, BRL por padrao) e outras informacoes (ate 220).
  - Pelo menos uma despesa, com categoria, fornecedor, valor (ate 999.999,99), data do documento, descricao (ate 220) e anexo. Todos obrigatorios.
- Enviar pede confirmacao.
- Fechar o formulario com alteracoes pergunta se quer guardar como rascunho.

| Acao | Rascunho | Em analise | Aprovado | Recusado |
|---|---|---|---|---|
| Editar | sim | nao | nao | nao |
| Excluir | sim | sim | nao | nao |
| Ver detalhes | nao (desktop) | sim | sim | sim |

- Os detalhes avisam que o documento digital nao substitui o recibo fisico, que deve ser guardado ate o fim do processo (desktop).

## spa-colab-supervisor

- Mostra as solicitacoes dos liderados. Busca por nome do colaborador ou titulo.
- Com `reimbursementAll` o filtro ganha "Visualizar Reembolsos De": liderados diretos e indiretos, ou so diretos. So com `reimbursementDirectly` esse campo nao aparece.
- Decide so quando o status e "Em analise 1/2", e so as despesas que ainda esperam a gestao.
- Nao cria, edita nem exclui.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Quem aparece | colaboradores | a propria pessoa | liderados |
| Solicitar | nao | sim | nao |
| Aprovar ou recusar | sim, em qualquer analise | nao | sim, so na etapa da gestao |
| Excluir | sempre | rascunho ou em analise | nao |
| Indicadores do mes | sim | nao | nao |
| O que liga as abas da gestao | a empresa ter a permissao de aprovacao pra liderancas | a propria pessoa ter chave de aprovacao de gestor | sempre ligadas |
| Total | "Total a ser pago" | "Total a receber" | "Total a receber" |

## Referencias cruzadas

- [[Features/features]]
- [[Features/equipe]]
