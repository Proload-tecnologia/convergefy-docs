# API: Conversas e mensagens

Endpoints de conversas, mensagens, agendamentos, templates da API Oficial, mensagens rápidas e arquivos. Referência técnica para desenvolvedores.

Na Central de Ajuda: https://docs.convergefy.com.br/#/api-conversas

Antes de usar, leia a [visão geral da API](https://docs.convergefy.com.br/kb/api.md): como criar o token, o endereço base, os limites e os links temporários de arquivos. Toda rota abaixo é relativa ao endereço base e leva os headers `Authorization: Bearer SEU_TOKEN` e `Accept: application/json`.

Endereço base: `https://api.convergefy.com.br/api/companies/{company}`

## Conversas

Atendimentos entre um contato e a empresa. Rotas com `{chat}` respondem 403 se a conversa estiver com outro atendente, em outro departamento ou numa conexão sem acesso.

### GET /chats

**Listar conversas**

Conversas que o usuário pode ver, da atividade mais recente para a mais antiga. Paginada por `page` e `take`.

`count_only`, `summary_only` e `pinned` mudam o formato da resposta.

Parâmetros:

| Parâmetro                 | Onde  | Tipo               | Obrigatório | Descrição                                                                                  |
| ------------------------- | ----- | ------------------ | ----------- | ------------------------------------------------------------------------------------------ |
| `status`                  | query | string             | não         | Status da conversa.. valores: "waiting", "in\_progress", "finished"                        |
| `company_user_ids[]`      | query | array de string    | não         | Atendentes. Repita o parâmetro para vários.                                                |
| `team_id`                 | query | string             | não         | Departamento.                                                                              |
| `connection_id`           | query | string             | não         | Conexão.                                                                                   |
| `lead_id`                 | query | string             | não         | Contato.                                                                                   |
| `tag_ids[]`               | query | array de string    | não         | Tags do contato. Basta casar uma. Repita o parâmetro para várias.                          |
| `search`                  | query | string             | não         | Busca no contato por nome, e-mail, telefone, documento ou id externo.. máx. 255 caracteres |
| `from`                    | query | string (date-time) | não         | Última atividade a partir desta data.                                                      |
| `to`                      | query | string (date-time) | não         | Última atividade até esta data.                                                            |
| `first_message_from`      | query | string (date-time) | não         | Primeira mensagem a partir desta data.                                                     |
| `first_message_to`        | query | string (date-time) | não         | Primeira mensagem até esta data.                                                           |
| `has_unread_messages`     | query | boolean            | não         | Só conversas não lidas.. padrão: false                                                     |
| `has_unanswered_messages` | query | boolean            | não         | Só conversas cuja última mensagem é do contato.. padrão: false                             |
| `no_messages`             | query | boolean            | não         | Ordena e filtra datas pela criação da conversa.. padrão: false                             |
| `count_only`              | query | boolean            | não         | Devolve só `{ "count": N }`.. padrão: false                                                |
| `summary_only`            | query | boolean            | não         | Devolve totais das filas Aguardando e Em atendimento.. padrão: false                       |
| `pinned`                  | query | boolean            | não         | Só as conversas fixadas, sem paginação.. padrão: false                                     |
| `exclude_pinned`          | query | boolean            | não         | Tira as conversas fixadas da lista.. padrão: false                                         |
| `take`                    | query | integer            | não         | Itens por página.. padrão: 20. mín.: 1. máx.: 100                                          |
| `page`                    | query | integer            | não         | Página.. padrão: 1. mín.: 1                                                                |

Respostas:

- `200`: Formato depende do modo: lista paginada (`ChatListResponse`), contagem (`ChatCount`), resumo (`ChatQueueSummary`) ou, com `pinned=true`, um array `[Chat]` solto.
  (ChatListResponse | ChatCount | ChatQueueSummary)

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
      "id": "Xk9Rb2",
      "status": "in_progress",
      "last_message_at": "2026-12-16T14:30:12.000000Z",
      "last_incoming_at": "2026-12-16T14:29:55.000000Z",
      "last_message_type": "incoming",
      "first_message_at": "2026-12-10T12:00:03.000000Z",
      "messages_read_at": "2026-12-16T14:20:00.000000Z",
      "unread_count": 2,
      "marked_unread": null,
      "waba_service_windows": [
        {
          "connection_id": "Pq4Wn8",
          "expires_at": "2026-12-17T14:29:55.000000Z"
        }
      ],
      "waba_free_entry_point_windows": [],
      "instagram_service_windows": [],
      "clerk": {
        "id": "Lm2Yd7",
        "name": "João Atendente",
        "email": "joao@example.com",
        "photo": null,
        "display_name": "João"
      },
      "team": {
        "id": "Zt5Hc3",
        "name": "Atendimento"
      },
      "connection": {
        "id": "Pq4Wn8",
        "type": "waba",
        "name": "Loja Principal",
        "phone": "+5511988880000"
      },
      "connection_name": "Loja Principal",
      "last_message": {
        "id": "Vb7Jk1",
        "type": "incoming",
        "content": "Oi, gostaria de saber o preço",
        "content_restricted": false,
        "uid": "wamid.HBgNNTUxMTk5OTk5MDAwMA",
        "meta": null,
        "sent": true,
        "read": false,
        "delivered": true,
        "error": false,
        "revoked_at": null,
        "edited_at": null,
        "attachments": [],
        "date": "2026-12-16T14:29:55.000000Z",
        "connection_phone": "5511988880000",
        "connection_name": "Loja Principal",
        "company_user_name": null,
        "created_at": "2026-12-16T14:29:56.000000Z",
        "chat_id": "Xk9Rb2",
        "lead_id": "Ra3Ne9",
        "connection_id": "Pq4Wn8"
      },
      "lead": {
        "id": "Ra3Ne9",
        "phone": "+5511999990000",
        "name": "Maria Teste",
        "photo": null,
        "email": "maria@example.com",
        "document": null,
        "external_id": null,
        "address": null,
        "waba_username": null,
        "instagram_username": null,
        "tags": [],
        "custom_fields": [],
        "primary_clerk_id": null,
        "created_at": "2026-12-10T12:00:03.000000Z",
        "updated_at": "2026-12-16T14:29:56.000000Z"
      },
      "created_at": "2026-12-10T12:00:03.000000Z",
      "updated_at": "2026-12-16T14:30:12.000000Z",
      "company_user_id": "Lm2Yd7",
      "team_id": "Zt5Hc3",
      "company_id": "Ob6Cs4",
      "connection_id": "Pq4Wn8",
      "lead_id": "Ra3Ne9"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats?page=1",
    "last": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats?page=3",
    "prev": null,
    "next": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats?page=2"
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 3,
    "path": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats",
    "per_page": 20,
    "to": 20,
    "total": 47,
    "links": []
  }
}
```

### POST /chats

**Abrir conversa com um contato**

Encontra ou cria a conversa de um contato, sem enviar mensagem. Responde 201 se criou e 200 se já existia.

`connection_id` é obrigatório quando a empresa usa uma conversa por conexão.

Corpo (`application/json`):

| Campo           | Tipo           | Obrigatório | Descrição                                              |
| --------------- | -------------- | ----------- | ------------------------------------------------------ |
| `lead_id`       | string         | sim         | Contato.                                               |
| `connection_id` | string \| null | não         | Conexão da conversa.                                   |
| `draft`         | boolean        | não         | Cria como rascunho, fora da lista até a primeira ação. |

Exemplo:

```json
{
  "lead_id": "Ra3Ne9",
  "connection_id": "Pq4Wn8",
  "draft": false
}
```

Respostas:

- `200`: A conversa já existia. (Chat)

- `201`: Conversa criada agora. (Chat)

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
  "id": "Xk9Rb2",
  "status": "waiting",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### GET /chats/{chat}/details

**Detalhes da conversa**

Dados da conversa, sem as mensagens. Mesmo formato de um item de `GET /chats`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `200`: A conversa. (Chat)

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
  "id": "Xk9Rb2",
  "status": "waiting",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/start

**Iniciar (assumir) o atendimento**

O usuário assume a conversa: status `in_progress`, com ele como atendente. Se já está em atendimento, nada muda.

Enviar mensagem já faz isso sozinho.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `200`: A conversa já atualizada (sem `last_message`). (Chat)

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
  "id": "Xk9Rb2",
  "status": "in_progress",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/finish

**Finalizar o atendimento**

Finaliza a conversa (status `finished`). Conforme a configuração da empresa, também libera atendente e departamento.

Se o contato escrever de novo, ela volta para `waiting`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `200`: A conversa já atualizada (sem `last_message`). (Chat)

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
  "id": "Xk9Rb2",
  "status": "finished",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/transfer

**Transferir a conversa para departamento e/ou atendente**

Transfere para um departamento, um atendente ou os dois. A conversa volta para `waiting`.

Com os dois, o atendente precisa ser do departamento.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo             | Tipo           | Obrigatório | Descrição                |
| ----------------- | -------------- | ----------- | ------------------------ |
| `team_id`         | string \| null | não         | Departamento de destino. |
| `company_user_id` | string \| null | não         | Atendente de destino.    |

Exemplo:

```json
{
  "team_id": "Zt5Hc3"
}
```

Respostas:

- `200`: A conversa já transferida (sem `last_message`). (Chat)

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
  "id": "Xk9Rb2",
  "status": "waiting",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/mark-read

**Marcar a conversa como lida**

Marca a conversa como lida para todos os atendentes e desfaz o "não lida" manual.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo       | Tipo                       | Obrigatório | Descrição                                                        |
| ----------- | -------------------------- | ----------- | ---------------------------------------------------------------- |
| `timestamp` | string \| null (date-time) | não         | Lida até este instante. Sem ele, até a última mensagem recebida. |

Exemplo:

```json
{
  "timestamp": "2026-12-16T14:30:12Z"
}
```

Respostas:

- `200`: A conversa atualizada (sem `last_message`). (Chat)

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
  "id": "Xk9Rb2",
  "status": "waiting",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/mark-unread

**Marcar a conversa como não lida**

Marca a conversa como não lida. Só `mark-read` desfaz.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `200`: A conversa atualizada (sem `last_message`). (Chat)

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
  "id": "Xk9Rb2",
  "status": "waiting",
  "last_message_at": null,
  "last_incoming_at": null,
  "last_message_type": null,
  "first_message_at": null,
  "messages_read_at": null,
  "unread_count": 0,
  "marked_unread": null,
  "waba_service_windows": [],
  "waba_free_entry_point_windows": [],
  "instagram_service_windows": [],
  "team": {
    "id": "Zt5Hc3",
    "name": "Atendimento"
  },
  "connection": {
    "id": "Pq4Wn8",
    "type": "waba",
    "name": "Loja Principal",
    "phone": "+5511988880000"
  },
  "connection_name": "Loja Principal",
  "lead": {
    "id": "Ra3Ne9",
    "phone": "+5511999990000",
    "name": "Maria Teste",
    "tags": [],
    "custom_fields": [],
    "primary_clerk_id": null,
    "created_at": "2026-12-10T12:00:03.000000Z",
    "updated_at": "2026-12-10T12:00:03.000000Z"
  },
  "created_at": "2026-12-16T14:30:12.000000Z",
  "updated_at": "2026-12-16T14:30:12.000000Z",
  "team_id": "Zt5Hc3",
  "company_id": "Ob6Cs4",
  "connection_id": "Pq4Wn8",
  "lead_id": "Ra3Ne9"
}
```

### POST /chats/{chat}/pin

**Fixar a conversa no topo da lista**

Fixa a conversa no topo da lista do usuário. Até 3 por atendente; passou disso, 422.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `204`: Fixada (ou já estava fixada).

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

### DELETE /chats/{chat}/pin

**Desafixar a conversa**

Tira a conversa das fixadas do usuário.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Respostas:

- `204`: Desafixada.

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

### POST /chats/{chat}/presence

**Enviar indicador "digitando" ou "gravando áudio"**

Mostra ao contato "digitando…" ou "gravando áudio…". Só funciona em conexão WhatsApp Web; nas outras é ignorado.

Limite: 30 por minuto por atendente e conversa.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo              | Tipo            | Obrigatório | Descrição                                                                                                               |
| ------------------ | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| `connection_id`    | string          | sim         | Conexão da conversa.                                                                                                    |
| `presence`         | string          | sim         | `composing` (digitando), `recording` (gravando áudio) ou `paused` (parou).. valores: "composing", "recording", "paused" |
| `duration_seconds` | integer \| null | não         | Segundos que o indicador fica visível sem novo sinal.. mín.: 1. máx.: 15                                                |

Exemplo:

```json
{
  "connection_id": "Pq4Wn8",
  "presence": "composing",
  "duration_seconds": 10
}
```

Respostas:

- `202`: Aceito (sem corpo).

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

## Mensagens

Histórico, envio (texto, mídia, citação), edição, apagar para todos, leitura e indicador de digitação. Rotas com `{chat}` seguem a regra de quem pode agir na conversa (veja Conversas).

### GET /chats/{chat}

**Listar mensagens da conversa**

Histórico da conversa, da mais nova para a mais antiga, com paginação por cursor (o `id` de uma mensagem da conversa). Envie no máximo um entre `before`, `after` e `around`; combinar dois é 422.

`meta.older` e `meta.newer` trazem o id da mensagem da ponta de cada lado da janela para continuar a rolagem (`before=meta.older`, `after=meta.newer`), ou `null` se não há mais nada. Cursor fora da conversa (ou do filtro `type`) devolve 422 no campo do cursor com a mensagem "Mensagem não encontrada nesta conversa.".

Se a conexão da mensagem é restrita para o usuário, ela vem com `content_restricted = true`, `content = null`, `meta = null` e `attachments = []`.

Parâmetros:

| Parâmetro | Onde  | Tipo    | Obrigatório | Descrição                                                                                                                                                                                                                    |
| --------- | ----- | ------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `chat`    | path  | string  | sim         | Id da conversa.                                                                                                                                                                                                              |
| `take`    | query | integer | não         | Mensagens por janela.. padrão: 50. mín.: 1. máx.: 100                                                                                                                                                                        |
| `type`    | query | string  | não         | `incoming` (recebidas), `outgoing` (enviadas), `internal` (notas internas) ou `system` (eventos como mudança de status ou transferência). Sem filtro, todos os tipos.. valores: "incoming", "outgoing", "internal", "system" |
| `before`  | query | string  | não         | Id da mensagem; devolve as imediatamente mais antigas que ela.                                                                                                                                                               |
| `after`   | query | string  | não         | Id da mensagem; devolve as imediatamente mais novas que ela (a lista continua da mais nova para a mais antiga).                                                                                                              |
| `around`  | query | string  | não         | Id da mensagem; devolve ela, cerca de metade de `take` mais antigas e o restante mais novas.                                                                                                                                 |

Respostas:

