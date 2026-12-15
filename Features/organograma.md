---
tags: [ feature, organograma ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self, spa-colab-supervisor ]
fontes: [ CON-180, CON-200 ]
---

# Organograma

Estrutura de lideranca da empresa, montada a partir da pessoa gestora de cada colaborador.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/insights/organograma` | admin | `report.organizational_chart.view` | `organizational_chart` | `src/Organogram` |
| spa-colab-self | `/organograma` | colaborador | uma de: `companyOrganogram`, `departmentOrganogram` (colaborador), `organogramCompany`, `organogramDepartment` (gestor) | `organizational_chart` | `src/Organogram` |
| spa-colab-supervisor | `/area-da-lideranca/organograma-gestao` | lideranca (`role: manager`) | `organogramCompany` ou `organogramDepartment` | `organizational_chart` | `src/Team/containers/Organogram` |

### O que muda sem acesso

- **spa-admin**: sem a permissao redireciona pro dashboard. Area bloqueada redireciona pra `/painel`.
- **spa-colab-self**: area bloqueada redireciona pra `/painel`. Sem nenhuma das quatro chaves, toast "Usuario nao possui permissao necessaria." e volta pro Painel.
- **spa-colab-supervisor**: area bloqueada volta pra `/area-da-lideranca`. Sem as duas chaves, o mesmo toast e volta pra home da lideranca.

## Comum a todas as visoes

Organisms `OrgHeaderFilters` e `OrgChart` em `@convenia/src/organisms/Employee`.

- Cada card mostra foto, nome e cargo. Card com liderados tem um botao pra abrir e fechar o nivel de baixo.
- Controles: abrir ou fechar todos os niveis, aproximar e afastar (100%, 75%, 50% e 25%).
- Busca "Pesquise por nome" com sugestoes. Escolher uma pessoa centraliza o card dela.
- Clicar num card abre os detalhes: unidade de negocio, admissao, departamento, centro de custo, pessoa gestora principal, ate 5 gestoras secundarias e e-mail. So aparecem os campos que a API devolve. O salario nunca aparece.
- O card de detalhes destaca quem esta em ferias.
- O atalho pro perfil leva aos detalhes da pessoa, quando a API devolve o link.
- Falha ao abrir os detalhes: "Informacoes do colaborador nao puderam ser carregadas."
- Sem estrutura: "Ainda nao ha um organograma". A busca some.
- Nao funciona no mobile: aparece um aviso no lugar.

## spa-admin

### Abas

- **Organograma** (`/insights/organograma`): o grafico.
- **Demais Colaboradores** (`/insights/organograma/demais-colaboradores`): quem nao tem pessoa gestora configurada, ou tem uma gestora de unidade que o usuario nao acessa. Cards agrupados por unidade, com um aviso que explica o motivo.

A busca sugere so as pessoas da aba aberta.

### Filtros

- "Unidade de negocios": a unidade atual vem marcada e nao pode ser tirada.
- "Pessoa gestora": mostra so a equipe das gestoras escolhidas. Vale so pra aba Organograma.
- O contador soma as unidades extras e as pessoas gestoras. Trocar as unidades remove do filtro a gestora que nao esta mais no resultado.

### Exportar

- "Baixar" so aparece quando ha dados.
- O modal pede o formato (PDF ou PNG, obrigatorio) e tem a opcao "Incluir demais colaboradores". O titulo avisa se vai sair o organograma completo ou o filtrado.
- Confirmar abre outra aba em `/avulso/exportando-organograma/:format`, que gera e baixa o arquivo sozinha.

## spa-colab-self

- Uma tela so com o grafico. Sem abas, filtro ou exportacao.
- Quem tambem e lideranca com `organogramCompany` ou `organogramDepartment` recebe aqui a estrutura da visao de gestor.

## spa-colab-supervisor

- A mesma tela da visao do colaborador, sempre com os dados de gestor. Sem abas, filtro ou exportacao.

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Aba Demais Colaboradores | sim | nao | nao |
| Filtros | unidade e pessoa gestora | nao | nao |
| Exportar PDF ou PNG | sim | nao | nao |
| Orientacao no estado vazio | atribuir pessoas gestoras e conferir o filtro de unidades | falar com o RH | falar com o RH |

## Referencias cruzadas

- [[Features/features]]
- [[Features/equipe]]
