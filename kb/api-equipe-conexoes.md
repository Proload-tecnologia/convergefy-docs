# API: Conexões e equipe

Endpoints de conexões, departamentos e atendentes. Referência técnica para desenvolvedores.

Na Central de Ajuda: https://docs.convergefy.com.br/#/api-equipe-conexoes

Antes de usar, leia a [visão geral da API](https://docs.convergefy.com.br/kb/api.md): como criar o token, o endereço base, os limites e os links temporários de arquivos. Toda rota abaixo é relativa ao endereço base e leva os headers `Authorization: Bearer SEU_TOKEN` e `Accept: application/json`.

Endereço base: `https://api.convergefy.com.br/api/companies/{company}`

## Conexões

Os números e contas pelos quais as mensagens entram e saem. Aqui só a leitura: criar e ligar conexões é feito no painel.

### GET /connections

**Lista as conexões (canais) da empresa**

Lista as conexões da empresa: WhatsApp Web (`zap`), API Oficial (`waba`) e Instagram (`instagram`). Traz também as que a pessoa autenticada não pode usar, com `restricted: true`; mostre-as desabilitadas.

Para saber se a conexão está pronta para enviar, use o booleano `connected`, não compare `status`: o WhatsApp Web grava minúsculas (`connected`) e a API Oficial e o Instagram gravam MAIÚSCULAS (`CONNECTED`). Os campos secretos (`token`, `token_exp`) nunca são devolvidos.

Excluídas ficam ocultas, a não ser que `include_deleted=true`. Ordem fixa, da mais nova para a mais antiga.

Parâmetros:

| Parâmetro                   | Onde  | Tipo    | Obrigatório | Descrição                                                                                                                                                                                                                                                                                                                                           |
| --------------------------- | ----- | ------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                      | query | string  | não         | Canal da conexão.. valores: "zap", "waba", "instagram"                                                                                                                                                                                                                                                                                              |
| `status`                    | query | string  | não         | Só para o WhatsApp Web: `disconnected`, `provisioning`, `qr_code`, `connecting`, `connected` ou `disconnecting`, em minúsculas e comparação exata. Valor em maiúsculas dá 422; para API Oficial e Instagram, filtre por `type` e leia `connected`.. valores: "disconnected", "provisioning", "qr\_code", "connecting", "connected", "disconnecting" |
| `team_id`                   | query | string  | não         | Só conexões vinculadas a este departamento.                                                                                                                                                                                                                                                                                                         |
| `search`                    | query | string  | não         | Texto contido no nome, no telefone ou no `external_id`.. máx. 255 caracteres                                                                                                                                                                                                                                                                        |
| `include_deleted`           | query | boolean | não         | Inclui conexões excluídas (`deleted_at` preenchido).. padrão: false                                                                                                                                                                                                                                                                                 |
| `include_chat_with_lead_id` | query | string  | não         | Id de um contato. Cada conexão traz `chat`, a conversa dele nela (ou `null`); sem o parâmetro, a chave não existe.                                                                                                                                                                                                                                  |
| `page`                      | query | integer | não         | Página.. padrão: 1. mín.: 1                                                                                                                                                                                                                                                                                                                         |
| `take`                      | query | integer | não         | Itens por página (padrão 20, máximo 100).. padrão: 20. mín.: 1. máx.: 100                                                                                                                                                                                                                                                                           |

Respostas:

- `200`: Página de conexões. (ConnectionList)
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
      "id": "aB3dE",
      "company_id": "xK9pQ",
      "team_id": "mN4rT",
      "type": "waba",
      "name": "Comercial",
      "phone": "+5511999990000",
      "wa_lid": null,
      "status": "CONNECTED",
      "connected": true,
      "sending_restriction": null,
      "external_id": "109876543210987",
      "waba_id": "123456789012345",
      "config": {},
      "meta": {
        "business_id": "987654321098765",
        "business_name": "Empresa Teste",
        "waba_name": "Empresa Teste",
        "phone": {
          "id": "109876543210987",
          "display_phone_number": "+55 11 99999-0000",
          "verification_status": "VERIFIED",
          "quality_rating": "GREEN"
        }
      },
      "photo": null,
      "status_updated_at": "2026-12-15T13:20:11.000000Z",
      "created_at": "2026-10-02T14:00:00.000000Z",
      "updated_at": "2026-12-15T13:20:11.000000Z",
      "deleted_at": null,
      "team": {
        "id": "mN4rT",
        "company_id": "xK9pQ",
        "active": true,
        "name": "Atendimento",
        "created_at": "2026-10-01T12:00:00.000000Z",
        "updated_at": "2026-10-01T12:00:00.000000Z"
      },
      "restricted": false
    },
    {
      "id": "zQ7wL",
      "company_id": "xK9pQ",
      "team_id": "mN4rT",
      "type": "zap",
      "name": "WhatsApp Web da recepção",
      "phone": "+5511988880000",
      "wa_lid": "55119888800001@lid",
      "status": "connected",
      "connected": true,
      "sending_restriction": null,
      "external_id": "instancia-abc123",
      "waba_id": null,
      "config": {
        "processes_groups": false,
        "restrict_new_groups": false
      },
      "meta": {
        "zap": {
          "qr": null,
          "device_jid": null
        }
      },
      "photo": null,
      "status_updated_at": "2026-12-16T09:01:44.000000Z",
      "created_at": "2026-09-20T10:00:00.000000Z",
      "updated_at": "2026-12-16T09:01:44.000000Z",
      "deleted_at": null,
      "team": {
        "id": "mN4rT",
        "company_id": "xK9pQ",
        "active": true,
        "name": "Atendimento",
        "created_at": "2026-10-01T12:00:00.000000Z",
        "updated_at": "2026-10-01T12:00:00.000000Z"
      },
      "restricted": false
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/xK9pQ/connections?page=1",
    "last": "https://api.convergefy.com.br/api/companies/xK9pQ/connections?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "path": "https://api.convergefy.com.br/api/companies/xK9pQ/connections",
    "per_page": 20,
    "to": 2,
    "total": 2
  }
}
```

## Departamentos

Departamentos de atendimento e seus membros. Criar, renomear e excluir exigem o perfil Cadastros: Administrar; definir os atendentes é só para administradores. Consultar é livre a qualquer membro.

### GET /teams

**Listar departamentos**

Lista os departamentos da empresa, em página. O `id` serve de destino de transferência e de filtro de conversas. Cada item traz `company_users_count`, sem a lista de atendentes (para vê-la use `GET /teams/{team}` ou `GET /users?team_id=...`).

Ordena sempre por `created_at`; `order` só reconhece `DESC` em maiúsculas.

Parâmetros:

| Parâmetro | Onde  | Tipo    | Obrigatório | Descrição                                                                                                                                |
| --------- | ----- | ------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `page`    | query | integer | não         | Número da página (padrão 1).. padrão: 1. mín.: 1                                                                                         |
| `take`    | query | integer | não         | Itens por página (padrão 15). Sem limite máximo; envie um inteiro positivo, pois valor não numérico causa erro 500.. padrão: 15. mín.: 1 |
| `order`   | query | string  | não         | Direção da ordenação. Só `DESC` (maiúsculo) inverte; qualquer outro valor resulta em `ASC`.. valores: "ASC", "DESC". padrão: "ASC"       |
| `search`  | query | string  | não         | Busca parcial, sem diferenciar maiúsculas de minúsculas, no nome do departamento.                                                        |
| `active`  | query | integer | não         | Filtra por ativos (`1`) ou inativos (`0`). Sem o parâmetro, vêm todos.. valores: 0, 1                                                    |

Respostas:

- `200`: Página de departamentos. (object)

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
  "data": [
    {
      "id": "q9VW",
      "company_id": "6XMa",
      "active": true,
      "name": "Atendimento",
      "created_at": "2026-09-29T16:19:13.000000Z",
      "updated_at": "2026-09-29T16:19:13.000000Z",
      "company_users_count": 2
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/6XMa/teams?page=1",
    "last": "https://api.convergefy.com.br/api/companies/6XMa/teams?page=1",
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
        "url": "https://api.convergefy.com.br/api/companies/6XMa/teams?page=1",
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
    "path": "https://api.convergefy.com.br/api/companies/6XMa/teams",
    "per_page": 15,
    "to": 1,
    "total": 1
  }
}
```

