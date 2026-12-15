---
tags: [ feature, equipe ]
date: 2026-12-15
visoes: [ spa-colab-supervisor ]
fontes: [ CON-179, CON-180, CON-198 ]
---

# Equipe

Lista de liderados, detalhes de cada pessoa e relatorios da lideranca.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | nao existe | - | - | - | - |
| spa-colab-self | nao existe | - | - | - | - |
| spa-colab-supervisor, lista e detalhes | `/area-da-lideranca/colaborador` | lideranca (`role: manager`) | `salary` pra salario e historico | - | `src/Team` |
| spa-colab-supervisor, relatorios | `/area-da-lideranca/relatorios` | lideranca (`role: manager`) | menu: `reportPersonal`, `reportProfessional`, `reportVacation` ou `reportDevelopment` | `report` | `src/Team` |

### O que muda sem acesso

- Quem nao e lideranca volta pra `/`.
- Sem `salary`: nao aparecem o salario do card, a secao "Vinculo Salarial" nem a aba Historico. A chave e verificada na empresa de cada colaborador.
- Relatorios com a area bloqueada: redireciona pra `/painel`. O item de menu some pra quem e so gestora secundaria.

## Comum a todas as visoes

Nada em comum: a feature so existe em spa-colab-supervisor.

## spa-admin

A feature nao existe nesta visao. O RH trabalha com o cadastro em `/colaboradores`, que nao faz parte deste mapa. Os relatorios do RH estao em [[Features/relatorios]].

## spa-colab-self

A feature nao existe nesta visao.

## spa-colab-supervisor

### Lista `/area-da-lideranca/colaborador`

- Colunas: Colaborador (nome e cargo), Empresa, Departamento, Admissao, Ultima alteracao salarial, Salario e Status. Mobile: so Colaborador.
- Busca: "Procure pelo colaborador, CPF ou matricula".
- Filtros: status, departamentos, times (so depois de escolher um departamento), cargos, vinculos, centros de custo e ordenacao (A-Z, Z-A, status). O botao mostra quantos estao ativos.
- Quem nao casa com a busca ou o filtro aparece apagado e nao abre.
- O salario vem escondido. O botao de mostrar so aparece com a chave `salary` ou quando a API devolve algum salario.
- A lista carrega mais pessoas com o scroll.

### Detalhes `/area-da-lideranca/colaborador/:employeeId/:companyId`

A raiz redireciona pra `informacoes-pessoais`. As setas passam pra pessoa anterior e proxima.

| Aba | Rota | Conteudo |
|---|---|---|
| Pessoal, Informacoes pessoais | `informacoes-pessoais` | dados pessoais, estrangeiro (so se for) e formacao |
| Pessoal, Enderecos e contatos | `informacoes-pessoais/enderecos-contatos` | endereco, contatos e contatos de emergencia |
| Pessoal, Dependentes | `informacoes-pessoais/dependentes` | dependentes |
| Profissional | `informacoes-profissionais` | trabalho, periodo de experiencia, estabilidades, jornada e vinculo salarial |
| Historico | `historico-salarial` | historico de vinculo e salario; so com `salary` |

- As secoes de Pessoal podem ser editadas. O lapis so aparece se a secao tem pelo menos um campo liberado pra edicao; cada campo segue a configuracao que vem da API.
- As secoes de Profissional sao somente leitura.
- Secao sem nenhum campo visivel some (formacao, endereco, contatos de emergencia, trabalho, experiencia e jornada) ou mostra um aviso no lugar (informacoes pessoais, estrangeiro e contatos).
- Historico vazio: "O colaborador nao possui historico de alteracoes".
- Sem permissao pra ver a pessoa: "Voce nao possui permissao para visualizar esse colaborador". Pessoa inexistente: "Colaborador nao foi encontrado". Os dois voltam pra home da lideranca.

### Relatorios `/area-da-lideranca/relatorios`

- So relatorios predefinidos, em cards. Nao ha personalizados.
- Busca por nome ou descricao e filtro por categoria. O que nao casa fica oculto.
- Clicar num card grava `?report=<id>` na URL e abre o modal de exportacao.
- Os campos do modal mudam por relatorio: status, periodo, vinculo, status de PDI, meta ou 1:1, categorias e risco de turnover.
- Exportacao demorada abre `/area-da-lideranca/relatorios/processando-relatorio/:type/:jobBatchId` e acompanha o progresso.
- Falha: "Relatorio nao foi exportado".

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Lista e detalhes de liderados | nao existe | nao existe | sim |
| Relatorios | sim, em [[Features/relatorios]] | nao existe | so predefinidos |

## Referencias cruzadas

- [[Features/features]]
- [[Features/relatorios]]
- [[Features/organograma]]
- [[Features/avaliacao-de-desempenho]]
- Mapa do scanner sobre a mesma tela: [convenia/obsidian#5](https://github.com/convenia/obsidian/pull/5), nota `feature-lideranca-colaborador`.
