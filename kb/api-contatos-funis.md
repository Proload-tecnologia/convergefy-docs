# API: Contatos e funis

Endpoints de contatos, campos personalizados, tags, funis, etapas e negócios. Referência técnica para desenvolvedores.

Na Central de Ajuda: https://docs.convergefy.com.br/#/api-contatos-funis

Antes de usar, leia a [visão geral da API](https://docs.convergefy.com.br/kb/api.md): como criar o token, o endereço base, os limites e os links temporários de arquivos. Toda rota abaixo é relativa ao endereço base e leva os headers `Authorization: Bearer SEU_TOKEN` e `Accept: application/json`.

Endereço base: `https://api.convergefy.com.br/api/companies/{company}`

## Tags

Etiquetas aplicadas aos contatos. Criar, editar e excluir exige o perfil Cadastros: Administrar.

### GET /tags

**Lista as tags da empresa**

Lista as tags da empresa, ordenadas por nome, em array simples (sem `data`, `links` ou `meta` e sem paginação).

A tag é aplicada ao contato, não à conversa, e não há rota própria para isso. `POST /leads` e `PUT`/`PATCH /leads/{lead}` aceitam `tag_ids`, que SUBSTITUI o conjunto de tags do contato: para adicionar, envie o conjunto atual mais a nova; `[]` ou `null` remove todas. Exige o perfil Contatos: Editar. A conversa herda as tags do contato, e a listagem de conversas filtra por `tag_ids`.

Parâmetros:

| Parâmetro | Onde  | Tipo   | Obrigatório | Descrição                                                                           |
| --------- | ----- | ------ | ----------- | ----------------------------------------------------------------------------------- |
| `search`  | query | string | não         | Texto contido no nome.. máx. 255 caracteres                                         |
| `color`   | query | string | não         | Cor hexadecimal de 6 dígitos, com ou sem `#` e em qualquer caixa. Vazio é ignorado. |

Respostas:

- `200`: Todas as tags que casam com o filtro, em array simples. (array de Tag)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `200`:

```json
[
  {
    "id": "tA1bC",
    "company_id": "xK9pQ",
    "name": "Cliente VIP",
    "color": "#ff0000",
    "created_at": "2026-10-05T09:00:00.000000Z",
    "updated_at": "2026-10-05T09:00:00.000000Z"
  },
  {
    "id": "tD2eF",
    "company_id": "xK9pQ",
    "name": "Orçamento enviado",
    "color": "#dddddd",
    "created_at": "2026-10-06T09:00:00.000000Z",
    "updated_at": "2026-10-06T09:00:00.000000Z"
  }
]
```

### POST /tags

**Cria uma tag**

Cria uma tag da empresa. Exige o perfil Cadastros: Administrar.

Se omitir `color`, o banco usa `#dddddd`, mas a resposta imediata do POST pode vir com `color: null`; consulte `GET /tags/{tag}` para ver a cor padrão. A cor é guardada em minúsculas. O nome é único por empresa.

Corpo (`application/json`):

| Campo   | Tipo   | Obrigatório | Descrição                                                                                                                    |
| ------- | ------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `name`  | string | sim         | Nome da tag.. máx. 255 caracteres                                                                                            |
| `color` | string | não         | `#` mais 6 dígitos hexadecimais. Opcional (ausente grava `#dddddd`). Não envie `null` nem `""`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "name": "Cliente VIP",
  "color": "#ff0000"
}
```

Respostas:

- `201`: Tag criada, sem envelope `data`. (Tag)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `201`:

```json
{
  "id": "tA1bC",
  "company_id": "xK9pQ",
  "name": "Cliente VIP",
  "color": "#ff0000",
  "created_at": "2026-12-16T10:00:00.000000Z",
  "updated_at": "2026-12-16T10:00:00.000000Z"
}
```

### GET /tags/{tag}

**Detalha uma tag**

Devolve uma tag da empresa, sem envelope `data`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição  |
| --------- | ---- | ------ | ----------- | ---------- |
| `tag`     | path | string | sim         | Id da tag. |

Respostas:

- `200`: A tag. (Tag)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "tA1bC",
  "company_id": "xK9pQ",
  "name": "Cliente VIP",
  "color": "#ff0000",
  "created_at": "2026-10-05T09:00:00.000000Z",
  "updated_at": "2026-10-05T09:00:00.000000Z"
}
```

### PUT /tags/{tag}

**Edita uma tag**

Altera nome e/ou cor. `PUT` e `PATCH` se comportam igual: só as chaves enviadas mudam. Exige o perfil Cadastros: Administrar.

A mudança vale para todos os contatos que já têm a tag.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição  |
| --------- | ---- | ------ | ----------- | ---------- |
| `tag`     | path | string | sim         | Id da tag. |

Corpo (`application/json`):

| Campo   | Tipo   | Obrigatório | Descrição                                                                                |
| ------- | ------ | ----------- | ---------------------------------------------------------------------------------------- |
| `name`  | string | não         | Se enviado, não pode ser vazio.. máx. 255 caracteres                                     |
| `color` | string | não         | `#` mais 6 dígitos hexadecimais. Não envie `null` nem `""`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "name": "Cliente VIP Ouro",
  "color": "#ffcc00"
}
```

Respostas:

- `200`: Tag atualizada, sem envelope `data`. (Tag)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `200`:

```json
{
  "id": "tA1bC",
  "company_id": "xK9pQ",
  "name": "Cliente VIP Ouro",
  "color": "#ffcc00",
  "created_at": "2026-10-05T09:00:00.000000Z",
  "updated_at": "2026-12-16T10:10:00.000000Z"
}
```

### PATCH /tags/{tag}

**Edita uma tag (PATCH)**

Idêntico ao `PUT`: altera só as chaves enviadas. Exige o perfil Cadastros: Administrar.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição  |
| --------- | ---- | ------ | ----------- | ---------- |
| `tag`     | path | string | sim         | Id da tag. |

Corpo (`application/json`):

| Campo   | Tipo   | Obrigatório | Descrição                                                                                |
| ------- | ------ | ----------- | ---------------------------------------------------------------------------------------- |
| `name`  | string | não         | Se enviado, não pode ser vazio.. máx. 255 caracteres                                     |
| `color` | string | não         | `#` mais 6 dígitos hexadecimais. Não envie `null` nem `""`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "color": "#ffcc00"
}
```

Respostas:

- `200`: Tag atualizada, sem envelope `data`. (Tag)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `200`:

```json
{
  "id": "tA1bC",
  "company_id": "xK9pQ",
  "name": "Cliente VIP",
  "color": "#ffcc00",
  "created_at": "2026-10-05T09:00:00.000000Z",
  "updated_at": "2026-12-16T10:10:00.000000Z"
}
```

### DELETE /tags/{tag}

**Exclui uma tag**

Exclui a tag e a remove de todos os contatos que a tinham. Exige o perfil Cadastros: Administrar.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição  |
| --------- | ---- | ------ | ----------- | ---------- |
| `tag`     | path | string | sim         | Id da tag. |

Respostas:

- `204`: Excluída. Sem corpo.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

## Contatos

Os contatos (leads) da empresa e seus campos personalizados. Criar, editar e excluir exige a permissão de edição de contatos; listar e ver é liberado a qualquer membro.

### GET /leads

**Listar contatos**

Lista os contatos da empresa, paginados (`data`, `links` e `meta`). O tamanho da página é `take` (padrão 20, máximo 500), não `per_page`.

`status`, `team_id` e `company_user_id` olham as conversas do contato: ele aparece se ao menos uma conversa casar com todos os critérios informados. `primary_clerk_id` olha o atendente principal do próprio contato. `tag_ids` é OR e ids inválidos são descartados em silêncio.

A ordenação padrão é `created_at` decrescente. `include_deal_totals=1` acrescenta `deal_totals` em cada contato.

Parâmetros:

| Parâmetro             | Onde  | Tipo            | Obrigatório | Descrição                                                                                                                                                                                              |
| --------------------- | ----- | --------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `search`              | query | string          | não         | Texto procurado em nome, e-mail, `external_id`, telefone e documento (sem diferenciar maiúsculas). Não busca por `instagram_username` nem `waba_username`. Máximo 255 caracteres.. máx. 255 caracteres |
| `tag_ids`             | query | array de string | não         | Ids de tags, no formato `tag_ids[]=ID1&tag_ids[]=ID2`. O contato precisa ter ao menos uma.                                                                                                             |
| `status`              | query | string          | não         | Situação de atendimento de alguma conversa do contato. `draft` não é aceito.. valores: "waiting", "in\_progress", "finished"                                                                           |
| `team_id`             | query | string          | não         | Id do departamento de alguma conversa do contato.                                                                                                                                                      |
| `company_user_id`     | query | string          | não         | Id do membro que atende alguma conversa do contato (não é o atendente principal).                                                                                                                      |
| `primary_clerk_id`    | query | string          | não         | Id do atendente principal do contato, ou o valor `_empty` para contatos sem atendente principal.                                                                                                       |
| `created_from`        | query | string          | não         | Início da janela sobre `created_at` (inclusivo). Formato exato `AAAA-MM-DDTHH:MM:SSZ` (UTC, sem milissegundos).                                                                                        |
| `created_to`          | query | string          | não         | Fim da janela sobre `created_at` (inclusivo). Mesmo formato de `created_from`, igual ou posterior a ele.                                                                                               |
| `include_deal_totals` | query | boolean         | não         | Se verdadeiro, cada contato traz `deal_totals` (contagem e soma de valor dos negócios por situação).. padrão: false                                                                                    |
| `sort`                | query | string          | não         | Coluna de ordenação.. valores: "id", "name", "phone", "email", "external\_id", "created\_at". padrão: "created\_at"                                                                                    |
| `sort_dir`            | query | string          | não         | valores: "asc", "desc". padrão: "desc"                                                                                                                                                                 |
| `take`                | query | integer         | não         | Itens por página.. padrão: 20. mín.: 1. máx.: 500                                                                                                                                                      |
| `page`                | query | integer         | não         | Número da página (a partir de 1).. padrão: 1. mín.: 1                                                                                                                                                  |

Respostas:

- `200`: Página de contatos. (LeadPage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "k3Xq9Lm2",
      "company_id": "a1B2c3",
      "phone": "+5511999990000",
      "name": "Maria Teste",
      "photo": null,
      "email": "maria@example.com",
      "document": "12345678909",
      "external_id": "crm-42",
      "address": "Rua das Flores, 100, São Paulo",
      "waba_username": null,
      "instagram_username": null,
      "tags": [
        {
          "id": "tG1",
          "company_id": "a1B2c3",
          "name": "VIP",
          "color": "#22c55e",
          "created_at": "2026-12-01T12:00:00.000000Z",
          "updated_at": "2026-12-01T12:00:00.000000Z"
        }
      ],
      "custom_fields": [
        {
          "id": "cF1",
          "slug": "cidade",
          "label": "Cidade",
          "type": "text",
          "value": "São Paulo"
        }
      ],
      "settings": {
        "discard_messages": false
      },
      "primary_clerk_id": "mB7",
      "primary_clerk": {
        "id": "mB7",
        "name": "João Atendente",
        "display_name": "João",
        "photo": null
      },
      "created_at": "2026-12-10T15:30:00.000000Z",
      "updated_at": "2026-12-10T15:30:00.000000Z"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/a1B2c3/leads?page=1",
    "last": "https://api.convergefy.com.br/api/companies/a1B2c3/leads?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "links": [
      {
        "url": null,
        "label": "&laquo; Anterior",
        "page": null,
        "active": false
      },
      {
        "url": "https://api.convergefy.com.br/api/companies/a1B2c3/leads?page=1",
        "label": "1",
        "page": 1,
        "active": true
      },
      {
        "url": null,
        "label": "Próximo &raquo;",
        "page": null,
        "active": false
      }
    ],
    "path": "https://api.convergefy.com.br/api/companies/a1B2c3/leads",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

### POST /leads

**Criar contato (idempotente)**

Cria um contato. Informe `phone` ou `instagram_username` (ao menos um); sem nenhum, o 422 traz `Informe o telefone ou o @ do Instagram.`. Responde 201 se criou e 200 se já existia.

O telefone vai em formato internacional, com código do país obrigatório (sem ele, `11999990000` seria lido como número dos EUA/Canadá). A pontuação é ignorada e o valor é guardado como `+` e dígitos. Telefone inválido dá 422 com `Informe um telefone válido, com DDD.`.

Se já existe contato com o mesmo telefone normalizado (ou, sem telefone, o mesmo `instagram_username`), devolve o existente com 200 sem alterar os campos enviados. Só `tag_ids` (substitui as tags) e `primary_clerk_id` são aplicados mesmo nesse caso.

Não cria conversa. Retorna o contato sem envelope `data`. `settings` não é aceito aqui (use `PUT /leads/{lead}`).

Corpo (`application/json`):

| Campo                | Tipo                    | Obrigatório | Descrição                                                                                                                                                                                                                            |
| -------------------- | ----------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `phone`              | string \| null          | não         | Telefone com código do país, com ou sem pontuação. Obrigatório se `instagram_username` não vier.                                                                                                                                     |
| `instagram_username` | string \| null          | não         | @ do Instagram, com ou sem `@` (1 a 30 caracteres entre letras, números, `.` e `_`). Obrigatório se `phone` não vier.. máx. 31 caracteres. formato: ^@?\[A-Za-z0-9.\_]{1,30}$                                                        |
| `name`               | string \| null          | não         | máx. 255 caracteres                                                                                                                                                                                                                  |
| `email`              | string \| null (email)  | não         | máx. 255 caracteres                                                                                                                                                                                                                  |
| `document`           | string \| null          | não         | CPF ou CNPJ, guardado sem pontuação. Um CPF/CNPJ inválido não é rejeitado: os dígitos verificadores são trocados pelos corretos.. máx. 255 caracteres                                                                                |
| `external_id`        | string \| null          | não         | Sem limite de tamanho definido na validação.                                                                                                                                                                                         |
| `address`            | string \| null          | não         | máx. 500 caracteres                                                                                                                                                                                                                  |
| `tag_ids`            | array de string \| null | não         | Ids de tags da empresa. Id inválido ou de outra empresa dá 422. Substitui as tags.                                                                                                                                                   |
| `primary_clerk_id`   | string \| null          | não         | Id de um membro da empresa.                                                                                                                                                                                                          |
| `custom_fields`      | LeadCustomFieldsInput   | não         | Objeto com o id da definição de campo como chave e o valor conforme o tipo. Chave que não é de uma definição da empresa dá 422 (`custom_fields.<id>`: `Custom field não existe ou pertence a outra company.`). `null` limpa o campo. |

Exemplo:

```json
{
  "phone": "+55 (11) 99999-0000",
  "name": "Maria Teste",
  "email": "maria@example.com",
  "tag_ids": [
    "tG1"
  ],
  "custom_fields": {
    "cF1": "São Paulo"
  }
}
```

Respostas:

- `200`: Já existia contato com o mesmo telefone (ou `@` do Instagram). Devolve o existente. (Lead)

- `201`: Contato criado. (Lead)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "k3Xq9Lm2",
  "company_id": "a1B2c3",
  "phone": "+5511999990000",
  "name": "Maria Teste",
  "photo": null,
  "email": "maria@example.com",
  "document": "12345678909",
  "external_id": "crm-42",
  "address": "Rua das Flores, 100, São Paulo",
  "waba_username": null,
  "instagram_username": null,
  "tags": [
    {
      "id": "tG1",
      "company_id": "a1B2c3",
      "name": "VIP",
      "color": "#22c55e",
      "created_at": "2026-12-01T12:00:00.000000Z",
      "updated_at": "2026-12-01T12:00:00.000000Z"
    }
  ],
  "custom_fields": [
    {
      "id": "cF1",
      "slug": "cidade",
      "label": "Cidade",
      "type": "text",
      "value": "São Paulo"
    }
  ],
  "settings": {
    "discard_messages": false
  },
  "primary_clerk_id": "mB7",
  "primary_clerk": {
    "id": "mB7",
    "name": "João Atendente",
    "display_name": "João",
    "photo": null
  },
  "created_at": "2026-12-10T15:30:00.000000Z",
  "updated_at": "2026-12-10T15:30:00.000000Z"
}
```

