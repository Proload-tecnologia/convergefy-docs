# Atendimento / Chat: Enviar mensagens

Tudo o que acontece na caixa de digitação: texto, mídia, áudio, notas internas, agendamento e transferência.

Na Central de Ajuda: https://docs.convergefy.com.br/#/chat-mensagens

## Em resumo

Esta página cobre o que acontece na caixa de digitação do Chat e depois do envio: texto, mídia, áudio, notas internas, agendamento e transferência. O status de cada mensagem, os limites e os erros estão em [Status, limites e erros](https://docs.convergefy.com.br/kb/chat-status.md). O resto do Chat está em [Atendimento / Chat](https://docs.convergefy.com.br/kb/chat.md).

Algumas regras mudam conforme o tipo de conexão: WhatsApp Web (liga por QR Code) ou API Oficial (o WhatsApp Business da Meta, também chamado WABA). Template é uma mensagem-modelo aprovada pela Meta e só existe na API Oficial. Veja [Conexões](https://docs.convergefy.com.br/kb/conexoes.md).

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo.

| O que você vê                                                                                                   | O que fazer                                                                                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mensagem com "Falha ao enviar" ou "Não foi possível enviar", aviso de janela de 24 h ou de conexão desconectada | Veja [Status, limites e erros](https://docs.convergefy.com.br/kb/chat-status.md).                                                                                                                         |
| "Anexos não são suportados no modo nota interna."                                                               | Saia do modo nota interna para enviar arquivos.                                                                                                                                                       |
| Aviso de que não deu para editar ou apagar agora                                                                | A mensagem pode ainda estar sendo enviada, a conexão pode estar fora do ar ou o prazo passou (15 minutos para editar, cerca de dois dias para apagar). Espere a mensagem ser enviada e tente de novo. |
| Editar ou Excluir não aparecem no menu da mensagem                                                              | Fora das janelas de 15 minutos (editar) e 48 horas (excluir), o item não aparece.                                                                                                                     |
| Um destino marcado com falha ao encaminhar                                                                      | Os outros destinos não são afetados. Veja o motivo marcado na janela, que continua aberta para tentar de novo.                                                                                        |

### Enviar uma mensagem em quatro passos

1. **Abrir a conversa** — Abra a conversa no Chat. Em conexão API Oficial, olhe a linha da janela de atendimento acima da caixa (ver [Limites e regras](https://docs.convergefy.com.br/kb/chat-status.md)).
2. **Escrever** — Digite no campo _"Mensagem ou / para atalhos"_. Se quiser, anexe arquivos em **Anexar arquivo**.
3. **Enviar** — No computador, aperte Enter. No celular, Enter quebra a linha: use o botão **"Enviar mensagem"**.
4. **Conferir o status** — Veja o ícone no balão. Se falhar, veja [Status, limites e erros](https://docs.convergefy.com.br/kb/chat-status.md).

## Enviar mensagens (a caixa de digitação)

O campo mostra _"Mensagem ou / para atalhos"_. Em nota interna: _"Digite uma nota interna..."_. Ao editar: _"Edite a mensagem..."_. Com arquivo anexado, o campo de legenda diz _"Legenda (opcional)..."_. No computador, Enter envia e Shift+Enter quebra a linha; no celular, Enter quebra a linha.

O botão da ponta direita muda:

- campo vazio: o microfone "Gravar áudio";
- texto ou anexo pronto: "Enviar mensagem";
- ao editar: o ✓ "Salvar edição".

Digite "/" no início para abrir mensagens rápidas, templates e automações manuais (ver [Mensagens rápidas](https://docs.convergefy.com.br/kb/mensagens-rapidas.md)).

Quando a conexão da conversa cai, aparece acima da caixa uma faixa âmbar: _"A conexão {nome} está desconectada. As mensagens não saem até ela voltar."_ Vale para WhatsApp Web e API Oficial, e não aparece em nota interna. Dá para continuar digitando. A faixa some sozinha quando a conexão volta.

**Prévia de link**

Ao digitar um texto com link, um cartão aparece acima do campo com a imagem, o título, a descrição e o endereço do site, como no WhatsApp. A mensagem sai com essa prévia. Para mandar só o texto, clique no × do cartão: vale só para aquela mensagem.

- Só o primeiro link do texto vira prévia, e só se começar com `https://`.
- Se o site não tem prévia, o cartão não aparece e a mensagem sai normalmente.
- Não aparece ao editar uma mensagem, em nota interna, com mensagem rápida aberta nem em legenda de anexo.
- Mensagens de automação, disparo e agendamento também saem com prévia.

No balão, a mensagem de texto com link mostra o mesmo cartão acima do texto. Clique nele para abrir o site. A mensagem enviada com o × não tem cartão. Na API Oficial, toda mensagem de texto recebida com link `https://` mostra o cartão. No WhatsApp Web, a mensagem recebida mostra o cartão só quando o WhatsApp gerou a prévia.

**Botões da barra de digitação**

- **Emojis** — Insere emojis no texto.
- **Gravar áudio** — Grava a voz na hora. Não importa arquivo: para enviar áudio já gravado, use Anexar → Áudios. Não existe em nota interna.
- **Anexar arquivo** — Menu com Documento, Imagens/Vídeos, Áudios e Contato (envia um cartão de contato). Os três primeiros já filtram os formatos aceitos. Desativado em nota interna. Dá para escolher vários arquivos de uma vez (veja abaixo).
- **Mensagens rápidas** — Modelos de texto prontos (ver [Mensagens rápidas](https://docs.convergefy.com.br/kb/mensagens-rapidas.md): atalho "/", favoritas e variáveis do contato).
- **Automações manuais** — Dispara uma automação à mão para aquele contato.
- **Modo nota interna** — Alterna para registrar uma nota só da equipe.
- **Agendar mensagem** — Programa um envio para o futuro.

**Anexar vários arquivos de uma vez**

Dá para escolher até 10 arquivos, que vão para uma bandeja acima do campo (_"{N} de 10"_) com legenda por arquivo (_"Legenda (opcional)..."_) e um × para tirar cada um.

O WhatsApp não junta tipos diferentes numa mensagem só (imagem com PDF, áudio com PDF): cada arquivo vai como uma mensagem. Áudio não tem legenda: a bandeja avisa _"Áudio é enviado sem legenda."_

> **Mensagens com botões: quem envia é a automação**
>
> A caixa de digitação não monta mensagens com botões ou lista. Isso é feito nas [Automações](https://docs.convergefy.com.br/kb/automacoes.md) (botões no passo de texto e passo Menu interativo, só em conexões WhatsApp Web).
>
> Na conversa, elas aparecem com o desenho de botões:
>
> - o botão de link abre o endereço;
> - o de código copia o código;
> - o de resposta rápida só o contato toca;
> - o de ligação não completa a chamada daqui.
>
> Quando o cliente toca num botão ou linha da lista (inclusive nos botões de resposta rápida de um template da API Oficial), entra uma mensagem de texto normal com o rótulo do botão (ex.: _"Falar com atendente"_). Quem ramifica pela escolha é a automação.

**Enviar e receber contatos (cartão de contato)**

Para enviar, abra Anexar → Contato, que abre "Enviar contato" (_"Escolha quem você quer enviar como cartão de contato."_). Busque em _"Buscar contato..."_, marque um ou vários e clique em "Enviar 1 contato" / "Enviar {N} contatos". "Incluir e-mail" e "Incluir endereço" valem para todos os marcados. Contato sem telefone aparece com "Sem telefone" e não dá para marcar. Cabem até 257 contatos por mensagem. Na API Oficial, a foto do contato não vai no cartão.

Para receber: o contato que o cliente manda aparece como um cartão com o nome. O botão "Conversar" cadastra a pessoa (se ainda não existir) e abre a conversa com ela; exige o nível Editar na área Contatos, e sem ele o botão some. Se o cartão tem vários contatos, o botão é "Ver todos os {N} contatos", que abre "Mostrar contato" com um "Conversar" para cada um. Cartão cujo número não tem WhatsApp mostra "Sem WhatsApp" e não oferece "Conversar".

**Enviar um template (API Oficial) com cabeçalho de mídia**

Se o cabeçalho do template for imagem, vídeo ou documento, o formulário mostra "Imagem do cabeçalho", "Vídeo do cabeçalho" ou "Documento do cabeçalho" para anexar o arquivo (o seletor já filtra o formato; o cabeçalho não tem legenda). Enquanto sobe: "Enviando…". Acima do limite: "Arquivo excede o limite de {limite}."

Não saem pela plataforma: cabeçalho de localização (_"Cabeçalho de localização ainda não é suportado no envio. Escolha outro template."_) e templates de autenticação (_"Templates de autenticação ainda não podem ser enviados pela plataforma."_).

**Cada mensagem tem um menu ('Ações da mensagem')**

Para abrir o menu, passe o mouse sobre a mensagem e clique na setinha do canto do balão ("Ações da mensagem"), ou clique com o botão direito no balão. A setinha some enquanto você arrasta para selecionar texto. O botão direito dentro de um texto selecionado abre o menu normal do navegador, para copiar.

Opções:

- "Responder": cita a mensagem. Mostra a prévia (com miniatura se for mídia) e "Cancelar resposta". Clicar na citação leva à mensagem original.
- "Encaminhar".
- "Copiar": texto ou legenda; em imagem, a própria imagem. Avisa "Mensagem copiada" (ou "Não foi possível copiar a mensagem"). Vídeo não tem "Copiar".
- "Baixar", só em mídia.
- "Editar" e "Excluir", nas mensagens que você enviou.

Clicar numa imagem ou vídeo abre o visualizador de mídia, com baixar, legenda e as mesmas ações.

> **Excluir apaga também no WhatsApp do cliente**
>
> A janela "Excluir mensagem?" avisa: _"A mensagem também será apagada no WhatsApp do cliente. Não é possível desfazer."_

**Editar e excluir uma mensagem enviada**

Só valem para mensagens que você enviou por uma conexão WhatsApp Web, já confirmadas pelo WhatsApp e ainda não apagadas.

- "Editar": só nos primeiros 15 minutos e só em texto ou mídia com legenda (áudio e mídia sem legenda não editam). Salve com o ✓ "Salvar edição"; o balão mostra "Editada".
- "Excluir": vale por 48 horas. Abre "Excluir mensagem?" (veja o aviso acima). Depois o balão fica como "Mensagem excluída".

Fora dessas janelas, o item não aparece no menu.

> **Mensagens excluídas no WhatsApp**
>
> Quando alguém apaga uma mensagem (o cliente ou o atendente), o balão fica esmaecido com o rótulo "Mensagem excluída" e um ícone de proibido. Não dá para responder, citar nem encaminhar uma mensagem excluída.

## Notas internas

Uma **nota interna** é um recado da equipe para a equipe, dentro da conversa. O cliente nunca a vê. Registra contexto para o próximo atendente (ex.: _"Cliente prefere ser chamado de João"_, _"Pediu retorno só depois das 18h"_), que assim entende a situação sem perguntar de novo ao cliente.

1. **Ativar o modo** — Ligue o **"Modo nota interna"**. Aparece o banner "Modo Nota Interna" (com um × para sair) e o campo muda para _"Digite uma nota interna..."_.
2. **Escrever e salvar** — A nota fica registrada em amarelo, com o rótulo "Nota Interna" (autor e horário). A seção "Notas internas" do painel direito reúne todas.

Nota aceita só texto (_"Anexos não são suportados no modo nota interna."_), não vai ao cliente e não muda o status do atendimento.

## Mensagens rápidas e automações manuais

**Mensagens rápidas no chat**

O botão "Mensagens rápidas" (ícone de raio) abre uma lista única: Favoritos no topo, Todas abaixo, com busca (_"Buscar..."_). Vazio: "Nenhuma mensagem rápida." / "Nenhum resultado." Ver [Mensagens rápidas](https://docs.convergefy.com.br/kb/mensagens-rapidas.md).

**Automações manuais no chat**

O botão "Automações manuais" lista as automações ativas com gatilho de Execução manual (busca _"Buscar automação..."_, seções "Favoritos" e "Todas"; "Todas" só aparece quando há favoritas e não favoritas). Ao escolher uma, abre "Iniciar automação?"; confirme em "Iniciar". Vazio: "Nenhuma automação com execução manual ativa." / "Nenhuma automação encontrada."

- Sucesso: "Automação iniciada com sucesso".
- Erros: "Esta automação não está ativa." (ative a automação antes) ou "Não foi possível executar a automação."

## Ouvir áudios

Só **um áudio toca por vez** em toda a tela: começar outro pausa o anterior, mesmo de outra conversa.

Se você sair da conversa com o áudio tocando, ele continua e aparece um mini player: no rodapé da lista no computador, no topo da tela no celular. Mostra avatar e nome da conversa (ou do grupo) de onde o áudio veio, não de quem gravou, com pausar/retomar, "Fechar áudio" e uma barra de progresso. Clicar no nome leva à conversa, e a bolha do áudio pisca. Com a conversa do áudio aberta não há mini player: o próprio balão controla.

A velocidade (1,0×, 1,5×, 2,0×, 2,5×, 3,0×) é preferência do seu navegador e vale para todos os áudios.

### Transcrever um áudio

Nos áudios que o cliente mandou numa conversa individual, o player tem um ícone ao lado da duração; ao passar o mouse, a dica diz _"Transcrever áudio"_. Clique e espere o ícone girando (dica _"Transcrevendo…"_): o texto aparece abaixo do player, com "Ler mais" quando é longo. A transcrição fica salva e aparece para quem acessa a conexão da conversa, que também vê o ícone girando enquanto ela é feita.

- Não aparece em áudio que você enviou, em grupo, em áudio apagado pelo contato, em áudio que não baixou, enquanto o áudio ainda está sendo baixado nem no modo de seleção de mensagens.
- Se a transcrição falhar, o ícone fica vermelho (dica _"Não foi possível transcrever. Clique para tentar de novo."_). Clique para tentar outra vez.
- Se o pedido nem chegar a ser aceito, aparece o aviso _"Não foi possível transcrever o áudio."_ Tente de novo.

> **No chat aberto por outra tela não há mini player**
>
> Quando o chat abre num painel lateral (a partir do Funil, por exemplo), fechar o painel para o áudio, e não há mini player.

## Agendar mensagem

1. **Abrir** — Clique em **Agendar mensagem**. Abre "Agendar mensagem" (ou "Editar agendamento" ao editar).
2. **Definir quando enviar** — Em "Quando enviar", escolha data e horário (_"Selecione data e horário"_). Precisa ser no futuro e em até 365 dias.
3. **Escolher o que enviar** — Em "O que enviar", escreva a mensagem (_"Mensagem ou / para atalhos"_). É o mesmo editor do chat: aceita anexo (com legenda) e o atalho "/". Em conexão da API Oficial aparece também o seletor "Mensagem" / "Template", para agendar um template aprovado. Texto com link mostra o cartão da [prévia de link](https://docs.convergefy.com.br/kb/chat-mensagens.md). O × fica guardado no agendamento.
4. **Confirmar** — Clique em **"Agendar envio"** (ou **"Salvar alterações"**).

**Onde ficam e como gerenciar os agendamentos**

Os agendamentos pendentes ficam no painel "Agendamentos" (à direita) e também como balões no fim da conversa. Cada um tem "Editar mensagem agendada" (ou "Editar template agendado") e "Excluir mensagem agendada".

Na API Oficial, se a janela de 24 h estiver fechada ou fechar antes do horário marcado, a janela avisa que a mensagem só chega se o contato responder antes. O botão "Usar um template" troca para template (ver [Limites e regras](https://docs.convergefy.com.br/kb/chat-status.md)).

- Sucesso: "Agendamento salvo para \[data/hora].", "Agendamento atualizado.", "Agendamento excluído."
- Erros: "Não foi possível salvar o agendamento." (também "atualizar" e "excluir") e "Escolha uma data e horário futuros" (data no passado).

## Transferir e encaminhar

Transferir passa o atendimento inteiro a outra pessoa. Encaminhar copia mensagens para outro contato.

> **Antes de transferir ou encaminhar**
>
> - Transferir: se você não pode ver todas as conversas e transferiu para outra pessoa (ou só para um departamento), a conversa fecha para você. Ela deixou de ser sua.
> - Encaminhar assume o atendimento, como qualquer envio: conversa em Aguardando passa para você e finalizada é reaberta. A que já está em atendimento continua com quem atende.

**Transferir o atendimento**

No cabeçalho, clique em **"Transferir"**. Abre "Transferir para": escolha "Selecione departamento" e/ou "Selecione atendente" e clique em "Transferir". A conversa vai para Aguardando do destino. Se você escolher só um departamento com distribuição automática, o sistema já pode escolher um atendente dele.

**Encaminhar mensagens (até 10)**

No menu "Ações da mensagem" escolha "Encaminhar".

- Entra o modo de seleção: barra no topo (_"X de 10 selecionada(s)"_) e uma caixinha em cada mensagem. Marque até 10; o × (_"Cancelar seleção"_) sai do modo.
- Clique em "Encaminhar". Em "Encaminhar {N} mensagem(ns)", busque o destino (_"Buscar conversa ou contato..."_), até 10 destinos.
- Para destinos sem conexão definida aparece o seletor "Enviar por" (_"Selecione a conexão"_).
- Vazio: "Nenhuma conversa recente" / "Nenhuma conversa ou contato encontrado".

O que acontece no envio:

- Conversa em andamento sai pela conexão dela. O seletor vale para contatos sem conversa e conversas sem conexão disponível.
- Contato sem conversa ganha uma nova na conexão escolhida, com você como responsável.
- Mídia reusa o arquivo guardado no sistema. Mensagens cujo arquivo não está mais disponível ficam de fora; o restante segue.
- Um destino com falha não impede os outros. Quem falhou fica marcado na janela com o motivo (_"Você não tem acesso a esta conversa"_, _"Conexão indisponível para este envio"_, _"Não foi possível abrir a conversa"_ ou _"Não foi possível enviar"_), e a janela continua aberta para tentar de novo. Nesse destino, as mensagens que faltavam também não saem.
