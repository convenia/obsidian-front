---
tags: [ feature, canal-de-denuncia ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self ]
fontes: [ CON-200 ]
---

# Canal de denuncia

O colaborador registra uma denuncia, com ou sem anonimato, e conversa com os responsaveis ate a conclusao. No codigo o modulo se chama `ComplaintsChannel`.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/comunicacoes/canal-de-denuncia` | responsavel pelo canal | sem permissao de usuario; precisa ser responsavel | `complaints_channel` | `src/ComplaintsChannel` |
| spa-colab-self | `/comunicacoes/canal-de-denuncia` | colaborador | a empresa precisa ter pelo menos um responsavel | `complaints_channel` | `src/ComplaintsChannel` |
| spa-colab-supervisor | nao existe | - | - | - | - |

### O que muda sem acesso

- **spa-admin**: area bloqueada redireciona pra `/painel`. Na lista, quem nao e responsavel volta pro Painel.
- **spa-colab-self**: area bloqueada, ou empresa sem responsavel, redireciona pra `/painel`.

## Comum a todas as visoes

Vale pra spa-admin e spa-colab-self. Organisms em `@convenia/src/organisms/ComplaintsChannel`.

### Lista

- Abas Abertas e Concluidas. Uma notificacao marca conversa nao lida.
- Colunas: Denuncia, Tema, Tipo (Identificada ou Anonima) e Status (Em analise ou Concluida). Mobile: Denuncia e Status.
- Busca "Busque por denuncia" e filtros por tema e tipo. O que nao casa aparece apagado e nao abre.

### Detalhe `/comunicacoes/canal-de-denuncia/:complaintId`

- Tema, tipo, colaborador, data de conclusao, descricao, anexos (com "Baixar todos") e comentarios.
- Cada pessoa edita e exclui os proprios comentarios.
- Denuncia concluida e so leitura.

## spa-admin

- Ve as denuncias dos temas que pode responder. Nao cria nem edita.
- Acoes: Concluir (so em aberto) e Excluir (sempre). As duas pedem confirmacao.
- Concluir mantem o historico e leva pra aba Concluidas. Excluir remove a denuncia tambem pro colaborador.
- Pode excluir um anexo enquanto a denuncia esta aberta. O anexo some pra todos.

### Configuracao dos responsaveis

Fica em `/configuracoes`, secao Acessos, aba "Canal de Denuncias". A aba some com a area bloqueada.

- Ate 8 responsaveis.
- Remover o ultimo abre um modal pra escolher substitutos. Com denuncia em aberto a troca e obrigatoria.
- "Identificar responsaveis no chat?": com "Nao", o colaborador ve "Responsavel pelo Canal de Denuncias" no lugar do nome e da foto. Vale so pra novas conversas.

## spa-colab-self

- Mostra so as proprias denuncias. Botao "Criar nova denuncia".

| Campo | Regra |
|---|---|
| Assunto | obrigatorio, de 3 a 67 caracteres |
| Tema | obrigatorio; avisa que quem responde por esse tema vai ver a denuncia |
| Descricao | obrigatoria, de 3 a 3000 caracteres |
| Deseja manter o anonimato? | obrigatorio; nao muda na edicao |
| Anexos | opcional, ate 50 arquivos e 95MB no total; documentos, imagens, audio e video |

- Enviar pede confirmacao: "Apos o envio, a denuncia nao podera ser excluida."
- Pode editar enquanto esta aberta. Nao conclui nem exclui.
- Em denuncia anonima, avisos lembram de nao se identificar nos anexos e nos comentarios.

## spa-colab-supervisor

A feature nao existe em `/area-da-lideranca`. A lideranca usa a mesma tela do colaborador.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Quem aparece | denuncias que pode responder | as proprias | - |
| Criar e editar | nao | sim | - |
| Concluir e excluir | sim | nao | - |
| Excluir anexo no detalhe | sim, em aberto | nao | - |
| Nome de quem responde | sempre | pode ser oculto | - |

## Referencias cruzadas

- [[Features/features]]