### POST /teams

**Criar departamento**

Cria um departamento ativo e sem atendentes (para incluí-los use `PUT /teams/{team}/members`). Responde 201 sem corpo: o `id` não é devolvido, então liste com `search` pelo nome criado para obtê-lo.

A mensagem de limite de tamanho do servidor diz "50 caracteres", mas a regra real é 255.

Corpo (`application/json`):

| Campo  | Tipo   | Obrigatório | Descrição                                                                  |
| ------ | ------ | ----------- | -------------------------------------------------------------------------- |
| `name` | string | sim         | Nome do departamento. Obrigatório e único na empresa.. máx. 255 caracteres |

Exemplo:

```json
{
  "name": "Financeiro"
}
```

Respostas:

- `201`: Departamento criado (sem corpo).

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

- `422`: Mensagens literais: `O campo name é obrigatório.` e `O name já foi registrado.` (já existe departamento com esse nome na empresa). (TeamValidationError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### GET /teams/{team}

**Ver departamento com seus atendentes**

Devolve o departamento com a lista completa de atendentes (`company_users`), sem paginação, no formato `Member` sem `teams` e `connections`.

Departamento inexistente ou de outra empresa é 404.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição           |
| --------- | ---- | ------ | ----------- | ------------------- |
| `team`    | path | string | sim         | ID do departamento. |

Respostas:

- `200`: Departamento com atendentes. (Team)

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
  "id": "q9VW",
  "company_id": "6XMa",
  "active": true,
  "name": "Atendimento",
  "created_at": "2026-09-29T16:19:13.000000Z",
  "updated_at": "2026-09-29T16:19:13.000000Z",
  "company_users": [
    {
      "id": "aABq",
      "user_id": "6JB6",
      "name": "Maria Teste",
      "email": "maria.teste@example.com",
      "phone_number": "+5511999990000",
      "photo": null,
      "active": true,
      "display_name": "Maria",
      "settings": {
        "named_messages": false
      },
      "is_admin": true,
      "roles": [],
      "email_verified_at": "2026-09-29T16:11:10.000000Z",
      "created_at": "2026-09-29T16:19:13.000000Z",
      "updated_at": "2026-11-12T15:09:33.000000Z",
      "has_connection_restriction": false,
      "primary_connection_id": null
    }
  ]
}
```

### PUT /teams/{team}

**Renomear departamento**

Altera o nome do departamento, único campo editável (`active` não é aceito). Reenviar o nome atual não conflita com a regra de unicidade.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição           |
| --------- | ---- | ------ | ----------- | ------------------- |
| `team`    | path | string | sim         | ID do departamento. |

Corpo (`application/json`):

| Campo  | Tipo   | Obrigatório | Descrição                                                                  |
| ------ | ------ | ----------- | -------------------------------------------------------------------------- |
| `name` | string | sim         | Nome do departamento. Obrigatório e único na empresa.. máx. 255 caracteres |

Exemplo:

```json
{
  "name": "Financeiro e Cobrança"
}
```

Respostas:

- `204`: Departamento atualizado (sem corpo).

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

- `422`: Mensagens literais: `O campo name é obrigatório.` e `O name já foi registrado.` (outro departamento da empresa já usa o nome). (TeamValidationError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

### PATCH /teams/{team}

**Renomear departamento (PATCH)**

Mesmo comportamento de `PUT /teams/{team}`.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição           |
| --------- | ---- | ------ | ----------- | ------------------- |
| `team`    | path | string | sim         | ID do departamento. |

Corpo (`application/json`):

| Campo  | Tipo   | Obrigatório | Descrição                                                                  |
| ------ | ------ | ----------- | -------------------------------------------------------------------------- |
| `name` | string | sim         | Nome do departamento. Obrigatório e único na empresa.. máx. 255 caracteres |

Exemplo:

```json
{
  "name": "Financeiro e Cobrança"
}
```

Respostas:

- `204`: Departamento atualizado (sem corpo).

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

### DELETE /teams/{team}

**Excluir departamento**

Exclui o departamento de forma definitiva, sem lixeira. O vínculo dos atendentes e as regras de distribuição de conversas do departamento são removidos junto.

Conversas e conexões que apontavam para ele ficam sem departamento (`team_id` nulo).

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição           |
| --------- | ---- | ------ | ----------- | ------------------- |
| `team`    | path | string | sim         | ID do departamento. |

Respostas:

- `204`: Departamento excluído (sem corpo).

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

### PUT /teams/{team}/members

**Definir os atendentes de um departamento**

Substitui toda a lista de atendentes do departamento: quem não vier sai, quem vier e ainda não estava entra. Enviar `[]` esvazia o departamento. Só administradores.

Atendente que é destinatário da regra de distribuição de conversas do departamento não pode ser removido: responde 422 e nada é alterado.

Parâmetros:

| Parâmetro | Onde | Tipo   | Obrigatório | Descrição           |
| --------- | ---- | ------ | ----------- | ------------------- |
| `team`    | path | string | sim         | ID do departamento. |

Corpo (`application/json`):

| Campo              | Tipo            | Obrigatório | Descrição                                                                                                                                                                         |
| ------------------ | --------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `company_user_ids` | array de string | sim         | Lista completa de IDs de atendentes do departamento (`Member.id`, não `user_id`). A chave precisa estar presente, mesmo vazia. Sem repetição; cada ID precisa existir na empresa. |

Exemplo:

```json
{
  "company_user_ids": [
    "aABq",
    "aD36"
  ]
}
```

Respostas:

- `204`: Atendentes do departamento atualizados (sem corpo).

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

- `422`: Casos: `company_user_ids` ausente (`Deve estar presente.`); item que não é um id válido (`Deve ser um número inteiro.`); item repetido ou inexistente na empresa; ou remoção de quem é destinatário da distribuição do departamento (`Remova o membro da distribuição de chats da equipe antes de tirá-lo dela.`). (TeamValidationError)

- `429`: Muitas requisições (429). Algumas rotas têm limite por minuto, indicado na operação. Nelas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`; a 429 traz também `Retry-After`, com os segundos até poder tentar de novo.
  (ErrorMessage)