### GET /leads/{lead}

**Ver contato**

Retorna o contato, sem envelope `data`, com `tags`, `primary_clerk` e `ad_attribution` (origem do anúncio; `null` sem atribuição). Conversas e negócios do contato se obtêm pelo filtro `lead_id` de `GET /chats` e `GET /deals`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `lead`    | path | string | sim         | Id do contato. |

Respostas:

- `200`: Contato. (Lead)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "k3Xq9Lm2",
  "company_id": "a1B2c3",
  "phone": "+5511999990000",
  "name": "Maria Teste",
  "photo": null,
  "email": "maria@example.com",
  "document": "12345678909",
  "external_id": "crm-42",
  "address": "Rua das Flores, 100, São Paulo",
  "waba_username": null,
  "instagram_username": null,
  "tags": [
    {
      "id": "tG1",
      "company_id": "a1B2c3",
      "name": "VIP",
      "color": "#22c55e",
      "created_at": "2026-12-01T12:00:00.000000Z",
      "updated_at": "2026-12-01T12:00:00.000000Z"
    }
  ],
  "custom_fields": [
    {
      "id": "cF1",
      "slug": "cidade",
      "label": "Cidade",
      "type": "text",
      "value": "São Paulo"
    }
  ],
  "settings": {
    "discard_messages": false
  },
  "primary_clerk_id": "mB7",
  "primary_clerk": {
    "id": "mB7",
    "name": "João Atendente",
    "display_name": "João",
    "photo": null
  },
  "created_at": "2026-12-10T15:30:00.000000Z",
  "updated_at": "2026-12-10T15:30:00.000000Z"
}
```

### PUT /leads/{lead}

**Editar contato**

Atualiza o contato. `PATCH` é equivalente e só as chaves enviadas mudam. Retorna o contato sem envelope `data`.

`phone` segue a regra da criação, mas `null` é ignorado e a troca não verifica duplicidade. `name`, `email`, `document`, `external_id`, `address` e `instagram_username` aceitam `null` para limpar. `tag_ids` e `custom_fields` substituem o conjunto inteiro (sem merge).

`settings` é mesclado chave a chave (`null` remove a chave). Enviar a chave `settings`, mesmo `null`, exige também o perfil Contatos: Administrar, senão 403. Chave desconhecida dá 422 com `Configuração de Lead desconhecida.`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `lead`    | path | string | sim         | Id do contato. |

Corpo (`application/json`):

| Campo                       | Tipo                    | Obrigatório | Descrição                                                                                                                                 |
| --------------------------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `phone`                     | string \| null          | não         | Novo telefone. `null` é ignorado.                                                                                                         |
| `instagram_username`        | string \| null          | não         | máx. 31 caracteres. formato: ^@?\[A-Za-z0-9.\_]{1,30}$                                                                                    |
| `name`                      | string \| null          | não         | máx. 255 caracteres                                                                                                                       |
| `email`                     | string \| null (email)  | não         | máx. 255 caracteres                                                                                                                       |
| `document`                  | string \| null          | não         | máx. 255 caracteres                                                                                                                       |
| `external_id`               | string \| null          | não         |                                                                                                                                           |
| `address`                   | string \| null          | não         | máx. 500 caracteres                                                                                                                       |
| `tag_ids`                   | array de string \| null | não         | Substitui as tags. `[]` ou `null` remove todas.                                                                                           |
| `primary_clerk_id`          | string \| null          | não         | Id do membro. `null` remove.                                                                                                              |
| `custom_fields`             | LeadCustomFieldsInput   | não         | Substitui todos os valores: envie todos os que devem permanecer. As chaves são os ids de `GET /lead-custom-fields`. `null` limpa o campo. |
| `settings`                  | object \| null          | não         | Exige também o perfil Contatos: Administrar.                                                                                              |
| `settings.discard_messages` | boolean \| null         | não         | `null` remove a chave (volta ao padrão `false`).                                                                                          |

Exemplo:

```json
{
  "name": "Maria Teste Silva",
  "tag_ids": [
    "tG1",
    "tG2"
  ],
  "custom_fields": {
    "cF1": "Campinas"
  },
  "settings": {
    "discard_messages": true
  }
}
```

Respostas:

- `200`: Contato atualizado. (Lead)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "k3Xq9Lm2",
  "company_id": "a1B2c3",
  "phone": "+5511999990000",
  "name": "Maria Teste",
  "photo": null,
  "email": "maria@example.com",
  "document": "12345678909",
  "external_id": "crm-42",
  "address": "Rua das Flores, 100, São Paulo",
  "waba_username": null,
  "instagram_username": null,
  "tags": [
    {
      "id": "tG1",
      "company_id": "a1B2c3",
      "name": "VIP",
      "color": "#22c55e",
      "created_at": "2026-12-01T12:00:00.000000Z",
      "updated_at": "2026-12-01T12:00:00.000000Z"
    }
  ],
  "custom_fields": [
    {
      "id": "cF1",
      "slug": "cidade",
      "label": "Cidade",
      "type": "text",
      "value": "São Paulo"
    }
  ],
  "settings": {
    "discard_messages": false
  },
  "primary_clerk_id": "mB7",
  "primary_clerk": {
    "id": "mB7",
    "name": "João Atendente",
    "display_name": "João",
    "photo": null
  },
  "created_at": "2026-12-10T15:30:00.000000Z",
  "updated_at": "2026-12-10T15:30:00.000000Z"
}
```

### DELETE /leads/{lead}

**Excluir contato**

Exclui o contato de forma definitiva, em cascata com as conversas, mensagens, negócios e demais vínculos dele. As tags em si permanecem. Responde 204 sem corpo.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `lead`    | path | string | sim         | Id do contato. |

Respostas:

- `204`: Contato excluído.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### POST /leads/bulk-delete

**Excluir contatos em massa**

Enfileira a exclusão de vários contatos. Exige o perfil Contatos: Administrar. A exclusão é definitiva e em cascata, como `DELETE /leads/{lead}`.

Selecione por `lead_ids` (1 a 500 ids distintos, sem filtros) ou pelos mesmos filtros da listagem. Sem `lead_ids` e sem filtro, a seleção é todos os contatos da empresa.

`expected_count` é obrigatório. Se a contagem atual da seleção diferir (ou for zero), nada é excluído e responde 409. O 202 só confirma que foi enfileirada; ao terminar, quem pediu recebe uma notificação.

Corpo (`application/json`):

| Campo              | Tipo                    | Obrigatório | Descrição                                                            |
| ------------------ | ----------------------- | ----------- | -------------------------------------------------------------------- |
| `expected_count`   | integer                 | sim         | Quantidade que o usuário viu e confirmou.. mín.: 1                   |
| `lead_ids`         | array de string         | não         | Ids dos contatos, distintos.. mín. 1 itens. máx. 500 itens           |
| `search`           | string \| null          | não         | máx. 255 caracteres                                                  |
| `tag_ids`          | array de string \| null | não         |                                                                      |
| `status`           | string \| null          | não         | valores: "waiting", "in\_progress", "finished", null                 |
| `team_id`          | string \| null          | não         |                                                                      |
| `primary_clerk_id` | string \| null          | não         | Id do membro ou `_empty` (contatos sem atendente principal).         |
| `created_from`     | string \| null          | não         | Formato `AAAA-MM-DDTHH:MM:SSZ`.                                      |
| `created_to`       | string \| null          | não         | Formato `AAAA-MM-DDTHH:MM:SSZ`, igual ou posterior a `created_from`. |
| `origin`           | string \| null          | não         | valores: "meta", "google", "other", "untracked", null                |

Exemplo:

```json
{
  "lead_ids": [
    "k3Xq9Lm2",
    "p8Zr1Nv4"
  ],
  "expected_count": 2
}
```

Respostas:

- `202`: Exclusão enfileirada. (object)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `409`: A contagem atual da seleção difere de `expected_count` (ou é zero). Nada foi excluído. (object)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `202`:

```json
{
  "matched": 2
}
```

### GET /lead-custom-fields

**Listar campos personalizados do contato**

Lista as definições de campos personalizados, em ordem de posição, em `data` e sem paginação. Os `id` são as chaves de `custom_fields` nos contatos. A `position` não vem no JSON; use a ordem do array.

Respostas:

- `200`: Definições, em ordem. (object)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "cF1",
      "company_id": "a1B2c3",
      "name": "Cidade",
      "slug": "cidade",
      "type": "text",
      "options": null,
      "created_at": "2026-12-01T12:00:00.000000Z",
      "updated_at": "2026-12-01T12:00:00.000000Z"
    },
    {
      "id": "cF2",
      "company_id": "a1B2c3",
      "name": "Plano",
      "slug": "plano",
      "type": "select_single",
      "options": [
        "Básico",
        "Premium"
      ],
      "created_at": "2026-12-01T12:05:00.000000Z",
      "updated_at": "2026-12-01T12:05:00.000000Z"
    }
  ]
}
```

### POST /lead-custom-fields

**Criar campo personalizado do contato**

Cria uma definição de campo personalizado. Exige o perfil Contatos: Administrar. O `type` não pode ser alterado depois.

Tipos e valor em `custom_fields`: `text` (string), `number` (valor numérico), `date` (string ISO-8601) e `select_single` (um dos valores de `options`, texto idêntico).

Corpo (`application/json`):

| Campo      | Tipo                    | Obrigatório | Descrição                                                                                                                           |
| ---------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | string                  | sim         | máx. 255 caracteres                                                                                                                 |
| `slug`     | string                  | não         | Opcional; gerado de `name` se omitido. Único na empresa; só `a-z`, `0-9`, `_` e `-`.. máx. 255 caracteres. formato: ^\[a-z0-9\_-]+$ |
| `type`     | string                  | sim         | valores: "text", "number", "date", "select\_single"                                                                                 |
| `options`  | array de string \| null | não         | Obrigatório (mínimo 1 item) para `select_single`; proibido nos demais tipos.                                                        |
| `position` | integer \| null         | não         | Se omitido, o campo fica na posição 0.. mín.: 0                                                                                     |

Exemplo:

```json
{
  "name": "Plano",
  "type": "select_single",
  "options": [
    "Básico",
    "Premium"
  ]
}
```

Respostas:

- `201`: Campo criado. (LeadCustomField)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `201`:

```json
{
  "id": "cF1",
  "company_id": "a1B2c3",
  "name": "Cidade",
  "slug": "cidade",
  "type": "text",
  "options": null,
  "created_at": "2026-12-01T12:00:00.000000Z",
  "updated_at": "2026-12-01T12:00:00.000000Z"
}
```

### GET /lead-custom-fields/{leadCustomField}

**Ver campo personalizado do contato**

Retorna uma definição de campo personalizado, sem envelope `data`.

Parâmetros:

| Parâmetro         | Onde | Tipo   | Obrigatório | Descrição                               |
| ----------------- | ---- | ------ | ----------- | --------------------------------------- |
| `leadCustomField` | path | string | sim         | Id da definição do campo personalizado. |

Respostas:

- `200`: Definição. (LeadCustomField)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "cF1",
  "company_id": "a1B2c3",
  "name": "Cidade",
  "slug": "cidade",
  "type": "text",
  "options": null,
  "created_at": "2026-12-01T12:00:00.000000Z",
  "updated_at": "2026-12-01T12:00:00.000000Z"
}
```

### PUT /lead-custom-fields/{leadCustomField}

**Editar campo personalizado do contato**

Atualiza `name`, `slug`, `options` ou `position` (`PATCH` também). Exige o perfil Contatos: Administrar. O `type` não é editável e é ignorado se enviado. Alterar `slug` não afeta os valores já gravados nos contatos.

Parâmetros:

| Parâmetro         | Onde | Tipo   | Obrigatório | Descrição                               |
| ----------------- | ---- | ------ | ----------- | --------------------------------------- |
| `leadCustomField` | path | string | sim         | Id da definição do campo personalizado. |

