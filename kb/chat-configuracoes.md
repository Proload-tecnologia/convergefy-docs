# Atendimento / Chat: Configurações e permissões

As opções de atendimento (para você e para a empresa toda) e os níveis de acesso que decidem o que cada membro vê e faz no Chat.

Na Central de Ajuda: https://docs.convergefy.com.br/#/chat-configuracoes

## Em resumo

Esta página reúne o que se ajusta no [Chat](https://docs.convergefy.com.br/kb/chat.md): as **configurações de atendimento** (algumas valem só para você, outras para a empresa toda) e as **permissões**, que decidem quem vê todas as conversas, quem vê só as suas e as que estão sem dono nos seus departamentos, e quem pode mudar as opções da empresa. Os níveis de cada membro ficam em [Equipe e permissões](https://docs.convergefy.com.br/kb/equipe-permissoes.md).

## Configurações de atendimento

A engrenagem ao lado do filtro abre a janela lateral "Configurações de atendimento" (_"Como as conversas aparecem na lista e o que acontece ao finalizar."_), com duas partes.

- **Para você** — "Fechar conversa ao finalizar": ao finalizar, a conversa sai da tela e você volta para a lista. Desligado, ela continua aberta. Vale só para a sua conta.
- **Para toda a empresa** — Só aparece para quem tem o nível Administrar na área Atendimento, ou para administradores.

Em "Para toda a empresa":

- **Manter atendente ao finalizar** — A conversa continua com quem atendeu. Desligado, fica sem atendente ao finalizar. Vem ligado.
- **Manter departamento ao finalizar** — A conversa continua no departamento para onde foi transferida. Desligado, fica sem departamento ao finalizar. Vem ligado.
- **Distribuição de conversas** — Abre o painel "Distribuição de conversas" (_"Para quem vão as conversas que chegam sem atendente."_). Explicada em [Tags e Departamentos](https://docs.convergefy.com.br/kb/tags-departamentos.md).
- **Mostrar nome do atendente na lista** — O primeiro nome de quem atende aparece no card da conversa. Desligado, só o ícone. Vem desligado.
- **Mandar como link o anexo não aceito** — Só na API Oficial: o arquivo que o WhatsApp não aceita vai ao contato como uma mensagem de texto com um link para baixar (_"Baixe aqui o arquivo {nome}: {link}"_, depois da legenda, se houver). No chat, a mensagem continua aparecendo como anexo. Desligado, o envio desse arquivo falha. Vem desligado. Não muda nada no WhatsApp Web.

Como os dois primeiros vêm ligados, um cliente finalizado que volta a escrever reabre em Aguardando com o mesmo atendente e departamento.

## Permissões de acesso ao atendimento

Conversa de outro atendente fica travada para quem não pode ver todas as conversas, para duas pessoas não mexerem no mesmo cliente. O que aparece depende de onde você tentou abrir:

- “{nome} é responsável por essa conversa” — tela no lugar da conversa quando ela é de outra pessoa. Se não dá para saber quem é, o título é _"Esta conversa está restrita"_, com o recado _"Peça a transferência para continuar esse atendimento."_ Resolver: peça a transferência: o atendente responsável (ou quem pode ver todas as conversas) transfere o atendimento para você.
- “Todos os atendimentos deste contato estão sendo conduzidos por outros atendentes. Você não tem acesso para abrir aqui.” — aparece ao abrir a conversa a partir de outra tela (cartão do Funil, painel de Rastreamento): nenhuma conversa desse contato está livre para você. Na tela de Chat elas simplesmente não são listadas. Resolver: peça a transferência ao colega responsável, ou a alguém que pode ver todas as conversas.
- “Você não tem permissão para fazer isso.” — aviso ao tentar agir no chat de outro atendente. Resolver: a conversa é de outra pessoa ou de uma conexão que você não acessa: peça transferência ou apoio de quem pode ver todas.