## Atendentes

Membros da empresa e papéis. Qualquer membro pode consultar.

### GET /users

**Listar atendentes da empresa**

Lista os atendentes da empresa, em página, com `teams`, `roles`, `is_admin` e `connections`. O `id` é o ID do atendente na empresa e é o usado nos filtros de conversa (por exemplo `company_user_ids`); `user_id` é o ID da conta global da pessoa.

Não há presença nem disponibilidade; o único indicador de estado é `active`, e inativos aparecem na lista salvo com `active=1`.

Parâmetros:

| Parâmetro      | Onde  | Tipo    | Obrigatório | Descrição                                                                                                                                                                                                                                |
| -------------- | ----- | ------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`         | query | integer | não         | Número da página (padrão 1).. padrão: 1. mín.: 1                                                                                                                                                                                         |
| `take`         | query | integer | não         | Itens por página (padrão 20, máximo 1000).. padrão: 20. mín.: 1. máx.: 1000                                                                                                                                                              |
| `sort`         | query | string  | não         | Campo de ordenação. `name` ordena pelo nome que a tela mostra (o de exibição, ou o da conta quando não há); os demais pelas colunas do perfil na empresa.. valores: "name", "email", "created\_at", "updated\_at". padrão: "created\_at" |
| `order`        | query | string  | não         | `ASC` (padrão) ou `DESC`, aceita minúsculas.. valores: "ASC", "DESC", "asc", "desc". padrão: "ASC"                                                                                                                                       |
| `team_id`      | query | string  | não         | ID de um departamento; devolve só os atendentes dele. Valor que não for um id válido é 422.                                                                                                                                              |
| `active`       | query | integer | não         | `1` só atendentes ativos, `0` só desativados.. valores: 0, 1                                                                                                                                                                             |
| `search`       | query | string  | não         | Busca parcial, sem diferenciar maiúsculas de minúsculas, no nome, no nome de exibição ou no e-mail.. máx. 255 caracteres                                                                                                                 |
| `name`         | query | string  | não         | Busca parcial no nome da pessoa ou no nome de exibição.. máx. 255 caracteres                                                                                                                                                             |
| `email`        | query | string  | não         | Busca parcial no e-mail.. máx. 255 caracteres                                                                                                                                                                                            |
| `phone_number` | query | string  | não         | Busca parcial no telefone da pessoa.. máx. 50 caracteres                                                                                                                                                                                 |

Respostas:

- `200`: Página de atendentes. (object)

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
      "id": "aD36",
      "user_id": "WpXW",
      "name": "Maria Teste",
      "email": "maria.teste@example.com",
      "phone_number": "+5511999990000",
      "photo": null,
      "active": true,
      "display_name": "Maria",
      "settings": {
        "named_messages": false
      },
      "is_admin": false,
      "roles": [
        "chat.supervisor",
        "leads.editor"
      ],
      "email_verified_at": "2026-09-29T16:11:10.000000Z",
      "created_at": "2026-09-29T16:19:13.000000Z",
      "updated_at": "2026-09-29T16:19:13.000000Z",
      "teams": [
        {
          "id": "q9VW",
          "company_id": "6XMa",
          "active": true,
          "name": "Atendimento",
          "created_at": "2026-09-29T16:19:13.000000Z",
          "updated_at": "2026-09-29T16:19:13.000000Z",
          "pivot": {
            "company_user_id": 9,
            "team_id": 5
          }
        }
      ],
      "has_connection_restriction": false,
      "primary_connection_id": null,
      "connections": []
    }
  ],
  "links": {
    "first": "https://api.convergefy.com.br/api/companies/6XMa/users?page=1",
    "last": "https://api.convergefy.com.br/api/companies/6XMa/users?page=1",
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
        "url": "https://api.convergefy.com.br/api/companies/6XMa/users?page=1",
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
    "path": "https://api.convergefy.com.br/api/companies/6XMa/users",
    "per_page": 20,
    "to": 1,
    "total": 1
  }
}
```