Corpo (`application/json`):

| Campo      | Tipo                    | Obrigatório | Descrição                                                                                       |
| ---------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------- |
| `name`     | string                  | não         | máx. 255 caracteres                                                                             |
| `slug`     | string                  | não         | máx. 255 caracteres. formato: ^\[a-z0-9\_-]+$                                                   |
| `options`  | array de string \| null | não         | Obrigatório com ao menos 1 item se o campo é `select_single`; vazio ou `null` nos outros tipos. |
| `position` | integer                 | não         | mín.: 0                                                                                         |

Exemplo:

```json
{
  "name": "Plano contratado"
}
```

Respostas:

- `200`: Campo atualizado. (LeadCustomField)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "cF1",
  "company_id": "a1B2c3",
  "name": "Cidade",
  "slug": "cidade",
  "type": "text",
  "options": null,
  "created_at": "2026-12-01T12:00:00.000000Z",
  "updated_at": "2026-12-01T12:00:00.000000Z"
}
```

### DELETE /lead-custom-fields/{leadCustomField}

**Excluir campo personalizado do contato**

Exclui a definição e remove o valor correspondente de todos os contatos. Exige o perfil Contatos: Administrar. Responde 204 sem corpo.

Parâmetros:

| Parâmetro         | Onde | Tipo   | Obrigatório | Descrição                               |
| ----------------- | ---- | ------ | ----------- | --------------------------------------- |
| `leadCustomField` | path | string | sim         | Id da definição do campo personalizado. |

Respostas:

- `204`: Campo excluído.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### POST /lead-custom-fields/{leadCustomField}/move

**Reordenar campo personalizado do contato**

Move o campo para logo depois de `after_id`. Exige o perfil Contatos: Administrar. Retorna a lista inteira reordenada em `data`.

Parâmetros:

| Parâmetro         | Onde | Tipo   | Obrigatório | Descrição                        |
| ----------------- | ---- | ------ | ----------- | -------------------------------- |
| `leadCustomField` | path | string | sim         | Id da definição que será movida. |

Corpo (`application/json`):

| Campo      | Tipo           | Obrigatório | Descrição                                                              |
| ---------- | -------------- | ----------- | ---------------------------------------------------------------------- |
| `after_id` | string \| null | não         | Id do campo que ficará logo acima. `null` ou omitido move para o topo. |

Exemplo:

```json
{
  "after_id": "cF1"
}
```

Respostas:

- `200`: Lista completa reordenada. (object)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "cF1",
      "company_id": "a1B2c3",
      "name": "Cidade",
      "slug": "cidade",
      "type": "text",
      "options": null,
      "created_at": "2026-12-01T12:00:00.000000Z",
      "updated_at": "2026-12-01T12:00:00.000000Z"
    }
  ]
}
```

## Funis

Funis e etapas do CRM. Qualquer membro lista e consulta; criar, editar, reordenar e excluir exige o perfil Funis: Administrar.

### GET /boards

**Lista os funis da empresa**

Lista os funis da empresa, paginados, na ordem manual definida pelo usuário.

Um funil pode ser restrito (`has_member_restriction`). A filtragem só acontece com `apply_member_restriction=true`; sem ele, a lista traz todos, inclusive os restritos. Telas de atendimento devem sempre enviá-lo.

Cada item traz `deals_count` (todos os negócios do funil) e `stages_count` (só etapas comuns). `member_ids` não vem na listagem e `stages` só vem com `with_stages=true`.

Parâmetros:

| Parâmetro                  | Onde  | Tipo    | Obrigatório | Descrição                                                                                                                                                |
| -------------------------- | ----- | ------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `search`                   | query | string  | não         | Trecho do nome do funil.                                                                                                                                 |
| `apply_member_restriction` | query | boolean | não         | Se `true`, esconde os funis restritos dos quais o usuário do token não participa, a menos que seja administrador.. padrão: false                         |
| `with_stages`              | query | boolean | não         | Se `true`, cada funil inclui `stages` (comuns na ordem do funil, depois Ganho, Perda e Desqualificado), cada uma com `conversion_events`.. padrão: false |
| `take`                     | query | integer | não         | Itens por página.. padrão: 20. mín.: 1                                                                                                                   |
| `page`                     | query | integer | não         | padrão: 1. mín.: 1                                                                                                                                       |

Respostas:

- `200`: Página de funis. (BoardPage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "name": "Vendas",
      "has_member_restriction": false,
      "deals_count": 128,
      "stages_count": 4,
      "created_at": "2026-03-10T14:20:00.000000Z",
      "updated_at": "2026-11-02T09:15:30.000000Z"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards?page=1",
    "last": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

### POST /boards

**Cria um funil**

Cria um funil no fim da ordem manual, com a etapa comum "Novo" (cor `#cccccc`) e as colunas fixas Ganho (`won`), Perda (`lost`) e Desqualificado (`disqualified`).

A resposta traz `stages` e `member_ids`, mas não `deals_count` nem `stages_count`.

Corpo (`application/json`):

| Campo                    | Tipo            | Obrigatório | Descrição                                                                                                                                    |
| ------------------------ | --------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                   | string          | sim         | máx. 255 caracteres                                                                                                                          |
| `has_member_restriction` | boolean         | não         | Se `true`, só os membros de `member_ids` (e os administradores) veem o funil na listagem com `apply_member_restriction=true`.. padrão: false |
| `member_ids`             | array de string | não         | Ids dos membros da empresa (os mesmos de `company_user_id`), sem repetição.                                                                  |

Exemplo:

```json
{
  "name": "Vendas",
  "has_member_restriction": true,
  "member_ids": [
    "Qw8Ek",
    "Rt5Nd"
  ]
}
```

Respostas:

- `201`: Funil criado. (Board)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `201`:

```json
{
  "id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "name": "Vendas",
  "has_member_restriction": true,
  "member_ids": [
    "Qw8Ek",
    "Rt5Nd"
  ],
  "stages": [
    {
      "id": "Ys2Wc",
      "board_id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "kind": "open",
      "name": "Novo",
      "color": "#cccccc",
      "position": 0,
      "created_at": "2026-12-16T12:00:00.000000Z",
      "updated_at": "2026-12-16T12:00:00.000000Z"
    },
    {
      "id": "Ys2Wd",
      "board_id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "kind": "won",
      "name": "Ganho",
      "color": "#22c55e",
      "position": 9997,
      "created_at": "2026-12-16T12:00:00.000000Z",
      "updated_at": "2026-12-16T12:00:00.000000Z"
    }
  ],
  "created_at": "2026-12-16T12:00:00.000000Z",
  "updated_at": "2026-12-16T12:00:00.000000Z"
}
```

### POST /boards/reorder

**Reordena os funis**

Define a ordem dos funis. A ordem enviada ocupa só as posições dos funis que o usuário enxerga; os restritos que ele não vê ficam onde estão. Funis omitidos vão para o fim.

Ids inexistentes, de outra empresa ou inválidos são descartados em silêncio. Responde 204 sem corpo.

Corpo (`application/json`):

| Campo       | Tipo            | Obrigatório | Descrição                    |
| ----------- | --------------- | ----------- | ---------------------------- |
| `board_ids` | array de string | sim         | Ids dos funis na nova ordem. |

Exemplo:

```json
{
  "board_ids": [
    "Bn4Hs",
    "Xa7Bq"
  ]
}
```

Respostas:

- `204`: Ordem gravada.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### GET /boards/{board}

**Detalha um funil**

Retorna o funil com `stages` (comuns em ordem, depois Ganho, Perda e Desqualificado, cada uma com `conversion_events`), `member_ids`, `deals_count` e `stages_count`. Os negócios vêm de `GET /boards/{board}/stages/{stage}/deals`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Respostas:

- `200`: O funil. (Board)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "name": "Vendas",
  "has_member_restriction": false,
  "member_ids": [],
  "deals_count": 128,
  "stages_count": 2,
  "stages": [
    {
      "id": "Ys2Wc",
      "board_id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "kind": "open",
      "name": "Novo",
      "color": "#cccccc",
      "position": 0,
      "conversion_events": null,
      "created_at": "2026-03-10T14:20:00.000000Z",
      "updated_at": "2026-03-10T14:20:00.000000Z"
    },
    {
      "id": "Ys2We",
      "board_id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "kind": "open",
      "name": "Proposta enviada",
      "color": "#3b82f6",
      "position": 1,
      "conversion_events": {
        "meta": [
          "Lead"
        ],
        "google": []
      },
      "created_at": "2026-03-10T14:25:00.000000Z",
      "updated_at": "2026-03-10T14:25:00.000000Z"
    },
    {
      "id": "Ys2Wd",
      "board_id": "Xa7Bq",
      "company_id": "Lm3Zp",
      "kind": "won",
      "name": "Ganho",
      "color": "#22c55e",
      "position": 9997,
      "conversion_events": {
        "meta": [
          "Purchase"
        ],
        "google": []
      },
      "created_at": "2026-03-10T14:20:00.000000Z",
      "updated_at": "2026-03-10T14:20:00.000000Z"
    }
  ],
  "created_at": "2026-03-10T14:20:00.000000Z",
  "updated_at": "2026-11-02T09:15:30.000000Z"
}
```

### PUT /boards/{board}

**Atualiza um funil**

Atualiza o funil (`PUT` e `PATCH` são iguais; todos os campos são opcionais).

`member_ids` substitui a lista inteira de membros; sem a chave, a lista permanece, e `[]` remove todos. Alterar `has_member_restriction` não mexe na lista. A resposta traz `member_ids`, mas não `stages`, `deals_count` nem `stages_count`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo                    | Tipo            | Obrigatório | Descrição                                            |
| ------------------------ | --------------- | ----------- | ---------------------------------------------------- |
| `name`                   | string          | não         | Não pode ser vazio se enviado.. máx. 255 caracteres  |
| `has_member_restriction` | boolean         | não         |                                                      |
| `member_ids`             | array de string | não         | Substitui a lista inteira de membros. Sem repetição. |

Exemplo:

```json
{
  "name": "Vendas Consultivas",
  "has_member_restriction": true,
  "member_ids": [
    "Qw8Ek"
  ]
}
```

Respostas:

- `200`: Funil atualizado. (Board)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "name": "Vendas Consultivas",
  "has_member_restriction": true,
  "member_ids": [
    "Qw8Ek"
  ],
  "created_at": "2026-03-10T14:20:00.000000Z",
  "updated_at": "2026-12-16T12:05:00.000000Z"
}
```

### PATCH /boards/{board}

**Atualiza um funil (parcial)**

Idêntico a `PUT /boards/{board}`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo                    | Tipo            | Obrigatório | Descrição                                            |
| ------------------------ | --------------- | ----------- | ---------------------------------------------------- |
| `name`                   | string          | não         | Não pode ser vazio se enviado.. máx. 255 caracteres  |
| `has_member_restriction` | boolean         | não         |                                                      |
| `member_ids`             | array de string | não         | Substitui a lista inteira de membros. Sem repetição. |

Exemplo:

```json
{
  "name": "Vendas Consultivas",
  "has_member_restriction": true,
  "member_ids": [
    "Qw8Ek"
  ]
}
```

Respostas:

- `200`: Funil atualizado. (Board)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "name": "Vendas",
  "has_member_restriction": false,
  "deals_count": 128,
  "stages_count": 4,
  "created_at": "2026-03-10T14:20:00.000000Z",
  "updated_at": "2026-11-02T09:15:30.000000Z"
}
```

### DELETE /boards/{board}

**Exclui um funil**

Exclui o funil e apaga em cascata todas as etapas e todos os negócios, sem pedir confirmação. Responde 204 sem corpo.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Respostas:

- `204`: Funil excluído.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### GET /boards/{board}/deals/status-counts

**Conta os negócios do funil por status**

Conta os negócios do funil por status, com os mesmos filtros da listagem por etapa (menos `status`). Status sem negócio volta `0`. Em `values` vem a soma de `product_value` (centavos) por status.

`company_user_ids` e `tag_ids` vão com colchetes, por exemplo `company_user_ids[]=Qw8Ek&company_user_ids[]=_empty`.

Parâmetros:

| Parâmetro          | Onde  | Tipo               | Obrigatório | Descrição                                                                                                                                                                                                                                          |
| ------------------ | ----- | ------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `board`            | path  | string             | sim         | Id do funil.                                                                                                                                                                                                                                       |
| `lead_id`          | query | string             | não         | Só negócios deste contato.                                                                                                                                                                                                                         |
| `company_user_ids` | query | array de string    | não         | Ids dos membros que criaram o negócio. `_empty` inclui também negócios sem criador (automação ou agente de IA). Ids inválidos são descartados em silêncio.                                                                                         |
| `search`           | query | string             | não         | Trecho do título ou das anotações do negócio.. máx. 255 caracteres                                                                                                                                                                                 |
| `tag_ids`          | query | array de string    | não         | Só negócios cujo contato tem ao menos uma dessas tags. Ids inválidos são descartados.                                                                                                                                                              |
| `date_field`       | query | string             | não         | Data comparada por `from` e `to`. `created` (padrão): criação do negócio. `finished`: ganho, perda ou desqualificação (negócio aberto fica de fora). `sold`: data da venda (só ganhos).. valores: "created", "finished", "sold". padrão: "created" |
| `from`             | query | string (date-time) | não         | Início do período (inclusive). Envie com fuso, por exemplo `2026-12-01T00:00:00-03:00`.                                                                                                                                                            |
| `to`               | query | string (date-time) | não         | Fim do período (inclusive), igual ou posterior a `from`.                                                                                                                                                                                           |

Respostas:

- `200`: Contagens por status. (DealStatusCounts)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "all": 128,
  "active": 90,
  "won": 25,
  "lost": 10,
  "disqualified": 3,
  "values": {
    "all": 4520000,
    "active": 3100000,
    "won": 1200000,
    "lost": 200000,
    "disqualified": 20000
  }
}
```

### POST /boards/{board}/stages

**Cria uma etapa no funil**

