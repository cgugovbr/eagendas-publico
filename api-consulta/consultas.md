# e-Agendas - Consultas disponíveis na API

Referência das consultas, dos filtros e dos campos retornados pela API de Consulta.
Para saber como gerar o token e fazer a primeira requisição, veja o [guia inicial](./README.md).

- [Regras gerais](#regras-gerais)
- [Por onde começar](#por-onde-começar)
- [Órgãos](#órgãos)
- [Cargos comissionados](#cargos-comissionados)
- [Cargos efetivos](#cargos-efetivos)
- [Códigos de cargos comissionados](#códigos-de-cargos-comissionados)
- [Objetivos de compromissos](#objetivos-de-compromissos)
- [Agentes públicos obrigados](#agentes-públicos-obrigados)
- [Compromissos](#compromissos)
- [Afastamentos](#afastamentos)
- [Substituições](#substituições)
- [Viagens](#viagens)
- [Presentes e hospitalidades](#presentes-e-hospitalidades)

## Regras gerais

- Todas as consultas usam o método `GET` e exigem o token de acesso.
- Os caminhos abaixo são relativos à URL da API, por exemplo `https://eagendas.cgu.gov.br/api/v2/orgaos`.
- As datas são informadas e retornadas no formato `dd-mm-aaaa`, por exemplo `19-06-2023`. Datas com hora são retornadas como `dd-mm-aaaa hh:mm`.
- O filtro `situacao` aceita `ativo` ou `inativo`.
- Nas consultas por período, `data_inicio` e `data_termino` são obrigatórias e a data de término não pode ser anterior à de início.
- Compromissos, afastamentos, substituições, viagens e presentes só são retornados quando estão publicados.
- Os CPFs são retornados mascarados, por exemplo `***.456.789-**`.
- Os ids usados nos exemplos podem não existir no ambiente consultado.

## Por onde começar

A maioria das consultas depende do id do órgão (`orgao_id`) ou do agente público (`apo_id`). Um caminho comum é:

1. Buscar o órgão: `/orgaos?sigla=CGU`. O campo `id` da resposta é o `orgao_id`.
2. Buscar o agente público no órgão: `/agentes-publicos-obrigados?orgao_id=832&nome_apo=Maria`. A resposta traz o `apo_id`.
3. Consultar a agenda: `/compromissos?apo_id=1219&data_inicio=01-06-2023&data_termino=30-06-2023`.

> O `apo_id` identifica o agente público em um cargo de um órgão, e não a pessoa. Quem ocupou mais de um cargo pode ter mais de um `apo_id`.

## Órgãos

| Consulta | Descrição |
|---|---|
| `/orgaos` | Lista os órgãos |
| `/orgaos/{id}` | Busca pelo id do órgão |
| `/orgaos/siorg/{codigo_siorg}` | Busca pelo código SIORG |

**Filtros de `/orgaos`** (todos opcionais)

| Filtro | Descrição |
|---|---|
| `nome` | Nome ou parte do nome. Com mais de uma palavra, retorna os órgãos que contêm qualquer uma delas |
| `sigla` | Sigla ou parte da sigla |
| `codigo` | Código SIORG |
| `situacao` | `ativo` ou `inativo` |

**Resposta:** lista `orgaos`

| Campo | Descrição |
|---|---|
| `id` | Id do órgão, usado como `orgao_id` nas demais consultas |
| `codigo_uorg` | Código SIORG |
| `nome`, `sigla` | Nome e sigla |
| `situacao` | `Ativo` ou `Inativo` |
| `classificacao_administrativa` | Administração Pública Direta ou Indireta |
| `data_criacao_orgao` | Data de criação do órgão |
| `data_ativacao_eagendas`, `data_inativacao_eagendas` | Datas de ativação e de inativação no e-Agendas |

## Cargos comissionados

| Consulta | Descrição |
|---|---|
| `/cargos-comissionados` | Lista os cargos comissionados de um órgão |
| `/cargos-comissionados/{id}` | Busca pelo id do cargo. Também exige `orgao_id` |

**Filtros de `/cargos-comissionados`**

| Filtro | Obrigatório | Descrição |
|---|---|---|
| `orgao_id` | Sim | Id do órgão |
| `situacao` | Se não houver `descricao` | `ativo` ou `inativo` |
| `descricao` | Se não houver `situacao` | Nome ou parte do nome do cargo |

**Resposta:** lista `cargos_comissionados`, com `id` (usado como `cargo_comissao_id` nas demais consultas), `descricao`, `situacao`, `data_inicio` e `data_termino`.

## Cargos efetivos

| Consulta | Descrição |
|---|---|
| `/cargos-efetivos` | Lista os cargos efetivos de um órgão |
| `/cargos-efetivos/{id}` | Busca pelo id do cargo. Também exige `orgao_id` |

**Filtros de `/cargos-efetivos`:** os mesmos de [cargos comissionados](#cargos-comissionados).

**Resposta:** lista `cargos_efetivos`, com `id` (usado como `cargo_efetivo_id` nas demais consultas), `descricao` e `situacao`.

## Códigos de cargos comissionados

| Consulta | Descrição |
|---|---|
| `/codigos-cargos-comissionados` | Lista os códigos de cargos comissionados de um órgão |
| `/codigos-cargos-comissionados/{id}` | Busca pelo id do código. Também exige `orgao_id` |

**Filtros de `/codigos-cargos-comissionados`:** `orgao_id` é obrigatório, junto com pelo menos um dos demais.

| Filtro | Descrição |
|---|---|
| `orgao_id` | Id do órgão |
| `codigo` | Código ou parte do código, por exemplo `FCE` |
| `descricao` | Descrição ou parte da descrição |
| `situacao` | `ativo` ou `inativo` |

**Resposta:** lista `codigos_cargos_comissionados`, com `id`, `descricao`, `codigo`, `situacao` e os dados do código equivalente, quando houver: `equivalencia_id`, `equivalencia_codigo` e `equivalencia_descricao`.

## Objetivos de compromissos

| Consulta | Descrição |
|---|---|
| `/objetivos-compromissos` | Lista os objetivos ativos |
| `/objetivos-compromissos/{id}` | Busca pelo id do objetivo. Objetivos inativos não são retornados |

**Filtro de `/objetivos-compromissos`** (opcional): `tipo_compromisso`, com o valor `audiencia` ou `reuniao`.

**Resposta:** lista `objetivos_compromissos`, com `id`, `descricao`, `tipo_compromisso` e `situacao`.

## Agentes públicos obrigados

| Consulta | Descrição |
|---|---|
| `/agentes-publicos-obrigados` | Lista os agentes públicos obrigados de um órgão |
| `/agentes-publicos-obrigados/{id}` | Busca pelo `apo_id` |

**Filtros de `/agentes-publicos-obrigados`**

| Filtro | Obrigatório | Descrição |
|---|---|---|
| `orgao_id` | Sim | Id do órgão |
| `nome_apo` | Não | Nome ou parte do nome do agente público. O texto é buscado exatamente como informado |
| `cargo_efetivo_id` | Não | Id do cargo efetivo |
| `cargo_comissao_id` | Não | Id do cargo comissionado |
| `situacao` | Não | `ativo` ou `inativo` |

**Resposta:** lista `agentes_publicos_obrigados`

| Campo | Descrição |
|---|---|
| `apo_id` | Id do agente público obrigado, usado nas demais consultas |
| `apo_nome`, `apo_cpf` | Nome e CPF mascarado |
| `apo_tipo_exercicio` | Tipo de perfil: titular ou eventual |
| `orgao_id`, `orgao` | Id, sigla e nome do órgão |
| `cargo_efetivo_id`, `cargo_efetivo` | Cargo efetivo |
| `codigo_comissao_id`, `codigo_comissao` | Código do cargo comissionado |
| `cargo_comissao_id`, `cargo_comissao` | Cargo comissionado |
| `data_inicio`, `data_termino` | Período no cargo |
| `situacao` | `Ativo` ou `Inativo` |

## Compromissos

| Consulta | Descrição |
|---|---|
| `/compromissos` | Lista os compromissos publicados em um período |
| `/compromissos/{id}` | Busca pelo id do compromisso |

**Filtros de `/compromissos`:** informe o período e uma das opções abaixo.

- `apo_id`; ou
- `orgao_id` com `cargo_comissao_id`, `cargo_efetivo_id` ou ambos.

| Filtro | Descrição |
|---|---|
| `data_inicio`, `data_termino` | Período. Retorna compromissos que começam ou terminam dentro dele |
| `apo_id` | Id do agente público obrigado. Se informado, os filtros de órgão e cargo são ignorados |
| `orgao_id` | Id do órgão |
| `cargo_comissao_id` | Id do cargo comissionado. Inclui os compromissos de substitutos do cargo vago |
| `cargo_efetivo_id` | Id do cargo efetivo |

> **[IMPORTANTE]** Cada consulta retorna no máximo **1.000 compromissos**, sem aviso quando o limite é atingido. Se receber 1.000 registros, divida a consulta em períodos menores.

**Resposta:** lista `compromissos`

| Campo | Descrição |
|---|---|
| `id` | Id do compromisso |
| `tipo_compromisso` | Audiência, Audiência pública, Evento ou Reunião |
| `assunto`, `detalhamento` | Assunto e detalhamento |
| `local` | Local do compromisso, ou `Virtual` |
| `viagem_id` | Id da viagem relacionada, quando houver |
| `data_inicio`, `data_termino`, `hora_inicio`, `hora_termino` | Datas e horários |
| `publicado_em` | Data de publicação. Pode vir vazia; nesse caso, use o `publicado_em` de cada item de `participantes_publicos` |
| `ultima_atualizacao` | Data da última atualização |
| `objetivos_compromisso` | Lista com `objetivo_id` e `objetivo_descricao`. No objetivo "outros", vem somente o `objetivo_id` |
| `participantes_publicos` | Agentes públicos participantes |
| `participantes_privados` | Participantes privados |
| `representantes` | Representantes de outros órgãos e entidades |

**Itens de `participantes_publicos`**

| Campo | Descrição |
|---|---|
| `apo_id`, `apo_nome`, `apo_cpf` | Identificação. `apo_id` e `apo_cpf` são nulos para quem não é agente público obrigado no sistema |
| `apo_tipo_exercicio` | `Titular` ou `Em substituição` |
| `orgao_id`, `orgao` | Órgão |
| `cargo_efetivo_id`, `cargo_comissao_id`, `cargo` | Cargo |
| `situacao` | Situação do compromisso na agenda do participante |
| `tipo_participacao` | `Responsável pelo registro` ou `Convidado` |
| `publicado_em` | Data de publicação na agenda do participante. Retornado somente para agentes públicos obrigados |
| `situacao_checkin` | Situação do check-in. Retornado somente para quem não é agente público obrigado no sistema |

**Itens de `participantes_privados`**

| Campo | Descrição |
|---|---|
| `nome`, `pais`, `documento` | Identificação. O CPF é mascarado e só é retornado para brasileiros |
| `tipo_representacao` | `Interesse próprio`, `Pessoa Física`, `Representa onde trabalha`, `Pessoa Jurídica` ou `Entidade sem personalidade jurídica` |
| `cargo_instituicao`, `nome_instituicao`, `cnpj_instituicao` | Preenchidos quando a pessoa representa onde trabalha |
| `representado_nome`, `representado_cpf` | Preenchidos quando representa uma pessoa física |
| `representado_instituicao`, `representado_cnpj` | Preenchidos quando representa outra pessoa jurídica |
| `representado_entidade`, `representado_areas_atuacao` | Preenchidos quando representa entidade sem personalidade jurídica |
| `situacao_checkin` | Situação do check-in |
| `relacao_com_governo` | Mantido por compatibilidade, sempre nulo |

**Itens de `representantes`:** `representante_nome`, `representante_orgao`, `representante_cargo` e `situacao_checkin`. Os demais campos (`representante_tipo`, `representante_pais`, `representante_pessoa_juridica` e os terminados em `_organismo_internacional`) são mantidos por compatibilidade e sempre nulos.

O campo `situacao_checkin` pode ser nulo ou ter valores como `nao-realizado`, `realizado`, `aceito` e `desfeito`. Participantes incluídos no check-in e ainda não aceitos, ou recusados, não são retornados.

## Afastamentos

| Consulta | Descrição |
|---|---|
| `/afastamentos` | Lista os afastamentos de um agente público em um período, com ou sem substituto |
| `/afastamentos/{id}` | Busca pelo id do afastamento |

**Filtros de `/afastamentos`** (todos obrigatórios): `apo_id`, `data_inicio` e `data_termino`. Retorna os afastamentos com pelo menos um dia dentro do período.

**Resposta:** lista `afastamentos`

| Campo | Descrição |
|---|---|
| `id` | Id do afastamento |
| `situacao` | Situação do registro |
| `apo_id`, `apo_nome` | Agente público afastado |
| `apo_substituto_id`, `apo_substituto_nome` | Substituto, quando houver |
| `data_inicio`, `data_termino` | Período do afastamento |

## Substituições

| Consulta | Descrição |
|---|---|
| `/substituicoes` | Lista as substituições feitas por um agente público em um período |
| `/substituicoes/{id}` | Busca pelo id do afastamento que gerou a substituição |

**Filtros de `/substituicoes`** (todos obrigatórios): `apo_substituto_id` (id do agente público substituto), `data_inicio` e `data_termino`.

**Resposta:** lista `substituicoes`, com os mesmos campos de [afastamentos](#afastamentos) e também `cargo_vago_descricao`, com o nome do cargo vago. Na substituição de cargo vago, `apo_id` e `apo_nome` são nulos.

## Viagens

| Consulta | Descrição |
|---|---|
| `/viagens` | Lista as viagens publicadas em um período |
| `/viagens/{id}` | Busca pelo id da viagem |

**Filtros de `/viagens`:** informe o período (`data_inicio` e `data_termino`) e uma das opções abaixo. Retorna as viagens com pelo menos um dia dentro do período.

- `apo_id`; ou
- `orgao_id` com `cargo_comissao_id`. Inclui as viagens de substitutos do cargo vago.

**Resposta:** lista `viagens`

| Campo | Descrição |
|---|---|
| `id` | Id da viagem |
| `apo_id`, `apo_nome`, `apo_tipo_exercicio` | Agente público |
| `data_inicio`, `data_termino` | Período da viagem |
| `pais_origem`, `uf_origem`, `cidade_origem` | Origem |
| `pais_destino`, `uf_destino`, `cidade_destino` | Destino |
| `tipo_transporte` | Tipo de transporte |
| `publicado_em`, `ultima_atualizacao` | Datas de publicação e da última atualização |
| `motivos_viagem` | Lista com os motivos da viagem |
| `itens_recebidos` | Itens custeados ou oferecidos por terceiros |

**Itens de `itens_recebidos`:** `id`, `descricao`, `tipo`, `ofertante_id`, `ofertante_nome`, `ofertante_tipo` (por exemplo, `pessoa_fisica` ou `pessoa_juridica`), `ofertante_documento` (CNPJ ou CPF mascarado) e `valor` (por exemplo, `1.250,00`).

## Presentes e hospitalidades

| Consulta | Descrição |
|---|---|
| `/presentes-hospitalidades` | Lista os presentes e hospitalidades publicados em um período |
| `/presentes-hospitalidades/{id}` | Busca pelo id do registro |

**Filtros de `/presentes-hospitalidades`:** informe o período (`data_inicio` e `data_termino`) e uma das opções abaixo.

- `apo_id`; ou
- `orgao_id` com `cargo_comissao_id`. Inclui os registros de substitutos do cargo vago.

**Resposta:** lista `presentes_hospitalidades`

| Campo | Descrição |
|---|---|
| `id` | Id do registro |
| `apo_id`, `apo_nome` | Agente público |
| `apo_tipo_execicio` | `Titular` ou `Em substituição`. O nome do campo é escrito desta forma na resposta |
| `compromisso_id` | Id do compromisso relacionado, quando houver |
| `data` | Data do recebimento |
| `situacao` | Situação do registro |
| `publicado_em`, `ultima_atualizacao` | Datas de publicação e da última atualização |
| `itens_recebidos` | Itens recebidos, com os mesmos campos dos itens de [viagens](#viagens), exceto `valor` |
