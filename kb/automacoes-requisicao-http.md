# Automações: Enviar requisição HTTP

O bloco que envia os dados do atendimento para outro sistema, como um fluxo do n8n, e segue a automação conforme o resultado.

Na Central de Ajuda: https://docs.convergefy.com.br/#/automacoes-requisicao-http

## Em resumo

O bloco **"Enviar requisição HTTP"** (_"Envia os dados do atendimento para outro sistema."_) fica em **Condições**. Ele chama um endereço que você informa, com os dados do contato, do negócio ou da conversa. Requisição HTTP é a forma padrão de um sistema avisar outro pela internet.

Ele serve para **avisar**: a resposta do outro sistema **não** vira variável na automação.

### Algo deu errado?

| O que você vê                                                                                   | O que fazer                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _"Informe o endereço."_                                                                         | Preencha o campo "Endereço".                                                                                                                                                                                           |
| _"Comece com http\:// ou https\://."_                                                           | Complete o endereço com o protocolo.                                                                                                                                                                                   |
| _"Informe o nome."_ na linha de um cabeçalho ou campo                                           | Dê um nome à linha que tem valor, ou apague a linha.                                                                                                                                                                   |
| _"Use só letras, números, hífen e sublinhado."_ num cabeçalho                                   | Troque o nome do cabeçalho: sem espaço, acento ou outro símbolo.                                                                                                                                                       |
| _"Nome repetido. Vale o último campo da lista."_                                                | É só um aviso. Renomeie um dos campos se os dois precisam chegar.                                                                                                                                                      |
| _"Conflito com cliente.nome. Vale o último campo da lista."_ (o nome citado é o do outro campo) | Também é aviso: um campo como `cliente` disputa o lugar de `cliente.nome`. Troque o nome de um dos dois.                                                                                                               |
| No painel Execuções, _"Endereço inválido"_                                                      | O endereço ficou vazio ou mal formado depois de preencher as variáveis. Confira o que a variável traz.                                                                                                                 |
| _"Endereço bloqueado"_                                                                          | O endereço aponta para uma rede interna. Use um endereço público.                                                                                                                                                      |
| _"Destino não respondeu"_                                                                       | O outro sistema passou de 10 segundos. Faça ele responder na hora e processar depois.                                                                                                                                  |
| _"Falha de conexão"_                                                                            | Confira se o endereço existe, se o outro sistema está no ar e se o certificado dele é válido.                                                                                                                          |
| _"Destino respondeu com erro"_                                                                  | O outro sistema recusou a chamada ou tentou redirecionar. Confira método, cabeçalhos (como a chave de acesso) e campos que ele espera. Se houver redirecionamento, use o endereço final (por exemplo, com `https://`). |

## Configurar o bloco

> **O envio acontece na hora e não é repetido**
>
> Com a automação ativa, cada passagem pelo bloco chama o outro sistema de verdade. Se falhar, não há nova tentativa, porque repetir poderia iniciar o fluxo do destino duas vezes.

1. **Método e endereço** — Em **"Método"**, escolha _POST_ (padrão), _PUT_, _PATCH_ ou _DELETE_, conforme o outro sistema pedir. _GET_ não está disponível: o outro sistema precisa aceitar um desses quatro (no n8n, ajuste o método no bloco Webhook). Em **"Endereço"**, cole o endereço completo, começando com `http://` ou `https://`.
2. **Cabeçalhos (opcional)** — Clique em **"Adicionar cabeçalho"**. É onde costuma ir a chave de acesso do outro sistema, por exemplo `Authorization`.
3. **Campos** — Clique em **"Adicionar campo"** e informe o nome e o valor de cada dado que vai no envio.
4. **Ligar as saídas** — Ligue **"Sucesso"** e **"Falha na requisição"** aos próximos blocos.

O endereço, os valores dos cabeçalhos e os valores dos campos aceitam variáveis, pelo botão **{ }** ao lado de cada um. Veja os grupos em [Variáveis](https://docs.convergefy.com.br/kb/automacoes-acoes.md).

**Como os campos chegam ao outro sistema**

Os campos vão no corpo da requisição, em JSON (o formato de texto que os sistemas usam para trocar dados). O painel explica: _"Use ponto para agrupar: cliente.nome vira nome dentro de cliente."_

- Se o valor for **só uma variável**, ele vai no formato original (número, texto, lista). Sem valor, vai vazio (`null` ou texto vazio, conforme a variável).
- Se o valor misturar **texto e variáveis**, vai como texto, e a variável sem valor some do texto.
- Com o mesmo nome em duas linhas, vale a última.
- O _valor do produto_ do negócio vai em **centavos**: R$ 150,00 chega como `15000`. Já o _Valor_ dos Dados da compra vai como texto, `R$ 150,00`.
- Resposta de formulário da Meta vai como lista, mesmo quando é uma só.

## Saídas do bloco

- **Sucesso** (green) — o outro sistema recebeu e respondeu sem erro (código 2xx).
- **Falha na requisição** (orange) — endereço inválido ou bloqueado, sem resposta em 10 segundos, falha de conexão ou resposta de erro. Um redirecionamento também conta como falha: o bloco não o segue.
- **Tratamento de erro** (red) — o envio falhou do lado da Convergefy.

> **Sem a saída de falha ligada**
>
> Se "Falha na requisição" não estiver ligada a nada, a falha segue pela saída "Tratamento de erro". Sem nenhuma das duas ligada, a execução para com falha.

## Responder na conversa certa

O grupo de variáveis **"Conversa"** traz o "ID da conversa", o "ID da conexão", o "ID da mensagem" e o "Texto da mensagem". Envie o ID da conversa quando o outro sistema for responder o contato pela [API](https://docs.convergefy.com.br/kb/api-conversas.md).

Quando o gatilho da automação não vem de uma conversa, o ID da conversa é o da conversa do contato na conexão usada pela automação ou, sem ela, o da mais recente, mesmo que de outra conexão. Se o contato ainda não tem conversa, o ID vai vazio.