Cria uma etapa comum no fim das etapas comuns. Ganho, Perda e Desqualificado já existem em todo funil e não são criadas aqui.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo   | Tipo           | Obrigatório | Descrição                                                                                  |
| ------- | -------------- | ----------- | ------------------------------------------------------------------------------------------ |
| `name`  | string         | sim         | máx. 255 caracteres                                                                        |
| `color` | string \| null | não         | Cor hexadecimal de 6 dígitos com `#`. Sem ela, usa `#cccccc`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "name": "Negociação",
  "color": "#f59e0b"
}
```

Respostas:

- `201`: Etapa criada. (Stage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `201`:

```json
{
  "id": "Ys2Wf",
  "board_id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "kind": "open",
  "name": "Negociação",
  "color": "#f59e0b",
  "position": 10,
  "created_at": "2026-12-16T12:10:00.000000Z",
  "updated_at": "2026-12-16T12:10:00.000000Z"
}
```

### POST /boards/{board}/stages/reorder

**Reordena as etapas do funil**

Define a ordem das etapas comuns. Ganho, Perda e Desqualificado são fixas e ficam sempre no fim. Ids inexistentes, de outro funil ou inválidos são descartados em silêncio; etapas omitidas vão para o fim das comuns.

Responde 204 sem corpo.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo       | Tipo            | Obrigatório | Descrição                            |
| ----------- | --------------- | ----------- | ------------------------------------ |
| `stage_ids` | array de string | sim         | Ids das etapas comuns na nova ordem. |

Exemplo:

```json
{
  "stage_ids": [
    "Ys2We",
    "Ys2Wc",
    "Ys2Wf"
  ]
}
```

Respostas:

- `204`: Ordem gravada.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### PUT /boards/{board}/stages/{stage}

**Renomeia ou recolore uma etapa**

Renomeia ou recolore a etapa (`PUT` e `PATCH` são equivalentes; campos opcionais). `position` é ignorado em silêncio (use `POST /boards/{board}/stages/reorder`). A etapa precisa pertencer ao funil da URL, senão 404.

Nas colunas Ganho, Perda e Desqualificado devolve 422 com `errors.stage[0]` = "As colunas Ganho, Perda e Desqualificado são fixas.".

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                  |
| --------- | ---- | ------ | ----------- | ---------------------------------------------------------- |
| `board`   | path | string | sim         | Id do funil.                                               |
| `stage`   | path | string | sim         | Id da etapa. Precisa pertencer ao funil da URL, senão 404. |

Corpo (`application/json`):

| Campo   | Tipo           | Obrigatório | Descrição                                                 |
| ------- | -------------- | ----------- | --------------------------------------------------------- |
| `name`  | string         | não         | Não pode ser vazio se enviado.. máx. 255 caracteres       |
| `color` | string \| null | não         | `null` volta para `#cccccc`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "name": "Negociação final",
  "color": "#ef4444"
}
```

Respostas:

- `200`: Etapa atualizada. (Stage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Validação do corpo, ou etapa de desfecho. (BusinessRuleError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Ys2Wf",
  "board_id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "kind": "open",
  "name": "Negociação final",
  "color": "#ef4444",
  "position": 10,
  "created_at": "2026-12-16T12:10:00.000000Z",
  "updated_at": "2026-12-16T12:20:00.000000Z"
}
```

### PATCH /boards/{board}/stages/{stage}

**Renomeia ou recolore uma etapa (parcial)**

Idêntico a `PUT /boards/{board}/stages/{stage}`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                  |
| --------- | ---- | ------ | ----------- | ---------------------------------------------------------- |
| `board`   | path | string | sim         | Id do funil.                                               |
| `stage`   | path | string | sim         | Id da etapa. Precisa pertencer ao funil da URL, senão 404. |

Corpo (`application/json`):

| Campo   | Tipo           | Obrigatório | Descrição                                                 |
| ------- | -------------- | ----------- | --------------------------------------------------------- |
| `name`  | string         | não         | Não pode ser vazio se enviado.. máx. 255 caracteres       |
| `color` | string \| null | não         | `null` volta para `#cccccc`.. formato: ^#\[a-fA-F0-9]{6}$ |

Exemplo:

```json
{
  "name": "Negociação final",
  "color": "#ef4444"
}
```

Respostas:

- `200`: Etapa atualizada. (Stage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Ys2Wc",
  "board_id": "Xa7Bq",
  "company_id": "Lm3Zp",
  "kind": "open",
  "name": "Novo",
  "color": "#cccccc",
  "position": 0,
  "created_at": "2026-12-16T12:00:00.000000Z",
  "updated_at": "2026-12-16T12:00:00.000000Z"
}
```

### DELETE /boards/{board}/stages/{stage}

**Exclui uma etapa**

Exclui a etapa. Responde 204 sem corpo.

Devolve 422 com a chave em `errors` quando:

- é etapa de desfecho: `errors.stage` = "As colunas Ganho, Perda e Desqualificado são fixas.".
- é a última etapa comum: `errors.stage` = "Cannot delete the last stage of the board.".
- tem negócios abertos: `errors.stage` = "Cannot delete a stage that still has deals.". Mova ou exclua os negócios antes.
- tem só negócios finalizados: `errors.stage` = "Esta coluna tem N negócio(s) finalizado(s). Mude para Todos e limpe os filtros para vê-lo(s) e movê-lo(s) antes de excluir." e `errors.finished_deals` = `[N]`, que permite reconhecer o caso sem ler o texto.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                  |
| --------- | ---- | ------ | ----------- | ---------------------------------------------------------- |
| `board`   | path | string | sim         | Id do funil.                                               |
| `stage`   | path | string | sim         | Id da etapa. Precisa pertencer ao funil da URL, senão 404. |

Respostas:

- `204`: Etapa excluída.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Regra de negócio impede a exclusão. (BusinessRuleError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### GET /boards/{board}/stages/{stage}/deals

**Lista os negócios de uma etapa (coluna do kanban)**

Lista os negócios de uma etapa (a coluna do kanban), paginados (`data`, `links` e `meta`). Também serve para Ganho, Perda e Desqualificado. `meta.product_value_sum` é a soma de `product_value` (centavos) de todos os negócios da etapa que casam com os filtros, não só da página.

Ordena por `sort` (padrão `position` crescente; menor valor fica mais perto do topo, e valores negativos são normais).

Cada negócio traz `stage`, `lead` (com `tags` e foto), `company_user` (se houver criador), `lead_origin` (`meta`, `google`, `other` ou `null`), `lead_origin_entry` (`form` se veio de formulário de anúncio) e `unread_chat_id` (conversa com mensagem não lida mais recente que o usuário pode ver, ou `null`).

`company_user_ids` e `tag_ids` vão com colchetes.

Parâmetros:

| Parâmetro          | Onde  | Tipo               | Obrigatório | Descrição                                                                                                                                                                                                                                          |
| ------------------ | ----- | ------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `board`            | path  | string             | sim         | Id do funil.                                                                                                                                                                                                                                       |
| `stage`            | path  | string             | sim         | Id da etapa. Precisa pertencer ao funil da URL, senão 404.                                                                                                                                                                                         |
| `lead_id`          | query | string             | não         | Só negócios deste contato.                                                                                                                                                                                                                         |
| `company_user_ids` | query | array de string    | não         | Ids dos membros que criaram o negócio. `_empty` inclui também negócios sem criador (automação ou agente de IA). Ids inválidos são descartados em silêncio.                                                                                         |
| `search`           | query | string             | não         | Trecho do título ou das anotações do negócio.. máx. 255 caracteres                                                                                                                                                                                 |
| `tag_ids`          | query | array de string    | não         | Só negócios cujo contato tem ao menos uma dessas tags. Ids inválidos são descartados.                                                                                                                                                              |
| `date_field`       | query | string             | não         | Data comparada por `from` e `to`. `created` (padrão): criação do negócio. `finished`: ganho, perda ou desqualificação (negócio aberto fica de fora). `sold`: data da venda (só ganhos).. valores: "created", "finished", "sold". padrão: "created" |
| `from`             | query | string (date-time) | não         | Início do período (inclusive). Envie com fuso, por exemplo `2026-12-01T00:00:00-03:00`.                                                                                                                                                            |
| `to`               | query | string (date-time) | não         | Fim do período (inclusive), igual ou posterior a `from`.                                                                                                                                                                                           |
| `status`           | query | DealStatus         | não         | Só negócios com este status.. valores: "active", "won", "lost", "disqualified"                                                                                                                                                                     |
| `sort`             | query | string             | não         | valores: "position", "created\_at", "product\_value". padrão: "position"                                                                                                                                                                           |
| `sort_dir`         | query | string             | não         | valores: "asc", "desc". padrão: "asc"                                                                                                                                                                                                              |
| `take`             | query | integer            | não         | Itens por página (1 a 500).. padrão: 20. mín.: 1. máx.: 500                                                                                                                                                                                        |
| `page`             | query | integer            | não         | padrão: 1. mín.: 1                                                                                                                                                                                                                                 |

Respostas:

- `200`: Página de negócios da etapa. (DealPage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "Dk4Pq",
      "board_id": "Xa7Bq",
      "stage_id": "Ys2Wc",
      "lead_id": "Lq9Mv",
      "company_user_id": "Qw8Ek",
      "company_id": "Lm3Zp",
      "title": "Plano anual Maria Teste",
      "notes": "Pediu desconto para pagamento à vista.",
      "product_name": "Plano Premium",
      "product_value": 149900,
      "position": -65536,
      "status": "active",
      "finished_at": null,
      "sold_at": null,
      "lead_origin": "meta",
      "lead_origin_entry": "form",
      "unread_chat_id": "Ch5Tn",
      "stage": {
        "id": "Ys2Wc",
        "board_id": "Xa7Bq",
        "company_id": "Lm3Zp",
        "kind": "open",
        "name": "Novo",
        "color": "#cccccc",
        "position": 0,
        "created_at": "2026-03-10T14:20:00.000000Z",
        "updated_at": "2026-03-10T14:20:00.000000Z"
      },
      "lead": {
        "id": "Lq9Mv",
        "name": "Maria Teste",
        "phone": "+5511999990000",
        "tags": []
      },
      "company_user": {
        "id": "Us3Rb",
        "name": "Carlos Atendente",
        "email": "carlos@example.com",
        "photo": null,
        "display_name": "Carlos"
      },
      "created_at": "2026-12-10T10:00:00.000000Z",
      "updated_at": "2026-12-10T10:00:00.000000Z"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards/Xa7Bq/stages/Ys2Wc/deals?page=1",
    "last": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards/Xa7Bq/stages/Ys2Wc/deals?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/Lm3Zp/boards/Xa7Bq/stages/Ys2Wc/deals",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "product_value_sum": 149900
  }
}
```

### DELETE /boards/{board}/stages/{stage}/deals

**Exclui em massa os negócios de uma etapa**

Exclui em massa os negócios da etapa que casam com os filtros (os mesmos de `GET .../stages/{stage}/deals`, na query string, sem `sort`, `take` nem `page`). Exige o perfil Funis: Operar. Só exclui negócios, não a etapa.

Sem nenhum filtro, apaga todos os negócios da etapa, e não há como desfazer. Responde 200 com o total excluído em `deleted` (pode ser `0`).

Parâmetros:

| Parâmetro          | Onde  | Tipo               | Obrigatório | Descrição                                                                                                                                                                                                                                          |
| ------------------ | ----- | ------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `board`            | path  | string             | sim         | Id do funil.                                                                                                                                                                                                                                       |
| `stage`            | path  | string             | sim         | Id da etapa. Precisa pertencer ao funil da URL, senão 404.                                                                                                                                                                                         |
| `lead_id`          | query | string             | não         | Só negócios deste contato.                                                                                                                                                                                                                         |
| `company_user_ids` | query | array de string    | não         | Ids dos membros que criaram o negócio. `_empty` inclui também negócios sem criador (automação ou agente de IA). Ids inválidos são descartados em silêncio.                                                                                         |
| `search`           | query | string             | não         | Trecho do título ou das anotações do negócio.. máx. 255 caracteres                                                                                                                                                                                 |
| `tag_ids`          | query | array de string    | não         | Só negócios cujo contato tem ao menos uma dessas tags. Ids inválidos são descartados.                                                                                                                                                              |
| `date_field`       | query | string             | não         | Data comparada por `from` e `to`. `created` (padrão): criação do negócio. `finished`: ganho, perda ou desqualificação (negócio aberto fica de fora). `sold`: data da venda (só ganhos).. valores: "created", "finished", "sold". padrão: "created" |
| `from`             | query | string (date-time) | não         | Início do período (inclusive). Envie com fuso, por exemplo `2026-12-01T00:00:00-03:00`.                                                                                                                                                            |
| `to`               | query | string (date-time) | não         | Fim do período (inclusive), igual ou posterior a `from`.                                                                                                                                                                                           |
| `status`           | query | DealStatus         | não         | Só negócios com este status.. valores: "active", "won", "lost", "disqualified"                                                                                                                                                                     |

Respostas:

