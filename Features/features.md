---
tags: [ feature, indice ]
date: 2026-12-15
aliases: [ mapa-de-features ]
---

# Features

Mapas do comportamento de cada feature do frontend, por visao. Ler antes de planejar, revisar ou testar uma mudanca, pra saber o que cada papel deve ver e poder fazer.

- As regras foram conferidas no codigo da `origin/main` de `spa-admin` e `spa-colab` na data de cada nota.
- Textos da interface aparecem sem acento, como no resto do vault. No produto eles tem acento.
- O mapa descreve o comportamento esperado. Nao registra bug, resultado de teste nem dado de empresa ou pessoa.

## Visoes

| Visao | App | Rotas | Quem usa |
|---|---|---|---|
| spa-admin | `spa-admin` | `/desenvolvimento`, `/gestao`, `/insights`, `/comunicacoes`, `/recrutamento`, `/colaboradores`, `/configuracoes` | RH e administradores |
| spa-colab-self | `spa-colab` | todas fora de `/area-da-lideranca` | a propria pessoa, inclusive a lideranca |
| spa-colab-supervisor | `spa-colab` | `/area-da-lideranca` (`src/Team`) | lideranca, sobre os liderados |

## Mapas

| Feature | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| [[Features/avaliacao-de-desempenho]] | mapeado | mapeado | mapeado |
| [[Features/canal-de-denuncia]] | mapeado | mapeado | nao existe |
| [[Features/disc]] | mapeado | mapeado | mapeado |
| [[Features/equipe]] | nao existe | nao existe | mapeado |
| [[Features/ferias]] | mapeado | mapeado | mapeado |
| [[Features/indicadores]] | mapeado | nao existe | mapeado |
| [[Features/metas]] | mapeado | mapeado | nao existe |
| [[Features/organograma]] | mapeado | mapeado | mapeado |
| [[Features/pdi]] | mapeado | mapeado | mapeado |
| [[Features/recrutamento]] | mapeado | mapeado | nao existe |
| [[Features/reembolsos]] | mapeado | mapeado | mapeado |
| [[Features/relatorios]] | mapeado | nao existe | mapeado em [[Features/equipe]] |
| [[Features/reunioes-1-1]] | mapeado | mapeado | mapeado |

## Regras de acesso compartilhadas

### spa-admin

- A rota exige todas as permissoes de `meta.permissions`, somando as das rotas pai. Faltou uma, redireciona pro dashboard.
- O item de menu tem verificacao propria. Um item escondido nao garante que a rota esta bloqueada.
- Area bloqueada (`meta.companyArea`), conforme o caso:
  - A area faz parte do plano: redireciona, em geral pra `/painel`.
  - A area nao faz parte do plano: tela de upgrade ("nao faz parte do seu plano").
  - A area e um add-on (`bpo`, `recruitment`, `signatures`, `ai_agent`, `disc_assessment`): tela de contratacao do add-on.
- Empresa em trial acessa tudo, menos `signatures` e `recruitment`.
- Rota desconhecida leva pra Colaboradores.
- Rota com `hideMobile` mostra um aviso no lugar da tela em dispositivos moveis.

### spa-colab

- `meta.role: manager`: quem nao e lideranca volta pra `/`.
- `meta.permissionName`: area bloqueada redireciona pra `/painel`. Com uma lista de areas, so redireciona se todas estiverem bloqueadas.
- Rota desconhecida leva pra Minhas Informacoes.
- Algumas telas verificam de novo ao carregar e respondem com toast e redirecionamento. Cada mapa diz quais.

| Verificacao no codigo | O que responde |
|---|---|
| `PERMISSIONS_EMPLOYEE_HAS_ACCESS(key)` | a chave de colaborador esta liberada |
| `TEAM_SUPERVISOR_HAS_ACCESS(key)` | a chave de gestor esta liberada |
| `TEAM_SUPERVISOR_HAS_COMPANY_PERMISSIONS(name)` | a permissao de gestor existe em alguma empresa |
| `TEAM_SUPERVISOR_HAS_EMPLOYEE_COMPANY_PERMISSIONS(name)` | a permissao existe na empresa daquele liderado |

## Como manter

- Um arquivo por feature, uma secao por visao. Visao sem a feature: dizer em uma linha. Visao nao conferida: escrever "Nao mapeado".
- "Comum a todas as visoes" so recebe regra confirmada em todas as visoes que tem a feature.
- Mudou o comportamento no codigo, atualizar o mapa e a `date`.

## Referencias cruzadas

- [[home]]
- [[Playbook/visao-profile]]
- Mapas do scanner no vault `convenia/obsidian`: [PR 2](https://github.com/convenia/obsidian/pull/2) e [PR 5](https://github.com/convenia/obsidian/pull/5).