### GET /users/{company\_user}

**Ver um atendente**

Devolve um atendente no mesmo formato dos itens de `GET /users`. O `{company_user}` é o `id` do atendente na empresa, não o `user_id`.

Parâmetros:

| Parâmetro      | Onde | Tipo   | Obrigatório | Descrição                                 |
| -------------- | ---- | ------ | ----------- | ----------------------------------------- |
| `company_user` | path | string | sim         | ID do atendente na empresa (`Member.id`). |

Respostas:

- `200`: Atendente. (Member)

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
  "id": "aD36",
  "user_id": "WpXW",
  "name": "Maria Teste",
  "email": "maria.teste@example.com",
  "phone_number": "+5511999990000",
  "photo": null,
  "active": true,
  "display_name": "Maria",
  "settings": {
    "named_messages": false
  },
  "is_admin": false,
  "roles": [
    "chat.supervisor"
  ],
  "email_verified_at": "2026-09-29T16:11:10.000000Z",
  "created_at": "2026-09-29T16:19:13.000000Z",
  "updated_at": "2026-09-29T16:19:13.000000Z",
  "teams": [
    {
      "id": "q9VW",
      "company_id": "6XMa",
      "active": true,
      "name": "Atendimento",
      "created_at": "2026-09-29T16:19:13.000000Z",
      "updated_at": "2026-09-29T16:19:13.000000Z",
      "pivot": {
        "company_user_id": 9,
        "team_id": 5
      }
    }
  ],
  "has_connection_restriction": false,
  "primary_connection_id": null,
  "connections": []
}
```

### GET /roles

**Catálogo de perfis de acesso**

Devolve o catálogo fixo de perfis que podem aparecer em `Member.roles`, agrupados por área do produto. Serve para traduzir o valor técnico (por exemplo `chat.supervisor`) no rótulo exibido na tela de membros ("Supervisor").

Cada grupo lista seus degraus em ordem crescente de poder, e o de cima inclui as permissões do de baixo. Sem perfil do grupo, vale o nível base (`base_label`). O perfil `admin` não está no catálogo: é indicado por `Member.is_admin`.

A resposta é um array direto, sem envelope `data`.

Respostas:

- `200`: Lista de grupos de permissão. (array de PermissionGroup)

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
[
  {
    "key": "chat",
    "label": "Atendimento",
    "description": "Conversas do chat e grupos do WhatsApp.",
    "base_label": "Atendente",
    "base_description": "Atende os próprios chats e a fila dos seus departamentos: envia mensagens, notas internas e agendamentos, transfere, finaliza, marca como lido, usa o agente de IA e roda automações no chat. Vê os grupos não restritos.",
    "warning": null,
    "roles": [
      {
        "name": "chat.supervisor",
        "label": "Supervisor",
        "description": "Vê e age em todos os chats, sem a regra de fila, dentro das conexões que pode acessar. Vê também os grupos restritos."
      },
      {
        "name": "chat.admin",
        "label": "Administrar",
        "description": "Tudo do Supervisor, mais as configurações de atendimento da empresa, liberar e restringir grupos e o modo de grupos de cada conexão."
      }
    ]
  }
]
```