- `200`: Total excluído. (DeletedCount)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "deleted": 12
}
```

## Negócios

Negócios dentro dos funis: criar, mover, ganhar, perder e reabrir. Criar, alterar, excluir e mover exigem o perfil Funis: Operar; consultar é livre a qualquer membro.

### POST /boards/{board}/deals/bulk-delete

**Exclui negócios em massa**

Exclui negócios em massa, de forma síncrona. Responde 200 com `deleted`.

Selecione por `deal_ids` (até 500) ou por `stage_id` (negócios da etapa que casam com os filtros opcionais), exatamente um dos dois; os dois ou nenhum é 422. Com `deal_ids` os filtros são ignorados e ids de outro funil ficam de fora.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo              | Tipo                       | Obrigatório | Descrição                                                                                                                                               |
| ------------------ | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `deal_ids`         | array de string            | não         | Ids de negócios do funil da URL.. mín. 1 itens. máx. 500 itens                                                                                          |
| `stage_id`         | string                     | não         | Id de uma etapa do funil da URL.                                                                                                                        |
| `lead_id`          | string \| null             | não         |                                                                                                                                                         |
| `company_user_ids` | array de string            | não         | Ids de membros criadores; `_empty` inclui negócios sem criador.                                                                                         |
| `search`           | string \| null             | não         | máx. 255 caracteres                                                                                                                                     |
| `tag_ids`          | array de string            | não         |                                                                                                                                                         |
| `origin`           | string \| null             | não         | valores: "meta", "google", "other", "untracked", null                                                                                                   |
| `date_field`       | string \| null             | não         | valores: "created", "finished", "sold", null                                                                                                            |
| `from`             | string \| null (date-time) | não         |                                                                                                                                                         |
| `to`               | string \| null (date-time) | não         |                                                                                                                                                         |
| `status`           | DealStatus                 | não         | Status do negócio: `active` (aberto), `won` (Ganho), `lost` (Perda), `disqualified` (Desqualificado).. valores: "active", "won", "lost", "disqualified" |

Exemplo:

```json
{
  "deal_ids": [
    "Dk4Pq",
    "Dk4Pr"
  ]
}
```

Respostas:

- `200`: Total excluído. (DeletedCount)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "deleted": 2
}
```

### POST /boards/{board}/deals/bulk-move

**Move negócios em massa para uma etapa**

Move negócios em massa para `target_stage_id`, que pode ser etapa de outro funil da empresa (o funil do negócio muda junto). Seleção igual à de `bulk-delete`. Responde 202 com `matched` e processa em fila; com `matched` igual a `0`, nada é enfileirado.

Os negócios entram no topo da etapa de destino, mantendo a ordem relativa; os que já estão nela ficam de fora. Destino Ganho, Perda ou Desqualificado define o status da coluna (e `finished_at`; em Ganho, `sold_at` = agora). Em etapa comum o status é mantido, a menos que `reopen = true`, que volta os finalizados para `active` e limpa `finished_at` e `sold_at`. `reopen = true` com destino de desfecho é 422 ("Reabrir só funciona ao mover para uma etapa comum.").

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo              | Tipo                       | Obrigatório | Descrição                                                                                                                                               |
| ------------------ | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `deal_ids`         | array de string            | não         | Ids de negócios do funil da URL.. mín. 1 itens. máx. 500 itens                                                                                          |
| `stage_id`         | string                     | não         | Id de uma etapa do funil da URL.                                                                                                                        |
| `lead_id`          | string \| null             | não         |                                                                                                                                                         |
| `company_user_ids` | array de string            | não         | Ids de membros criadores; `_empty` inclui negócios sem criador.                                                                                         |
| `search`           | string \| null             | não         | máx. 255 caracteres                                                                                                                                     |
| `tag_ids`          | array de string            | não         |                                                                                                                                                         |
| `origin`           | string \| null             | não         | valores: "meta", "google", "other", "untracked", null                                                                                                   |
| `date_field`       | string \| null             | não         | valores: "created", "finished", "sold", null                                                                                                            |
| `from`             | string \| null (date-time) | não         |                                                                                                                                                         |
| `to`               | string \| null (date-time) | não         |                                                                                                                                                         |
| `status`           | DealStatus                 | não         | Status do negócio: `active` (aberto), `won` (Ganho), `lost` (Perda), `disqualified` (Desqualificado).. valores: "active", "won", "lost", "disqualified" |
| `target_stage_id`  | string                     | sim         | Id da etapa de destino (de qualquer funil da empresa).                                                                                                  |
| `reopen`           | boolean                    | não         | Com destino em etapa comum, volta negócios finalizados para `active`.. padrão: false                                                                    |

Exemplo:

```json
{
  "deal_ids": [
    "Dk4Pq",
    "Dk4Pr"
  ],
  "target_stage_id": "Ys2We"
}
```

Respostas:

- `202`: Movimentação aceita e enfileirada. (BulkMatched)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `202`:

```json
{
  "matched": 2
}
```

### POST /boards/{board}/deals/bulk-finish

**Finaliza negócios abertos em massa**

Finaliza negócios abertos em massa, levando-os ao topo da coluna de desfecho do funil da URL (criada se faltar). Seleção igual à de `bulk-delete`, mas `status` aqui é o desfecho desejado (`won`, `lost` ou `disqualified`), não um filtro. Só negócios `active` são afetados.

Não há como informar `product_value` nem `sold_at` em massa: em `won`, `sold_at` = agora e o valor do negócio permanece. Responde 202 com `matched` e processa em fila.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição    |
| --------- | ---- | ------ | ----------- | ------------ |
| `board`   | path | string | sim         | Id do funil. |

Corpo (`application/json`):

| Campo              | Tipo                       | Obrigatório | Descrição                                                                          |
| ------------------ | -------------------------- | ----------- | ---------------------------------------------------------------------------------- |
| `deal_ids`         | array de string            | não         | Ids de negócios do funil da URL.. mín. 1 itens. máx. 500 itens                     |
| `stage_id`         | string                     | não         | Id de uma etapa do funil da URL.                                                   |
| `lead_id`          | string \| null             | não         |                                                                                    |
| `company_user_ids` | array de string            | não         | Ids de membros criadores; `_empty` inclui negócios sem criador.                    |
| `search`           | string \| null             | não         | máx. 255 caracteres                                                                |
| `tag_ids`          | array de string            | não         |                                                                                    |
| `origin`           | string \| null             | não         | valores: "meta", "google", "other", "untracked", null                              |
| `date_field`       | string \| null             | não         | valores: "created", "finished", "sold", null                                       |
| `from`             | string \| null (date-time) | não         |                                                                                    |
| `to`               | string \| null (date-time) | não         |                                                                                    |
| `status`           | DealFinishedStatus         | sim         | Desfecho aceito para finalizar um negócio.. valores: "won", "lost", "disqualified" |

Exemplo:

```json
{
  "stage_id": "Ys2We",
  "status": "lost"
}
```

Respostas:

- `202`: Finalização aceita e enfileirada. (BulkMatched)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `202`:

```json
{
  "matched": 7
}
```

### GET /deals

**Lista negócios (visão geral ou de um contato)**

Lista negócios de todos os funis, em página (`data`, `links`, `meta`). Use `board_id` ou `lead_id` para restringir; a tela de um contato usa `lead_id`.

`meta.product_value_sum` (centavos) soma os negócios que casam com os filtros. Cada negócio vem com `stage`, `lead` (com `tags` e foto) e `company_user`. Aqui `company_user_id` é filtro singular.

Parâmetros:

| Parâmetro         | Onde  | Tipo                | Obrigatório | Descrição                                                                                                                                   |
| ----------------- | ----- | ------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `board_id`        | query | string              | não         | Id do funil.                                                                                                                                |
| `lead_id`         | query | string              | não         | Id do contato.                                                                                                                              |
| `company_user_id` | query | string              | não         | Id do membro que criou o negócio.                                                                                                           |
| `search`          | query | string              | não         | Trecho do título ou das anotações do negócio.. máx. 255 caracteres                                                                          |
| `sum_status`      | query | array de DealStatus | não         | Status que entram na soma de `meta.product_value_sum` (ex. `sum_status[]=active&sum_status[]=won`). Ausente soma todos. Não filtra a lista. |
| `sort`            | query | string              | não         | valores: "created\_at", "product\_value", "title". padrão: "created\_at"                                                                    |
| `sort_dir`        | query | string              | não         | valores: "asc", "desc". padrão: "desc"                                                                                                      |
| `take`            | query | integer             | não         | Itens por página (1 a 100).. padrão: 20. mín.: 1. máx.: 100                                                                                 |
| `page`            | query | integer             | não         | padrão: 1. mín.: 1                                                                                                                          |

Respostas:

- `200`: Página de negócios. (DealPage)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "Dk4Pq",
      "board_id": "Xa7Bq",
      "stage_id": "Ys2Wd",
      "lead_id": "Lq9Mv",
      "company_user_id": "Qw8Ek",
      "company_id": "Lm3Zp",
      "title": "Plano anual Maria Teste",
      "notes": null,
      "product_name": "Plano Premium",
      "product_value": 149900,
      "position": -65536,
      "status": "won",
      "finished_at": "2026-12-12T15:30:00.000000Z",
      "sold_at": "2026-12-12T15:30:00.000000Z",
      "stage": {
        "id": "Ys2Wd",
        "board_id": "Xa7Bq",
        "company_id": "Lm3Zp",
        "kind": "won",
        "name": "Ganho",
        "color": "#22c55e",
        "position": 9997,
        "created_at": "2026-03-10T14:20:00.000000Z",
        "updated_at": "2026-03-10T14:20:00.000000Z"
      },
      "lead": {
        "id": "Lq9Mv",
        "name": "Maria Teste",
        "phone": "+5511999990000",
        "tags": []
      },
      "created_at": "2026-12-10T10:00:00.000000Z",
      "updated_at": "2026-12-12T15:30:00.000000Z"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/Lm3Zp/deals?page=1",
    "last": "https://api.convergefy.com.br/api/companies/Lm3Zp/deals?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/Lm3Zp/deals",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "product_value_sum": 149900
  }
}
```

### POST /deals

**Cria um negócio**

Cria um negócio para um contato. Informe `stage_id` ou `board_id` (só com `board_id`, entra na primeira etapa comum do funil). O negócio entra no topo da etapa e, em Ganho, Perda ou Desqualificado, já nasce com o status da coluna.

Com `product_id`, nome e valor do produto são copiados e `product_name` e `product_value` enviados são ignorados. O criador é o membro do token, não pode ser informado nem alterado depois, e fica `null` em negócios criados por automação ou agente de IA.

Corpo (`application/json`):

| Campo           | Tipo            | Obrigatório | Descrição                                                                                                                                        |
| --------------- | --------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `lead_id`       | string          | sim         | Id do contato da empresa.                                                                                                                        |
| `stage_id`      | string \| null  | não         | Id da etapa. Obrigatório se `board_id` não for enviado; com os dois, `board_id` é ignorado.                                                      |
| `board_id`      | string \| null  | não         | Id do funil. Obrigatório se `stage_id` não for enviado.                                                                                          |
| `title`         | string          | sim         | máx. 255 caracteres                                                                                                                              |
| `notes`         | string \| null  | não         | máx. 65535 caracteres                                                                                                                            |
| `product_id`    | string \| null  | não         | Id de um produto da empresa. Sobrescreve `product_name` e `product_value`.                                                                       |
| `product_name`  | string \| null  | não         | máx. 255 caracteres                                                                                                                              |
| `product_value` | integer \| null | não         | Valor em centavos (ex. `149900` = R$ 1.499,00). Sem produto e sem valor, fica `0`. Acima de 2.147.483.647 o banco rejeita com erro 500.. mín.: 0 |

Exemplo:

```json
{
  "lead_id": "Lq9Mv",
  "board_id": "Xa7Bq",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900
}
```

Respostas:

- `201`: Negócio criado. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `201`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": 0,
  "status": "active",
  "finished_at": null,
  "sold_at": null,
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "company_user": {
    "id": "Us3Rb",
    "name": "Carlos Atendente",
    "email": "carlos@example.com",
    "photo": null,
    "display_name": "Carlos"
  },
  "created_at": "2026-12-16T12:30:00.000000Z",
  "updated_at": "2026-12-16T12:30:00.000000Z"
}
```

### GET /deals/{deal}

**Detalha um negócio**

Retorna o negócio com `stage`, `lead` (com `tags` e foto) e `company_user` (quando houver criador).

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Respostas:

- `200`: O negócio. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": null,
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": 0,
  "status": "active",
  "finished_at": null,
  "sold_at": null,
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "created_at": "2026-12-16T12:30:00.000000Z",
  "updated_at": "2026-12-16T12:30:00.000000Z"
}
```

### PUT /deals/{deal}

**Atualiza dados de um negócio**

Edita apenas dados do negócio; `PUT` e `PATCH` são equivalentes e basta enviar os campos que quer mudar. Para mudar de etapa use `POST /deals/{deal}/move`; para ganhar ou perder, `POST /deals/{deal}/finish`.

`status`, `stage_id`, `lead_id`, `position` e o criador não são editáveis aqui.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Corpo (`application/json`):

| Campo           | Tipo               | Obrigatório | Descrição                                                          |
| --------------- | ------------------ | ----------- | ------------------------------------------------------------------ |
| `title`         | string             | não         | Não pode ser vazio se enviado.. máx. 255 caracteres                |
| `notes`         | string \| null     | não         | `null` limpa as anotações.. máx. 65535 caracteres                  |
| `product_name`  | string \| null     | não         | máx. 255 caracteres                                                |
| `product_value` | integer \| null    | não         | Valor em centavos. `null` grava `0`.. mín.: 0                      |
| `sold_at`       | string (date-time) | não         | Data da venda. Só em negócio ganho (senão 422); não aceita `null`. |

Exemplo:

```json
{
  "title": "Plano anual Maria Teste (renovação)",
  "product_value": 139900
}
```

Respostas:

- `200`: Negócio atualizado. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": -65536,
  "status": "active",
  "finished_at": null,
  "sold_at": null,
  "lead_origin": "meta",
  "lead_origin_entry": "form",
  "unread_chat_id": "Ch5Tn",
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "company_user": {
    "id": "Us3Rb",
    "name": "Carlos Atendente",
    "email": "carlos@example.com",
    "photo": null,
    "display_name": "Carlos"
  },
  "created_at": "2026-12-10T10:00:00.000000Z",
  "updated_at": "2026-12-10T10:00:00.000000Z"
}
```

### PATCH /deals/{deal}

**Atualiza dados de um negócio (parcial)**

Idêntico a `PUT /deals/{deal}`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Corpo (`application/json`):

| Campo           | Tipo               | Obrigatório | Descrição                                                          |
| --------------- | ------------------ | ----------- | ------------------------------------------------------------------ |
| `title`         | string             | não         | Não pode ser vazio se enviado.. máx. 255 caracteres                |
| `notes`         | string \| null     | não         | `null` limpa as anotações.. máx. 65535 caracteres                  |
| `product_name`  | string \| null     | não         | máx. 255 caracteres                                                |
| `product_value` | integer \| null    | não         | Valor em centavos. `null` grava `0`.. mín.: 0                      |
| `sold_at`       | string (date-time) | não         | Data da venda. Só em negócio ganho (senão 422); não aceita `null`. |

