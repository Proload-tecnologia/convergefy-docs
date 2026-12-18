# API

Assunto técnico, para desenvolvedores que vão integrar outro sistema ou montar a própria tela de atendimento: como criar o token, fazer a primeira chamada, os limites, os arquivos e a referência de cada endpoint.

Na Central de Ajuda: https://docs.convergefy.com.br/#/api

## Em resumo

A API é a mesma que o painel da Convergefy usa. Com ela, outro sistema lista conversas, envia mensagens, cria contatos e move negócios, como uma pessoa faria na tela.

- **O token é de uma pessoa.** Ele é criado em **Minha conta → Tokens de API** e age como quem o criou: vê e faz só o que essa pessoa pode no painel, em cada empresa em que ela participa. Valem as permissões atuais dela: se mudarem, o token muda junto.
- **Tudo dentro de uma empresa.** Toda rota começa com `https://api.convergefy.com.br/api/companies/SUA_EMPRESA`.
- **Referência completa** em três páginas: [Conversas e mensagens](https://docs.convergefy.com.br/kb/api-conversas.md), [Contatos e funis](https://docs.convergefy.com.br/kb/api-contatos-funis.md) e [Conexões e equipe](https://docs.convergefy.com.br/kb/api-equipe-conexoes.md). O arquivo [openapi.yaml](https://docs.convergefy.com.br/openapi.yaml) traz tudo num formato que ferramentas e IAs de programação leem direto.

> **O token tem o seu acesso**
>
> Quem tem o token faz na Convergefy tudo o que você faz: lê conversas, envia mensagens em nome da empresa, apaga negócios. Guarde o token como uma senha e crie um por integração, para revogar só o que for preciso.

### Algo deu errado?

| O que você vê                                                    | O que fazer                                                                                                                                                                                    |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `401` com `Unauthenticated.`                                     | O token está errado, foi revogado ou faltou o header `Authorization: Bearer SEU_TOKEN`. Confira o header ou crie outro token.                                                                  |
| `402`                                                            | A assinatura da empresa está inativa. Regularize no painel.                                                                                                                                    |
| `403` com `Your email address is not verified.`                  | Quem criou o token ainda não confirmou o e-mail. Confirme pelo link enviado no cadastro.                                                                                                       |
| `403` com `This action is unauthorized.`                         | Falta permissão para essa ação. O token tem as permissões de quem o criou: peça o acesso a um administrador (veja [Equipe e permissões](https://docs.convergefy.com.br/kb/equipe-permissoes.md)).  |
| `403` com `Você não tem permissão para interagir com este chat.` | A conversa está com outro atendente, em outro departamento ou numa conexão a que a pessoa não tem acesso. Veja [quem pode agir numa conversa](https://docs.convergefy.com.br/kb/api-conversas.md). |
| `404` com `Company not found`                                    | O identificador da empresa no endereço está errado, ou quem criou o token não participa (mais) dela.                                                                                           |
| `422`                                                            | Algum campo foi recusado. O corpo traz `errors`, com a mensagem de cada campo.                                                                                                                 |
| `429`                                                            | Muitas requisições seguidas numa rota com limite. Espere os segundos de `Retry-After`.                                                                                                         |
| O link de um arquivo dá `403`                                    | O link venceu. Busque a mensagem de novo para receber um link novo.                                                                                                                            |

## Criar um token

1. **Abrir Tokens de API** — Clique no seu avatar (as suas iniciais, no canto inferior esquerdo), depois em **"Minha conta"**, e escolha **"Tokens de API"**.
2. **Criar** — Clique em **"Criar token"**. Na janela **"Criar Token de API"**, dê um **"Nome do token"** que diga onde ele será usado (ex.: _"Integração Zapier"_, de 3 a 100 caracteres) e clique em **"Criar token"**.
3. **Copiar agora** — Aparece **"Token gerado com sucesso"**, com o aviso **"Exibido apenas uma vez"**: _"Copie e guarde este token agora. Por segurança, ele não será exibido novamente após você fechar esta janela."_ Copie o token e guarde num lugar seguro.

Na lista, cada token mostra o nome, a data de criação e o **"Último uso"**. O token não vence sozinho: vale até ser revogado.

### Revogar um token

Clique em **"Revogar"** ao lado do token. A confirmação avisa que ele _"será permanentemente invalidado e qualquer integração que o utilize deixará de funcionar imediatamente"_. Confirme em **"Revogar token"**. Não tem como desfazer: para voltar a integrar, crie outro token.

## Fazer a primeira chamada

Toda requisição leva dois headers:

```
Authorization: Bearer SEU_TOKEN
Accept: application/json
```

O endereço base é `https://api.convergefy.com.br/api/companies/SUA_EMPRESA`. Troque `SUA_EMPRESA` pelo identificador da empresa: abra o painel na empresa e copie o trecho do endereço do navegador logo depois do domínio. Exemplo: em `…/Ab3x/chat`, o identificador é `Ab3x`.

Para listar as conversas:

```
curl "https://api.convergefy.com.br/api/companies/SUA_EMPRESA/chats" \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Accept: application/json"
```

**Ids, listas e paginação**

- **Ids são textos curtos** (ex.: `Ab3x`), não números. Use sempre o `id` que a API devolve.
- **Listas paginadas** usam `page` e `take` (itens por página). A resposta traz `data`, `links` e `meta`. Em conversas e mensagens, `take` vai de 1 a 100; nas outras rotas o limite está na referência.
- **Mensagens de uma conversa** vêm por cursor: `before`, `after` ou `around`, com o `id` de uma mensagem. A resposta traz `meta.older` e `meta.newer` para continuar.
- **Filtro com vários valores** repete o parâmetro com colchetes: `tag_ids[]=Ab3x&tag_ids[]=Cd9z`. Basta casar um dos valores.
- **Datas** vêm em ISO 8601, em UTC.

## Enviar mensagens

Envie com `POST /chats/{chat}/messages`, informando a conexão de envio (`connection_id`). A resposta chega na hora, mas a entrega ao WhatsApp acontece logo depois: acompanhe pelo status da mensagem, como no balão do chat.

> **Enviar é na hora e assume a conversa**
>
> O envio sai para o contato assim que a API recebe, sem confirmação. Enviar numa conversa que não está em atendimento (aguardando ou finalizada) a coloca em atendimento, com quem criou o token como atendente, como acontece no painel. Repetir a chamada depois de um erro de rede envia a mensagem de novo: confira o histórico antes de reenviar.

- **Texto:** até 4.096 caracteres, ou 1.024 como legenda de arquivo.
- **Arquivo:** primeiro envie o arquivo em `POST /chats/{chat}/uploads`, que devolve um `id`. Depois envie a mensagem com esse `id` em `storage_file_id`. O WhatsApp e o Instagram têm limites próprios de tamanho e formato: veja [Status, limites e erros](https://docs.convergefy.com.br/kb/chat-status.md).
- **Responder uma mensagem:** mande o `id` dela em `reply_to_message_id`.
- **API Oficial** (o WhatsApp Business da Meta, também chamado WABA): mensagem livre só até 24 horas depois da última mensagem do cliente. A janela é contada por conexão, e a conversa informa até quando ela vale em `waba_service_windows`. Fora da janela, envie um template com `POST /chats/{chat}/templates`. `GET /connections/{connection}/templates` lista os templates da conexão com o status de cada um; só os aprovados podem ser enviados. A API aceita mensagem livre fora da janela, mas a Meta recusa depois e o erro aparece em `meta.error` da mensagem. A regra completa está em [Status, limites e erros](https://docs.convergefy.com.br/kb/chat-status.md).
- **Mensagens rápidas** voltam com as variáveis cruas, como `{{lead.name}}`. Quem monta a tela troca as variáveis pelos dados do contato antes de enviar.

## Arquivos e links temporários

Os anexos das mensagens vêm em `attachments`, cada um com um `url` para baixar ou exibir.

- **O link não precisa de token.** Ele já vem assinado e pode ir direto numa imagem, num vídeo ou num link de download. Por isso, quem tiver o link baixa o arquivo enquanto ele vale: não grave o link em log nem o repasse a terceiros.
- **O link vence entre 30 e 60 minutos** depois de recebido. Guarde o `id` do arquivo, nunca o link. Para um link novo, busque a mensagem de novo ou chame `GET /attachments/{attachment}`. Link vencido ou alterado responde `403`.
- **Arquivo recebido do contato demora um pouco.** Enquanto o arquivo baixa, o anexo vem com `processing: true` e `url: null`, e `GET /attachments/{attachment}` responde `404`. Busque a mensagem de novo em seguida. Se o download falhar, o anexo vem com `error` preenchido e sem `url`.

## Limites e boas práticas

- **Algumas rotas têm limite por minuto**, indicado na referência: o indicador de "digitando…" (30 por minuto em cada conversa), a prévia de link (60 por minuto) e o download de arquivos. Nessas rotas, as respostas trazem `X-RateLimit-Limit` e `X-RateLimit-Remaining`.
- **Passou do limite, a resposta é `429`** com `Retry-After`: espere esses segundos e tente de novo.
- **Use com moderação no resto.** O token divide o servidor com o painel da empresa. Evite repetir em laço consultas que não mudaram e espace as consultas periódicas.
- **A API não avisa o seu sistema quando chega uma mensagem.** Para mostrar mensagens novas, consulte a conversa de tempos em tempos, por exemplo com `after` a partir da última mensagem que você já tem.

## Referência

Cada página lista os endpoints da área, com parâmetros, corpo, respostas, um exemplo `curl` e os modelos de dados.

- [Conversas e mensagens](https://docs.convergefy.com.br/kb/api-conversas.md): conversas, mensagens, agendamentos, templates da API Oficial, mensagens rápidas e arquivos.
- [Contatos e funis](https://docs.convergefy.com.br/kb/api-contatos-funis.md): contatos, campos personalizados, tags, funis, etapas e negócios.
- [Conexões e equipe](https://docs.convergefy.com.br/kb/api-equipe-conexoes.md): conexões, departamentos e atendentes.

O mesmo conteúdo em arquivo: [openapi.yaml](https://docs.convergefy.com.br/openapi.yaml) e [openapi.json](https://docs.convergefy.com.br/openapi.json), no formato OpenAPI 3.1.
