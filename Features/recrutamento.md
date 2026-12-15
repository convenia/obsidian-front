---
tags: [ feature, recrutamento ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self ]
fontes: [ CON-192, CON-201 ]
---

# Recrutamento

Vagas, candidaturas e banco de talentos. O RH conduz o processo; quem e pessoa avaliadora acompanha e avalia pelo spa-colab.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/recrutamento/vagas` e `/recrutamento/banco-de-talentos` | admin | rota: `recruitment.edit`; menu: `recruitment.view` | `recruitment` (add-on, fora do trial) | `src/Recruitment` |
| spa-colab-self | `/recrutamento/vagas` | pessoa avaliadora de alguma vaga | sem chave; verificado na API | `recruitment` | `src/Recruitment` |
| spa-colab-supervisor | nao existe | - | - | - | - |

### O que muda sem acesso

- **spa-admin**: sem a permissao redireciona pro dashboard. Area bloqueada no add-on: ver [[Features/features]].
- **spa-colab-self**: area bloqueada, ou quem nao e pessoa avaliadora, redireciona pra `/painel`. O item de menu some.

## Comum a todas as visoes

Vale pra spa-admin e spa-colab-self. Organisms em `@convenia/src/organisms/Recruitment`. Nao funciona no mobile: aparece um aviso com "Ir para painel".

### Lista de vagas

- Colunas: vaga e departamento, responsaveis, data de inicio, inscricoes (Abertas ou Pausadas), pessoas candidatas e status.
- Status: Rascunho, Programada, Em andamento, A vencer, Vencida e Concluida. A vencer e Vencida mostram os dias.
- Busca "Procure pelo nome da vaga" e filtros.
- Copiar link da vaga: nao aparece em Rascunho e Programada. Fica desabilitado com o portal de vagas inativo, a vaga concluida ou as inscricoes pausadas.

### Detalhe `/recrutamento/vagas/detalhes/:jobPositionId`

- Numeros da vaga, card com os parametros, busca e filtros de candidaturas.
- Abas Novas inscricoes (lista, `/novas-inscricoes`) e Etapas seguintes (quadro por etapa, `/etapas-seguintes`).
- Favoritar candidatura: desabilitado com a vaga concluida.

### Candidatura (modal)

- Abas nas duas visoes: Dados do formulario, Avaliacoes, Anotacoes e Historico.
- Cada pessoa faz uma avaliacao por candidatura, com nota e comentario.
- So quem escreveu edita a propria avaliacao ou anotacao.
- Com a vaga concluida ou a pessoa desclassificada, as avaliacoes nao podem ser editadas nem excluidas.
- "Marcar como nao visualizada".

## spa-admin

### Acoes da vaga por status

| Acao | Rascunho e Programada | Em andamento, A vencer e Vencida | Concluida |
|---|---|---|---|
| Editar | sim | sim | nao |
| Duplicar | sim | sim | sim |
| Compartilhar | sim | sim | sim |
| Pausar ou reabrir inscricoes | nao | sim | nao |
| Concluir vaga | nao | sim | nao |
| Excluir | sim | sim | sim |

- Compartilhar so aparece quando ha outra unidade de negocio disponivel. Cria um rascunho na unidade escolhida.
- Pausar tira a vaga do portal e deixa o link indisponivel ate reabrir.
- Concluir pausa as inscricoes, tira a vaga do portal e nao tem volta. Se as pessoas candidatas nao foram avisadas, o detalhe mostra "Notificar".
- Com todas as posicoes preenchidas, o detalhe sugere concluir a vaga.
- Portal de vagas inativo: aviso no topo da lista.

### Criar e editar vaga `/recrutamento/vagas/formulario/:jobPositionId?`

Passos: Parametros, Pagina da vaga, Formulario, Etapas e Responsaveis.

- Parametros: tipo de publicacao, datas, cargo, senioridade (some com a area dela bloqueada), remuneracao, departamento, time, vinculo, jornada, modalidade, local, numero de posicoes, motivo e publicacao no LinkedIn.
- Pagina: capa, titulo (ate 67 caracteres, unico) e descricao. "Preencher com IA" so aparece com a interacao com IA ligada nas configuracoes.
- Responsaveis: pessoa recrutadora e ate 5 pessoas avaliadoras. Avaliadora removida perde o acesso a vaga.
- Etapas: nao podem ser alteradas com a vaga Em andamento, A vencer ou Vencida.
- Editar uma vaga que ja tem candidaturas pede confirmacao. Sair sem salvar tambem.

### Candidaturas

- Incluir manualmente: desabilitado com a vaga concluida ou programada.
- Selecionar candidaturas abre as acoes em massa:

| Selecao | Acoes da etapa |
|---|---|
| Uma pessoa | Desclassificar, Movimentar entre etapas, Enviar para admissao |
| Varias, na mesma etapa | Desclassificar, Movimentar entre etapas |
| Varias, em etapas diferentes | Desclassificar |
| So desclassificadas | Movimentar entre etapas |
| Vaga concluida | nenhuma |

- E-mail e Enviar para Banco de Talentos valem pra qualquer selecao.
- Enviar avaliacao de perfil comportamental exige `community.disc_assessment.edit` e `recruitment.edit`. Nao aparece com a vaga concluida nem com pessoa desclassificada. Ver [[Features/disc]].
- O modal tem tambem as abas Perfil comportamental, E-mail e Outras vagas (se houver), etiquetas, e as acoes Banco de talentos, Enviar para admissao e Desclassificar.
- O RH pode excluir avaliacao e anotacao de outra pessoa.
- Quem ja tem admissao em andamento nao entra de novo: um modal oferece abrir a admissao.
- Desclassificar pede motivo e pode ser desfeito movendo a pessoa de etapa.

### Banco de talentos `/recrutamento/banco-de-talentos`

- Abas Todos, Disponiveis, Em Selecao e Indisponiveis, com contagem.
- Busca "Procure pelo nome, vaga ou palavras-chave" e filtros.
- Em massa: Atribuir a vaga e Enviar e-mail.
- Excluir e definitivo, mas a pessoa pode voltar por uma vaga em que esteja vinculada.
- Baixar um anexo mostra um aviso de seguranca, com a opcao de abrir no navegador.

## spa-colab-self

- Ve so as vagas em que e pessoa avaliadora. Nao cria, edita, pausa, conclui nem exclui vaga.
- Nao seleciona, move, desclassifica nem inclui pessoas. Nao ve WhatsApp, e-mail, perfil comportamental nem outras vagas.
- Pode favoritar, avaliar, anotar e marcar como nao visualizada. Exclui so o que escreveu.
- Vaga programada ou em rascunho: "A vaga ainda nao esta ativa", sem candidaturas.
- Nao tem banco de talentos.

## spa-colab-supervisor

A feature nao existe em `/area-da-lideranca`. A lideranca que e pessoa avaliadora usa a mesma tela do colaborador.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Vagas visiveis | da empresa | as que avalia | - |
| Gerir vagas | sim | nao | - |
| Mover, desclassificar e admitir | sim | nao | - |
| Avaliar, anotar e favoritar | sim | sim | - |
| Excluir avaliacao ou anotacao de outra pessoa | sim | nao | - |
| Banco de talentos | sim | nao | - |

## Referencias cruzadas

- [[Features/features]]
- [[Features/disc]]