Exemplo:

```json
{
  "title": "Plano anual Maria Teste (renovação)",
  "product_value": 139900
}
```

Respostas:

- `200`: Negócio atualizado. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": -65536,
  "status": "active",
  "finished_at": null,
  "sold_at": null,
  "lead_origin": "meta",
  "lead_origin_entry": "form",
  "unread_chat_id": "Ch5Tn",
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "company_user": {
    "id": "Us3Rb",
    "name": "Carlos Atendente",
    "email": "carlos@example.com",
    "photo": null,
    "display_name": "Carlos"
  },
  "created_at": "2026-12-10T10:00:00.000000Z",
  "updated_at": "2026-12-10T10:00:00.000000Z"
}
```

### DELETE /deals/{deal}

**Exclui um negócio**

Exclusão definitiva.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Respostas:

- `204`: Negócio excluído. Sem corpo.

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### POST /deals/{deal}/move

**Move um negócio de etapa ou de posição**

Move entre etapas, reordena dentro da mesma etapa ou muda de funil (`stage_id` pode ser de outro funil da empresa). Sem `after_deal_id` o negócio vai para o topo da etapa; com ele, fica logo abaixo desse negócio, que precisa estar na etapa de destino (senão 422, "After deal must belong to the target stage.").

Mover para Ganho, Perda ou Desqualificado define o status da coluna e grava `finished_at` (em Ganho, também `sold_at`). Mover para etapa comum mantém o status atual: um negócio ganho continua `won`, a menos que `reopen = true`, que o volta para `active` e limpa `finished_at` e `sold_at`. `reopen = true` com destino de desfecho é 422 ("Reabrir só funciona ao mover para uma etapa comum.").

`product_value` e `sold_at` só podem ser enviados ao mover para a coluna Ganho; senão 422.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Corpo (`application/json`):

| Campo           | Tipo                       | Obrigatório | Descrição                                                                                                                 |
| --------------- | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| `stage_id`      | string                     | sim         | Id da etapa de destino (pode ser a atual, para reordenar).                                                                |
| `after_deal_id` | string \| null             | não         | Id do negócio que ficará logo acima. `null` ou ausente = topo da etapa.                                                   |
| `product_value` | integer \| null            | não         | Valor da venda em centavos. Só ao mover para a coluna Ganho.. mín.: 0                                                     |
| `sold_at`       | string \| null (date-time) | não         | Data da venda. Só ao mover para a coluna Ganho. Se o negócio já estava ganho, não muda; sem ela, vale o momento do ganho. |
| `reopen`        | boolean                    | não         | Com destino em etapa comum, volta um negócio finalizado para `active`.. padrão: false                                     |

Exemplo:

```json
{
  "stage_id": "Ys2Wc",
  "after_deal_id": "Dk4Pr"
}
```

Respostas:

- `200`: Negócio movido. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wd",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": null,
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": -65536,
  "status": "won",
  "finished_at": "2026-12-16T12:00:00.000000Z",
  "sold_at": "2026-12-16T12:00:00.000000Z",
  "stage": {
    "id": "Ys2Wd",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "won",
    "name": "Ganho",
    "color": "#22c55e",
    "position": 9997,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "created_at": "2026-12-10T10:00:00.000000Z",
  "updated_at": "2026-12-16T12:00:00.000000Z"
}
```

### POST /deals/{deal}/finish

**Finaliza um negócio como ganho, perda ou desqualificado**

Finaliza um negócio aberto (`active`), levando-o ao topo da coluna de desfecho do funil dele (criada se faltar). Negócio já finalizado é 422 com "Cannot finish a finished deal."; para mudar o desfecho, use `POST /deals/{deal}/move`.

`product_value` e `sold_at` só são aceitos com `status = won` (com os outros desfechos, 422). Sem `product_value`, o valor atual permanece; sem `sold_at`, vale o momento do ganho.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Corpo (`application/json`):

| Campo           | Tipo                       | Obrigatório | Descrição                                                                                                           |
| --------------- | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------- |
| `status`        | DealFinishedStatus         | sim         | Desfecho: `won` (Ganho), `lost` (Perda) ou `disqualified` (Desqualificado).. valores: "won", "lost", "disqualified" |
| `product_value` | integer \| null            | não         | Valor da venda em centavos. Só com `status = won`.. mín.: 0                                                         |
| `sold_at`       | string \| null (date-time) | não         | Data da venda, com fuso. Só com `status = won`.                                                                     |

Exemplo:

```json
{
  "status": "won",
  "product_value": 149900,
  "sold_at": "2026-12-16T09:00:00-03:00"
}
```

Respostas:

- `200`: Negócio finalizado. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Corpo inválido ou negócio já finalizado ("Cannot finish a finished deal."). (BusinessRuleError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": -65536,
  "status": "won",
  "finished_at": "2026-12-16T18:00:00.000000Z",
  "sold_at": "2026-12-16T18:00:00.000000Z",
  "lead_origin": "meta",
  "lead_origin_entry": "form",
  "unread_chat_id": "Ch5Tn",
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "company_user": {
    "id": "Us3Rb",
    "name": "Carlos Atendente",
    "email": "carlos@example.com",
    "photo": null,
    "display_name": "Carlos"
  },
  "created_at": "2026-12-10T10:00:00.000000Z",
  "updated_at": "2026-12-10T10:00:00.000000Z"
}
```

### POST /deals/{deal}/reopen

**Reabre um negócio finalizado**

Reabre um negócio finalizado: volta o status para `active` e limpa `finished_at` e `sold_at`, sem mudar de etapa. Sem corpo.

Só funciona se o negócio já estiver numa etapa comum. Se ainda estiver na coluna Ganho, Perda ou Desqualificado, use `POST /deals/{deal}/move` com `reopen = true` e uma etapa comum como destino.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição      |
| --------- | ---- | ------ | ----------- | -------------- |
| `deal`    | path | string | sim         | Id do negócio. |

Respostas:

- `200`: Negócio reaberto. (Deal)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

- `422`: Negócio não finalizado ("Só um negócio finalizado pode ser reaberto.") ou ainda numa coluna de desfecho ("Tire o negócio da coluna Ganho, Perda ou Desqualificado antes de reabri-lo."). (BusinessRuleError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "Dk4Pq",
  "board_id": "Xa7Bq",
  "stage_id": "Ys2Wc",
  "lead_id": "Lq9Mv",
  "company_user_id": "Qw8Ek",
  "company_id": "Lm3Zp",
  "title": "Plano anual Maria Teste",
  "notes": "Pediu desconto para pagamento à vista.",
  "product_name": "Plano Premium",
  "product_value": 149900,
  "position": -65536,
  "status": "active",
  "finished_at": null,
  "sold_at": null,
  "lead_origin": "meta",
  "lead_origin_entry": "form",
  "unread_chat_id": "Ch5Tn",
  "stage": {
    "id": "Ys2Wc",
    "board_id": "Xa7Bq",
    "company_id": "Lm3Zp",
    "kind": "open",
    "name": "Novo",
    "color": "#cccccc",
    "position": 0,
    "created_at": "2026-03-10T14:20:00.000000Z",
    "updated_at": "2026-03-10T14:20:00.000000Z"
  },
  "lead": {
    "id": "Lq9Mv",
    "name": "Maria Teste",
    "phone": "+5511999990000",
    "tags": []
  },
  "company_user": {
    "id": "Us3Rb",
    "name": "Carlos Atendente",
    "email": "carlos@example.com",
    "photo": null,
    "display_name": "Carlos"
  },
  "created_at": "2026-12-10T10:00:00.000000Z",
  "updated_at": "2026-12-10T10:00:00.000000Z"
}
```

## Modelos

### Tag

Tag da empresa, aplicada a contatos.

| Campo        | Tipo               | Obrigatório | Descrição                                                                |
| ------------ | ------------------ | ----------- | ------------------------------------------------------------------------ |
| `id`         | string             | sim         | Id da tag.                                                               |
| `company_id` | string             | não         |                                                                          |
| `name`       | string             | sim         | Nome, único por empresa.                                                 |
| `color`      | string \| null     | não         | Cor `#rrggbb` em minúsculas. Padrão `#dddddd`.. formato: ^#\[a-f0-9]{6}$ |
| `created_at` | string (date-time) | não         |                                                                          |
| `updated_at` | string (date-time) | não         |                                                                          |

### TagInput

| Campo   | Tipo   | Obrigatório | Descrição                                                                                                                    |
| ------- | ------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `name`  | string | sim         | Nome da tag.. máx. 255 caracteres                                                                                            |
| `color` | string | não         | `#` mais 6 dígitos hexadecimais. Opcional (ausente grava `#dddddd`). Não envie `null` nem `""`.. formato: ^#\[a-fA-F0-9]{6}$ |

### TagUpdateInput

Só as chaves enviadas são alteradas.

| Campo   | Tipo   | Obrigatório | Descrição                                                                                |
| ------- | ------ | ----------- | ---------------------------------------------------------------------------------------- |
| `name`  | string | não         | Se enviado, não pode ser vazio.. máx. 255 caracteres                                     |
| `color` | string | não         | `#` mais 6 dígitos hexadecimais. Não envie `null` nem `""`.. formato: ^#\[a-fA-F0-9]{6}$ |

### Lead

Contato (identidade no CRM). Não traz dados de atendimento (esses ficam em `Chat`). `id` e `company_id` são ids e só aparecem quando existem.

| Campo                | Tipo                          | Obrigatório | Descrição                                                                                                                            |
| -------------------- | ----------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                 | string                        | não         | Id do contato.                                                                                                                       |
| `company_id`         | string                        | não         | Id da empresa.                                                                                                                       |
| `phone`              | string \| null                | não         | Telefone em E.164 com `+` (ex.`+5511999990000`). Pode ser `null` em contato só do Instagram.                                         |
| `name`               | string \| null                | não         |                                                                                                                                      |
| `photo`              | string \| null                | não         | URL assinada da foto mais recente (WhatsApp ou Instagram), somente leitura. `null` se não houver.                                    |
| `email`              | string \| null                | não         |                                                                                                                                      |
| `document`           | string \| null                | não         | CPF ou CNPJ, em geral sem pontuação.                                                                                                 |
| `external_id`        | string \| null                | não         | Identificador do contato em outro sistema, definido pelo cliente.                                                                    |
| `address`            | string \| null                | não         |                                                                                                                                      |
| `waba_username`      | string \| null                | não         | Nome de usuário do WhatsApp Business (preenchido pelo sistema, não editável pela API).                                               |
| `instagram_username` | string \| null                | não         | @ do Instagram, sem o `@` e em minúsculas.                                                                                           |
| `tags`               | array de Tag                  | não         |                                                                                                                                      |
| `custom_fields`      | array de LeadCustomFieldValue | não         | Valores dos campos personalizados que o contato tem preenchidos, ordenados pela posição da definição. Campos sem valor não aparecem. |
| `settings`           | LeadSettings                  | não         | Configurações do contato. Hoje existe só uma chave.                                                                                  |
| `primary_clerk_id`   | string \| null                | não         | Id do membro (`CompanyUser`) definido como atendente principal. `null` se não houver. Sempre presente.                               |
| `primary_clerk`      | LeadPrimaryClerk \| null      | não         | Resumo do atendente principal. `null` sem atendente principal.                                                                       |
| `ad_attribution`     | LeadAdAttribution \| null     | não         | Origem do anúncio (última atribuição), somente leitura. Só vem em `GET /leads/{lead}`. `null` quando o contato não tem atribuição.   |
| `deal_totals`        | LeadDealTotals                | não         | Só vem na listagem com `include_deal_totals=1`. Uma entrada por situação de negócio.                                                 |
| `created_at`         | string (date-time)            | não         |                                                                                                                                      |
| `updated_at`         | string (date-time)            | não         |                                                                                                                                      |

### LeadSettings

Configurações do contato. Hoje existe só uma chave.

| Campo              | Tipo    | Obrigatório | Descrição                                                                                                                                                     |
| ------------------ | ------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `discard_messages` | boolean | não         | Quando verdadeiro, as mensagens RECEBIDAS deste contato (qualquer conexão e tipo) não são armazenadas. Padrão `false`. Alterar exige `leads.manage_settings`. |

### LeadCustomFieldValue

