---
tags: [ feature, indicadores ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-supervisor ]
fontes: [ CON-176, CON-181, CON-197, CON-198 ]
---

# Indicadores

Graficos estrategicos sobre a empresa (RH) ou sobre os liderados (lideranca). No codigo o modulo se chama `Strategic`.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/insights/indicadores` | admin | `report.strategic.view` | `strategic_report` (bloqueio por aba) | `src/Strategic` |
| spa-colab-self | nao existe | - | - | - | - |
| spa-colab-supervisor | `/area-da-lideranca/indicadores` | lideranca (`role: manager`) | chaves `reportRisks`, `reportSalary`, `reportMovements`, `reportDiversity` (uma por aba) | `strategic_report` | `src/Team` (Strategic) |

### O que muda sem acesso

- **spa-admin**: sem a permissao a rota redireciona pro dashboard. Com a area bloqueada depende do plano:
  - Empresa em trial ou area liberada: todas as abas abrem.
  - Area bloqueada nos planos `integrate`, `agile` ou `strategic`: so a aba Todos abre, com Headcount e os graficos de turnover. As outras abas mostram a tela de upgrade, sem busca.
  - Area bloqueada em outro plano: tudo bloqueado.
- **spa-colab-supervisor**: area bloqueada redireciona pra `/painel`. Sem a chave de uma aba, a aba some e os graficos dela somem tambem de Todos.

## Comum a todas as visoes

Vale pra spa-admin e spa-colab-supervisor.

- Abas: Todos, Riscos, Salario, Movimentacoes e Diversidade.
- A busca por nome do grafico nao esconde nada: o que casa vem primeiro e o resto aparece apagado no fim.
- Cada grafico tem o proprio filtro e o proprio botao de baixar.
- Nao funciona no mobile: aparece um estado vazio no lugar dos graficos.

## spa-admin

Rotas: `/insights/indicadores/{todos,riscos,salario,movimentacoes,diversidade}`.

### Graficos e filtros

| Aba | Grafico | Filtro |
|---|---|---|
| Riscos | Colaboradores PCD | unidades e periodo |
| Riscos | Jovem Aprendiz | periodo |
| Riscos | Diferenca salarial entre cargos | departamentos |
| Salario | Custo por departamento | sem filtro |
| Salario | Colaboradores por departamento | sem filtro |
| Salario | Promocoes | periodo |
| Salario | Promocoes por departamento | departamentos |
| Movimentacoes | Headcount | periodo |
| Movimentacoes | Admissoes | periodo |
| Movimentacoes | Desligamentos | periodo |
| Movimentacoes | Tempo de casa | departamentos |
| Movimentacoes | Turnover anual | meses, filtros organizacionais e demograficos |
| Movimentacoes | Turnover mensal | meses, filtros organizacionais e demograficos |
| Movimentacoes | Turnover por empresa | meses e unidades |
| Diversidade | Distribuicao por genero, etnia e faixa etaria | departamentos |
| Diversidade | Media salarial por genero e por etnia | departamentos |
| Diversidade | Residencia e Naturalidade | departamentos |

- Filtros organizacionais: departamentos, cargos, centros de custo, vinculos e tempo de casa. Demograficos: faixas etarias e generos.
- A aba Todos junta os graficos de todas as abas.
- "Turnover por empresa" so aparece em Todos quando o usuario tem acesso a duas unidades ou mais.
- Jovem Aprendiz avisa quando o percentual fica abaixo de 5% ou acima de 15%.

### Exportar

- Opcoes "Planilha em XLS" e "Grafico em PNG".
- Nos graficos de turnover a planilha pede confirmacao antes, e ha um modal de boas praticas.

### Mobile

Estado vazio com o botao "Ir para colaboradores".

## spa-colab-self

A feature nao existe nesta visao.

## spa-colab-supervisor

Rotas: `/area-da-lideranca/indicadores` (Todos) e `/riscos`, `/salario`, `/movimentacoes`, `/diversidade`.

- A aba Todos sempre aparece. As outras dependem da chave de gestor de cada uma.

| Aba | Chave | Graficos |
|---|---|---|
| Riscos | `reportRisks` | Diferenca salarial entre cargos |
| Salario | `reportSalary` | Promocoes |
| Movimentacoes | `reportMovements` | Headcount, Admissoes, Desligamentos, Tempo de casa |
| Diversidade | `reportDiversity` | os mesmos 7 da visao admin |

- Headcount tem uma condicao a mais. Em Todos depende da area `report`; na aba Movimentacoes so aparece pra uma lista de empresas fixada no codigo (`hasStrategicPermission`).
- Filtros: departamentos ou periodo, conforme o grafico. O botao mostra quantos estao ativos.
- Baixar gera so a planilha. Nao ha PNG.
- Mobile: "Ops! Dispositivo incompativel".

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Existe | sim | nao | sim |
| De quem sao os dados | empresa e unidades | - | liderados |
| O que libera uma aba | plano da empresa | - | chave de gestor |
| Aba sem acesso | aparece, com tela de upgrade | - | nao aparece |
| PCD, Jovem Aprendiz, turnover, custo por departamento | sim | - | nao |
| Exportar em PNG | sim | - | nao |

## Referencias cruzadas

- [[Features/features]]
- [[Features/relatorios]]
- [[Features/equipe]]