## Modelos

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

### ConnectionList

Página de conexões.

| Campo               | Tipo                | Obrigatório | Descrição |
| ------------------- | ------------------- | ----------- | --------- |
| `data`              | array de Connection | não         |           |
| `links`             | object              | não         |           |
| `links.first`       | string \| null      | não         |           |
| `links.last`        | string \| null      | não         |           |
| `links.prev`        | string \| null      | não         |           |
| `links.next`        | string \| null      | não         |           |
| `meta`              | object              | não         |           |
| `meta.current_page` | integer             | não         |           |
| `meta.from`         | integer \| null     | não         |           |
| `meta.last_page`    | integer             | não         |           |
| `meta.path`         | string              | não         |           |
| `meta.per_page`     | integer             | não         |           |
| `meta.to`           | integer \| null     | não         |           |
| `meta.total`        | integer             | não         |           |
| `meta.links`        | array de object     | não         |           |

### PaginationLinks

Bloco `links` de uma coleção paginada. `prev` e `next` são nulos nas pontas.

| Campo   | Tipo                 | Obrigatório | Descrição |
| ------- | -------------------- | ----------- | --------- |
| `first` | string (uri)         | não         |           |
| `last`  | string (uri)         | não         |           |
| `prev`  | string \| null (uri) | não         |           |
| `next`  | string \| null (uri) | não         |           |