| Campo   | Tipo                                                 | Obrigatório | Descrição                                                                                                                                                                       |
| ------- | ---------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`    | string \| null                                       | não         | Id da definição do campo.                                                                                                                                                       |
| `slug`  | string                                               | não         |                                                                                                                                                                                 |
| `label` | string                                               | não         | Nome (`name`) da definição.                                                                                                                                                     |
| `type`  | string                                               | não         | valores: "text", "number", "date", "select\_single"                                                                                                                             |
| `value` | string \| number \| boolean \| array de item \| null | não         | Valor gravado. `text` string; `number` número (ou texto numérico como foi enviado); `date` string ISO-8601; `select_single` um item de `options`. Pode ser `null` se foi limpo. |

### LeadPrimaryClerk

| Campo          | Tipo           | Obrigatório | Descrição                     |
| -------------- | -------------- | ----------- | ----------------------------- |
| `id`           | string         | não         | Id do membro (`CompanyUser`). |
| `name`         | string         | não         | Nome do usuário.              |
| `display_name` | string \| null | não         | Nome de exibição na empresa.  |
| `photo`        | string \| null | não         | URL da foto do usuário.       |

### LeadDealTotals

Só vem na listagem com `include_deal_totals=1`. Uma entrada por situação de negócio.

| Campo          | Tipo          | Obrigatório | Descrição |
| -------------- | ------------- | ----------- | --------- |
| `active`       | LeadDealTotal | sim         |           |
| `won`          | LeadDealTotal | sim         |           |
| `lost`         | LeadDealTotal | sim         |           |
| `disqualified` | LeadDealTotal | sim         |           |

### LeadDealTotal

| Campo   | Tipo    | Obrigatório | Descrição                                                 |
| ------- | ------- | ----------- | --------------------------------------------------------- |
| `count` | integer | não         | Quantidade de negócios na situação.                       |
| `value` | integer | não         | Soma do valor dos negócios, em centavos. 0 se não houver. |

### LeadAdAttribution

Origem do contato pela última atribuição (somente leitura). Para `platform` `meta` ou `google`, existe também um objeto com o nome da plataforma (`meta` ou `google`) com o detalhe do clique/anúncio, que não é detalhado aqui. `other` (só UTM) não tem esse objeto.

| Campo          | Tipo                       | Obrigatório | Descrição                                                                                                       |
| -------------- | -------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| `platform`     | string                     | não         | valores: "meta", "google", "other"                                                                              |
| `channel`      | string \| null             | não         | valores: "whatsapp\_message", "instagram\_message", "magic\_link", "meta\_lead\_form", "signup", "manual", null |
| `clicked_at`   | string \| null (date-time) | não         |                                                                                                                 |
| `utm_source`   | string \| null             | não         |                                                                                                                 |
| `utm_medium`   | string \| null             | não         |                                                                                                                 |
| `utm_campaign` | string \| null             | não         |                                                                                                                 |
| `utm_content`  | string \| null             | não         |                                                                                                                 |
| `utm_term`     | string \| null             | não         |                                                                                                                 |
| `meta`         | object \| null             | não         |                                                                                                                 |
| `google`       | object \| null             | não         |                                                                                                                 |

### LeadCreateRequest

Corpo de `POST /leads`. Informe `phone` ou `instagram_username`. Chaves não listadas (inclusive `settings`) são ignoradas.

| Campo                | Tipo                    | Obrigatório | Descrição                                                                                                                                                                                                                            |
| -------------------- | ----------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `phone`              | string \| null          | não         | Telefone com código do país, com ou sem pontuação. Obrigatório se `instagram_username` não vier.                                                                                                                                     |
| `instagram_username` | string \| null          | não         | @ do Instagram, com ou sem `@` (1 a 30 caracteres entre letras, números, `.` e `_`). Obrigatório se `phone` não vier.. máx. 31 caracteres. formato: ^@?\[A-Za-z0-9.\_]{1,30}$                                                        |
| `name`               | string \| null          | não         | máx. 255 caracteres                                                                                                                                                                                                                  |
| `email`              | string \| null (email)  | não         | máx. 255 caracteres                                                                                                                                                                                                                  |
| `document`           | string \| null          | não         | CPF ou CNPJ, guardado sem pontuação. Um CPF/CNPJ inválido não é rejeitado: os dígitos verificadores são trocados pelos corretos.. máx. 255 caracteres                                                                                |
| `external_id`        | string \| null          | não         | Sem limite de tamanho definido na validação.                                                                                                                                                                                         |
| `address`            | string \| null          | não         | máx. 500 caracteres                                                                                                                                                                                                                  |
| `tag_ids`            | array de string \| null | não         | Ids de tags da empresa. Id inválido ou de outra empresa dá 422. Substitui as tags.                                                                                                                                                   |
| `primary_clerk_id`   | string \| null          | não         | Id de um membro da empresa.                                                                                                                                                                                                          |
| `custom_fields`      | LeadCustomFieldsInput   | não         | Objeto com o id da definição de campo como chave e o valor conforme o tipo. Chave que não é de uma definição da empresa dá 422 (`custom_fields.<id>`: `Custom field não existe ou pertence a outra company.`). `null` limpa o campo. |

### LeadUpdateRequest

Corpo de `PUT`/`PATCH /leads/{lead}`. Todas as chaves são opcionais.

| Campo                       | Tipo                    | Obrigatório | Descrição                                                                                                                                 |
| --------------------------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `phone`                     | string \| null          | não         | Novo telefone. `null` é ignorado.                                                                                                         |
| `instagram_username`        | string \| null          | não         | máx. 31 caracteres. formato: ^@?\[A-Za-z0-9.\_]{1,30}$                                                                                    |
| `name`                      | string \| null          | não         | máx. 255 caracteres                                                                                                                       |
| `email`                     | string \| null (email)  | não         | máx. 255 caracteres                                                                                                                       |
| `document`                  | string \| null          | não         | máx. 255 caracteres                                                                                                                       |
| `external_id`               | string \| null          | não         |                                                                                                                                           |
| `address`                   | string \| null          | não         | máx. 500 caracteres                                                                                                                       |
| `tag_ids`                   | array de string \| null | não         | Substitui as tags. `[]` ou `null` remove todas.                                                                                           |
| `primary_clerk_id`          | string \| null          | não         | Id do membro. `null` remove.                                                                                                              |
| `custom_fields`             | LeadCustomFieldsInput   | não         | Substitui todos os valores: envie todos os que devem permanecer. As chaves são os ids de `GET /lead-custom-fields`. `null` limpa o campo. |
| `settings`                  | object \| null          | não         | Exige também o perfil Contatos: Administrar.                                                                                              |
| `settings.discard_messages` | boolean \| null         | não         | `null` remove a chave (volta ao padrão `false`).                                                                                          |

### LeadCustomFieldsInput

Objeto cujas chaves são os ids (ids) das definições de campo e os valores seguem o tipo da definição. Chave que não é de uma definição da empresa dá 422 (`custom_fields.<id>`: `Custom field não existe ou pertence a outra company.`). Valor `null` limpa o campo. Mensagens de tipo: `Valor deve ser string para type=text.`, `Valor deve ser numérico para type=number.`, `Valor deve ser uma data ISO-8601 (ex.: 2026-12-31) para type=date.`, `Valor deve estar entre as options da definition.`

### LeadBulkDeleteRequest

Informe `lead_ids` OU filtros (nunca os dois). Sem nenhum dos dois, a seleção é todos os contatos da empresa.

| Campo              | Tipo                    | Obrigatório | Descrição                                                            |
| ------------------ | ----------------------- | ----------- | -------------------------------------------------------------------- |
| `expected_count`   | integer                 | sim         | Quantidade que o usuário viu e confirmou.. mín.: 1                   |
| `lead_ids`         | array de string         | não         | Ids dos contatos, distintos.. mín. 1 itens. máx. 500 itens           |
| `search`           | string \| null          | não         | máx. 255 caracteres                                                  |
| `tag_ids`          | array de string \| null | não         |                                                                      |
| `status`           | string \| null          | não         | valores: "waiting", "in\_progress", "finished", null                 |
| `team_id`          | string \| null          | não         |                                                                      |
| `primary_clerk_id` | string \| null          | não         | Id do membro ou `_empty` (contatos sem atendente principal).         |
| `created_from`     | string \| null          | não         | Formato `AAAA-MM-DDTHH:MM:SSZ`.                                      |
| `created_to`       | string \| null          | não         | Formato `AAAA-MM-DDTHH:MM:SSZ`, igual ou posterior a `created_from`. |
| `origin`           | string \| null          | não         | valores: "meta", "google", "other", "untracked", null                |

### LeadPage

| Campo   | Tipo          | Obrigatório | Descrição |
| ------- | ------------- | ----------- | --------- |
| `data`  | array de Lead | sim         |           |
| `links` | LeadPageLinks | sim         |           |
| `meta`  | LeadPageMeta  | sim         |           |

### LeadPageLinks

| Campo   | Tipo           | Obrigatório | Descrição |
| ------- | -------------- | ----------- | --------- |
| `first` | string \| null | não         |           |
| `last`  | string \| null | não         |           |
| `prev`  | string \| null | não         |           |
| `next`  | string \| null | não         |           |

### LeadPageMeta

| Campo            | Tipo            | Obrigatório | Descrição |
| ---------------- | --------------- | ----------- | --------- |
| `current_page`   | integer         | não         |           |
| `from`           | integer \| null | não         |           |
| `last_page`      | integer         | não         |           |
| `links`          | array de object | não         |           |
| `links[].url`    | string \| null  | não         |           |
| `links[].label`  | string          | não         |           |
| `links[].page`   | integer \| null | não         |           |
| `links[].active` | boolean         | não         |           |
| `path`           | string          | não         |           |
| `per_page`       | integer         | não         |           |
| `to`             | integer \| null | não         |           |
| `total`          | integer         | não         |           |

### LeadCustomField

Definição de campo personalizado de contato.

| Campo        | Tipo                    | Obrigatório | Descrição                                           |
| ------------ | ----------------------- | ----------- | --------------------------------------------------- |
| `id`         | string                  | não         | Id da definição.                                    |
| `company_id` | string                  | não         |                                                     |
| `name`       | string                  | não         |                                                     |
| `slug`       | string                  | não         |                                                     |
| `type`       | string                  | não         | valores: "text", "number", "date", "select\_single" |
| `options`    | array de string \| null | não         | Opções do `select_single`; `null` nos outros tipos. |
| `created_at` | string (date-time)      | não         |                                                     |
| `updated_at` | string (date-time)      | não         |                                                     |

### LeadCustomFieldCreateRequest

| Campo      | Tipo                    | Obrigatório | Descrição                                                                                                                           |
| ---------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`     | string                  | sim         | máx. 255 caracteres                                                                                                                 |
| `slug`     | string                  | não         | Opcional; gerado de `name` se omitido. Único na empresa; só `a-z`, `0-9`, `_` e `-`.. máx. 255 caracteres. formato: ^\[a-z0-9\_-]+$ |
| `type`     | string                  | sim         | valores: "text", "number", "date", "select\_single"                                                                                 |
| `options`  | array de string \| null | não         | Obrigatório (mínimo 1 item) para `select_single`; proibido nos demais tipos.                                                        |
| `position` | integer \| null         | não         | Se omitido, o campo fica na posição 0.. mín.: 0                                                                                     |

### LeadCustomFieldUpdateRequest

Todas as chaves opcionais. `type` não é editável.

| Campo      | Tipo                    | Obrigatório | Descrição                                                                                       |
| ---------- | ----------------------- | ----------- | ----------------------------------------------------------------------------------------------- |
| `name`     | string                  | não         | máx. 255 caracteres                                                                             |
| `slug`     | string                  | não         | máx. 255 caracteres. formato: ^\[a-z0-9\_-]+$                                                   |
| `options`  | array de string \| null | não         | Obrigatório com ao menos 1 item se o campo é `select_single`; vazio ou `null` nos outros tipos. |
| `position` | integer                 | não         | mín.: 0                                                                                         |

### LeadCustomFieldMoveRequest

| Campo      | Tipo           | Obrigatório | Descrição                                                              |
| ---------- | -------------- | ----------- | ---------------------------------------------------------------------- |
| `after_id` | string \| null | não         | Id do campo que ficará logo acima. `null` ou omitido move para o topo. |

### StageKind

Tipo da etapa. `open` é a etapa comum (criada, renomeada e ordenada pelo usuário). `won` (nome "Ganho"), `lost` ("Perda") e `disqualified` ("Desqualificado") são as colunas de desfecho: existem em todo funil, são fixas (não renomeiam, não excluem, não reordenam), ficam sempre no fim e o negócio dentro delas tem o status correspondente.

Valores: `open`, `won`, `lost`, `disqualified`

### DealStatus

Status do negócio: `active` (aberto), `won` (Ganho), `lost` (Perda), `disqualified` (Desqualificado). Negócio em coluna de desfecho tem o status da coluna; em etapa comum costuma ser `active`, mas pode ser finalizado se foi movido para fora de um desfecho sem `reopen`.

Valores: `active`, `won`, `lost`, `disqualified`

### DealFinishedStatus

Desfecho aceito para finalizar um negócio.

Valores: `won`, `lost`, `disqualified`

### Stage

Etapa (coluna) de um funil.

| Campo                      | Tipo               | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------- | ------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                       | string             | não         | Id.                                                                                                                                                                                                                                                                                                                                                                                                |
| `board_id`                 | string             | não         | Id do funil.                                                                                                                                                                                                                                                                                                                                                                                       |
| `company_id`               | string             | não         |                                                                                                                                                                                                                                                                                                                                                                                                    |
| `kind`                     | StageKind          | não         | Tipo da etapa. `open` é a etapa comum (criada, renomeada e ordenada pelo usuário). `won` (nome "Ganho"), `lost` ("Perda") e `disqualified` ("Desqualificado") são as colunas de desfecho: existem em todo funil, são fixas (não renomeiam, não excluem, não reordenam), ficam sempre no fim e o negócio dentro delas tem o status correspondente. . valores: "open", "won", "lost", "disqualified" |
| `name`                     | string             | não         | Nome. Nas colunas de desfecho: "Ganho", "Perda", "Desqualificado".                                                                                                                                                                                                                                                                                                                                 |
| `color`                    | string             | não         | Cor hexadecimal `#rrggbb`. Padrão das comuns `#cccccc`; Ganho `#22c55e`, Perda `#ef4444`, Desqualificado `#6b7280`.                                                                                                                                                                                                                                                                                |
| `position`                 | integer            | não         | Ordem da coluna. Etapas comuns têm valores baixos (0, 10, 20 ao criar; renumeradas 0, 1, 2 ao reordenar). Ganho = 9997, Perda = 9998, Desqualificado = 9999. Menor vem primeiro.                                                                                                                                                                                                                   |
| `conversion_events`        | object \| null     | não         | Só aparece quando o endpoint carrega a regra de conversão (`GET /boards/{board}` e `GET /boards` com `with_stages=true`). Nomes dos eventos de conversão que a coluna envia a plataformas de anúncio; `null` quando a coluna não envia nenhum.                                                                                                                                                     |
| `conversion_events.meta`   | array de string    | não         | Nomes de eventos enviados à Meta.                                                                                                                                                                                                                                                                                                                                                                  |
| `conversion_events.google` | array de string    | não         | Nomes das ações de conversão do Google (ou o id da ação, quando sem nome).                                                                                                                                                                                                                                                                                                                         |
| `created_at`               | string (date-time) | não         |                                                                                                                                                                                                                                                                                                                                                                                                    |
| `updated_at`               | string (date-time) | não         |                                                                                                                                                                                                                                                                                                                                                                                                    |

