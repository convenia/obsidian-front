---
tags: [ feature, disc ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-173, CON-177, CON-178, CON-185, CON-186, CON-194 ]
---

# Disc

Avaliacao de perfil comportamental com a metodologia DISC. Na interface do spa-colab o nome e "Perfil comportamental".

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/desenvolvimento/disc` | admin | `community.disc_assessment.edit` | `disc_assessment` (add-on) | `src/Disc` |
| spa-colab-self | `/meu-desenvolvimento/perfil-comportamental` | colaborador | `permissionName: disc_assessment` + chave de colaborador `discAssessment` | `disc_assessment` | `src/Disc` |
| spa-colab-supervisor | `/area-da-lideranca/perfil-comportamental` | lideranca (`role: manager`) | chave de gestor `disc.assessment.view` | `disc_assessment` | `src/Team/containers/Disc` |

### O que muda sem acesso

- **spa-admin**: sem a permissao de edit a rota redireciona pro dashboard. Area bloqueada no add-on: ver [[Features/features]].
- **spa-colab-self**: area bloqueada redireciona pra `/painel`. Resposta 401 ao buscar o resultado tambem leva pra `/painel`.
- **spa-colab-supervisor**: sem a chave de gestor ou com a area bloqueada, volta pra `/area-da-lideranca`.

## Comum a todas as visoes

Organisms em `@convenia/src/organisms/Disc`: `DiscProfile` (resultado de uma pessoa) e `DiscProfilePdf`. A lista `DiscParticipantsList` e usada so em spa-admin e spa-colab-supervisor.

### Status da avaliacao

| Status | Texto | Cor |
|---|---|---|
| `not_started` | Nao iniciada | neutro |
| `pending` | Pendente | alerta |
| `expired` | Expirada | erro |
| `completed` | Concluida | sucesso |

### Aspectos

Dominancia, Influencia, Estabilidade e Conformidade. A lista e o cabecalho mostram o aspecto dominante e o secundario; avaliacao nao iniciada nao mostra nenhum.

### Resultado de uma pessoa

- Card lateral com admissao, departamento, time, centro de custo, vinculo, pessoa gestora e email. O salario nunca aparece aqui.
- Cabecalho da avaliacao: metodologia, tipo (Dissertativa ou Objetiva), periodo, data de conclusao, aspecto dominante e secundario. Nao aparece quando a avaliacao nao foi iniciada.
- Com status Concluida: grafico de subtracos, percentual de cada aspecto, e analise com Pontos Fortes, Desafios e Recomendacoes. Secao sem itens nao aparece.
- Com outro status: mensagem de estado vazio, que muda por visao (tabela no fim).
- O botao de ajuda abre o guia de resultados.
- O PDF so sai com a avaliacao concluida.

## spa-admin

Gestao das avaliacoes da empresa: envio, prazo, saldo e resultado.

### `/desenvolvimento/disc`

- Abas "Colaboradores" e "Pessoas externas". Cada aba tem os proprios filtros.
- No primeiro acesso abre sozinho o modal "saiba mais"; depois so pelo botao de ajuda (desktop).
- Indicadores: aspecto predominante (so na aba Colaboradores), avaliacoes enviadas, respondidas e sem resposta (pendentes e expiradas). Os numeros consideram busca e filtros.
- Lista: pessoa, origem (so externas), aspecto dominante, aspecto secundario, data de envio, data final e status. Mobile: pessoa e status. Pagina de 10 com scroll.
- Busca e filtros vao pra API. O que nao casa aparece apagado, depois dos resultados, sem acoes e sem clique.
- Filtros: status, aspecto dominante, data de envio e data final. Em colaboradores tambem cargo, tempo minimo de casa, departamento, time, centro de custo, vinculo e pessoa gestora; em externas, origem.
- Clicar na linha abre `/desenvolvimento/disc/:employeeId/details`.

### Acoes por status

| Acao | Nao iniciada | Pendente | Expirada | Concluida |
|---|---|---|---|---|
| Enviar avaliacao | sim | nao | sim | nao |
| Copiar link | nao | sim | nao | nao |
| Notificar participante | nao | sim | nao | nao |
| Alterar data final | nao | sim | nao | nao |
| Cancelar envio | nao | sim | nao | nao |
| Exportar (PDF) | nao | nao | nao | sim |
| Enviar nova avaliacao | nao | nao | nao | sim |
| Excluir resultado | nao | nao | nao | sim |

- Pessoa externa tem tambem "Excluir pessoa externa" em qualquer status. O modal exige digitar "excluir".
- Acao em massa: so na aba Colaboradores. Permite enviar, notificar, alterar data final e cancelar; cada acao so atinge quem esta no status certo. Avaliacao concluida nao pode ser selecionada. Marcar todas as linhas visiveis seleciona todos os itens do filtro, nao so a pagina.

### Regras de envio

- Enviar pede tipo (Dissertativa ou Objetiva) e data final, que deve ser depois de hoje.
- Cada envio usa uma avaliacao do saldo. Sem saldo suficiente abre "Avaliacoes insuficientes", com opcao de comprar.
- Colaborador sem e-mail profissional nao recebe envio nem notificacao. Um modal lista quem esta sem e-mail, permite baixar a planilha e seguir com os demais.
- Nova avaliacao: o resultado atual continua ate a nova ser concluida; depois e substituido, sem volta.
- Cancelar envio devolve a avaliacao ao saldo. Excluir resultado nao devolve, e a pessoa volta pra "Nao iniciada".
- Pessoas externas: ate 10 por envio, com nome e e-mail obrigatorios.

### Saldo e compra

- O indicador de saldo abre "Comprar Avaliacoes": pacotes com quantidade, resumo e forma de pagamento. Ao confirmar, o checkout abre em outra aba.
- Com uma compra aguardando pagamento, aparece antes "Pagamento em processamento", com "Ver Faturas" ou seguir pra nova compra.
- `/desenvolvimento/disc?comprar=1` abre o modal de compra direto.

### `/desenvolvimento/disc/:employeeId/details`

- As mesmas acoes por status ficam no menu do cabecalho.
- Pessoa externa: o card mostra origem, email, telefone (ou WhatsApp) e localizacao, com botao de excluir.
- "Acessar candidaturas" e "Acessar perfil do talento" so aparecem pra pessoa externa, com a permissao `recruitment.edit` e se houver candidatura ou perfil de talento. Ver [[Features/recrutamento]].

## spa-colab-self

- Mostra so o proprio resultado. Uma unica tela, sem lista.
- Pendente: "Acessar avaliacao" abre o link em outra aba, e o cabecalho tem "Copiar link".
- Concluida: o cabecalho tem "Baixar PDF".
- Nao iniciada ou expirada: so a mensagem, sem botao. A pessoa depende de um novo envio.
- Falha ao buscar: "Nao foi possivel carregar" com "Tentar novamente".

## spa-colab-supervisor

Somente leitura dos liderados.

- `/area-da-lideranca/perfil-comportamental`: indicadores Aspecto predominante, Perfis gerados e Avaliacoes sem resposta. Sem "Avaliacoes enviadas".
- Filtros: status, aspecto dominante e cargo. Se a busca nao acha ninguem, a lista completa aparece apagada.
- Nao tem abas, selecao, envio, saldo nem pessoa externa. A unica acao da linha e "Exportar", com a avaliacao concluida.
- `/area-da-lideranca/perfil-comportamental/:employeeId/details`: resultado com "Baixar PDF" se concluida. As setas do card passam pra pessoa anterior e proxima da lista carregada, em ciclo.
- Falha ao buscar: "Nao foi possivel carregar" com "Tentar novamente".

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Quem aparece | colaboradores e pessoas externas | a propria pessoa | liderados |
| Enviar, notificar, cancelar, mudar prazo | sim | nao | nao |
| Responder a avaliacao | nao | sim | nao |
| Copiar link | sim, se pendente | sim, se pendente | nao |
| Baixar PDF | sim, se concluida | sim, se concluida | sim, se concluida |
| Excluir resultado | sim | nao | nao |
| Comprar avaliacoes | sim | nao | nao |
| Vazio, nao iniciada | botao "Enviar avaliacao" | avisa que o link chega por e-mail | avisa que o RH ainda nao enviou |
| Vazio, expirada | botao "Enviar avaliacao" | aguardar novo envio | o RH precisa enviar de novo |

## Referencias cruzadas

- [[Features/features]]
- [[Features/recrutamento]]
- [[Playbook/visao-profile]]
