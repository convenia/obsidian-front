---
tags: [ feature, metas ]
date: 2026-12-15
visoes: [ spa-admin, spa-colab-self ]
fontes: [ CON-174, CON-176, CON-197, CON-199, feature-metas ]
---

# Metas

Metas de empresa, departamento ou time, acompanhadas por indicadores. No codigo o modulo se chama `Goals`.

## Acesso

| Visao | Rota base | Papel | Permissao (codigo) | Area bloqueada | Modulo |
|---|---|---|---|---|---|
| spa-admin | `/desenvolvimento/metas` | admin | rota: `community.goal.edit`; menu: `community.goal.view` | `goals` | `src/Goals` |
| spa-colab-self | `/metas` | colaborador ou lideranca | chave de colaborador `goals`, ou de gestor `all.goals.levels` ou `exclude.goals.company.level` | `goals` | `src/Goals` |
| spa-colab-supervisor | nao existe | - | - | - | - |

### O que muda sem acesso

- **spa-admin**: sem a permissao redireciona pro dashboard. Area bloqueada: ver [[Features/features]].
- **spa-colab-self**: area bloqueada, ou nenhuma das chaves, redireciona pra `/painel`.

## Comum a todas as visoes

Vale pra spa-admin e spa-colab-self. Organisms em `@convenia/src/organisms/Goals`.

### Lista

- Numeros gerais no topo, abas por nivel e cards que abrem e fecham. O primeiro card vem aberto.
- O card mostra status, progresso atual e esperado, responsavel, datas e a tabela de indicadores. Campo sem valor aparece como alerta, por exemplo "Definir responsavel.".
- Busca "Procure pela meta". Filtro por status (Nao iniciada, Em andamento, Concluida, Todas), data de inicio e data limite. Limpar volta pra Todas.

### Detalhe

Abas: Indicadores, Metas relacionadas (so meta de empresa), Evolucao e Comentarios.

- Meta em risco mostra o aviso "A meta esta em risco pois o progresso realizado esta abaixo do esperado."
- Meta finalizada bloqueia edicao da meta, indicadores, lancamentos e comentarios.

### Formulario da meta

| Campo | Regra |
|---|---|
| Nivel | Departamento ou Time; Empresa so em spa-admin; nao muda na edicao |
| Departamento | obrigatorio em Departamento e Time |
| Time | obrigatorio em Time |
| Meta da empresa | opcional; nao aparece no nivel Empresa |
| Ano, Vigencia, Data de inicio, Data limite | obrigatorios |
| Nome, Descricao, Responsavel | obrigatorios, no segundo passo |

- Vigencias: Mensal, Trimestral, Semestral, Anual e Personalizado. A data limite e calculada e so e livre em Personalizado.
- Com uma meta da empresa vinculada, vigencia e datas precisam caber no periodo dela.
- Depois de criar, um modal oferece criar o primeiro indicador.

### Indicadores

- Campos: nome, descricao, responsavel, pessoas relacionadas (opcional), metrica esperada (Aumentar, Diminuir, Manter ou Projeto), formato, valor inicial, valor final e forma de apuracao (ultimo resultado, media ou acumulado).
- Aumentar exige valor final maior que o inicial; Diminuir, menor. Manter copia o valor inicial pro final e nao aceita acumulado.
- Projeto nao tem formato nem valores: o progresso vem das tarefas concluidas.
- Formato e forma de apuracao nao mudam depois de criados.
- Limite de 10 indicadores por meta. A partir do quarto, um modal lembra que 3 e o recomendado.
- Atualizar pede data e novo valor. Nao e possivel com a meta nao iniciada.
- Os detalhes do indicador tem visao geral e tarefas relacionadas.

### Evolucao

- Um indicador por vez, com valores atual, inicial e final, metrica, progresso e grafico. Indicadores do tipo Projeto nao entram.
- Clicar num ponto abre os lancamentos do periodo, com editar e excluir. Os dois pedem confirmacao, porque mudam o progresso da meta.
- Sem indicadores: "Ainda nao existe historico de evolucao".

### Comentarios

Ate 1100 caracteres. Adicionar, editar e excluir.

## spa-admin

Rotas: `/desenvolvimento/metas`, `/:type` (`empresa`, `departamentos`, `times`) e `/:type/:id/{indicadores,metas-relacionadas,evolucao,comentarios}`.

- Abas: Visao Geral (metas em destaque e metas em risco; nao aparece no mobile), Empresa, Departamentos e Times.
- O filtro tem tambem departamento e time. A lista de times depende dos departamentos escolhidos.
- "Adicionar meta" abre primeiro as boas praticas e depois o formulario.
- Menu do card: Duplicar, Editar e Excluir. Tambem da pra criar e atualizar indicador direto da lista.
- Duplicar pede confirmacao e abre a copia. A copia vem sem datas: precisa ser revisada, e nao pode ser finalizada antes disso.
- "Finalizar meta" fica no topo do detalhe (desktop) e pode ser desfeito. Finalizar, reabrir ou excluir uma meta de empresa com metas atreladas pergunta se vale pra todas ou so pra ela.
- O RH edita qualquer meta, indicador e comentario, se a meta nao estiver finalizada.
- O aviso de comentario nao lido so aparece pra quem e responsavel pela meta.

## spa-colab-self

Rotas: `/metas`, `/metas/:type` (`empresa`, `departamentos`, `times`) e `/metas/:type/:id/{indicadores-da-meta,metas-relacionadas,evolucao-da-meta,comentarios-da-meta}`.

- Abas: Minhas metas, Departamento, Time e Empresa. Empresa so aparece com `all.goals.levels`: de gestor, se a pessoa e lideranca; de colaborador, nos outros casos. Pela URL sem a chave, toast "Usuario nao possui a permissao necessaria." e volta pras minhas metas.
- A aba Empresa e somente leitura: sem botao de detalhes, sem criar e sem atualizar.
- O filtro nao tem departamento nem time.

### Quem pode o que

| Acao | Quem |
|---|---|
| Criar meta | lideranca com chave de gestor, fora da aba Empresa |
| Editar e excluir meta | lideranca com chave de gestor que tambem e responsavel pela meta |
| Adicionar indicador | responsavel pela meta |
| Editar e excluir indicador | responsavel pela meta ou pelo indicador |
| Atualizar indicador, tarefas e lancamentos | responsavel pela meta, pelo indicador ou pessoa relacionada ao indicador |
| Comentar | os mesmos da linha anterior |

- Ao criar, o responsavel ja vem preenchido com a propria pessoa, que e a unica opcao.
- Nao ha duplicar nem finalizar.

## spa-colab-supervisor

A feature nao existe em `/area-da-lideranca`. A lideranca usa `/metas`, com as chaves de gestor (ver acima).

## Diferencas entre visoes

| Comportamento | spa-admin | spa-colab-self | spa-colab-supervisor |
|---|---|---|---|
| Aba inicial | Visao Geral | minhas metas | - |
| Meta de empresa | cria e edita | so leitura, com chave | - |
| Duplicar, finalizar e reabrir | sim | nao | - |
| Filtro por departamento e time | sim | nao | - |
| Responsavel ao criar | escolhe | a propria pessoa | - |
| Editar meta e indicador | qualquer um | so quem e responsavel | - |

## Referencias cruzadas

- [[Features/features]]
- [[Features/pdi]]
- [[Features/avaliacao-de-desempenho]]
- [[Features/relatorios]]