### PaginationMeta

Bloco `meta` de uma coleção paginada. `per_page` e o parâmetro de tamanho da página variam por rota (nas listagens do painel o parâmetro se chama `take`).

| Campo            | Tipo                 | Obrigatório | Descrição                                                                          |
| ---------------- | -------------------- | ----------- | ---------------------------------------------------------------------------------- |
| `current_page`   | integer              | não         |                                                                                    |
| `from`           | integer \| null      | não         |                                                                                    |
| `last_page`      | integer              | não         |                                                                                    |
| `links`          | array de object      | não         | Links de navegação prontos para renderizar (anterior, números de página, próximo). |
| `links[].url`    | string \| null (uri) | não         |                                                                                    |
| `links[].label`  | string               | não         |                                                                                    |
| `links[].page`   | integer \| null      | não         |                                                                                    |
| `links[].active` | boolean              | não         |                                                                                    |
| `path`           | string (uri)         | não         |                                                                                    |
| `per_page`       | integer              | não         |                                                                                    |
| `to`             | integer \| null      | não         |                                                                                    |
| `total`          | integer              | não         |                                                                                    |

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

### TeamInput

| Campo  | Tipo   | Obrigatório | Descrição                                                                  |
| ------ | ------ | ----------- | -------------------------------------------------------------------------- |
| `name` | string | sim         | Nome do departamento. Obrigatório e único na empresa.. máx. 255 caracteres |

### TeamValidationError

Formato padrão do erro 422.

| Campo     | Tipo   | Obrigatório | Descrição |
| --------- | ------ | ----------- | --------- |
| `message` | string | não         |           |
| `errors`  | object | não         |           |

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

### PermissionGroup

Um grupo do catálogo de permissões (uma área do produto) com seus perfis em ordem crescente.

| Campo                 | Tipo            | Obrigatório | Descrição                                                                                                                           |
| --------------------- | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `key`                 | string          | não         | valores: "chat", "leads", "deals", "automations", "ai\_agents", "bulk\_campaigns", "calendar", "connections", "catalog", "tracking" |
| `label`               | string          | não         | Nome da área na tela (por exemplo "Atendimento").                                                                                   |
| `description`         | string          | não         |                                                                                                                                     |
| `base_label`          | string          | não         | Rótulo do nível base, sem nenhum perfil do grupo (por exemplo "Atendente", "Ver", "Nenhum").                                        |
| `base_description`    | string          | não         |                                                                                                                                     |
| `warning`             | string \| null  | não         |                                                                                                                                     |
| `roles`               | array de object | não         |                                                                                                                                     |
| `roles[].name`        | string          | não         | Valor técnico, o mesmo que aparece em `Member.roles`.                                                                               |
| `roles[].label`       | string          | não         |                                                                                                                                     |
| `roles[].description` | string          | não         |                                                                                                                                     |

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