### Board

Funil de vendas. Os campos opcionais dependem do endpoint (veja cada operação).

| Campo                    | Tipo               | Obrigatório | Descrição                                                                                                                                                            |
| ------------------------ | ------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                     | string             | não         | Id.                                                                                                                                                                  |
| `company_id`             | string             | não         |                                                                                                                                                                      |
| `name`                   | string             | não         |                                                                                                                                                                      |
| `has_member_restriction` | boolean            | não         | Quando `true`, o funil só é listado (com `apply_member_restriction=true`) para os membros de `member_ids` e para os administradores.                                 |
| `member_ids`             | array de string    | não         | Ids dos membros (`CompanyUser`) liberados. Presente em `GET /boards/{board}`, `POST /boards` e `PUT/PATCH /boards/{board}`; ausente em `GET /boards`.                |
| `deals_count`            | integer            | não         | Total de negócios do funil, em todas as etapas e status. Presente em `GET /boards` e `GET /boards/{board}`.                                                          |
| `stages_count`           | integer            | não         | Número de etapas COMUNS (exclui Ganho, Perda e Desqualificado). Presente em `GET /boards` e `GET /boards/{board}`.                                                   |
| `stages`                 | array de Stage     | não         | Etapas comuns na ordem de `position`, seguidas de Ganho, Perda e Desqualificado. Presente em `GET /boards/{board}`, `POST /boards` e `GET /boards?with_stages=true`. |
| `created_at`             | string (date-time) | não         |                                                                                                                                                                      |
| `updated_at`             | string (date-time) | não         |                                                                                                                                                                      |

### BoardUpdateRequest

Todos os campos são opcionais.

| Campo                    | Tipo            | Obrigatório | Descrição                                            |
| ------------------------ | --------------- | ----------- | ---------------------------------------------------- |
| `name`                   | string          | não         | Não pode ser vazio se enviado.. máx. 255 caracteres  |
| `has_member_restriction` | boolean         | não         |                                                      |
| `member_ids`             | array de string | não         | Substitui a lista inteira de membros. Sem repetição. |

### StageUpdateRequest

Todos os campos são opcionais. `position` não é aceito (ignorado).

| Campo   | Tipo           | Obrigatório | Descrição                                                 |
| ------- | -------------- | ----------- | --------------------------------------------------------- |
| `name`  | string         | não         | Não pode ser vazio se enviado.. máx. 255 caracteres       |
| `color` | string \| null | não         | `null` volta para `#cccccc`.. formato: ^#\[a-fA-F0-9]{6}$ |

### DealUpdateRequest

Todos os campos são opcionais.

| Campo           | Tipo               | Obrigatório | Descrição                                                          |
| --------------- | ------------------ | ----------- | ------------------------------------------------------------------ |
| `title`         | string             | não         | Não pode ser vazio se enviado.. máx. 255 caracteres                |
| `notes`         | string \| null     | não         | `null` limpa as anotações.. máx. 65535 caracteres                  |
| `product_name`  | string \| null     | não         | máx. 255 caracteres                                                |
| `product_value` | integer \| null    | não         | Valor em centavos. `null` grava `0`.. mín.: 0                      |
| `sold_at`       | string (date-time) | não         | Data da venda. Só em negócio ganho (senão 422); não aceita `null`. |

### DealCreator

Membro que criou o negócio: dados da conta da pessoa mais o `display_name` na empresa. O `id` é o id do usuário, diferente de `Deal.company_user_id` (o membro). Use `Deal.company_user_id` para filtrar e para ligar com a lista de atendentes.

| Campo               | Tipo                       | Obrigatório | Descrição                                                                               |
| ------------------- | -------------------------- | ----------- | --------------------------------------------------------------------------------------- |
| `id`                | string                     | não         | Id do usuário.                                                                          |
| `name`              | string                     | não         |                                                                                         |
| `email`             | string (email)             | não         |                                                                                         |
| `phone_number`      | string \| null             | não         |                                                                                         |
| `photo`             | string \| null             | não         | URL assinada da foto.                                                                   |
| `email_verified_at` | string \| null (date-time) | não         |                                                                                         |
| `created_at`        | string (date-time)         | não         |                                                                                         |
| `updated_at`        | string (date-time)         | não         |                                                                                         |
| `display_name`      | string \| null             | não         | Nome de exibição do membro na empresa, o que a tela mostra. Quando `null`, vale `name`. |

### Deal

Negócio (oportunidade) de um contato num funil.

| Campo               | Tipo                       | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                        |
| ------------------- | -------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                | string                     | não         | Id.                                                                                                                                                                                                                                                                                                                              |
| `company_id`        | string                     | não         |                                                                                                                                                                                                                                                                                                                                  |
| `board_id`          | string                     | não         | Id do funil atual.                                                                                                                                                                                                                                                                                                               |
| `stage_id`          | string                     | não         | Id da etapa atual.                                                                                                                                                                                                                                                                                                               |
| `lead_id`           | string                     | não         | Id do contato (`Lead`).                                                                                                                                                                                                                                                                                                          |
| `company_user_id`   | string                     | não         | Id do MEMBRO que criou o negócio (não é um "responsável" editável). Ausente (chave omitida) quando o negócio foi criado por automação ou agente de IA.                                                                                                                                                                           |
| `title`             | string                     | não         |                                                                                                                                                                                                                                                                                                                                  |
| `notes`             | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                  |
| `product_name`      | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                  |
| `product_value`     | integer                    | não         | Valor do negócio em CENTAVOS (inteiro, `149900` = R$ 1.499,00). Padrão `0`. Não há campo de moeda.                                                                                                                                                                                                                               |
| `position`          | integer (int64)            | não         | Ordem dentro da etapa; menor = mais perto do topo. Pode ser negativo. O servidor administra o valor (veja `POST /deals/{deal}/move`).                                                                                                                                                                                            |
| `status`            | DealStatus                 | não         | Status do negócio: `active` (aberto), `won` (Ganho), `lost` (Perda), `disqualified` (Desqualificado). Negócio em coluna de desfecho tem o status da coluna; em etapa comum costuma ser `active`, mas pode ser finalizado se foi movido para fora de um desfecho sem `reopen`. . valores: "active", "won", "lost", "disqualified" |
| `finished_at`       | string \| null (date-time) | não         | Momento em que entrou num desfecho (ganho, perda, desqualificado). `null` em negócio aberto.                                                                                                                                                                                                                                     |
| `sold_at`           | string \| null (date-time) | não         | Data da venda. Só negócios ganhos; `null` nos demais.                                                                                                                                                                                                                                                                            |
| `stage`             | Stage                      | não         | Etapa (coluna) de um funil.                                                                                                                                                                                                                                                                                                      |
| `lead`              | Lead                       | não         | Contato (identidade no CRM). Não traz dados de atendimento (esses ficam em `Chat`). `id` e `company_id` são ids e só aparecem quando existem.                                                                                                                                                                                    |
| `lead_origin`       | string \| null             | não         | Plataforma da última atribuição de anúncio do contato. Só em `GET /boards/{board}/stages/{stage}/deals`.. valores: "meta", "google", "other", null                                                                                                                                                                               |
| `lead_origin_entry` | string \| null             | não         | `form` quando o contato chegou por formulário de anúncio; `null` caso contrário. Só em `GET /boards/{board}/stages/{stage}/deals`.. valores: "form", null                                                                                                                                                                        |
| `unread_chat_id`    | string \| null             | não         | Id da conversa com mensagem não lida mais recente do contato entre as que o usuário do token pode ver. Só em `GET /boards/{board}/stages/{stage}/deals`.                                                                                                                                                                         |
| `company_user`      | DealCreator                | não         | Membro que criou o negócio: dados da conta da pessoa mais o `display_name` na empresa. O `id` é o id do usuário, diferente de `Deal.company_user_id` (o membro). Use `Deal.company_user_id` para filtrar e para ligar com a lista de atendentes.                                                                                 |
| `created_at`        | string (date-time)         | não         |                                                                                                                                                                                                                                                                                                                                  |
| `updated_at`        | string (date-time)         | não         |                                                                                                                                                                                                                                                                                                                                  |

### DealStatusCounts

Contagens de negócios por status e soma de valores (centavos).

| Campo                 | Tipo    | Obrigatório | Descrição                                      |
| --------------------- | ------- | ----------- | ---------------------------------------------- |
| `all`                 | integer | não         |                                                |
| `active`              | integer | não         |                                                |
| `won`                 | integer | não         |                                                |
| `lost`                | integer | não         |                                                |
| `disqualified`        | integer | não         |                                                |
| `values`              | object  | não         | Soma de `product_value` (centavos) por status. |
| `values.all`          | integer | não         |                                                |
| `values.active`       | integer | não         |                                                |
| `values.won`          | integer | não         |                                                |
| `values.lost`         | integer | não         |                                                |
| `values.disqualified` | integer | não         |                                                |

### DealBulkSelection

Seleção dos negócios de uma ação em massa. Envie EXATAMENTE UM entre `stage_id` e `deal_ids`. Com `stage_id`, os filtros opcionais restringem a seleção. Com `deal_ids`, os filtros são ignorados.

| Campo              | Tipo                       | Obrigatório | Descrição                                                                                                                                               |
| ------------------ | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `deal_ids`         | array de string            | não         | Ids de negócios do funil da URL.. mín. 1 itens. máx. 500 itens                                                                                          |
| `stage_id`         | string                     | não         | Id de uma etapa do funil da URL.                                                                                                                        |
| `lead_id`          | string \| null             | não         |                                                                                                                                                         |
| `company_user_ids` | array de string            | não         | Ids de membros criadores; `_empty` inclui negócios sem criador.                                                                                         |
| `search`           | string \| null             | não         | máx. 255 caracteres                                                                                                                                     |
| `tag_ids`          | array de string            | não         |                                                                                                                                                         |
| `origin`           | string \| null             | não         | valores: "meta", "google", "other", "untracked", null                                                                                                   |
| `date_field`       | string \| null             | não         | valores: "created", "finished", "sold", null                                                                                                            |
| `from`             | string \| null (date-time) | não         |                                                                                                                                                         |
| `to`               | string \| null (date-time) | não         |                                                                                                                                                         |
| `status`           | DealStatus                 | não         | Status do negócio: `active` (aberto), `won` (Ganho), `lost` (Perda), `disqualified` (Desqualificado).. valores: "active", "won", "lost", "disqualified" |

### DeletedCount

| Campo     | Tipo    | Obrigatório | Descrição                         |
| --------- | ------- | ----------- | --------------------------------- |
| `deleted` | integer | não         | Quantidade de negócios excluídos. |

### BulkMatched

| Campo     | Tipo    | Obrigatório | Descrição                                             |
| --------- | ------- | ----------- | ----------------------------------------------------- |
| `matched` | integer | não         | Quantidade de negócios que serão processados em fila. |

### BusinessRuleError

Erro 422 de regra de negócio. As mensagens saem no idioma da aplicação (pt-BR quando há tradução, inglês quando não há).

| Campo     | Tipo   | Obrigatório | Descrição |
| --------- | ------ | ----------- | --------- |
| `message` | string | não         |           |
| `errors`  | object | não         |           |

### FunnelPageLinks

| Campo   | Tipo           | Obrigatório | Descrição |
| ------- | -------------- | ----------- | --------- |
| `first` | string \| null | não         |           |
| `last`  | string \| null | não         |           |
| `prev`  | string \| null | não         |           |
| `next`  | string \| null | não         |           |

### FunnelPageMeta

| Campo          | Tipo            | Obrigatório | Descrição |
| -------------- | --------------- | ----------- | --------- |
| `current_page` | integer         | não         |           |
| `from`         | integer \| null | não         |           |
| `last_page`    | integer         | não         |           |
| `path`         | string          | não         |           |
| `per_page`     | integer         | não         |           |
| `to`           | integer \| null | não         |           |
| `total`        | integer         | não         |           |
| `links`        | array de object | não         |           |

### BoardPage

| Campo   | Tipo            | Obrigatório | Descrição |
| ------- | --------------- | ----------- | --------- |
| `data`  | array de Board  | não         |           |
| `links` | FunnelPageLinks | não         |           |
| `meta`  | FunnelPageMeta  | não         |           |

### DealPage

| Campo                    | Tipo                    | Obrigatório | Descrição                                                                                           |
| ------------------------ | ----------------------- | ----------- | --------------------------------------------------------------------------------------------------- |
| `data`                   | array de Deal           | não         |                                                                                                     |
| `links`                  | FunnelPageLinks         | não         |                                                                                                     |
| `meta`                   | FunnelPageMeta & object | não         |                                                                                                     |
| `meta.current_page`      | integer                 | não         |                                                                                                     |
| `meta.from`              | integer \| null         | não         |                                                                                                     |
| `meta.last_page`         | integer                 | não         |                                                                                                     |
| `meta.path`              | string                  | não         |                                                                                                     |
| `meta.per_page`          | integer                 | não         |                                                                                                     |
| `meta.to`                | integer \| null         | não         |                                                                                                     |
| `meta.total`             | integer                 | não         |                                                                                                     |
| `meta.links`             | array de object         | não         |                                                                                                     |
| `meta.product_value_sum` | integer                 | não         | Soma de `product_value` (centavos) de todos os negócios que casam com os filtros, não só da página. |

### ErrorMessage

Corpo padrão de erro.

| Campo     | Tipo   | Obrigatório | Descrição                                                                                          |
| --------- | ------ | ----------- | -------------------------------------------------------------------------------------------------- |
| `message` | string | sim         | Mensagem do erro. Parte vem em português e parte em inglês, conforme a origem (ver cada resposta). |

### ValidationErrorBody

Corpo do 422.

| Campo     | Tipo   | Obrigatório | Descrição                                                                             |
| --------- | ------ | ----------- | ------------------------------------------------------------------------------------- |
| `message` | string | sim         | Primeira mensagem de erro, com sufixo `(e N outros erros)` quando há mais de um erro. |
| `errors`  | object | sim         | Mapa campo para lista de mensagens.                                                   |
