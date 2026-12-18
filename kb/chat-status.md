# Atendimento / Chat: Status, limites e erros

O que acontece depois do envio: o status de cada mensagem no balão, as etiquetas e recibos, os limites de tamanho e formato, a janela de 24 horas da API Oficial e os erros que podem aparecer.

Na Central de Ajuda: https://docs.convergefy.com.br/#/chat-status

## Em resumo

Depois que você envia, o balão da mensagem mostra se ela saiu, se foi entregue e lida, ou se falhou e por quê. Esta página explica esses estados, os limites de cada mensagem e os erros esperados. Como escrever e enviar está em [Enviar mensagens](https://docs.convergefy.com.br/kb/chat-mensagens.md).

Algumas regras mudam conforme o tipo de conexão: WhatsApp Web (liga por QR Code) ou API Oficial (o WhatsApp Business da Meta, também chamado WABA). Veja [Conexões](https://docs.convergefy.com.br/kb/conexoes.md).

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo.

| O que você vê                                                                           | O que fazer                                                                                                                                                                                                                                                                                                                                        |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Falha ao enviar" no balão (vermelho)                                                   | O navegador não conseguiu mandar a mensagem para a Convergefy, em geral por internet instável, e ela nem chegou a sair. Clique em "Tentar novamente"; se persistir, confira sua internet.                                                                                                                                                          |
| "Não foi possível enviar" no balão (vermelho, às vezes sublinhado)                      | A mensagem chegou à Convergefy, mas o WhatsApp não a entregou. Clique no texto para ver o motivo, resolva o que ele indica e use "Tentar novamente", quando aparecer.                                                                                                                                                                              |
| Falha sem o botão "Tentar novamente"                                                    | Reenviar não adianta: conta do WhatsApp restrita, contato que bloqueou o número ou envio não autorizado.                                                                                                                                                                                                                                           |
| Aviso "Fora da janela de 24 h: o WhatsApp só entrega template até o contato responder." | Na API Oficial, só um template aprovado pela Meta reabre a conversa. Use o botão "Enviar template".                                                                                                                                                                                                                                                |
| Faixa âmbar "A conexão {nome} está desconectada. As mensagens não saem até ela voltar." | A faixa é explicada em [Enviar mensagens](https://docs.convergefy.com.br/kb/chat-mensagens.md). Reconecte o número em [Conexões](https://docs.convergefy.com.br/kb/conexoes.md). A faixa some sozinha quando a conexão volta. Mensagem enviada nesse meio-tempo fica como "Falha ao enviar": use "Tentar novamente". |
| "A conexão desta conversa não está pronta para enviar."                                 | Confira em Conexões se o número está conectado; reconecte se preciso e reenvie.                                                                                                                                                                                                                                                                    |
| "Selecione uma conexão para enviar a mensagem."                                         | Escolha o número no seletor de conexão do cabeçalho.                                                                                                                                                                                                                                                                                               |
| "O arquivo anexado não está mais disponível. Anexe de novo."                            | Anexe o arquivo outra vez e reenvie.                                                                                                                                                                                                                                                                                                               |

## Status de envio no balão

**O que cada estado da mensagem significa**

- **Enviando** (blue) — a mensagem está saindo (relógio ou ícone girando). Anexo enviado por você mostra um anel com a porcentagem (ex.: "37%") sobre a imagem ou o vídeo, ou no lugar do botão de tocar ou baixar. A primeira metade é o arquivo subindo; depois o anel avança devagar até 95% enquanto espera o WhatsApp, pula para 100% quando a mensagem sai e some. Se o envio falhar, some sem chegar a 100%. O anel só aparece na aba do navegador que enviou: recarregando a página ou em outro aparelho, volta o relógio. Não há como cancelar.
- **Falha ao enviar** (red) — o seu navegador não conseguiu mandar a mensagem para a Convergefy (em geral internet instável). Ela nem chegou a sair. Como resolver: clique em Tentar novamente; se persistir, confira sua internet.
- **Não foi possível enviar** (red) — a mensagem chegou à Convergefy, mas o WhatsApp não a entregou. Como resolver: clique no texto para ver o motivo; resolva o que ele indica e use Tentar novamente, quando aparecer.

Quando o WhatsApp informa por que não entregou, "Não foi possível enviar" fica sublinhado e clicável. Abre "Falha no envio" com:

- **Código** — o código de erro do WhatsApp (só quando existe).
- **Motivo** — a explicação em português, para os erros mais comuns. Nos outros, o texto original do WhatsApp, que costuma vir em inglês.
- **Quando** — data e hora da falha.
- **Detalhes técnicos** — a resposta completa do WhatsApp, com botão de copiar. Útil para mandar ao suporte.

* Vale para a falha na hora do envio (número sem WhatsApp, mensagem recusada pela Meta) e para a que o WhatsApp avisa depois (janela de 24h fechada na API Oficial). Algumas falhas não trazem motivo, como conexão fora do ar por muito tempo: o texto aparece sem sublinhado.
* Com a conexão desconectada, a mensagem não sai e fica no balão como "Falha ao enviar", com "Tentar novamente". Reenvie depois que a conexão voltar.
* Em mensagens de template (API Oficial), a falha aparece só como "Falha no envio", sem detalhes e sem "Tentar novamente".
* "Tentar novamente" aparece embaixo da falha. Não aparece quando reenviar não adianta: conta do WhatsApp restrita, contato que bloqueou o número ou envio não autorizado.
* Por que falha: em geral a conexão está caída (WhatsApp Web desconectado), o número não tem WhatsApp ou, na API Oficial, a janela de atendimento fechou ou o status da conexão bloqueia o envio (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)).

## Tempo real e o "digitando..."

Mensagens novas, contagens e a bolinha de status da conexão atualizam sozinhas, sem recarregar. Detalhes em [Tempo real](https://docs.convergefy.com.br/kb/tempo-real.md) e [Notificações](https://docs.convergefy.com.br/kb/notificacoes.md).

> **Aviso de sincronização de histórico**
>
> Coexistência é quando o número da API Oficial já vinha sendo usado no WhatsApp Business App. Quando uma conexão em coexistência importa o histórico do WhatsApp, o topo do Chat mostra "Sincronizando histórico" (depois, "Sincronização de histórico"), com barra e percentual por conexão. Só vê quem tem o nível Administrar na área Conexões, ou administrador. Ao terminar: "Histórico concluído". Se o cliente recusar: "Cliente recusou compartilhar o histórico" (fecha no ×). As conversas antigas entram sozinhas, já finalizadas. Detalhes em [Conexões](https://docs.convergefy.com.br/kb/conexoes.md).

> **Sobre o 'digitando.../gravando áudio...'**
>
> O cliente vê _"digitando…"_ / _"gravando áudio…"_ no WhatsApp dele quando você digita ou grava áudio numa conversa de conexão WhatsApp Web, e quando uma automação envia (toggle "Mostrar digitando" num passo de mensagem; ver [Automações](https://docs.convergefy.com.br/kb/automacoes.md)). Nota interna não emite o aviso, e a API Oficial também não. O contrário não existe: a Convergefy não mostra "o cliente está digitando" ao atendente.

## Etiquetas e recibos no balão

**Quem enviou, formulário de anúncio e recibos**

- Etiqueta de origem: além do nome do atendente, o balão pode mostrar quem enviou de fato: "Agente de IA" (um [agente de IA](https://docs.convergefy.com.br/kb/agentes-ia.md) respondendo a conversa, ou um agente de automação dentro de uma automação), "Agendada", "Disparo em massa", "API", "Celular" (enviada pelo aparelho, em conexão de coexistência), "Sistema" ou "Automação" com o nome da automação. Na lista, o card mostra o ícone da origem da última mensagem.
- Encaminhada: numa mensagem recebida que o cliente encaminhou de outra conversa (vale para WhatsApp Web e API Oficial), aparece acima do conteúdo o texto _"Encaminhada"_, em itálico e com um ícone de seta dupla. Não aparece em mensagem apagada.
- Resposta de formulário de anúncio: aparece como um cartão no meio da conversa, no momento em que o contato enviou o formulário.
- Cartão de link: mensagem com link mostra a prévia do site acima do texto (ver "Prévia de link", em [Enviar mensagens](https://docs.convergefy.com.br/kb/chat-mensagens.md)).
- Recibos: ✓ enviado, ✓✓ entregue, ✓✓ azul lido. Em áudio, "Áudio escutado". Em grupo ficam escondidos.
- Histórico longo: a conversa carrega aos poucos. Ao subir para ver mensagens antigas, aparece "Ir para as mensagens mais recentes".
- Conexão sem acesso: as mensagens aparecem como "Conteúdo restrito", a conexão aparece no seletor como "Sem acesso" (_"Você não tem acesso a esta conexão"_) e a caixa de digitação fica bloqueada.

## Limites e regras

**Limites de tamanho, formato e a janela de 24h (API Oficial)**

- Texto: até 4096 caracteres, ou 1024 quando é legenda de anexo. Mensagem agendada: 2000.
- Anexos: até 100 MB cada, em lotes de até 10 arquivos. Formatos: imagens (jpg, png, gif, webp), vídeo (mp4, 3gpp), áudio (ogg, webm, mp3, m4a, aac) e documentos (pdf, doc, docx, xls, xlsx, ppt, pptx, txt e, só em WhatsApp Web, zip e csv). Na API Oficial o WhatsApp aplica tetos menores por tipo (abaixo).
- Tetos da API Oficial: a Meta recusa acima de 5 MB para imagem, 16 MB para vídeo, 16 MB para áudio e 100 MB para documento. Para reduzir recusas, a plataforma ajusta o arquivo sozinha:

  - JPEG e PNG acima de 5 MB são reduzidos;
  - GIF vira MP4;
  - áudio fora dos formatos aceitos vira OGG/Opus.

  Se a conversão falhar, a mensagem sai com _"Não foi possível converter o anexo para um formato aceito pela WABA."_ Vídeo e áudio acima de 16 MB e documento acima de 100 MB não são reduzidos: a própria plataforma recusa antes de mandar, e a mensagem fica como "Não foi possível enviar", com o motivo ao clicar no texto (ex.: _"A WABA aceita vídeos de até 16 MB."_). Comprima antes.

  Com a opção "Mandar como link o anexo não aceito" ligada (em [Configurações de atendimento](https://docs.convergefy.com.br/kb/chat-configuracoes.md)), o arquivo que a plataforma recusa na hora de mandar (como vídeo ou áudio acima de 16 MB, ou uma conversão que falhou) vai ao cliente como texto com um link para baixar, em vez de falhar: a legenda, se houver, e _"Baixe aqui o arquivo {nome}: {link}"_. Documento de tipo que a API Oficial não aceita (como ZIP ou CSV) é barrado já ao anexar e não vira link (ver "Ao anexar arquivos", abaixo). Ao abrir o link, o cliente vê por um instante _"Abrindo o link…"_ e o download começa (se não começar, _"Não abriu? Clique aqui."_). Link que não vale mais mostra _"Este link não está mais disponível."_
- Nota interna: só texto, sem anexo.
- Agendamento: data e hora futuras, em até 365 dias.
- Template: só em conexão da API Oficial. O WhatsApp só permite mensagem livre até 24 horas depois da última mensagem do cliente. Passada a janela, só um template aprovado pela Meta reabre a conversa.
- Conversa que veio de um anúncio de clique para o WhatsApp: a Meta pode abrir uma janela maior que 24 horas (em geral, 72 horas). O prazo maior só aparece depois que você envia uma mensagem na conversa e a Meta confirma o envio: é nessa confirmação que ela informa o prazo. Antes disso, o aviso mostra a janela de 24 horas.
- Aviso da janela (API Oficial): com uma conexão da API Oficial escolhida, uma linha acima da caixa de mensagem mostra a janela daquela conexão:

  - _"Janela de atendimento aberta até 15:30."_
  - Na última hora, em âmbar: _"A janela de atendimento fecha em 20 min."_
  - Se vai até o dia seguinte: _"Janela de atendimento aberta até amanhã, 15:30."_
  - Se vai mais longe (conversa de anúncio): o dia da semana, como _"Janela de atendimento aberta até qui., 15:30."_, ou a data, como _"Janela de atendimento aberta até 28/11, 15:30."_
  - Fechada: _"Fora da janela de 24 h: o WhatsApp só entrega template até o contato responder."_, com o botão "Enviar template".

  A janela é por conexão: se a conversa escolhe a linha de envio, trocar de conexão troca o aviso. Mensagem do histórico importado na coexistência não abre janela. O aviso só informa; se a mensagem sair fora da janela, a falha aparece no balão.

## Erros e avisos esperados

**Ao iniciar conversa ou criar contato**

- “Telefone é obrigatório.” — faltou o número. Resolver: informe o telefone do contato.
- “Telefone inválido. Verifique o número informado.” — o número não é válido. Resolver: confira DDD e dígitos.
- “Selecione uma conexão para iniciar a conversa.” — faltou a conexão. Resolver: escolha por qual número iniciar.
- “Não foi possível criar o contato.” — falha ao cadastrar o lead. Resolver: revise nome, telefone e e-mail e tente de novo.
- “Não foi possível iniciar a conversa.” — falha genérica ao abrir a conversa. Resolver: tente de novo; se persistir, recarregue a página.

**Ao enviar uma mensagem**

- “Selecione uma conexão para enviar a mensagem.” — faltou a conexão (ao encaminhar, a frase termina em 'para encaminhar'). Resolver: escolha o número no seletor de conexão do cabeçalho.
- “Este contato não tem um telefone válido para WhatsApp.” — o contato está sem número utilizável. Resolver: edite o contato e cadastre um telefone válido.
- “A conexão desta conversa não está pronta para enviar.” — a conexão foi removida, está desligada ou fora do ar (WhatsApp Web caído, ou número da API Oficial desconectado na Meta). Resolver: confira em Conexões se o número está conectado; reconecte se preciso e reenvie.
- “A mensagem respondida não está mais disponível.” — a mensagem citada não pode mais ser usada (por exemplo, ainda não foi confirmada pelo WhatsApp). Resolver: envie de novo sem citar, ou cite outra mensagem.
- “O arquivo anexado não está mais disponível. Anexe de novo.” — o anexo ainda está sendo processado ou expirou. Resolver: anexe o arquivo outra vez e reenvie.
- “Não foi possível enviar a mensagem.” — falha genérica no envio. Resolver: tente de novo; se persistir, confira a conexão e o contato.
- “Anexos não são suportados no modo nota interna.” — tentou anexar numa nota. Resolver: saia do modo nota interna para enviar arquivos.

**Ao anexar arquivos**

- “O arquivo "{nome}" excede o limite de 100 MB.” — o anexo passou do tamanho. Os outros arquivos do lote seguem. Resolver: reduza ou comprima o arquivo.
- “O arquivo "{nome}" não é um tipo aceito.” — tipo de arquivo não suportado. Resolver: use um formato aceito (ver Limites e regras).
- “A API oficial do WhatsApp não aceita "{nome}" como documento.” — a conversa é da API Oficial e a Meta não aceita esse documento (por exemplo ZIP ou CSV). Resolver: envie por uma conexão WhatsApp Web ou converta para PDF, DOC, XLS, PPT ou TXT.

**Ao editar, apagar, encaminhar ou carregar**

- “Não deu para editar agora. A mensagem pode ainda estar sendo enviada, a conexão pode estar fora do ar ou o prazo de 15 minutos já passou.” — a edição foi recusada. Resolver: espere a mensagem ser enviada e tente de novo; passados 15 minutos, não dá mais para editar.
- “Não deu para apagar agora. A mensagem pode ainda estar sendo enviada, a conexão pode estar fora do ar ou o prazo de cerca de dois dias já passou.” — a exclusão foi recusada. Resolver: espere a mensagem ser enviada e tente de novo; passado o prazo, não dá mais para apagar para todos.
- “Não foi possível encaminhar as mensagens.” — falha ao encaminhar. Resolver: confira o destino e a conexão e tente de novo.
- “Não foi possível carregar a conversa.” — falha ao abrir a conversa pelo cartão do Funil ou pelo painel de Rastreamento. Resolver: tente abrir de novo; se persistir, recarregue a página.

> **Templates da API Oficial e automações**
>
> Mensagens de template (API Oficial) têm avisos próprios, entre outros (ver [Erros e avisos comuns](https://docs.convergefy.com.br/kb/erros-comuns.md)):
>
> - _"Este template não pode ser enviado para este contato agora. Confira se ele está aprovado."_
> - _"Preencha todas as variáveis do template."_
> - _"Preencha o valor dos botões do template."_
> - _"A Meta recusou o arquivo do cabeçalho. Confira o arquivo escolhido."_
> - _"Este template usa um recurso que a Convergefy ainda não envia."_
>
> As automações também já enviam templates pela API Oficial (ver [Automações](https://docs.convergefy.com.br/kb/automacoes.md)).
