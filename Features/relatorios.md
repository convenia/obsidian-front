---
tags: [ feature, relatorios ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-supervisor ]
fontes: [ CON-198, feature-relatorios ]
---

# Relatorios

Exportacao de planilhas prontas (predefinidos) ou montadas pelo usuario (personalizados).

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin, predefinidos | `/insights/relatorios/pre-definidos` | admin | `reports.view` | `report` | `src/Reports` |
| spa-admin, personalizados | `/insights/relatorios/personalizados` | admin | `reports.view`; aba: `report.custom.view` | `custom_reports` | `src/Reports` |
| spa-colab-self | nao existe | - | - | - | - |
| spa-colab-supervisor | `/area-da-lideranca/relatorios` | lideranca | ver [[Features/equipe]] | `report` | `src/Team` |

### O que muda sem acesso

- Sem `reports.view` redireciona pro dashboard.
- As duas areas bloqueadas: redireciona pra `/painel`. So uma bloqueada: a aba dela mostra a tela de upgrade ou redireciona, conforme o plano (ver [[Features/features]]).
- Sem `report.custom.view` a aba Personalizados nao fica disponivel.

## Comum a todas as visoes

Vale pros predefinidos, em spa-admin e spa-colab-supervisor.

- Cards com nome, descricao e categoria. Busca por nome ou descricao e filtro por categoria, que funcionam juntos. O que nao casa fica oculto.
- Clicar num card grava `?report=<id>` na URL e abre o modal de exportacao. Fechar ou exportar limpa a URL.
- Os campos do modal mudam por relatorio.
- Exportacao demorada abre uma tela que acompanha o progresso e baixa o arquivo no fim.

## spa-admin

`/insights/relatorios` redireciona pra `pre-definidos`.

### Predefinidos

- Busca: "Procure por relatorio ou descricao". Com mais de uma categoria marcada, vale qualquer uma delas.
- Alguns relatorios ainda abrem no sistema antigo, em outra aba.
- O modal mostra os campos que sempre saem, os adicionais que podem ser marcados e os filtros: empresas, status dos colaboradores, periodo, vinculo e outros do proprio relatorio (beneficio, status de vaga, status e categoria de reembolso, tempo de casa).
- Os relatorios de turnover tem um botao de boas praticas.

### Personalizados

- Lista com busca "Procure por relatorio", por nome ou descricao. O card mostra quem alterou por ultimo e com quem foi compartilhado.
- Clicar no card exporta, com confirmacao (desktop). No mobile, exportar fica no menu.
- Menu: Compartilhar, Editar, Duplicar e Excluir.
- Vazio: "Nao existem relatorios personalizados".

| Acao | Regra |
|---|---|
| Criar (`/criar`) | escolhe empresas, campos por secao e filtros; exporta primeiro e depois pergunta se quer salvar com nome e descricao |
| Editar (`/editar/:reportId`) | salva e oferece exportar; se for compartilhado, avisa que muda pra todos |
| Sair com alteracoes | pede confirmacao |
| Compartilhar | somente eu, todos os administradores ou administradores especificos; so quem tem permissao de relatorios personalizados |
| Excluir | definitivo; se for compartilhado, some so pra quem excluiu |

## spa-colab-self

A feature nao existe nesta visao.

## spa-colab-supervisor

So predefinidos, sobre os liderados. Detalhes em [[Features/equipe]].

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Predefinidos | sim | nao | sim |
| Personalizados | sim | nao | nao |
| Area `report` bloqueada | tela de upgrade ou `/painel` | - | `/painel` |

## Referencias cruzadas

- [[Features/features]]
- [[Features/equipe]]
- [[Features/indicadores]]