- `200`: Janela de mensagens, mais novas primeiro. (MessageListResponse)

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
      "id": "Vb7Jk1",
      "type": "outgoing",
      "content": "Olá, Maria! Em que posso ajudar?",
      "content_restricted": false,
      "uid": "wamid.HBgNNTUxMTk5OTk5MDAwMA",
      "meta": {
        "origin": "chat",
        "client_op_id": "6f1c1c7e-3f0a-4a27-9b7a-0a1d3b8f2e11"
      },
      "sent": true,
      "read": true,
      "delivered": true,
      "error": false,
      "revoked_at": null,
      "edited_at": null,
      "attachments": [],
      "date": "2026-12-16T14:30:12.000000Z",
      "connection_phone": "5511988880000",
      "connection_name": "Loja Principal",
      "company_user_name": "João Atendente",
      "created_at": "2026-12-16T14:30:12.000000Z",
      "connection": {
        "id": "Pq4Wn8",
        "type": "waba",
        "name": "Loja Principal",
        "phone": "+5511988880000"
      },
      "clerk": {
        "id": "Lm2Yd7",
        "name": "João Atendente",
        "photo": null,
        "display_name": "João"
      },
      "company_id": "Ob6Cs4",
      "chat_id": "Xk9Rb2",
      "lead_id": "Ra3Ne9",
      "connection_id": "Pq4Wn8",
      "company_user_id": "Lm2Yd7"
    }
  ],
  "meta": {
    "older": "Vb7Jk1",
    "newer": null
  }
}
```

### POST /chats/{chat}/uploads

**Enviar um arquivo para usar em uma mensagem**

Grava um arquivo no armazenamento privado da empresa e devolve o `id` para usar como `storage_file_id` em `POST /chats/{chat}/messages` (ou `header_media_file_id` no envio de template). Não envia nada ao contato. O corpo é `multipart/form-data` e o arquivo fica pronto na hora.

Marcadores em `meta`: `meta[voice]=true` envia o áudio como nota de voz (sem a chave, todo `audio/*` já vai como nota de voz); `meta[gif_playback]=true` envia imagem animada como GIF (`image/gif` já é GIF por padrão); `meta[seconds]`, `meta[width]`, `meta[height]` e `meta[waveform]` são só informativos.

Não há validação de tamanho nem de MIME nesta rota.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`multipart/form-data`):

| Campo               | Tipo            | Obrigatório | Descrição                                                                      |
| ------------------- | --------------- | ----------- | ------------------------------------------------------------------------------ |
| `file`              | string (binary) | sim         | O arquivo.                                                                     |
| `type`              | string \| null  | não         | MIME a gravar, no lugar do detectado.                                          |
| `name`              | string \| null  | não         | Nome original a gravar, no lugar do nome do arquivo.                           |
| `meta`              | object          | não         | Marcadores de mídia, em multipart como `meta[voice]=true`, `meta[seconds]=12`. |
| `meta.width`        | integer         | não         |                                                                                |
| `meta.height`       | integer         | não         |                                                                                |
| `meta.seconds`      | integer         | não         |                                                                                |
| `meta.voice`        | boolean         | não         | Áudio enviado como nota de voz (PTT).                                          |
| `meta.waveform`     | string          | não         |                                                                                |
| `meta.gif_playback` | boolean         | não         | Imagem enviada como GIF animado.                                               |

Respostas:

- `201`: Arquivo gravado. (ChatUploadResponse)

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
  "id": "Fd8Qw5"
}
```

### POST /chats/{chat}/messages

**Enviar mensagem (texto, mídia, contato, menu) ou criar nota interna**

Envia uma mensagem ao contato pela conexão informada, ou grava uma nota interna (`type = internal`). Responde 201 na hora com `sent = false`; o resultado chega depois (`sent = true`, ou `error = true` com o motivo em `meta.error`). Enviar numa conversa que não está `in_progress` assume a conversa.

Um tipo por envio (combinar é 422):

- Texto: `content`, até 4096 caracteres.
- Arquivo: `storage_file_id` (de `POST /chats/{chat}/uploads`) e `content` opcional como legenda, até 1024.
- Resposta: `reply_to_message_id` de uma mensagem da conversa já confirmada (`uid` preenchido).
- Cartões de contato: `contacts`. Menu interativo: `interactive`, só no WhatsApp Web.

API Oficial fora da janela de 24h: a API aceita, mas a Meta recusa depois (`meta.error.code = "131047"`); use `POST /chats/{chat}/templates`. Instagram: só responde quem já escreveu para a conta; sem citação, cartão ou menu.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo                 | Tipo                                | Obrigatório | Descrição                                                                                                                            |
| --------------------- | ----------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `type`                | string \| null                      | não         | Use `internal` para nota interna. Qualquer outro valor (ou vazio) é envio normal ao contato.. máx. 32 caracteres                     |
| `connection_id`       | string \| null                      | não         | Conexão de envio. Obrigatório, exceto em nota interna.                                                                               |
| `content`             | string \| null                      | não         | Texto da mensagem, ou legenda quando há `storage_file_id`. Até 4096 caracteres (1024 com mídia).. máx. 4096 caracteres               |
| `storage_file_id`     | string \| null                      | não         | Arquivo enviado por `POST /chats/{chat}/uploads`.                                                                                    |
| `reply_to_message_id` | string \| null                      | não         | Mensagem a citar (mesma conversa e conexão, com `uid` confirmado).                                                                   |
| `link_preview`        | boolean                             | não         | `false` desliga a prévia do primeiro link. Só vale para texto.                                                                       |
| `client_op_id`        | string \| null (uuid)               | não         | UUID gerado pelo cliente, gravado em `meta.client_op_id` para casar a mensagem otimista com a real. Não há deduplicação no servidor. |
| `interactive`         | InteractiveMessageInput \| null     | não         |                                                                                                                                      |
| `contacts`            | array de SharedContactInput \| null | não         | mín. 1 itens. máx. 257 itens                                                                                                         |
| `ptt`                 | boolean \| null                     | não         | Aceito, mas ignorado. Para nota de voz use `meta.voice` no upload.                                                                   |
| `gif_playback`        | boolean \| null                     | não         | Aceito, mas ignorado. Para GIF use `meta.gif_playback` no upload.                                                                    |

Exemplo:

```json
{
  "connection_id": "Pq4Wn8",
  "content": "Olá, Maria! Em que posso ajudar?",
  "client_op_id": "6f1c1c7e-3f0a-4a27-9b7a-0a1d3b8f2e11"
}
```

Respostas:

- `201`: Mensagem gravada e enfileirada para envio (ou nota interna criada). (Message)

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
  "id": "Vb7Jk2",
  "type": "outgoing",
  "content": "Olá, Maria! Em que posso ajudar?",
  "content_restricted": false,
  "uid": null,
  "meta": {
    "origin": "chat",
    "client_op_id": "6f1c1c7e-3f0a-4a27-9b7a-0a1d3b8f2e11"
  },
  "sent": false,
  "read": false,
  "delivered": false,
  "error": false,
  "revoked_at": null,
  "edited_at": null,
  "attachments": [],
  "date": "2026-12-16T14:31:00.000000Z",
  "connection_phone": "5511988880000",
  "connection_name": "Loja Principal",
  "company_user_name": "João Atendente",
  "created_at": "2026-12-16T14:31:00.000000Z",
  "company_id": "Ob6Cs4",
  "chat_id": "Xk9Rb2",
  "lead_id": "Ra3Ne9",
  "connection_id": "Pq4Wn8",
  "company_user_id": "Lm2Yd7"
}
```

### POST /chats/{chat}/templates

**Enviar template da API Oficial (WABA)**

Envia um template aprovado pela Meta numa conexão API Oficial. É o único jeito de falar com o contato fora da janela de 24h. Responde 201 na hora, como o envio de mensagem, e assume a conversa.

O template é achado por `name` + `language` (lista em `GET /connections/{connection}/templates`). `components` leva só os valores das variáveis, no formato da Cloud API da Meta:

- `body` (e `header` de texto): `{ "type": "body", "parameters": [ {"type":"text","text":"..."} ] }`. Variável nomeada leva `parameter_name`.
- `header` de mídia: prefira `header_media_file_id`.
- Botão de URL: `{ "type":"button","sub_type":"url","index":"0","parameters":[{"type":"text","text":"sufixo"}] }`.
- Template sem variáveis: omita `components`.

422 quando o template não existe ou não está aprovado, a conexão não é API Oficial ou os parâmetros não batem (ex.: "Esperado 2 parâmetros, recebido 1.").

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo                  | Tipo                                   | Obrigatório | Descrição                                                                                                                                  |
| ---------------------- | -------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`        | string                                 | sim         | Conexão WABA.                                                                                                                              |
| `name`                 | string                                 | sim         | Nome do template, igual ao `name` de `WabaTemplate`.                                                                                       |
| `language`             | string                                 | sim         | Idioma do template, igual ao `language` de `WabaTemplate` (ex.: `pt_BR`).. máx. 255 caracteres                                             |
| `components`           | array de TemplateSendComponent \| null | não         | Valores das variáveis. Omitir para template sem variáveis.                                                                                 |
| `header_media_file_id` | string \| null                         | não         | Arquivo enviado por `POST /chats/{chat}/uploads` para o cabeçalho de mídia (IMAGE, VIDEO, DOCUMENT). Exclusivo com um componente `header`. |
| `client_op_id`         | string \| null (uuid)                  | não         |                                                                                                                                            |

Exemplo:

```json
{
  "connection_id": "Pq4Wn8",
  "name": "confirmacao_pedido",
  "language": "pt_BR",
  "components": [
    {
      "type": "body",
      "parameters": [
        {
          "type": "text",
          "text": "Maria Teste"
        },
        {
          "type": "text",
          "text": "12345"
        }
      ]
    }
  ]
}
```

Respostas:

- `201`: Template gravado e enfileirado para envio. (Message)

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

- `503`: Falha transitória ao enviar a mídia do cabeçalho para a Meta. Pode repetir. (object)

Exemplo de resposta `201`:

```json
{
  "id": "Vb7Jk3",
  "type": "outgoing",
  "content": "waba_template__confirmacao_pedido__pt_BR",
  "content_restricted": false,
  "uid": null,
  "meta": {
    "origin": "chat",
    "template": {
      "name": "confirmacao_pedido",
      "language": "pt_BR",
      "category": "UTILITY",
      "sub_category": null,
      "components": [
        {
          "type": "BODY",
          "text": "Olá {{1}}, seu pedido {{2}} foi confirmado.",
          "values": [
            "Maria Teste",
            "12345"
          ]
        }
      ]
    }
  },
  "sent": false,
  "read": false,
  "delivered": false,
  "error": false,
  "revoked_at": null,
  "edited_at": null,
  "attachments": [],
  "date": "2026-12-16T14:32:00.000000Z",
  "connection_phone": "5511988880000",
  "connection_name": "Loja Principal",
  "company_user_name": "João Atendente",
  "created_at": "2026-12-16T14:32:00.000000Z",
  "company_id": "Ob6Cs4",
  "chat_id": "Xk9Rb2",
  "lead_id": "Ra3Ne9",
  "connection_id": "Pq4Wn8",
  "company_user_id": "Lm2Yd7"
}
```

### PUT /chats/{chat}/messages/{message}

**Editar uma mensagem enviada**

Edita no WhatsApp o texto (ou a legenda, se tem mídia) de uma mensagem que a empresa já enviou. `PUT` e `PATCH` são equivalentes.

Responde 202 sem corpo e nada é gravado na hora: `content` e `edited_at` só mudam quando o provedor confirma, via atualização em tempo real. Se o WhatsApp não aceitar, o texto antigo continua valendo.

Regras (422 no campo `content`): só conexão Zap, conectada, vinculada a uma instância e acessível ao usuário; só mensagem `outgoing` e não apagada; a mensagem já precisa ter `uid`; até 15 minutos depois do envio; áudio, figurinha, localização e contato não são editáveis. Recusas do provedor também voltam como 422.

Em mensagem de texto, `content` é obrigatório (1 a 4096). Em mensagem com mídia aceita legenda de até 1024 e pode ir vazio ou `null` para apagar a legenda (a chave precisa estar presente). A assinatura do atendente não é reaplicada: se a mensagem tem o prefixo `*Nome*:`, inclua-o no novo texto.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                       |
| --------- | ---- | ------ | ----------- | --------------------------------------------------------------- |
| `chat`    | path | string | sim         | Id da conversa.                                                 |
| `message` | path | string | sim         | Id da mensagem. Precisa pertencer à conversa da URL, senão 404. |

Corpo (`application/json`):

| Campo     | Tipo           | Obrigatório | Descrição                                                                                                                                           |
| --------- | -------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `content` | string \| null | sim         | Novo texto. Texto: obrigatório, até 4096. Mídia: a chave precisa estar presente; até 1024, e `null` ou vazio apaga a legenda.. máx. 4096 caracteres |

Exemplo:

```json
{
  "content": "Olá, Maria! Em que posso te ajudar hoje?"
}
```

Respostas:

- `202`: Edição aceita e despachada ao provedor (sem corpo).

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

- `503`: Falha temporária no provedor. Pode repetir. (object)

### PATCH /chats/{chat}/messages/{message}

**Editar uma mensagem enviada (alias de PUT)**

Idêntico a `PUT /chats/{chat}/messages/{message}` (`editChatMessage`): mesmo corpo, mesmas regras e mesma resposta 202 sem corpo.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                       |
| --------- | ---- | ------ | ----------- | --------------------------------------------------------------- |
| `chat`    | path | string | sim         | Id da conversa.                                                 |
| `message` | path | string | sim         | Id da mensagem. Precisa pertencer à conversa da URL, senão 404. |

Corpo (`application/json`):

| Campo     | Tipo           | Obrigatório | Descrição                                                                                                                                           |
| --------- | -------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `content` | string \| null | sim         | Novo texto. Texto: obrigatório, até 4096. Mídia: a chave precisa estar presente; até 1024, e `null` ou vazio apaga a legenda.. máx. 4096 caracteres |

Exemplo:

```json
{
  "content": "Olá, Maria! Em que posso te ajudar hoje?"
}
```

Respostas:

- `202`: Edição aceita e despachada ao provedor (sem corpo).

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

- `503`: Falha temporária no provedor. Pode repetir. (object)

### POST /chats/{chat}/messages/{message}/revoke

**Apagar mensagem para todos**

Apaga no WhatsApp, para todos os participantes, uma mensagem que a empresa enviou (ela vira "Mensagem apagada"). Sem corpo.

Responde 202 sem corpo e nada é gravado na hora: `revoked_at` só é preenchido quando o provedor confirma, via atualização em tempo real.

Regras (422 com `{ "message": "..." }`, sem `errors`): só conexão Zap, conectada, vinculada a uma instância e acessível ao usuário; só mensagem `outgoing` ainda não apagada e já com `uid`; até 48 horas depois do envio. Notas internas e mensagens recebidas não podem ser apagadas por aqui.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição                                                       |
| --------- | ---- | ------ | ----------- | --------------------------------------------------------------- |
| `chat`    | path | string | sim         | Id da conversa.                                                 |
| `message` | path | string | sim         | Id da mensagem. Precisa pertencer à conversa da URL, senão 404. |

Respostas:

- `202`: Pedido aceito e despachado ao provedor (sem corpo).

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

- `422`: Regra de negócio. Corpo `{ "message": "<motivo>" }`, sem `errors`. (object)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

- `503`: Falha temporária no provedor. Pode repetir. (object)

## Mensagens agendadas

Mensagens programadas para sair numa data e hora.

### GET /chats/{chat}/scheduled-messages

**Listar mensagens agendadas da conversa**

Agendamentos pendentes da conversa, do mais distante para o mais próximo. Paginada por `page` e `take`. Se o envio falhar, o agendamento sai da lista e uma mensagem `system` explica o motivo na conversa.

Parâmetros:

| Parâmetro         | Onde  | Tipo                 | Obrigatório | Descrição                                                                                                         |
| ----------------- | ----- | -------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------- |
| `chat`            | path  | string               | sim         | Id da conversa.                                                                                                   |
| `from`            | query | string               | não         | Início do intervalo de `scheduled_at`, em UTC e exatamente no formato `YYYY-MM-DDTHH:MM:SSZ`.                     |
| `to`              | query | string               | não         | Fim do intervalo de `scheduled_at`, mesmo formato de `from`. Deve ser maior ou igual a `from`.                    |
| `type`            | query | ScheduledMessageType | não         | Filtra pelo tipo do agendamento.. valores: "text", "media", "message\_preset", "internal\_note", "waba\_template" |
| `company_user_id` | query | string               | não         | Membro que criou o agendamento.                                                                                   |
| `sort`            | query | string               | não         | valores: "scheduled\_at", "created\_at". padrão: "scheduled\_at"                                                  |
| `sort_dir`        | query | string               | não         | valores: "asc", "desc". padrão: "desc"                                                                            |
| `take`            | query | integer              | não         | padrão: 20. mín.: 1. máx.: 100                                                                                    |
| `page`            | query | integer              | não         | padrão: 1. mín.: 1                                                                                                |

Respostas:

- `200`: Página de agendamentos. (ScheduledMessageListResponse)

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
      "id": "Gh3Tm6",
      "type": "text",
      "content": "Oi Maria, passando para lembrar da reunião de amanhã",
      "link_preview": true,
      "scheduled_at": "2026-12-17T12:00:00+00:00",
      "waba_template_name": null,
      "waba_template_language": null,
      "template_components": null,
      "template_params": null,
      "message_preset": null,
      "attachments": [],
      "created_at": "2026-12-16T14:35:00.000000Z",
      "updated_at": "2026-12-16T14:35:00.000000Z",
      "company_id": "Ob6Cs4",
      "chat_id": "Xk9Rb2",
      "connection_id": "Pq4Wn8",
      "company_user_id": "Lm2Yd7"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats/Xk9Rb2/scheduled-messages?page=1",
    "last": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats/Xk9Rb2/scheduled-messages?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/Ob6Cs4/chats/Xk9Rb2/scheduled-messages",
    "per_page": 20,
    "to": 1,
    "total": 1,
    "links": []
  }
}
```

### POST /chats/{chat}/scheduled-messages

**Agendar uma mensagem**

Agenda uma mensagem para a data e hora indicadas; no horário, o envio é automático e o agendamento some da lista. Não assume a conversa.

`scheduled_at` em UTC no formato `YYYY-MM-DDTHH:MM:SSZ`, no futuro, até 365 dias. Até 1000 agendamentos pendentes por conversa. Não disponível no Instagram.

`type` define os campos: `text` (`content`), `media` (`storage_file_ids`, `content` como legenda), `message_preset` (`message_preset_id`), `internal_note` (`content`) ou `waba_template` (`waba_template_name`, `waba_template_language` e `template_components`, no formato de `POST /chats/{chat}/templates`).

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição       |
| --------- | ---- | ------ | ----------- | --------------- |
| `chat`    | path | string | sim         | Id da conversa. |

Corpo (`application/json`):

| Campo                    | Tipo                                   | Obrigatório | Descrição                                                                                                                 |
| ------------------------ | -------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| `scheduled_at`           | string                                 | sim         | UTC, exatamente `YYYY-MM-DDTHH:MM:SSZ`. No futuro e até 365 dias à frente.                                                |
| `connection_id`          | string                                 | sim         | Conexão do envio. Não pode ser Instagram; em `waba_template`, precisa ser WABA.                                           |
| `type`                   | ScheduledMessageType                   | sim         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template"                                           |
| `content`                | string \| null                         | não         | Obrigatório em `text` e `internal_note`. Em `media`, legenda opcional.. máx. 65535 caracteres                             |
| `link_preview`           | boolean                                | não         | `false` desliga a prévia do link.                                                                                         |
| `message_preset_id`      | string \| null                         | não         | Obrigatório em `message_preset`.                                                                                          |
| `storage_file_ids`       | array de string \| null                | não         | Obrigatório em `media`; não aceito em `waba_template`. Sem repetição.                                                     |
| `waba_template_name`     | string \| null                         | não         | Obrigatório em `waba_template`.. máx. 512 caracteres                                                                      |
| `waba_template_language` | string \| null                         | não         | Obrigatório em `waba_template`.. máx. 255 caracteres                                                                      |
| `template_components`    | array de TemplateSendComponent \| null | não         | Valores no formato de envio da Cloud API (ver `TemplateSendComponent`). Exclusivo com `template_params`.                  |
| `template_params`        | object \| null                         | não         | Mapa achatado de chave para texto, resolvido no envio (aceita variáveis do contato). Exclusivo com `template_components`. |
| `header_media_file_id`   | string \| null                         | não         | Arquivo do cabeçalho de mídia do template. Exclusivo com cabeçalho de texto.                                              |

Exemplo:

```json
{
  "type": "text",
  "connection_id": "Pq4Wn8",
  "content": "Oi Maria, passando para lembrar da reunião de amanhã",
  "scheduled_at": "2026-12-17T12:00:00Z"
}
```

Respostas:

- `201`: Agendamento criado. (ScheduledMessage)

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
  "id": "Gh3Tm6",
  "type": "text",
  "content": "Oi Maria, passando para lembrar da reunião de amanhã",
  "link_preview": true,
  "scheduled_at": "2026-12-17T12:00:00+00:00",
  "waba_template_name": null,
  "waba_template_language": null,
  "template_components": null,
  "template_params": null,
  "message_preset": null,
  "attachments": [],
  "created_at": "2026-12-16T14:35:00.000000Z",
  "updated_at": "2026-12-16T14:35:00.000000Z",
  "company_id": "Ob6Cs4",
  "chat_id": "Xk9Rb2",
  "connection_id": "Pq4Wn8",
  "company_user_id": "Lm2Yd7"
}
```

### PUT /chats/{chat}/scheduled-messages/{scheduled\_message}

**Editar um agendamento**

Altera um agendamento pendente. Só os campos enviados mudam, com as mesmas regras da criação. `storage_file_ids` substitui a lista de anexos inteira.

Parâmetros:

| Parâmetro           | Onde | Tipo   | Obrigatório | Descrição                                                          |
| ------------------- | ---- | ------ | ----------- | ------------------------------------------------------------------ |
| `chat`              | path | string | sim         | Id da conversa.                                                    |
| `scheduled_message` | path | string | sim         | Id do agendamento. Precisa pertencer à conversa da URL, senão 404. |

Corpo (`application/json`):

| Campo                    | Tipo                                   | Obrigatório | Descrição                                                                       |
| ------------------------ | -------------------------------------- | ----------- | ------------------------------------------------------------------------------- |
| `scheduled_at`           | string                                 | não         | UTC, exatamente `YYYY-MM-DDTHH:MM:SSZ`.                                         |
| `connection_id`          | string                                 | não         |                                                                                 |
| `type`                   | ScheduledMessageType                   | não         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template" |
| `content`                | string \| null                         | não         | máx. 65535 caracteres                                                           |
| `link_preview`           | boolean                                | não         |                                                                                 |
| `message_preset_id`      | string \| null                         | não         |                                                                                 |
| `storage_file_ids`       | array de string \| null                | não         | Substitui toda a lista de anexos.                                               |
| `waba_template_name`     | string \| null                         | não         |                                                                                 |
| `waba_template_language` | string \| null                         | não         |                                                                                 |
| `template_components`    | array de TemplateSendComponent \| null | não         |                                                                                 |
| `template_params`        | object \| null                         | não         |                                                                                 |
| `header_media_file_id`   | string \| null                         | não         |                                                                                 |

Exemplo:

```json
{
  "scheduled_at": "2026-12-18T12:00:00Z",
  "content": "Oi Maria, a reunião foi remarcada"
}
```

Respostas:

- `200`: Agendamento atualizado. (ScheduledMessage)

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
  "id": "Gh3Tm6",
  "type": "text",
  "content": "Oi Maria, passando para lembrar da reunião de amanhã",
  "link_preview": true,
  "scheduled_at": "2026-12-17T12:00:00+00:00",
  "waba_template_name": null,
  "waba_template_language": null,
  "template_components": null,
  "template_params": null,
  "message_preset": null,
  "attachments": [],
  "created_at": "2026-12-16T14:35:00.000000Z",
  "updated_at": "2026-12-16T14:35:00.000000Z",
  "company_id": "Ob6Cs4",
  "chat_id": "Xk9Rb2",
  "connection_id": "Pq4Wn8",
  "company_user_id": "Lm2Yd7"
}
```

### PATCH /chats/{chat}/scheduled-messages/{scheduled\_message}

**Editar um agendamento (alias de PUT)**

Igual ao `PUT`.

Parâmetros:

| Parâmetro           | Onde | Tipo   | Obrigatório | Descrição                                                          |
| ------------------- | ---- | ------ | ----------- | ------------------------------------------------------------------ |
| `chat`              | path | string | sim         | Id da conversa.                                                    |
| `scheduled_message` | path | string | sim         | Id do agendamento. Precisa pertencer à conversa da URL, senão 404. |

Corpo (`application/json`):

| Campo                    | Tipo                                   | Obrigatório | Descrição                                                                       |
| ------------------------ | -------------------------------------- | ----------- | ------------------------------------------------------------------------------- |
| `scheduled_at`           | string                                 | não         | UTC, exatamente `YYYY-MM-DDTHH:MM:SSZ`.                                         |
| `connection_id`          | string                                 | não         |                                                                                 |
| `type`                   | ScheduledMessageType                   | não         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template" |
| `content`                | string \| null                         | não         | máx. 65535 caracteres                                                           |
| `link_preview`           | boolean                                | não         |                                                                                 |
| `message_preset_id`      | string \| null                         | não         |                                                                                 |
| `storage_file_ids`       | array de string \| null                | não         | Substitui toda a lista de anexos.                                               |
| `waba_template_name`     | string \| null                         | não         |                                                                                 |
| `waba_template_language` | string \| null                         | não         |                                                                                 |
| `template_components`    | array de TemplateSendComponent \| null | não         |                                                                                 |
| `template_params`        | object \| null                         | não         |                                                                                 |
| `header_media_file_id`   | string \| null                         | não         |                                                                                 |

Exemplo:

```json
{
  "scheduled_at": "2026-12-18T12:00:00Z"
}
```

Respostas:

- `200`: Agendamento atualizado. (ScheduledMessage)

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
  "id": "Gh3Tm6",
  "type": "text",
  "content": "Oi Maria, passando para lembrar da reunião de amanhã",
  "link_preview": true,
  "scheduled_at": "2026-12-17T12:00:00+00:00",
  "waba_template_name": null,
  "waba_template_language": null,
  "template_components": null,
  "template_params": null,
  "message_preset": null,
  "attachments": [],
  "created_at": "2026-12-16T14:35:00.000000Z",
  "updated_at": "2026-12-16T14:35:00.000000Z",
  "company_id": "Ob6Cs4",
  "chat_id": "Xk9Rb2",
  "connection_id": "Pq4Wn8",
  "company_user_id": "Lm2Yd7"
}
```

### DELETE /chats/{chat}/scheduled-messages/{scheduled\_message}

**Cancelar um agendamento**

Cancela o agendamento pendente. Se a conexão do agendamento é restrita para o usuário, responde 403 ("Você não tem acesso à conexão deste agendamento.").

Parâmetros:

| Parâmetro           | Onde | Tipo   | Obrigatório | Descrição                                                          |
| ------------------- | ---- | ------ | ----------- | ------------------------------------------------------------------ |
| `chat`              | path | string | sim         | Id da conversa.                                                    |
| `scheduled_message` | path | string | sim         | Id do agendamento. Precisa pertencer à conversa da URL, senão 404. |

Respostas:

- `204`: Agendamento removido.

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

## Templates (API Oficial)

Modelos de mensagem aprovados pela Meta, usados para falar com o contato pela API Oficial (o WhatsApp Business da Meta, também chamado WABA) fora da janela de 24 horas.

### GET /connections/{connection}/templates

**Lista os templates de mensagem de uma conexão da API Oficial**

Lista os templates da conta WhatsApp Business de uma conexão `waba`. Só templates com `status: APPROVED` podem ser enviados; os demais aparecem na lista, mas o envio é recusado.

A consulta vai à Meta na hora e o corpo é a resposta crua da Graph API (`data` e `paging`). Não filtra por status, nome ou idioma: filtre no cliente. As variáveis vêm no texto de `HEADER` e `BODY`: `{{1}}`, `{{2}}`... em `parameter_format: POSITIONAL` e `{{primeiro_nome}}` em `NAMED`. Quem envia monta os valores em `POST /chats/{chat}/templates`.

Se o erro da Meta for repassado (token expirado, permissão), pode voltar como 5xx. Com `status` `TOKEN_INVALID`, peça para reconectar a conexão.

Parâmetros:

| Parâmetro    | Onde  | Tipo    | Obrigatório | Descrição                                                                                             |
| ------------ | ----- | ------- | ----------- | ----------------------------------------------------------------------------------------------------- |
| `connection` | path  | string  | sim         | Id da conexão, do tipo `waba`.                                                                        |
| `take`       | query | integer | não         | Templates por página, de 1 a 100 (padrão 20).. padrão: 20. mín.: 1. máx.: 100                         |
| `after`      | query | string  | não         | Cursor da próxima página, copiado de `paging.cursors.after`. Quando `paging.next` não existe, acabou. |

Respostas:

- `200`: Página de templates, no formato da Graph API da Meta. (WabaTemplateList)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)
- `422`: Conexão sem condição de listar templates (`message`, em inglês): `Only WABA connections have message templates.`, `WABA ID is missing for this connection.` ou `WABA access token is missing for this connection.`. Para `take` ou `after` inválidos, o erro de validação padrão. (object)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "1234567890123456",
      "name": "boas_vindas",
      "status": "APPROVED",
      "category": "UTILITY",
      "language": "pt_BR",
      "parameter_format": "POSITIONAL",
      "components": [
        {
          "type": "HEADER",
          "format": "TEXT",
          "text": "Olá, {{1}}!",
          "example": {
            "header_text": [
              "Maria"
            ]
          }
        },
        {
          "type": "BODY",
          "text": "Seu pedido {{1}} foi confirmado e sai para entrega em {{2}}.",
          "example": {
            "body_text": [
              [
                "12345",
                "amanhã"
              ]
            ]
          }
        },
        {
          "type": "FOOTER",
          "text": "Equipe Empresa Teste"
        },
        {
          "type": "BUTTONS",
          "buttons": [
            {
              "type": "QUICK_REPLY",
              "text": "Falar com atendente"
            }
          ]
        }
      ],
      "quality_score": {
        "score": "GREEN"
      }
    },
    {
      "id": "1234567890123457",
      "name": "oferta_semana",
      "status": "PENDING",
      "category": "MARKETING",
      "language": "pt_BR",
      "parameter_format": "POSITIONAL",
      "components": [
        {
          "type": "BODY",
          "text": "Confira as ofertas da semana."
        }
      ]
    }
  ],
  "paging": {
    "cursors": {
      "before": "MAZDZD",
      "after": "MjQZD"
    }
  }
}
```

## Mensagens rápidas

Respostas prontas da empresa, com variáveis e anexo. Todo membro vê todas; criar, editar e excluir exige o perfil Cadastros: Administrar.

### GET /message-presets

**Lista as mensagens rápidas da empresa**

Lista as mensagens rápidas da empresa. Não há mensagem privada por pessoa; as favoritas de cada membro ficam em rotas de sessão, fora desta API.

O tipo não é um campo: é calculado pelo anexo. `text` se não há anexo; `image`, `audio` ou `video` pelo MIME do primeiro anexo; `document` para qualquer outro MIME.

Parâmetros:

| Parâmetro  | Onde  | Tipo    | Obrigatório | Descrição                                                                                 |
| ---------- | ----- | ------- | ----------- | ----------------------------------------------------------------------------------------- |
| `search`   | query | string  | não         | Texto contido no nome (não busca no conteúdo).. máx. 255 caracteres                       |
| `type`     | query | string  | não         | Tipo derivado do anexo.. valores: "text", "audio", "image", "video", "document"           |
| `sort`     | query | string  | não         | Campo de ordenação (padrão `name`).. valores: "id", "name", "created\_at". padrão: "name" |
| `sort_dir` | query | string  | não         | Sentido da ordenação (padrão crescente).. valores: "asc", "desc". padrão: "asc"           |
| `page`     | query | integer | não         | Página.. padrão: 1. mín.: 1                                                               |
| `take`     | query | integer | não         | Itens por página (padrão 20, máximo 100).. padrão: 20. mín.: 1. máx.: 100                 |

Respostas:

- `200`: Página de mensagens rápidas. (MessagePresetList)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `200`:

```json
{
  "data": [
    {
      "id": "pR2sT",
      "company_id": "xK9pQ",
      "name": "Saudação",
      "content": "Olá, {{lead.first_name}}! Aqui é da Empresa Teste. Como posso ajudar?",
      "attachments": [],
      "created_at": "2026-11-03T15:00:00.000000Z",
      "updated_at": "2026-11-03T15:00:00.000000Z"
    },
    {
      "id": "uV5wX",
      "company_id": "xK9pQ",
      "name": "Tabela de preços",
      "content": "Segue a tabela, {{lead.name}}.",
      "attachments": [
        {
          "id": "yZ8aB",
          "mime_type": "application/pdf",
          "original_name": "tabela-precos.pdf",
          "processing": false,
          "error": null,
          "url": "https://api.convergefy.com.br/storage/signed/exemplo",
          "meta": {}
        }
      ],
      "created_at": "2026-11-10T11:30:00.000000Z",
      "updated_at": "2026-11-10T11:30:00.000000Z"
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/xK9pQ/message-presets?page=1",
    "last": "https://api.convergefy.com.br/api/companies/xK9pQ/message-presets?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/xK9pQ/message-presets",
    "per_page": 20,
    "to": 2,
    "total": 2
  }
}
```

### POST /message-presets

**Cria uma mensagem rápida**

Cria uma mensagem rápida da empresa. Nada é enviado a ninguém. Exige o perfil Cadastros: Administrar.

`content` pode trazer variáveis `{{lead.campo}}`: `name`, `first_name`, `last_name`, `phone`, `email`, `document`, `address`, `external_id`, ou `{{lead.custom_fields.<slug>}}` para campos personalizados. A API NÃO substitui as variáveis: guarda e devolve o texto cru, e o envio de mensagem também o manda como está. Quem constrói a tela deve trocá-las pelos dados do contato antes de enviar, e variável sem dado vira texto vazio.

Para anexar, envie o arquivo antes em `POST /uploads` com `context=preset`.

Corpo (`application/json`):

| Campo              | Tipo                    | Obrigatório | Descrição                                                                                                                                         |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`             | string                  | sim         | Nome único na empresa (repetido dá 422).. máx. 255 caracteres                                                                                     |
| `content`          | string \| null          | não         | Texto, ou legenda quando há anexo, até 65.535 caracteres. `null` ou ausente vira `""`.. máx. 65535 caracteres                                     |
| `storage_file_ids` | array de string \| null | não         | Ids de arquivos enviados com `POST /uploads` (`context=preset`), prontos e da empresa. A API aceita vários, mas a tela usa um anexo por mensagem. |

Exemplo:

```json
{
  "name": "Saudação",
  "content": "Olá, {{lead.first_name}}! Aqui é da Empresa Teste. Como posso ajudar?",
  "storage_file_ids": []
}
```

Respostas:

- `201`: Mensagem rápida criada, sem envelope `data`. (MessagePreset)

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
  "id": "pR2sT",
  "company_id": "xK9pQ",
  "name": "Saudação",
  "content": "Olá, {{lead.first_name}}! Aqui é da Empresa Teste. Como posso ajudar?",
  "attachments": [],
  "created_at": "2026-12-16T10:00:00.000000Z",
  "updated_at": "2026-12-16T10:00:00.000000Z"
}
```

### GET /message-presets/{messagePreset}

**Detalha uma mensagem rápida**

Devolve uma mensagem rápida com seus anexos, sem envelope `data`. O `content` vem cru, com as variáveis `{{lead.*}}` sem substituir.

Parâmetros:

| Parâmetro       | Onde | Tipo   | Obrigatório | Descrição              |
| --------------- | ---- | ------ | ----------- | ---------------------- |
| `messagePreset` | path | string | sim         | Id da mensagem rápida. |

Respostas:

- `200`: A mensagem rápida. (MessagePreset)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `404`: Não encontrado (404): a empresa do caminho não existe ou o usuário não participa dela, o recurso não existe nesta empresa, ou o id veio em formato inválido. Algumas rotas têm mensagem própria, descrita na operação.
  (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "id": "uV5wX",
  "company_id": "xK9pQ",
  "name": "Tabela de preços",
  "content": "Segue a tabela, {{lead.name}}.",
  "attachments": [
    {
      "id": "yZ8aB",
      "mime_type": "application/pdf",
      "original_name": "tabela-precos.pdf",
      "processing": false,
      "error": null,
      "url": "https://api.convergefy.com.br/storage/signed/exemplo",
      "meta": {}
    }
  ],
  "created_at": "2026-11-10T11:30:00.000000Z",
  "updated_at": "2026-11-10T11:30:00.000000Z"
}
```

### PUT /message-presets/{messagePreset}

**Edita uma mensagem rápida**

Altera nome, conteúdo e/ou anexos. `PUT` e `PATCH` se comportam igual: só as chaves enviadas mudam. Exige o perfil Cadastros: Administrar.

As variáveis `{{lead.*}}` continuam sendo responsabilidade de quem envia.

Parâmetros:

| Parâmetro       | Onde | Tipo   | Obrigatório | Descrição              |
| --------------- | ---- | ------ | ----------- | ---------------------- |
| `messagePreset` | path | string | sim         | Id da mensagem rápida. |

Corpo (`application/json`):

| Campo              | Tipo                    | Obrigatório | Descrição                                                                 |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------------------------- |
| `name`             | string                  | não         | Se enviado, não pode ser vazio e é único na empresa.. máx. 255 caracteres |
| `content`          | string \| null          | não         | `null` vira `""`.. máx. 65535 caracteres                                  |
| `storage_file_ids` | array de string \| null | não         | Se enviada, substitui todos os anexos. `[]` ou `null` remove todos.       |

Exemplo:

```json
{
  "name": "Saudação inicial",
  "content": "Bom dia, {{lead.first_name}}!"
}
```

Respostas:

- `200`: Mensagem rápida atualizada, sem envelope `data`. (MessagePreset)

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
  "id": "pR2sT",
  "company_id": "xK9pQ",
  "name": "Saudação inicial",
  "content": "Bom dia, {{lead.first_name}}!",
  "attachments": [],
  "created_at": "2026-11-03T15:00:00.000000Z",
  "updated_at": "2026-12-16T10:05:00.000000Z"
}
```

### PATCH /message-presets/{messagePreset}

**Edita uma mensagem rápida (PATCH)**

Idêntico ao `PUT`: altera só as chaves enviadas. Exige o perfil Cadastros: Administrar.

Parâmetros:

| Parâmetro       | Onde | Tipo   | Obrigatório | Descrição              |
| --------------- | ---- | ------ | ----------- | ---------------------- |
| `messagePreset` | path | string | sim         | Id da mensagem rápida. |

Corpo (`application/json`):

| Campo              | Tipo                    | Obrigatório | Descrição                                                                 |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------------------------- |
| `name`             | string                  | não         | Se enviado, não pode ser vazio e é único na empresa.. máx. 255 caracteres |
| `content`          | string \| null          | não         | `null` vira `""`.. máx. 65535 caracteres                                  |
| `storage_file_ids` | array de string \| null | não         | Se enviada, substitui todos os anexos. `[]` ou `null` remove todos.       |

Exemplo:

```json
{
  "content": "Bom dia, {{lead.first_name}}!"
}
```

Respostas:

- `200`: Mensagem rápida atualizada, sem envelope `data`. (MessagePreset)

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
  "id": "pR2sT",
  "company_id": "xK9pQ",
  "name": "Saudação",
  "content": "Bom dia, {{lead.first_name}}!",
  "attachments": [],
  "created_at": "2026-11-03T15:00:00.000000Z",
  "updated_at": "2026-12-16T10:05:00.000000Z"
}
```

### DELETE /message-presets/{messagePreset}

**Exclui uma mensagem rápida**

Exclui a mensagem rápida e a tira das favoritas de quem a favoritou. Exige o perfil Cadastros: Administrar.

Parâmetros:

| Parâmetro       | Onde | Tipo   | Obrigatório | Descrição              |
| --------------- | ---- | ------ | ----------- | ---------------------- |
| `messagePreset` | path | string | sim         | Id da mensagem rápida. |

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

## Arquivos

Anexos: dados do arquivo e link temporário para baixar ou exibir.

### GET /attachments/{attachment}

**Obter um anexo e a URL temporária de download**

Devolve os dados de um arquivo e, em `url`, um link temporário para baixar ou exibir o conteúdo. Serve para o `id` de `POST /chats/{chat}/uploads` e para os itens de `attachments` de uma mensagem.

A `url` não precisa de token, mas qualquer alteração nos parâmetros invalida a assinatura (403). Ela vale de 30 a 60 minutos e vencida responde 403: guarde o `id`, nunca a URL, e renove chamando este endpoint ou buscando a mensagem de novo. O download tem limite por minuto; em 429, respeite o `Retry-After`.

Arquivo recebido do contato ainda em download vem com `processing: true` e `url: null` (se falhar, `error` traz o motivo), e este endpoint responde 404 `Arquivo não disponível.`.

Parâmetros:

| Parâmetro    | Onde | Tipo   | Obrigatório | Descrição                                                                                 |
| ------------ | ---- | ------ | ----------- | ----------------------------------------------------------------------------------------- |
| `attachment` | path | string | sim         | Id do arquivo (`attachments[].id` das mensagens ou `id` de `POST /chats/{chat}/uploads`). |

Respostas:

- `200`: Arquivo pronto, com a URL temporária. (StorageFile)

- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)

- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)

- `403`: Sem permissão (403). Causas comuns:

- o e-mail do usuário dono do token ainda não foi verificado;

- falta a permissão exigida pela rota;

- a conversa não está ao alcance do usuário (veja a tag Conversas).
  (ErrorMessage)

- `404`: O id não existe nesta empresa, ou o arquivo ainda não está pronto (em processamento ou com erro). (ErrorMessage)

Exemplo de resposta `200`:

```json
{
  "mime_type": "application/pdf",
  "original_name": "proposta-comercial.pdf",
  "processing": false,
  "error": null,
  "url": "https://api.convergefy.com.br/api/storage/companies/Ab3x/attachments/WGVO?expires=1797451200&signature=711e68fa187725e5ae37e66e38af61394097e03fd2fdb7ef40d7b8c1337484da",
  "meta": null,
  "id": "WGVO"
}
```

### POST /uploads

**Enviar um arquivo para usar fora de uma conversa**

Grava um arquivo e devolve o `id` para usar em outro recurso. Hoje o uso documentado é o anexo de mensagem rápida: envie com `context=preset` e passe o `id` em `storage_file_ids`. Para anexo numa conversa, use `POST /chats/{chat}/uploads`.

Corpo (`multipart/form-data`):

| Campo     | Tipo            | Obrigatório | Descrição                                                                                                                    |
| --------- | --------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `file`    | string (binary) | sim         | O arquivo.                                                                                                                   |
| `context` | string          | sim         | Onde o arquivo será usado. `preset` = mensagem rápida.. valores: "preset", "lead", "message"                                 |
| `name`    | string \| null  | não         | Nome do arquivo; sem ele, vale o nome original.. máx. 512 caracteres                                                         |
| `type`    | string \| null  | não         | Tipo MIME; sem ele, é detectado pelo arquivo.                                                                                |
| `meta`    | object \| null  | não         | Dados de mídia opcionais: `width`, `height`, `seconds` (inteiros), `voice`, `gif_playback` (booleanos) e `waveform` (texto). |

Respostas:

- `201`: Arquivo gravado. (object)
- `401`: Não autenticado (401): token ausente, inválido ou revogado. Envie sempre `Accept: application/json`; sem ele a resposta de erro pode não vir em JSON.
  (ErrorMessage)
- `402`: Assinatura inativa (402). A empresa está sem assinatura ativa e todas as rotas dela ficam bloqueadas até regularizar no painel.
  (ErrorMessage)
- `422`: Dados inválidos (422). `errors` traz uma chave por campo com a lista de mensagens daquele campo (campos aninhados usam ponto, como `meta.width`, ou índice, como `items.0.name`). `message` é a primeira mensagem; havendo mais, vem com o sufixo `(e N outros erros)`. Regras de negócio que recusam o pedido usam o mesmo formato.
  (ValidationErrorBody)

Exemplo de resposta `201`:

```json
{
  "id": "WGVO"
}
```

## Modelos

### ChatStatus

Ciclo de vida do atendimento.

- `draft`: rascunho. A conversa foi aberta pela tela (`POST /chats` com `draft=true`) mas ninguém a usou; fica fora de `GET /chats` e de qualquer contagem. A primeira ação real a transforma em `waiting` (sem mensagem de status).
- `waiting`: na fila. Conversa nova, transferida (sempre volta a `waiting`) ou reaberta. Pode ter departamento e/ou atendente (atribuição sem ter começado a atender).
- `in_progress`: em atendimento. Sempre com atendente. Entra por `POST start` ou por envio de mensagem do atendente.
- `finished`: finalizada (`POST finish`). Uma mensagem do contato reabre a conversa para `waiting`.

Valores: `draft`, `waiting`, `in_progress`, `finished`

### ChatUser

Membro da empresa que atende a conversa ou enviou a mensagem: dados da conta da pessoa mais o `display_name` na empresa. `id` é o id do **usuário**, e não o `company_user_id`.

| Campo                     | Tipo                       | Obrigatório | Descrição                                                                               |
| ------------------------- | -------------------------- | ----------- | --------------------------------------------------------------------------------------- |
| `id`                      | string                     | não         | Id do usuário.                                                                          |
| `name`                    | string                     | não         |                                                                                         |
| `email`                   | string                     | não         |                                                                                         |
| `email_verified_at`       | string \| null (date-time) | não         |                                                                                         |
| `phone_number`            | string \| null             | não         |                                                                                         |
| `two_factor_confirmed_at` | string \| null (date-time) | não         |                                                                                         |
| `created_at`              | string (date-time)         | não         |                                                                                         |
| `updated_at`              | string (date-time)         | não         |                                                                                         |
| `deleted_at`              | string \| null (date-time) | não         |                                                                                         |
| `photo`                   | string \| null             | não         | URL assinada da foto, ou `null`.                                                        |
| `display_name`            | string \| null             | não         | Nome de exibição do membro na empresa, o que a tela mostra. Quando `null`, vale `name`. |

### MarkedUnread

Marcação manual de "não lida".

| Campo | Tipo               | Obrigatório | Descrição                                 |
| ----- | ------------------ | ----------- | ----------------------------------------- |
| `by`  | string             | sim         | Id do membro (`company_user`) que marcou. |
| `at`  | string (date-time) | sim         |                                           |

### WabaServiceWindow

Janela de atendimento aberta de uma conexão WABA. Enquanto `expires_at` não passa, a conexão pode enviar mensagem livre; depois, só template.

| Campo           | Tipo               | Obrigatório | Descrição                                                                                                                      |
| --------------- | ------------------ | ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id` | string             | sim         | Id da conexão WABA.                                                                                                            |
| `expires_at`    | string (date-time) | sim         | Quando a janela fecha (última mensagem do contato naquela conexão + 24h, ou o prazo informado pela Meta na janela de anúncio). |

### InstagramServiceWindow

Janela de resposta do Instagram numa conexão em que o contato já escreveu. Diferente do WABA, a entrada permanece mesmo vencida; o relógio decide o estado.

| Campo                    | Tipo                       | Obrigatório | Descrição                                                                                                |
| ------------------------ | -------------------------- | ----------- | -------------------------------------------------------------------------------------------------------- |
| `connection_id`          | string                     | sim         | Id da conexão Instagram.                                                                                 |
| `expires_at`             | string \| null (date-time) | não         | Fim das 24h de resposta livre.                                                                           |
| `human_agent_expires_at` | string \| null (date-time) | não         | Fim dos 7 dias em que só um atendente humano pode responder (tag `HUMAN_AGENT`, aplicada pelo servidor). |

### CustomFieldValue

Valor de campo personalizado do contato.

| Campo   | Tipo           | Obrigatório | Descrição                                   |
| ------- | -------------- | ----------- | ------------------------------------------- |
| `id`    | string \| null | não         | Id da definição do campo.                   |
| `slug`  | string         | não         |                                             |
| `label` | string         | não         |                                             |
| `type`  | string         | não         |                                             |
| `value` |                | não         | Valor cru; o tipo depende do tipo do campo. |

### LeadContact

Identidade do contato dentro da conversa (`Chat.lead`). É uma versão enxuta do contato (sem campos de atendimento); o recurso completo do CRM é descrito em outra área (`Lead`).

| Campo                | Tipo                      | Obrigatório | Descrição                                                                                                         |
| -------------------- | ------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------- |
| `id`                 | string                    | não         | Id do contato.                                                                                                    |
| `company_id`         | string                    | não         |                                                                                                                   |
| `phone`              | string \| null            | não         |                                                                                                                   |
| `name`               | string \| null            | não         |                                                                                                                   |
| `photo`              | string \| null            | não         | URL da foto do contato.                                                                                           |
| `email`              | string \| null            | não         |                                                                                                                   |
| `document`           | string \| null            | não         |                                                                                                                   |
| `external_id`        | string \| null            | não         |                                                                                                                   |
| `address`            | string \| null            | não         |                                                                                                                   |
| `waba_username`      | string \| null            | não         |                                                                                                                   |
| `instagram_username` | string \| null            | não         |                                                                                                                   |
| `tags`               | array de Tag              | não         |                                                                                                                   |
| `custom_fields`      | array de CustomFieldValue | não         |                                                                                                                   |
| `primary_clerk_id`   | string \| null            | não         | Id do membro responsável principal pelo contato. Sempre presente (nulo quando não há).                            |
| `ad_attribution`     | object \| null            | não         | Origem de anúncio da última atribuição do contato (área de rastreamento). Só vem quando a relação está carregada. |
| `created_at`         | string (date-time)        | não         |                                                                                                                   |
| `updated_at`         | string (date-time)        | não         |                                                                                                                   |

### Chat

Conversa (atendimento) entre um contato e a empresa. Os ids (`*_id`) são ids e **ficam ausentes** (não `null`) quando vazios, por exemplo `company_user_id` sem atendente. Os objetos aninhados `clerk`, `team`, `connection` e `last_message` também ficam ausentes quando não se aplicam ou não foram carregados naquela rota.

**Quem pode agir na conversa:** veja a descrição da tag Conversas. Não há permissão extra para enviar, transferir ou finalizar.

| Campo                           | Tipo                            | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ------------------------------- | ------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                            | string                          | não         | Id da conversa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `status`                        | ChatStatus                      | sim         | Ciclo de vida do atendimento. - `draft`: rascunho. A conversa foi aberta pela tela (`POST /chats` com `draft=true`) mas ninguém a usou; fica fora de `GET /chats` e de qualquer contagem. A primeira ação real a transforma em `waiting` (sem mensagem de status). - `waiting`: na fila. Conversa nova, transferida (sempre volta a `waiting`) ou reaberta. Pode ter departamento e/ou atendente (atribuição sem ter começado a atender). - `in_progress`: em atendimento. Sempre com atendente. Entra por `POST start` ou por envio de mensagem do atendente. - `finished`: finalizada (`POST finish`). Uma mensagem do contato reabre a conversa para `waiting`. . valores: "draft", "waiting", "in\_progress", "finished"                                                                                                                                                                                                     |
| `last_message_at`               | string \| null (date-time)      | não         | Data da última mensagem real (recebida ou enviada). Notas internas e eventos de sistema não contam.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `last_incoming_at`              | string \| null (date-time)      | não         | Data da última mensagem recebida do contato.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `last_message_type`             | string \| null                  | não         | Quem mandou a última mensagem real. `incoming` = a conversa aguarda resposta.. valores: "incoming", "outgoing", null                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `first_message_at`              | string \| null (date-time)      | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `messages_read_at`              | string \| null (date-time)      | não         | Cursor de leitura da conversa (compartilhado por todos os atendentes).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `unread_count`                  | integer                         | sim         | Mensagens recebidas depois do cursor `messages_read_at`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `marked_unread`                 | MarkedUnread \| null            | não         | Marcação manual de "não lida". Independe de `unread_count` e só `mark-read` a desfaz.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `waba_service_windows`          | array de WabaServiceWindow      | sim         | Janelas de 24h abertas agora, uma por conexão WABA. Sempre presente (vazio quando não há). Sem janela aberta, só template é aceito pela Meta.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `waba_free_entry_point_windows` | array de WabaServiceWindow      | sim         | Janelas gratuitas de anúncio (Click to WhatsApp) abertas agora. Sempre presente. Informativo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `instagram_service_windows`     | array de InstagramServiceWindow | sim         | Janelas de resposta do Instagram. Sempre presente.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `clerk`                         | ChatUser                        | não         | Membro da empresa que atende a conversa ou enviou a mensagem: dados da conta da pessoa mais o `display_name` na empresa. `id` é o id do **usuário**, e não o `company_user_id`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `team`                          | Team                            | não         | Departamento da empresa. No produto, "Departamento" (no código ainda chamado de `team`). Os campos opcionais dependem do endpoint (veja cada um).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `connection`                    | Connection                      | não         | Uma conexão (canal) de atendimento, como o `ConnectionResource` devolve. Credenciais da Meta nunca aparecem.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `connection_name`               | string \| null                  | sim         | Nome da conexão no momento em que a conversa foi criada. `null` indica conversa single-mode (sem conexão fixa); permanece mesmo se a conexão for excluída (aí `connection_id` some).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `last_message`                  | Message                         | não         | Mensagem da conversa. **Status de entrega (mensagens `outgoing`)**, lido pelas quatro flags: - pendente: `sent = false`, `error = false` (acabou de ser gravada; o provedor ainda não confirmou); - enviada: `sent = true` (o provedor aceitou; `uid` preenchido); - entregue: `delivered = true`; - lida: `read = true` (implica entregue; áudio tocado também conta); - falhou: `error = true`, com o motivo em `meta.error` (`MessageDeliveryError`). `error` tem precedência sobre as demais flags: na API Oficial a falha pode chegar **depois** do aceite (ex.: fora da janela de 24h), então `sent` pode ficar `true` junto com `error = true`. Em `incoming`, `internal` e `system` as flags não indicam entrega ao contato (`sent` e `delivered` vêm `true`, `read` é `false`). Campos de relação (`connection`, `clerk`, `replied_to`, `attachments`) aparecem só quando a rota os carrega. Ids vazios ficam ausentes. |
| `lead`                          | LeadContact                     | não         | Identidade do contato dentro da conversa (`Chat.lead`). É uma versão enxuta do contato (sem campos de atendimento); o recurso completo do CRM é descrito em outra área (`Lead`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `created_at`                    | string (date-time)              | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `updated_at`                    | string (date-time)              | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `company_user_id`               | string                          | não         | Id do membro (`company_user`) atendente. Ausente sem atendente.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `team_id`                       | string                          | não         | Id do departamento. Ausente sem departamento.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `company_id`                    | string                          | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `connection_id`                 | string                          | não         | Id da conexão fixa da conversa (modo multi). Ausente em conversa single-mode.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `selected_connection_id`        | string                          | não         | Linha escolhida na tela ao abrir a conversa em single-mode. Ausente quando ninguém escolheu.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `lead_id`                       | string                          | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

### ChatListResponse

| Campo   | Tipo                | Obrigatório | Descrição               |
| ------- | ------------------- | ----------- | ----------------------- |
| `data`  | array de Chat       | sim         |                         |
| `links` | ChatPaginationLinks | sim         |                         |
| `meta`  | ChatPaginationMeta  | sim         | Metadados da paginação. |

### ChatPaginationLinks

| Campo   | Tipo           | Obrigatório | Descrição |
| ------- | -------------- | ----------- | --------- |
| `first` | string \| null | não         |           |
| `last`  | string \| null | não         |           |
| `prev`  | string \| null | não         |           |
| `next`  | string \| null | não         |           |

### ChatPaginationMeta

Metadados da paginação.

| Campo            | Tipo            | Obrigatório | Descrição                                         |
| ---------------- | --------------- | ----------- | ------------------------------------------------- |
| `current_page`   | integer         | não         |                                                   |
| `from`           | integer \| null | não         |                                                   |
| `last_page`      | integer         | não         |                                                   |
| `path`           | string          | não         |                                                   |
| `per_page`       | integer         | não         |                                                   |
| `to`             | integer \| null | não         |                                                   |
| `total`          | integer         | não         |                                                   |
| `links`          | array de object | não         | Botões de paginação prontos (url, label, active). |
| `links[].url`    | string \| null  | não         |                                                   |
| `links[].label`  | string          | não         |                                                   |
| `links[].active` | boolean         | não         |                                                   |

### ChatCount

| Campo   | Tipo    | Obrigatório | Descrição |
| ------- | ------- | ----------- | --------- |
| `count` | integer | sim         |           |

### ChatQueueSummary

Contagem das filas abertas (conversas, não mensagens). `finished` não entra. As duas chaves sempre existem.

| Campo         | Tipo            | Obrigatório | Descrição |
| ------------- | --------------- | ----------- | --------- |
| `waiting`     | ChatQueueCounts | sim         |           |
| `in_progress` | ChatQueueCounts | sim         |           |

### ChatQueueCounts

| Campo        | Tipo    | Obrigatório | Descrição                                         |
| ------------ | ------- | ----------- | ------------------------------------------------- |
| `total`      | integer | sim         |                                                   |
| `unread`     | integer | sim         | Com mensagem não lida ou marcadas como não lidas. |
| `unanswered` | integer | sim         | Sem resposta (última mensagem real é do contato). |

### OpenChatRequest

| Campo           | Tipo           | Obrigatório | Descrição                                              |
| --------------- | -------------- | ----------- | ------------------------------------------------------ |
| `lead_id`       | string         | sim         | Contato.                                               |
| `connection_id` | string \| null | não         | Conexão da conversa.                                   |
| `draft`         | boolean        | não         | Cria como rascunho, fora da lista até a primeira ação. |

### TransferChatRequest

Pelo menos um dos dois campos é obrigatório.

| Campo             | Tipo           | Obrigatório | Descrição                |
| ----------------- | -------------- | ----------- | ------------------------ |
| `team_id`         | string \| null | não         | Departamento de destino. |
| `company_user_id` | string \| null | não         | Atendente de destino.    |

### MarkChatReadRequest

| Campo       | Tipo                       | Obrigatório | Descrição                                                        |
| ----------- | -------------------------- | ----------- | ---------------------------------------------------------------- |
| `timestamp` | string \| null (date-time) | não         | Lida até este instante. Sem ele, até a última mensagem recebida. |

### ChatPresenceRequest

| Campo              | Tipo            | Obrigatório | Descrição                                                                                                               |
| ------------------ | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| `connection_id`    | string          | sim         | Conexão da conversa.                                                                                                    |
| `presence`         | string          | sim         | `composing` (digitando), `recording` (gravando áudio) ou `paused` (parou).. valores: "composing", "recording", "paused" |
| `duration_seconds` | integer \| null | não         | Segundos que o indicador fica visível sem novo sinal.. mín.: 1. máx.: 15                                                |

### ChatUploadRequest

| Campo               | Tipo            | Obrigatório | Descrição                                                                      |
| ------------------- | --------------- | ----------- | ------------------------------------------------------------------------------ |
| `file`              | string (binary) | sim         | O arquivo.                                                                     |
| `type`              | string \| null  | não         | MIME a gravar, no lugar do detectado.                                          |
| `name`              | string \| null  | não         | Nome original a gravar, no lugar do nome do arquivo.                           |
| `meta`              | object          | não         | Marcadores de mídia, em multipart como `meta[voice]=true`, `meta[seconds]=12`. |
| `meta.width`        | integer         | não         |                                                                                |
| `meta.height`       | integer         | não         |                                                                                |
| `meta.seconds`      | integer         | não         |                                                                                |
| `meta.voice`        | boolean         | não         | Áudio enviado como nota de voz (PTT).                                          |
| `meta.waveform`     | string          | não         |                                                                                |
| `meta.gif_playback` | boolean         | não         | Imagem enviada como GIF animado.                                               |

### ChatUploadResponse

| Campo | Tipo   | Obrigatório | Descrição                                                                    |
| ----- | ------ | ----------- | ---------------------------------------------------------------------------- |
| `id`  | string | sim         | Id do arquivo, para usar como `storage_file_id` (ou `header_media_file_id`). |

### InteractiveItemInput

| Campo          | Tipo                 | Obrigatório | Descrição                                                                             |
| -------------- | -------------------- | ----------- | ------------------------------------------------------------------------------------- |
| `type`         | string               | sim         | valores: "quick\_reply", "cta\_url", "cta\_copy", "cta\_call"                         |
| `display_text` | string               | sim         | máx. 20 caracteres                                                                    |
| `id`           | string \| null       | não         | Obrigatório em `quick_reply`. Único entre os botões da mensagem.. máx. 256 caracteres |
| `url`          | string \| null (uri) | não         | Obrigatório em `cta_url`.                                                             |
| `copy_code`    | string \| null       | não         | Obrigatório em `cta_copy`.                                                            |
| `phone_number` | string \| null       | não         | Obrigatório em `cta_call`.                                                            |

### InteractiveRowInput

| Campo         | Tipo           | Obrigatório | Descrição                                   |
| ------------- | -------------- | ----------- | ------------------------------------------- |
| `title`       | string         | sim         | máx. 24 caracteres                          |
| `description` | string \| null | não         | máx. 72 caracteres                          |
| `row_id`      | string         | sim         | Único em toda a lista.. máx. 200 caracteres |

### InteractiveSectionInput

| Campo   | Tipo                         | Obrigatório | Descrição          |
| ------- | ---------------------------- | ----------- | ------------------ |
| `title` | string                       | sim         | máx. 24 caracteres |
| `rows`  | array de InteractiveRowInput | sim         | mín. 1 itens       |

### InteractiveMessageInput

Menu interativo (somente conexão Zap). Dois formatos:

- `kind = buttons`: obrigatórios `body` (até 1024) e `items` (1 a 3 botões). Opcionais `header_title` (até 60) e `footer` (até 60).
- `kind = list`: obrigatórios `button_text` (até 20) e `sections` (1 a 10 seções, no máximo 10 linhas no total); informe `title` (até 60) e/ou `description` (até 4096), ao menos um.

| Campo          | Tipo                             | Obrigatório | Descrição                   |
| -------------- | -------------------------------- | ----------- | --------------------------- |
| `kind`         | string                           | sim         | valores: "buttons", "list"  |
| `header_title` | string \| null                   | não         | máx. 60 caracteres          |
| `body`         | string \| null                   | não         | máx. 1024 caracteres        |
| `footer`       | string \| null                   | não         | máx. 60 caracteres          |
| `items`        | array de InteractiveItemInput    | não         | mín. 1 itens. máx. 3 itens  |
| `title`        | string \| null                   | não         | máx. 60 caracteres          |
| `description`  | string \| null                   | não         | máx. 4096 caracteres        |
| `button_text`  | string \| null                   | não         | máx. 20 caracteres          |
| `sections`     | array de InteractiveSectionInput | não         | mín. 1 itens. máx. 10 itens |

### SharedContactInput

Cartão de contato a compartilhar.

| Campo               | Tipo            | Obrigatório | Descrição                                                |
| ------------------- | --------------- | ----------- | -------------------------------------------------------- |
| `name`              | string          | sim         | máx. 512 caracteres                                      |
| `phones`            | array de object | não         |                                                          |
| `phones[].number`   | string          | sim         | máx. 64 caracteres                                       |
| `phones[].wa_id`    | string \| null  | não         | máx. 32 caracteres                                       |
| `phones[].label`    | string \| null  | não         | máx. 64 caracteres                                       |
| `emails`            | array de object | não         |                                                          |
| `emails[].address`  | string          | sim         | máx. 255 caracteres                                      |
| `emails[].label`    | string \| null  | não         | máx. 64 caracteres                                       |
| `addresses`         | array de object | não         |                                                          |
| `addresses[].line`  | string          | sim         | máx. 512 caracteres                                      |
| `addresses[].label` | string \| null  | não         | máx. 64 caracteres                                       |
| `urls`              | array de object | não         |                                                          |
| `urls[].url`        | string          | sim         | máx. 2048 caracteres                                     |
| `urls[].label`      | string \| null  | não         | máx. 64 caracteres                                       |
| `org`               | object \| null  | não         |                                                          |
| `org.company`       | string \| null  | não         | máx. 255 caracteres                                      |
| `org.department`    | string \| null  | não         | máx. 255 caracteres                                      |
| `org.title`         | string \| null  | não         | máx. 255 caracteres                                      |
| `birthday`          | string \| null  | não         | Texto livre (aceita datas parciais).. máx. 32 caracteres |

### SendChatMessageRequest

Corpo de `POST /chats/{chat}/messages`. Combinações: texto (`content`), mídia (`storage_file_id` + `content` opcional), `contacts` ou `interactive` (cada um exclusivo, ver descrição da operação), ou nota interna (`type = internal`).

| Campo                 | Tipo                                | Obrigatório | Descrição                                                                                                                            |
| --------------------- | ----------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `type`                | string \| null                      | não         | Use `internal` para nota interna. Qualquer outro valor (ou vazio) é envio normal ao contato.. máx. 32 caracteres                     |
| `connection_id`       | string \| null                      | não         | Conexão de envio. Obrigatório, exceto em nota interna.                                                                               |
| `content`             | string \| null                      | não         | Texto da mensagem, ou legenda quando há `storage_file_id`. Até 4096 caracteres (1024 com mídia).. máx. 4096 caracteres               |
| `storage_file_id`     | string \| null                      | não         | Arquivo enviado por `POST /chats/{chat}/uploads`.                                                                                    |
| `reply_to_message_id` | string \| null                      | não         | Mensagem a citar (mesma conversa e conexão, com `uid` confirmado).                                                                   |
| `link_preview`        | boolean                             | não         | `false` desliga a prévia do primeiro link. Só vale para texto.                                                                       |
| `client_op_id`        | string \| null (uuid)               | não         | UUID gerado pelo cliente, gravado em `meta.client_op_id` para casar a mensagem otimista com a real. Não há deduplicação no servidor. |
| `interactive`         | InteractiveMessageInput \| null     | não         |                                                                                                                                      |
| `contacts`            | array de SharedContactInput \| null | não         | mín. 1 itens. máx. 257 itens                                                                                                         |
| `ptt`                 | boolean \| null                     | não         | Aceito, mas ignorado. Para nota de voz use `meta.voice` no upload.                                                                   |
| `gif_playback`        | boolean \| null                     | não         | Aceito, mas ignorado. Para GIF use `meta.gif_playback` no upload.                                                                    |

### TemplateSendParameter

Valor de uma variável de template, no formato da Cloud API da Meta.

| Campo                | Tipo   | Obrigatório | Descrição                                                                                     |
| -------------------- | ------ | ----------- | --------------------------------------------------------------------------------------------- |
| `type`               | string | sim         | valores: "text", "image", "video", "document", "location", "coupon\_code"                     |
| `text`               | string | não         | Valor da variável (`type = text`).                                                            |
| `parameter_name`     | string | não         | Nome da variável, para templates com variáveis nomeadas (`{{nome}}`). Obrigatório nesse caso. |
| `coupon_code`        | string | não         | Código a copiar (`type = coupon_code`, botão `copy_code`).                                    |
| `image`              | object | não         | Mídia do cabeçalho (`type = image`). Informe `link` (URL pública) ou `id` (media id da Meta). |
| `image.link`         | string | não         |                                                                                               |
| `image.id`           | string | não         |                                                                                               |
| `video`              | object | não         |                                                                                               |
| `video.link`         | string | não         |                                                                                               |
| `video.id`           | string | não         |                                                                                               |
| `document`           | object | não         |                                                                                               |
| `document.link`      | string | não         |                                                                                               |
| `document.id`        | string | não         |                                                                                               |
| `location`           | object | não         |                                                                                               |
| `location.latitude`  | string | não         |                                                                                               |
| `location.longitude` | string | não         |                                                                                               |
| `location.name`      | string | não         |                                                                                               |
| `location.address`   | string | não         |                                                                                               |

### TemplateSendComponent

Componente de envio da Cloud API. O texto fixo do template não é reenviado; só os valores das variáveis.

| Campo        | Tipo                           | Obrigatório | Descrição                                                                                |
| ------------ | ------------------------------ | ----------- | ---------------------------------------------------------------------------------------- |
| `type`       | string                         | sim         | Comparado sem diferenciar maiúsculas de minúsculas.. valores: "header", "body", "button" |
| `sub_type`   | string                         | não         | Só em `type = button`.. valores: "url", "copy\_code"                                     |
| `index`      | string                         | não         | Só em `type = button`. Posição do botão no template, a partir de `"0"`.                  |
| `parameters` | array de TemplateSendParameter | não         |                                                                                          |

### SendChatTemplateRequest

Corpo de `POST /chats/{chat}/templates`. A definição do template (parâmetros esperados) é descrita pelo schema `WabaTemplate`.

| Campo                  | Tipo                                   | Obrigatório | Descrição                                                                                                                                  |
| ---------------------- | -------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `connection_id`        | string                                 | sim         | Conexão WABA.                                                                                                                              |
| `name`                 | string                                 | sim         | Nome do template, igual ao `name` de `WabaTemplate`.                                                                                       |
| `language`             | string                                 | sim         | Idioma do template, igual ao `language` de `WabaTemplate` (ex.: `pt_BR`).. máx. 255 caracteres                                             |
| `components`           | array de TemplateSendComponent \| null | não         | Valores das variáveis. Omitir para template sem variáveis.                                                                                 |
| `header_media_file_id` | string \| null                         | não         | Arquivo enviado por `POST /chats/{chat}/uploads` para o cabeçalho de mídia (IMAGE, VIDEO, DOCUMENT). Exclusivo com um componente `header`. |
| `client_op_id`         | string \| null (uuid)                  | não         |                                                                                                                                            |

### EditChatMessageRequest

| Campo     | Tipo           | Obrigatório | Descrição                                                                                                                                           |
| --------- | -------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `content` | string \| null | sim         | Novo texto. Texto: obrigatório, até 4096. Mídia: a chave precisa estar presente; até 1024, e `null` ou vazio apaga a legenda.. máx. 4096 caracteres |

### MessageType

- `incoming`: recebida do contato.
- `outgoing`: enviada pela empresa (atendente, automação, agente de IA, agendamento ou eco do aparelho).
- `internal`: nota interna, visível só para a equipe.
- `system`: evento da plataforma (mudança de status/transferência, falha de agendamento). O texto vem pronto em `content`; em mudança de status o `meta` traz `actor`, `src`, `dst`, `old_status` e `new_status`.

Valores: `incoming`, `outgoing`, `internal`, `system`

### MessageTranscription

Transcrição de um áudio.

| Campo   | Tipo           | Obrigatório | Descrição                                           |
| ------- | -------------- | ----------- | --------------------------------------------------- |
| `state` | string         | sim         | valores: "missing", "processing", "ready", "failed" |
| `text`  | string \| null | sim         |                                                     |
| `error` | string \| null | sim         |                                                     |

### MessageAttachment

Arquivo anexado a uma mensagem (resumo do arquivo armazenado).

| Campo           | Tipo                 | Obrigatório | Descrição                                                                               |
| --------------- | -------------------- | ----------- | --------------------------------------------------------------------------------------- |
| `id`            | string               | sim         | Id do arquivo.                                                                          |
| `mime_type`     | string               | sim         |                                                                                         |
| `original_name` | string \| null       | não         |                                                                                         |
| `processing`    | boolean              | sim         | `true` enquanto o arquivo ainda está sendo processado.                                  |
| `error`         | string \| null       | sim         | Motivo da falha de processamento.                                                       |
| `url`           | string \| null       | sim         | URL assinada e temporária para exibir ou baixar. Renove relendo a mensagem.             |
| `meta`          | object \| null       | sim         | Metadados da mídia (`width`, `height`, `seconds`, `voice`, `waveform`, `gif_playback`). |
| `transcription` | MessageTranscription | não         | Transcrição de um áudio.                                                                |

### MessageQuote

Versão enxuta da mensagem citada (`Message.replied_to`). Mesmos campos de `Message`, sem `replied_to`, `mentions`, `chat_id` e `connection` aninhada.

| Campo                | Tipo                       | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------- | -------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                 | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `type`               | MessageType                | não         | - `incoming`: recebida do contato. - `outgoing`: enviada pela empresa (atendente, automação, agente de IA, agendamento ou eco do aparelho). - `internal`: nota interna, visível só para a equipe. - `system`: evento da plataforma (mudança de status/transferência, falha de agendamento). O texto vem pronto em `content`; em mudança de status o `meta` traz `actor`, `src`, `dst`, `old_status` e `new_status`. . valores: "incoming", "outgoing", "internal", "system" |
| `content`            | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `content_restricted` | boolean                    | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `uid`                | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `meta`               | object \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `sent`               | boolean                    | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `read`               | boolean                    | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `delivered`          | boolean                    | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `error`              | boolean                    | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `revoked_at`         | string \| null (date-time) | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `edited_at`          | string \| null (date-time) | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `attachments`        | array de MessageAttachment | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `date`               | string \| null (date-time) | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `connection_phone`   | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `connection_name`    | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `company_user_name`  | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `created_at`         | string (date-time)         | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `clerk`              | ChatUser                   | não         | Membro da empresa que atende a conversa ou enviou a mensagem: dados da conta da pessoa mais o `display_name` na empresa. `id` é o id do **usuário**, e não o `company_user_id`.                                                                                                                                                                                                                                                                                             |
| `company_id`         | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `lead_id`            | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `connection_id`      | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `company_user_id`    | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

### Message

Mensagem da conversa.

**Status de entrega (mensagens `outgoing`)**, lido pelas quatro flags:

- pendente: `sent = false`, `error = false` (acabou de ser gravada; o provedor ainda não confirmou);
- enviada: `sent = true` (o provedor aceitou; `uid` preenchido);
- entregue: `delivered = true`;
- lida: `read = true` (implica entregue; áudio tocado também conta);
- falhou: `error = true`, com o motivo em `meta.error` (`MessageDeliveryError`). `error` tem precedência sobre as demais flags: na API Oficial a falha pode chegar **depois** do aceite (ex.: fora da janela de 24h), então `sent` pode ficar `true` junto com `error = true`.

Em `incoming`, `internal` e `system` as flags não indicam entrega ao contato (`sent` e `delivered` vêm `true`, `read` é `false`).

Campos de relação (`connection`, `clerk`, `replied_to`, `attachments`) aparecem só quando a rota os carrega. Ids vazios ficam ausentes.

| Campo                | Tipo                       | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------- | -------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                 | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `type`               | MessageType                | sim         | - `incoming`: recebida do contato. - `outgoing`: enviada pela empresa (atendente, automação, agente de IA, agendamento ou eco do aparelho). - `internal`: nota interna, visível só para a equipe. - `system`: evento da plataforma (mudança de status/transferência, falha de agendamento). O texto vem pronto em `content`; em mudança de status o `meta` traz `actor`, `src`, `dst`, `old_status` e `new_status`. . valores: "incoming", "outgoing", "internal", "system"                                                              |
| `content`            | string \| null             | não         | Texto, ou legenda de mídia. `null` quando `content_restricted`. Mensagem de template enviada tem `waba_template__<nome>__<idioma>` e o texto renderizado fica em `meta.template`.                                                                                                                                                                                                                                                                                                                                                        |
| `content_restricted` | boolean                    | sim         | `true` quando a conexão da mensagem é restrita para o usuário: `content`, `meta` e `attachments` vêm vazios.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `uid`                | string \| null             | não         | Id da mensagem no provedor (ex.: `wamid...`). `null` até o provedor confirmar o envio. Necessário para citar, editar e apagar.                                                                                                                                                                                                                                                                                                                                                                                                           |
| `meta`               | object \| null             | não         | Dados extras livres, dependem do tipo e do canal. Chaves comuns: `origin` (`MessageOrigin`), `client_op_id`, `error` (`MessageDeliveryError`), `replied_to_uid`, `link_preview` (`false` quando desligada), `template` (snapshot do template WABA enviado: `name`, `language`, `category`, `sub_category`, `components`), `contacts` (cartões de contato), `interactive` (menu enviado), `sent_by_automation` (`{automation_id, automation_name}`) e, em mensagem `system` de status, `actor`, `src`, `dst`, `old_status`, `new_status`. |
| `mentions`           | array de object            | não         | Quem a mensagem menciona (só quando resolvido pelo servidor).                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `sent`               | boolean                    | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `read`               | boolean                    | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `delivered`          | boolean                    | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `error`              | boolean                    | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `revoked_at`         | string \| null (date-time) | não         | Preenchido quando a mensagem foi apagada para todos (a mensagem permanece na lista).                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `edited_at`          | string \| null (date-time) | não         | Momento da última edição aplicada pelo WhatsApp.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `attachments`        | array de MessageAttachment | sim         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `date`               | string \| null (date-time) | não         | Horário da mensagem no provedor, truncado ao segundo. É o eixo de ordenação da conversa.                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `connection_phone`   | string \| null             | não         | Telefone da conexão no momento da mensagem.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `connection_name`    | string \| null             | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `company_user_name`  | string \| null             | não         | Nome de quem enviou pelo Convergefy. Ausente/nulo quando enviada pelo aparelho.                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `created_at`         | string (date-time)         | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `connection`         | Connection                 | não         | Uma conexão (canal) de atendimento, como o `ConnectionResource` devolve. Credenciais da Meta nunca aparecem.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `clerk`              | ChatUser                   | não         | Membro da empresa que atende a conversa ou enviou a mensagem: dados da conta da pessoa mais o `display_name` na empresa. `id` é o id do **usuário**, e não o `company_user_id`.                                                                                                                                                                                                                                                                                                                                                          |
| `replied_to`         | MessageQuote               | não         | Versão enxuta da mensagem citada (`Message.replied_to`). Mesmos campos de `Message`, sem `replied_to`, `mentions`, `chat_id` e `connection` aninhada.                                                                                                                                                                                                                                                                                                                                                                                    |
| `company_id`         | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `chat_id`            | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `lead_id`            | string                     | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `connection_id`      | string                     | não         | Conexão pela qual a mensagem trafegou. Ausente em nota interna e evento de sistema.                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `company_user_id`    | string                     | não         | Membro que enviou. Ausente quando não há atendente humano.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

### MessageListResponse

| Campo        | Tipo             | Obrigatório | Descrição                                                                                        |
| ------------ | ---------------- | ----------- | ------------------------------------------------------------------------------------------------ |
| `data`       | array de Message | sim         | Mensagens, da mais nova para a mais antiga.                                                      |
| `meta`       | object           | sim         |                                                                                                  |
| `meta.older` | string \| null   | sim         | Id da mensagem mais antiga da janela, para `before=`. `null` quando não há mais histórico.       |
| `meta.newer` | string \| null   | sim         | Id da mensagem mais nova da janela, para `after=`. `null` quando não há mais mensagens recentes. |

### ScheduledMessageType

Valores: `text`, `media`, `message_preset`, `internal_note`, `waba_template`

### ScheduledMessage

Mensagem agendada pendente.

| Campo                    | Tipo                       | Obrigatório | Descrição                                                                                   |
| ------------------------ | -------------------------- | ----------- | ------------------------------------------------------------------------------------------- |
| `id`                     | string                     | sim         |                                                                                             |
| `type`                   | ScheduledMessageType       | sim         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template"             |
| `content`                | string \| null             | não         |                                                                                             |
| `link_preview`           | boolean                    | sim         | `false` quando a prévia do link foi desligada.                                              |
| `scheduled_at`           | string (date-time)         | sim         | Instante do envio (ISO 8601, devolvido com offset `+00:00`).                                |
| `waba_template_name`     | string \| null             | não         |                                                                                             |
| `waba_template_language` | string \| null             | não         |                                                                                             |
| `template_components`    | array de object \| null    | não         | Componentes gravados (formato de envio da Cloud API), quando o template foi agendado assim. |
| `template_params`        | object \| null             | não         | Mapa achatado de variáveis, quando o template foi agendado assim.                           |
| `message_preset`         | MessagePreset \| null      | não         |                                                                                             |
| `attachments`            | array de MessageAttachment | sim         | Arquivos anexados (mídia) ou o arquivo do cabeçalho do template.                            |
| `created_at`             | string (date-time)         | não         |                                                                                             |
| `updated_at`             | string (date-time)         | não         |                                                                                             |
| `company_id`             | string                     | não         |                                                                                             |
| `chat_id`                | string                     | não         |                                                                                             |
| `connection_id`          | string                     | não         |                                                                                             |
| `company_user_id`        | string                     | não         | Membro que criou o agendamento.                                                             |
| `message_preset_id`      | string                     | não         | Ausente quando não há mensagem rápida.                                                      |

### ScheduledMessageListResponse

| Campo   | Tipo                      | Obrigatório | Descrição               |
| ------- | ------------------------- | ----------- | ----------------------- |
| `data`  | array de ScheduledMessage | sim         |                         |
| `links` | ChatPaginationLinks       | sim         |                         |
| `meta`  | ChatPaginationMeta        | sim         | Metadados da paginação. |

### CreateScheduledMessageRequest

| Campo                    | Tipo                                   | Obrigatório | Descrição                                                                                                                 |
| ------------------------ | -------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| `scheduled_at`           | string                                 | sim         | UTC, exatamente `YYYY-MM-DDTHH:MM:SSZ`. No futuro e até 365 dias à frente.                                                |
| `connection_id`          | string                                 | sim         | Conexão do envio. Não pode ser Instagram; em `waba_template`, precisa ser WABA.                                           |
| `type`                   | ScheduledMessageType                   | sim         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template"                                           |
| `content`                | string \| null                         | não         | Obrigatório em `text` e `internal_note`. Em `media`, legenda opcional.. máx. 65535 caracteres                             |
| `link_preview`           | boolean                                | não         | `false` desliga a prévia do link.                                                                                         |
| `message_preset_id`      | string \| null                         | não         | Obrigatório em `message_preset`.                                                                                          |
| `storage_file_ids`       | array de string \| null                | não         | Obrigatório em `media`; não aceito em `waba_template`. Sem repetição.                                                     |
| `waba_template_name`     | string \| null                         | não         | Obrigatório em `waba_template`.. máx. 512 caracteres                                                                      |
| `waba_template_language` | string \| null                         | não         | Obrigatório em `waba_template`.. máx. 255 caracteres                                                                      |
| `template_components`    | array de TemplateSendComponent \| null | não         | Valores no formato de envio da Cloud API (ver `TemplateSendComponent`). Exclusivo com `template_params`.                  |
| `template_params`        | object \| null                         | não         | Mapa achatado de chave para texto, resolvido no envio (aceita variáveis do contato). Exclusivo com `template_components`. |
| `header_media_file_id`   | string \| null                         | não         | Arquivo do cabeçalho de mídia do template. Exclusivo com cabeçalho de texto.                                              |

### UpdateScheduledMessageRequest

Todos os campos são opcionais; só os enviados mudam. Mesmos formatos e limites de `CreateScheduledMessageRequest`.

| Campo                    | Tipo                                   | Obrigatório | Descrição                                                                       |
| ------------------------ | -------------------------------------- | ----------- | ------------------------------------------------------------------------------- |
| `scheduled_at`           | string                                 | não         | UTC, exatamente `YYYY-MM-DDTHH:MM:SSZ`.                                         |
| `connection_id`          | string                                 | não         |                                                                                 |
| `type`                   | ScheduledMessageType                   | não         | valores: "text", "media", "message\_preset", "internal\_note", "waba\_template" |
| `content`                | string \| null                         | não         | máx. 65535 caracteres                                                           |
| `link_preview`           | boolean                                | não         |                                                                                 |
| `message_preset_id`      | string \| null                         | não         |                                                                                 |
| `storage_file_ids`       | array de string \| null                | não         | Substitui toda a lista de anexos.                                               |
| `waba_template_name`     | string \| null                         | não         |                                                                                 |
| `waba_template_language` | string \| null                         | não         |                                                                                 |
| `template_components`    | array de TemplateSendComponent \| null | não         |                                                                                 |
| `template_params`        | object \| null                         | não         |                                                                                 |
| `header_media_file_id`   | string \| null                         | não         |                                                                                 |

### Connection

Uma conexão (canal) de atendimento, como o `ConnectionResource` devolve. Credenciais da Meta nunca aparecem.

| Campo                            | Tipo                          | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------- | ----------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                             | string                        | sim         | Id da conexão.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `company_id`                     | string                        | não         | Id da empresa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `team_id`                        | string                        | não         | Id do departamento vinculado. A chave só existe quando há departamento.                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `ai_agent_id`                    | string                        | não         | Id do agente de IA vinculado. A chave só existe quando há vínculo (sem vínculo, ausente, nunca `null`).                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `type`                           | string                        | sim         | `zap` é o WhatsApp Web, `waba` é a API Oficial do WhatsApp e `instagram` é o Direct do Instagram.. valores: "zap", "waba", "instagram"                                                                                                                                                                                                                                                                                                                                                                                                     |
| `name`                           | string                        | sim         | Nome dado à conexão pela empresa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `phone`                          | string \| null                | não         | Telefone da conta, só dígitos com DDI (ex. `5511999990000`). `null` no Instagram ou antes de conectar.                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `wa_lid`                         | string \| null                | não         | Identificador interno da conta WhatsApp por trás da conexão. `null` na API Oficial, no Instagram ou enquanto nunca conectou.                                                                                                                                                                                                                                                                                                                                                                                                               |
| `status`                         | string                        | sim         | Status do canal. A caixa depende do canal: `zap` em minúsculas (`disconnected`, `provisioning`, `qr_code`, `connecting`, `connected`, `disconnecting`); `waba` e `instagram` em MAIÚSCULAS (ex. `CONNECTED`, `DISCONNECTED`, `TOKEN_INVALID`; na API Oficial também `UNKNOWN`, `PENDING`, `FLAGGED`, `RESTRICTED`, `RATE_LIMITED`, `BANNED`, `UNVERIFIED`, `VERIFIED`, `MIGRATED`, `DELETED`). Para decidir se pode enviar, use `connected`.                                                                                               |
| `connected`                      | boolean                       | sim         | A conexão está pronta para enviar. Prefira este campo a comparar `status`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `sending_restriction`            | object \| null                | não         | Restrição de envio imposta pelo WhatsApp numa conexão `zap` ligada (a conexão responde a quem já conversa, mas não inicia conversa nova). `null` quando não há restrição, e sempre `null` em `waba` e `instagram`. Não confundir com `restricted`, que é o acesso do membro.                                                                                                                                                                                                                                                               |
| `sending_restriction.until`      | string \| null (date-time)    | não         | Fim da restrição informado pelo WhatsApp. `null` quando ele não informa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `sending_restriction.expires_at` | string \| null (date-time)    | não         | Quando a restrição deixa de valer sem aviso nenhum. `null` quando só um evento novo a encerra.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `external_id`                    | string \| null                | não         | Identificador no provedor. Na API Oficial é o `phone_number_id` da Meta. Numa conexão excluída recebe o sufixo `__deleted_<id>`.                                                                                                                                                                                                                                                                                                                                                                                                           |
| `waba_id`                        | string \| null                | não         | Identificador da conta WhatsApp Business (WABA) na Meta. `null` fora da API Oficial.                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `config`                         | object                        | não         | Configuração do provedor desta conexão, já desembrulhada. No `zap`: `processes_groups` (boolean, a conexão processa mensagens de grupo) e `restrict_new_groups` (boolean, grupos novos nascem restritos). Pode ser `{}`.                                                                                                                                                                                                                                                                                                                   |
| `meta`                           | object \| null                | não         | Dados do provedor. Formato livre e varia por canal; sem as credenciais. `zap`: sub-objeto `zap` com estado da instância (`qr`, `device_jid`, `device_name`, `last_error_code`...). `waba`: `business_id`, `business_name`, `waba_name`, `phone` (com `display_phone_number`, `verification_status`, `quality_rating`, `verified_name`, `health_status`), `last_error` (última recusa da Meta, com `code`, `reason`, `source` e `at`) e `history_sync`. `instagram`: `username` e `profile_picture_url`. Não dependa de chaves além dessas. |
| `photo`                          | string \| null                | não         | URL da foto da conta. Só o Instagram tem foto; nos outros canais é `null`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `status_updated_at`              | string \| null (date-time)    | não         | Quando o status mudou pela última vez. `null` se nunca mudou.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `created_at`                     | string (date-time)            | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `updated_at`                     | string (date-time)            | não         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `deleted_at`                     | string \| null (date-time)    | não         | Preenchido numa conexão excluída (só aparece com `include_deleted=true`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `team`                           | Team                          | não         | Departamento da empresa. No produto, "Departamento" (no código ainda chamado de `team`). Os campos opcionais dependem do endpoint (veja cada um).                                                                                                                                                                                                                                                                                                                                                                                          |
| `restricted`                     | boolean                       | não         | `true` quando a pessoa autenticada NÃO pode usar esta conexão (restrição de acesso por membro). A conexão aparece na lista de qualquer forma. Ausente quando a requisição não tem pessoa autenticada.                                                                                                                                                                                                                                                                                                                                      |
| `chat`                           | ConnectionChatPreview \| null | não         | Só existe com `include_chat_with_lead_id`. A conversa do contato nesta conexão, ou `null` se não há.                                                                                                                                                                                                                                                                                                                                                                                                                                       |

### ConnectionChatPreview

Prévia enxuta da conversa (contato, conexão) no seletor de conexão. Não traz mensagens nem contato.

| Campo              | Tipo                       | Obrigatório | Descrição                                                                                                                      |
| ------------------ | -------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `id`               | string                     | não         | Id da conversa.                                                                                                                |
| `company_id`       | string                     | não         |                                                                                                                                |
| `lead_id`          | string                     | não         | Id do contato.                                                                                                                 |
| `connection_id`    | string                     | não         |                                                                                                                                |
| `company_user_id`  | string                     | não         | Id do membro responsável. A chave só existe quando há responsável.                                                             |
| `team_id`          | string                     | não         | Id do departamento. A chave só existe quando há departamento.                                                                  |
| `status`           | string                     | não         | Situação do atendimento. Conversas em rascunho (`draft`) não entram na prévia.. valores: "waiting", "in\_progress", "finished" |
| `can_interact`     | boolean                    | não         | A pessoa autenticada pode atuar nesta conversa, pela mesma regra de acesso das rotas de conversa (veja a tag Conversas).       |
| `clerk`            | ChatUser \| null           | não         | Atendente da conversa, ou `null`.                                                                                              |
| `team`             | Team \| null               | não         | Departamento da conversa, ou `null`. A chave sempre existe.                                                                    |
| `last_message_at`  | string \| null (date-time) | não         |                                                                                                                                |
| `last_incoming_at` | string \| null (date-time) | não         |                                                                                                                                |
| `messages_read_at` | string \| null (date-time) | não         |                                                                                                                                |
| `connection_name`  | string \| null             | não         |                                                                                                                                |
| `created_at`       | string (date-time)         | não         |                                                                                                                                |
| `updated_at`       | string (date-time)         | não         |                                                                                                                                |

### WabaTemplate

Um template de mensagem da API Oficial, exatamente como a Graph API da Meta devolve (não passa por recurso do Convergefy). Só os campos abaixo são pedidos à Meta.

| Campo                 | Tipo                           | Obrigatório | Descrição                                                                                                                                                                                                                                            |
| --------------------- | ------------------------------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                  | string                         | não         | Identificador do template na Meta.                                                                                                                                                                                                                   |
| `name`                | string                         | não         | Nome do template (minúsculas e sublinhado). Junto com `language`, identifica o template no envio.                                                                                                                                                    |
| `status`              | string                         | não         | Situação de aprovação na Meta. Só `APPROVED` permite enviar. Valores documentados pela Meta: `APPROVED`, `PENDING`, `REJECTED`, `PAUSED`, `DISABLED`, `APPEAL_REQUESTED`, `IN_APPEAL`, `LIMIT_EXCEEDED`, `ARCHIVED`. A Meta pode acrescentar outros. |
| `category`            | string                         | não         | Categoria na Meta. Valores usuais `MARKETING`, `UTILITY` e `AUTHENTICATION`.                                                                                                                                                                         |
| `language`            | string                         | não         | Código de idioma da Meta (ex. `pt_BR`).                                                                                                                                                                                                              |
| `parameter_format`    | string                         | não         | Formato das variáveis. `POSITIONAL` usa `{{1}}`, `{{2}}`; `NAMED` usa `{{nome}}`. `POSITIONAL` é o padrão mesmo em template sem variável: ele diz o formato, não se há variáveis. Pode estar ausente. . valores: "POSITIONAL", "NAMED"               |
| `components`          | array de WabaTemplateComponent | não         | Partes do template (cabeçalho, corpo, rodapé, botões...).                                                                                                                                                                                            |
| `quality_score`       | object                         | não         | Qualidade do template segundo a Meta. Só vem em alguns templates.                                                                                                                                                                                    |
| `quality_score.score` | string                         | não         | `GREEN`, `YELLOW` ou `RED`.                                                                                                                                                                                                                          |

### WabaTemplateComponent

Componente do template. O campo `type` define o resto:

- `HEADER`: `format` (`TEXT`, `IMAGE`, `VIDEO`, `DOCUMENT`, `LOCATION`, `PRODUCT`), `text` (quando `TEXT`, pode ter variável) e `example`. Cabeçalho de mídia exige que o remetente envie um arquivo no envio.
- `BODY`: `text` (pode ter variáveis) e `example`. Em templates de autenticação não há `text` (a Meta monta o corpo).
- `FOOTER`: `text` fixo, sem variáveis.
- `BUTTONS`: `buttons`, lista com `type` `QUICK_REPLY`, `URL`, `PHONE_NUMBER`, `COPY_CODE` e outros que a Meta define. Botão `URL` com `{{1}}` no endereço é dinâmico e traz `example`.
- `CAROUSEL` e `LIMITED_TIME_OFFER`: estruturas da Meta, sem detalhe aqui.
  `example` declara as amostras das variáveis: `body_text` é aninhado (`[["12345","amanhã"]]`), `header_text` é plano (`["Maria"]`), e os formatos nomeados usam `body_text_named_params` e `header_text_named_params` (lista de `{param_name, example}`).

| Campo     | Tipo            | Obrigatório | Descrição                                                                  |
| --------- | --------------- | ----------- | -------------------------------------------------------------------------- |
| `type`    | string          | sim         | `HEADER`, `BODY`, `FOOTER`, `BUTTONS`, `CAROUSEL` ou `LIMITED_TIME_OFFER`. |
| `format`  | string          | não         | Só em `HEADER`.                                                            |
| `text`    | string          | não         | Texto do componente, com as variáveis no formato do template.              |
| `buttons` | array de object | não         | Só em `BUTTONS`.                                                           |
| `example` | object          | não         |                                                                            |

### WabaTemplateList

Página de templates, no formato da Graph API da Meta.

| Campo            | Tipo                  | Obrigatório | Descrição                                                                                            |
| ---------------- | --------------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| `data`           | array de WabaTemplate | não         |                                                                                                      |
| `paging`         | object                | não         | Cursores da Meta. Ausente se a Meta não devolver.                                                    |
| `paging.cursors` | object                | não         |                                                                                                      |
| `paging.next`    | string                | não         | URL da Meta da próxima página. Só existe quando há próxima página (não chame essa URL, use `after`). |

### MessagePreset

Mensagem rápida da empresa. Não há campo `type`: o tipo (texto, imagem, áudio, vídeo, documento) é deduzido do primeiro anexo. `content` é o texto ou a legenda, cru, com as variáveis `{{lead.*}}` sem substituir.

| Campo         | Tipo                 | Obrigatório | Descrição                                                                                                                                      |
| ------------- | -------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`          | string               | sim         | Id da mensagem rápida.                                                                                                                         |
| `company_id`  | string               | não         | Id da empresa.                                                                                                                                 |
| `name`        | string               | sim         | Nome único por empresa.                                                                                                                        |
| `content`     | string               | sim         | Texto ou legenda, cru. Pode ser `""`.                                                                                                          |
| `attachments` | array de StorageFile | não         | Arquivos anexados (vazio numa mensagem só de texto). Só vem quando a relação foi carregada, o que ocorre em todas as rotas desta documentação. |
| `created_at`  | string (date-time)   | não         |                                                                                                                                                |
| `updated_at`  | string (date-time)   | não         |                                                                                                                                                |

### MessagePresetList

Página de mensagens rápidas.

| Campo               | Tipo                   | Obrigatório | Descrição |
| ------------------- | ---------------------- | ----------- | --------- |
| `data`              | array de MessagePreset | não         |           |
| `links`             | object                 | não         |           |
| `links.first`       | string \| null         | não         |           |
| `links.last`        | string \| null         | não         |           |
| `links.prev`        | string \| null         | não         |           |
| `links.next`        | string \| null         | não         |           |
| `meta`              | object                 | não         |           |
| `meta.current_page` | integer                | não         |           |
| `meta.from`         | integer \| null        | não         |           |
| `meta.last_page`    | integer                | não         |           |
| `meta.path`         | string                 | não         |           |
| `meta.per_page`     | integer                | não         |           |
| `meta.to`           | integer \| null        | não         |           |
| `meta.total`        | integer                | não         |           |
| `meta.links`        | array de object        | não         |           |

### MessagePresetCreateInput

| Campo              | Tipo                    | Obrigatório | Descrição                                                                                                                                         |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`             | string                  | sim         | Nome único na empresa (repetido dá 422).. máx. 255 caracteres                                                                                     |
| `content`          | string \| null          | não         | Texto, ou legenda quando há anexo, até 65.535 caracteres. `null` ou ausente vira `""`.. máx. 65535 caracteres                                     |
| `storage_file_ids` | array de string \| null | não         | Ids de arquivos enviados com `POST /uploads` (`context=preset`), prontos e da empresa. A API aceita vários, mas a tela usa um anexo por mensagem. |

### MessagePresetUpdateInput

Só as chaves enviadas são alteradas.

| Campo              | Tipo                    | Obrigatório | Descrição                                                                 |
| ------------------ | ----------------------- | ----------- | ------------------------------------------------------------------------- |
| `name`             | string                  | não         | Se enviado, não pode ser vazio e é único na empresa.. máx. 255 caracteres |
| `content`          | string \| null          | não         | `null` vira `""`.. máx. 65535 caracteres                                  |
| `storage_file_ids` | array de string \| null | não         | Se enviada, substitui todos os anexos. `[]` ou `null` remove todos.       |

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

### Team

Departamento da empresa. No produto, "Departamento" (no código ainda chamado de `team`). Os campos opcionais dependem do endpoint (veja cada um).

| Campo                   | Tipo               | Obrigatório | Descrição                                                                                                                                |
| ----------------------- | ------------------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                    | string             | não         | ID do departamento.                                                                                                                      |
| `company_id`            | string             | não         | ID da empresa.                                                                                                                           |
| `active`                | boolean            | não         | Se o departamento está ativo. Nasce `true`; nenhuma rota pública desta área altera esse valor.                                           |
| `name`                  | string             | não         | Nome do departamento, único na empresa.                                                                                                  |
| `created_at`            | string (date-time) | não         |                                                                                                                                          |
| `updated_at`            | string (date-time) | não         |                                                                                                                                          |
| `company_users_count`   | integer            | não         | Quantidade de atendentes do departamento. Presente só em `GET /teams`.                                                                   |
| `company_users`         | array de Member    | não         | Atendentes do departamento. Presente só em `GET /teams/{team}`.                                                                          |
| `pivot`                 | object             | não         | Aparece apenas quando o departamento vem aninhado em `Member.teams`. Traz IDs INTEIROS internos (não ids), sem utilidade para o cliente. |
| `pivot.company_user_id` | integer            | não         |                                                                                                                                          |
| `pivot.team_id`         | integer            | não         |                                                                                                                                          |

### Member

Atendente (membro) da empresa: o perfil da pessoa DENTRO da empresa somado aos dados da conta (`name`, `email`, `phone_number`, `photo`). No código é o `company_user`. Não há campos de presença online nem de disponibilidade.

| Campo                        | Tipo                       | Obrigatório | Descrição                                                                                                                                                                                                                                                                                          |
| ---------------------------- | -------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                         | string                     | não         | ID do atendente na empresa. É o valor usado para referenciar o atendente (filtros de conversa, `company_user_ids`).                                                                                                                                                                                |
| `user_id`                    | string                     | não         | ID da conta da pessoa, igual em todas as empresas dela.                                                                                                                                                                                                                                            |
| `name`                       | string                     | não         | Nome da pessoa na conta.                                                                                                                                                                                                                                                                           |
| `email`                      | string                     | não         |                                                                                                                                                                                                                                                                                                    |
| `phone_number`               | string \| null             | não         | Telefone da conta da pessoa.                                                                                                                                                                                                                                                                       |
| `photo`                      | string \| null             | não         | URL assinada da foto da pessoa, ou `null` sem foto.                                                                                                                                                                                                                                                |
| `active`                     | boolean                    | não         | Se o atendente está ativo na empresa.                                                                                                                                                                                                                                                              |
| `display_name`               | string \| null             | não         | Nome de exibição na empresa. É o que aparece nas conversas; quando `null`, o nome exibido cai para `name`. Quando a opção `settings.named_messages` está ligada, as mensagens enviadas por ele saem prefixadas com `*{display_name}*:`.                                                            |
| `settings`                   | object                     | não         | Preferências públicas do atendente (as demais, pessoais, só aparecem em `GET /user`).                                                                                                                                                                                                              |
| `settings.named_messages`    | boolean                    | não         | Se as mensagens enviadas por ele levam o nome dele como prefixo.                                                                                                                                                                                                                                   |
| `is_admin`                   | boolean                    | não         | Se é administrador da empresa (todas as permissões).                                                                                                                                                                                                                                               |
| `roles`                      | array de string            | não         | Perfis do catálogo atribuídos (veja `GET /roles` para rótulos). Não inclui o `admin`, que é indicado por `is_admin`. Lista vazia significa só o nível base de cada área.                                                                                                                           |
| `email_verified_at`          | string \| null (date-time) | não         | Verificação do e-mail da conta da pessoa.                                                                                                                                                                                                                                                          |
| `created_at`                 | string (date-time)         | não         | Quando entrou na empresa.                                                                                                                                                                                                                                                                          |
| `updated_at`                 | string (date-time)         | não         |                                                                                                                                                                                                                                                                                                    |
| `teams`                      | array de Team              | não         | Departamentos do atendente. Presente em `GET /users` e `GET /users/{company_user}`; ausente quando o atendente vem aninhado em `Team.company_users`.                                                                                                                                               |
| `has_connection_restriction` | boolean                    | não         | Se o atendente está restrito às conexões listadas em `connections`. Com `false`, usa todas as conexões e a lista `connections` não limita nada.                                                                                                                                                    |
| `primary_connection_id`      | string \| null             | não         | ID da conexão preferida para envio. É uma referência a um item de `connections`.                                                                                                                                                                                                                   |
| `connections`                | array de Connection        | não         | Conexões atribuídas ao atendente (inclui conexões já excluídas). Só limita o acesso quando `has_connection_restriction` é `true`. Presente em `GET /users` e `GET /users/{company_user}`; ausente quando aninhado em `Team.company_users`. O schema `Connection` é definido pela área de conexões. |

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

### StorageFile

Arquivo armazenado (anexo de mensagem, upload). Aparece em `GET /attachments/{attachment}` e dentro de `attachments` de cada mensagem. Espelha `StorageFileResource`.

Estados: pronto (`processing: false`, `error: null`, `url` preenchida); em processamento (`processing: true`, `url: null`); com falha (`processing: false`, `error` com o motivo, `url: null`). O endpoint `GET /attachments/{attachment}` só devolve 200 para arquivo pronto.

| Campo                 | Tipo                 | Obrigatório | Descrição                                                                                                                                                                                        |
| --------------------- | -------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                  | string               | não         | Id do arquivo. Usar em `storage_file_id` ao enviar mensagem e em `GET /attachments/{attachment}`.                                                                                                |
| `mime_type`           | string \| null       | sim         | Tipo MIME informado no upload (`type`) ou detectado pelo cliente, ou o cabeçalho cru do provedor em anexos recebidos (pode vir com parâmetros, como `audio/ogg; codecs=opus`).                   |
| `original_name`       | string \| null       | sim         | Nome original do arquivo.                                                                                                                                                                        |
| `processing`          | boolean              | sim         | Verdadeiro enquanto o arquivo está sendo baixado ou processado em segundo plano.                                                                                                                 |
| `error`               | string \| null       | sim         | Motivo da falha de processamento, ou nulo.                                                                                                                                                       |
| `url`                 | string \| null (uri) | sim         | URL assinada e temporária (vale entre 30 e 60 minutos) para baixar ou exibir o arquivo sem token. Nula enquanto o arquivo não estiver pronto. Veja `GET /attachments/{attachment}` para renovar. |
| `meta`                | object \| null       | sim         | Metadados de mídia. Os campos conhecidos são os abaixo; pode haver outros.                                                                                                                       |
| `meta.width`          | integer              | não         | Largura em pixels (imagem e vídeo).                                                                                                                                                              |
| `meta.height`         | integer              | não         | Altura em pixels (imagem e vídeo).                                                                                                                                                               |
| `meta.seconds`        | integer              | não         | Duração em segundos (áudio e vídeo).                                                                                                                                                             |
| `meta.voice`          | boolean              | não         | Verdadeiro quando o áudio é uma nota de voz.                                                                                                                                                     |
| `meta.waveform`       | string               | não         | Forma de onda do áudio, codificada.                                                                                                                                                              |
| `meta.gif_playback`   | boolean              | não         | Verdadeiro quando o vídeo ou imagem deve tocar como GIF animado.                                                                                                                                 |
| `transcription`       | object               | não         | Transcrição do áudio. Só vem em anexos de áudio da listagem de mensagens do chat; nas demais respostas a chave não existe.                                                                       |
| `transcription.state` | string               | sim         | `ready` com `text` preenchido, `processing` em andamento, `failed` com `error`, `missing` quando nunca foi pedida.. valores: "ready", "processing", "failed", "missing"                          |
| `transcription.text`  | string \| null       | sim         |                                                                                                                                                                                                  |
| `transcription.error` | string \| null       | sim         |                                                                                                                                                                                                  |
