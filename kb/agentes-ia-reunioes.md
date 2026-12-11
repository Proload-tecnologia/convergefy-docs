# Agentes de IA: Marcar reuniões

O agente de IA pode marcar, remarcar e cancelar reuniões durante a conversa: oferece os horários livres de quem atende, confirma com o contato e marca na agenda do Google dessa pessoa.

Na Central de Ajuda: https://docs.convergefy.com.br/#/agentes-ia-reunioes

## Em resumo

Com **"Marcar reuniões"** ligado, o contato pede uma reunião no chat e o agente resolve sozinho, sem esperar um atendente:

1. escolhe o **tipo de reunião** que combina com a conversa;
2. oferece **horários livres** de quem atende;
3. quando o contato escolhe um dos horários, ou diz ele mesmo um dia e uma hora, o agente **marca na hora**, sem pedir outra confirmação;
4. a reunião entra na agenda do Google de quem atende e aparece na [Agenda](https://docs.convergefy.com.br/kb/agenda.md), ligada ao contato, e o contato recebe uma **mensagem de confirmação** (a padrão ou a que você escreveu no tipo), com o link do Google Meet quando houver;
5. se depois o contato disser que não pode comparecer, o mesmo agente **remarca ou cancela**, só depois do "sim" do contato.

Quem atende recebe o **convite do Google por e-mail**, e a conversa ganha uma linha de sistema que leva à reunião.

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo.

| O que você vê                                                                                            | O que fazer                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Na aba Agenda: "Nenhum atendente conectou a agenda do Google" ou "{N} atendentes sem a agenda do Google" | O agente não marca reuniões com quem aparece na lista. Cada atendente conecta a própria agenda na tela [Agenda](https://docs.convergefy.com.br/kb/agenda.md).                               |
| O agente não oferece reunião, mesmo com "Marcar reuniões" ligado                                         | Confira se você clicou em **"Salvar"** e **"Publicar alterações"**, se há ao menos um tipo, se as pessoas de "Quem atende" conectaram a agenda do Google e se as ferramentas de reunião estão ligadas em "Config. LLM". |
| O agente diz que não há horário livre                                                                    | Veja a grade de horários do tipo, a "Antecedência mínima", o "Agendar até" e se a pessoa que atende já está ocupada na [Agenda](https://docs.convergefy.com.br/kb/agenda.md). Uma reunião longa não cabe numa faixa curta.  |
| Ao salvar: "Adicione ao menos um tipo de reunião."                                                       | Com "Marcar reuniões" ligado é preciso ter um tipo. Clique em **"Adicionar tipo"**.                                                                                                                                     |
| Ao salvar: "Escolha quem atende." ou "Escolha ao menos dois membros para o rodízio."                     | Abra o tipo com o aviso e escolha as pessoas em "Quem atende".                                                                                                                                                          |
| O contato recebeu "Não consegui concluir agora. Pode me dizer outro horário que funcione para você?"     | O horário foi ocupado entre a oferta e o envio, ou o Google falhou. Nada foi marcado: o agente oferece outro horário.                                                                                                   |
| O contato recebeu "Não consegui cancelar agora. Vou pedir para um atendente verificar."                  | A reunião **continua marcada** e a conversa foi passada para os atendentes. Cancele pela [Agenda](https://docs.convergefy.com.br/kb/agenda.md).                                                                             |
| O agente não remarca uma reunião e chama um atendente                                                    | Reunião criada à mão na Agenda, ou de um tipo que já foi removido, só pode ser cancelada pelo agente. O horário novo precisa de um atendente.                                                                           |
| Uma reunião foi marcada num horário em que o atendente tinha compromisso no Google                       | O agente só enxerga os eventos da Agenda e os do Google com \[convergefy] no título. Peça ao atendente para pôr \[convergefy] no título do compromisso. Veja "O que conta como horário livre".                          |

## Ligar e configurar

A configuração fica na aba **"Agenda"** da página do agente (a última aba, depois de "Horários"). Como as outras abas, nada salva sozinho, e o agente só passa a usar o que está **publicado**.

1. **Conferir as agendas dos atendentes** — O agente só marca reuniões com quem conectou a própria agenda do Google. Com todos prontos, a aba mostra _"Todos os atendentes estão com a agenda do Google conectada"_. Senão, mostra quantos faltam e um chip por pessoa, com a situação: "desconectada", "falta escolher a agenda" ou "nunca conectou". Cada atendente conecta a própria agenda na tela [Agenda](https://docs.convergefy.com.br/kb/agenda.md); a aba do agente não conecta.
2. **Ligar** — Ligue **"Marcar reuniões"**. Ligado: _"O agente oferece os tipos abaixo quando o contato quer marcar."_ Desligado: _"O agente não marca reuniões. Os tipos abaixo ficam guardados."_
3. **Ajustar o geral** — Escolha o **"Fuso horário"**, a **"Antecedência mínima"** e **"Agendar até"** (veja a tabela abaixo).
4. **Criar os tipos** — Em **"Tipos de reunião"**, clique em **"Adicionar tipo"** e preencha cada cartão.
5. **Salvar e publicar** — Clique em **"Salvar"** e, num agente que já atende, em **"Publicar alterações"** (veja [Agentes de IA](https://docs.convergefy.com.br/kb/agentes-ia.md)).

### O que vale para todos os tipos

- **Marcar reuniões** — O interruptor geral. Desligado, o agente não oferece nem marca; os tipos ficam guardados para quando ligar de novo.
- **Fuso horário** — Cada fuso aparece com um nome amigável e o deslocamento em relação ao GMT (por exemplo, "Horário de Brasília" e _GMT-3_). A lista é agrupada em **"Brasil"** e **"Outros"**, com busca (_"Buscar fuso…"_). Padrão: "Horário de Brasília". _"Os horários dos tipos abaixo são lidos neste fuso."_ É também o fuso dos horários que o agente oferece ao contato.
- **Antecedência mínima** — "30 minutos", "1 hora", "2 horas", "4 horas", "1 dia" ou "2 dias". Padrão: 2 horas. _"O agente não oferece horário mais cedo que isso a partir de agora."_
- **Agendar até** — "7 dias", "14 dias", "30 dias", "60 dias" ou "90 dias". Padrão: 30 dias. _"Quantos dias à frente o agente oferece horários."_

### Tipos de reunião

Cada tipo é um cartão que mostra o nome, a duração e quem atende (por exemplo, "30 min" e "Ana Souza"; um ícone do modo no lugar da foto quando é rodízio, e **"Meet"** quando o link está ligado). Clique para abrir. Sem nenhum tipo, a aba mostra _"Nenhum tipo de reunião"_: _"Demonstração, consultoria, visita: cada tipo diz quanto dura, em que horários pode ser marcado e quem atende."_

- **Nome** — Obrigatório, até 100 caracteres (_"Informe o nome."_). Ex.: _"Demonstração do Produto X"_.
- **Quando usar** — Até 500 caracteres. _"O agente escolhe o tipo pela conversa lendo este campo."_ Com **mais de um tipo** é obrigatório: _"Com mais de um tipo, diga quando usar este."_ Com um tipo só é opcional, e o agente usa sempre ele.
- **Duração** — "15 min", "30 min", "45 min", "60 min" ou "90 min". Padrão: 30 min.
- **Horários** — A grade de dias e horas em que o tipo pode ser marcado. Cada tipo tem a sua: "Unhas" e "Cabelo" podem ter equipes e horários diferentes. Um tipo novo nasce de segunda a sexta, das 09:00 às 18:00. _"O agente só oferece horários em que a reunião inteira cabe nesta grade, no fuso escolhido acima."_ Sem nenhum horário: _"Escolha ao menos um horário para este tipo."_
- **Prioridades e Quem atende** — Quem fica com a reunião. Veja "Quem atende" a seguir.
- **Incluir link do Google Meet** — Ligado por padrão. _"O evento já sai com o link da chamada."_ O contato recebe o link na confirmação.
- **Modelo de título** — Opcional, até 255 caracteres. Aceita as variáveis de nome do contato, dia, hora e quem atende (veja abaixo). _"Vazio, o agente cria o título pela conversa."_ Se o título leva dia, hora ou atendente, ele é refeito quando a reunião é remarcada.
- **Mensagem de confirmação** — Opcional, até 1000 caracteres. É o que o contato recebe quando a reunião é marcada. Vazio, sai o padrão: _"Reunião marcada: terça, 08/12, às 14:00, com Ana."_ Aceita as variáveis do título e o "Link do Meet".
- **Mensagem de remarcação** — Opcional, até 1000 caracteres. O mesmo, para quando a reunião é remarcada. Vazio, sai _"Reunião remarcada para terça, 08/12, às 14:00, com Ana."_

**Variáveis do título e das mensagens**

Para inserir uma variável, clique no botão **{ }** no canto do campo ou digite **{**: abre a lista, e a escolhida entra no texto como uma etiqueta.

| Variável          | Vira                                     | Exemplo                     |
| ----------------- | ---------------------------------------- | --------------------------- |
| "Nome do contato" | o nome do contato (sem nome, o telefone) | Maria                       |
| "Dia"             | o dia da semana e a data                 | terça, 08/12                |
| "Hora"            | a hora de início, no fuso do agendamento | 14:00                       |
| "Quem atende"     | quem atende                              | Ana                         |
| "Link do Meet"    | o link do Google Meet (só nas mensagens) | <https://meet.google.com/…> |

Com "Incluir link do Google Meet" ligado e sem o "Link do Meet" na mensagem, o link vai numa linha no fim, para o contato nunca ficar sem ele. Exemplo: _"Prontinho, \[Nome do contato]! Sua demonstração ficou para \[Dia], às \[Hora], com \[Quem atende]."_ chega como _"Prontinho, Maria! Sua demonstração ficou para terça, 08/12, às 14:00, com Ana."_ e, na linha de baixo, _"Link: ..."_.

O botão **"Remover tipo"** apaga o cartão. Ele só deixa de valer nas conversas depois de salvar e publicar.

### Quem atende

Cada tipo diz quem fica com a reunião em duas partes: quem tem **prioridade** e, abaixo, a **distribuição** ("Quem atende"). Só entram **atendentes ativos com a agenda do Google conectada**: quem não conectou é pulado.

- **Priorizar o atendente principal do contato** — _"O atendente definido no cadastro do contato."_ Ligado por padrão.
- **Priorizar quem está atendendo a conversa** — _"Quem responde o contato no chat agora."_ Ligado por padrão. Com os dois ligados, o atendente principal vem primeiro.
- **Se o atendente priorizado estiver ocupado** — Aparece com ao menos uma prioridade ligada. **"Passar para o próximo atendente"** (padrão): no horário em que o priorizado está ocupado, a reunião vai para o próximo priorizado e depois para a distribuição. **"Marcar só com ele"**: o agente só oferece os horários livres do primeiro priorizado que tem agenda do Google. A distribuição só vale quando nenhum priorizado tem agenda.

Acima de "Quem atende", a aba diz quando a reunião chega lá. Com "Passar para o próximo atendente": _"Sem atendente priorizado com agenda do Google, ou com ele ocupado, a reunião vai para:"_. Com "Marcar só com ele": _"Sem atendente priorizado com agenda do Google, a reunião vai para:"_. Sem prioridade ligada: _"A reunião vai para:"_.

O campo "Quem atende" é uma lista com um ícone e uma explicação de uma linha por opção. Depois de escolher, a explicação da opção fica embaixo do campo. Na opção de departamento, cada departamento mostra a quantidade de membros (_"3 membros"_, _"1 membro"_).

| Opção                     | Como a reunião é distribuída                                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Um membro"               | A reunião é com essa pessoa.                                                                                                                                   |
| "Rodízio entre membros"   | Fica com a reunião quem, entre os membros livres no horário, tem menos reuniões desde 30 dias atrás (veja "Como o rodízio escolhe"). Precisa de ao menos dois. |
| "Rodízio no departamento" | Mesma regra, entre quem está no departamento na hora de marcar. Quem entra ou sai do departamento entra ou sai do rodízio.                                     |
| "O agente escolhe"        | O agente vê quem está livre em cada horário e escolhe pela conversa, sempre dentro do grupo de **"O agente escolhe entre"** (membros ou um departamento).      |

Só **membros ativos** entram. Um membro removido aparece como "Membro removido" no cartão, e um tipo em que ninguém pode atender fica **indisponível**: o agente não o oferece e diz ao contato que um atendente vai ajudar.

**Como o rodízio escolhe**

Entre os que estão livres no horário, fica com a reunião quem tem **menos reuniões na Agenda** (como responsável ou convidado), contando de 30 dias atrás em diante (passadas recentes e futuras, de qualquer tipo e de qualquer origem). Contar tudo, e não só o tipo, divide a carga real quando dois tipos usam o mesmo grupo. No empate, vale quem recebeu reunião há mais tempo (quem nunca recebeu vem antes) e, depois, a ordem de entrada na empresa.

Com prioridade ligada, o rodízio só vale quando nenhum priorizado com agenda está livre no horário (ou quando não há priorizado com agenda). Quem é priorizado não entra de novo no rodízio. Se a mesma pessoa é o atendente principal e quem atende a conversa, ela conta uma vez só.

## Como o agente conduz a conversa

O agente nunca calcula data, conflito nem rodízio: ele recebe a lista de horários pronta do sistema e devolve o escolhido.

1. **Escolher o tipo** — Com um tipo só, usa sempre ele. Com vários, escolhe pelo campo "Quando usar"; na dúvida, pergunta ao contato.
2. **Oferecer horários** — Consulta os horários livres do tipo e oferece **só os que a consulta devolveu**, no fuso configurado. Sem pedido de dia, a lista traz os próximos 5 dias com horário, com até 8 horários por dia. Se o contato pede um dia específico, o agente consulta aquele dia.
3. **Entender a escolha do contato** — Quando o contato escolhe um dos horários oferecidos, ou diz ele mesmo um dia e uma hora, o agente **marca na hora**: a escolha já vale como o "sim". Se o horário que o contato propôs não puder ser marcado, o agente explica o motivo e oferece outros. Ele **só pergunta antes** quando falta o dia ou a hora, ou quando não dá para saber qual horário o contato quis. Num tipo com "O agente escolhe", escolhe também quem atende.
4. **Marcar e confirmar** — A reunião é criada quando a resposta do agente é enviada, e o contato recebe numa só mensagem a "Mensagem de confirmação" do tipo. Se o campo está vazio, sai o padrão, por exemplo:

   _"Reunião marcada: sexta, 04/12, às 14:00, com Ana Souza."_ e, com Meet, uma segunda linha _"Link: ..."_.

> **Quem confirma é o sistema, não o agente**
>
> O agente é instruído a **não dizer** que marcou, remarcou ou cancelou: a confirmação sai sozinha, pelo sistema, só **depois** de a ação dar certo. Na resposta em que o agente marca ou remarca, **só a confirmação** chega ao contato: o que o agente escreveu nessa resposta é descartado, para o contato não receber duas mensagens dizendo a mesma coisa. Assim o contato nunca recebe confirmação de algo que não aconteceu. Se o contato mandar outra mensagem no meio da resposta, ou um atendente assumir a conversa, a resposta é descartada e **nada é marcado**.

**O que conta como horário livre**

- Os horários são de **30 em 30 minutos**, começando na hora cheia ou na meia hora, e a reunião inteira precisa caber na faixa do tipo.
- Entram só horários depois da "Antecedência mínima" e dentro de "Agendar até". A lista que o agente oferece começa **30 minutos depois** da antecedência mínima, para o horário oferecido continuar valendo enquanto o contato responde. Um horário que o próprio contato propõe vale pela antecedência mínima, sem esses 30 minutos.
- **Ocupado** é quem é responsável por outro evento da [Agenda](https://docs.convergefy.com.br/kb/agenda.md) que se sobrepõe ao horário, mesmo que o evento ainda não tenha chegado ao Google, e quem tem na própria agenda do Google um evento com **\[convergefy]** no título nesse horário. Evento de **dia inteiro não bloqueia**.
- Os outros compromissos da agenda do Google de cada atendente **não contam**. Para um compromisso pessoal bloquear o agente, escreva \[convergefy] no título dele (veja [Trazer eventos do Google](https://docs.convergefy.com.br/kb/agenda.md)).
- Se o Google não devolver a agenda de um atendente na hora da consulta, ele não fica livre em horário nenhum dessa vez, para o agente não marcar por cima de um compromisso.
- Horário em que o próprio contato já tem uma reunião não é oferecido.
- Se o horário for tomado nos poucos segundos entre a oferta e o envio, o agente tenta outro atendente do mesmo tipo; sem ninguém livre, a reunião não é marcada e o contato recebe o pedido de outro horário.

**O que vai no evento da Agenda**

- **Título**: o modelo do tipo com as variáveis trocadas, ou o título que o agente escreveu quando o tipo não tem modelo.
- **Descrição**: um resumo da conversa, para quem vai atender saber o assunto.
- **Responsável**: a pessoa que atende. O evento entra na agenda do Google dela.
- **Contato**: o da conversa. O **negócio** em aberto do contato entra quando ele tem um só; com dois ou mais, nenhum é ligado.
- **Meet**: o link é pedido quando o tipo tem "Incluir link do Google Meet". Se o Google falhar ao criar a sala, a reunião é marcada mesmo assim, sem link.
- **Origem**: nos detalhes do evento aparece **"Agendado por {nome do agente}"**.

### Remarcar e cancelar

Quando o contato diz que não pode comparecer, o agente consulta as reuniões futuras **dele** (nunca de outro contato), repete qual reunião e o que vai mudar e só age depois do "sim".

- **Remarcar** — Só vale para reunião **marcada por um agente a partir de um tipo que ainda existe** na configuração publicada, porque é do tipo que saem a duração, a grade e quem atende. O agente oferece novos horários (a reunião atual não conta como ocupada) e a confirmação é a "Mensagem de remarcação" do tipo ou, vazia, _"Reunião remarcada para ..., com ..."_. Quem atende continua o mesmo se estiver livre no novo horário; senão, vale a regra do tipo, e a confirmação traz o novo nome. O link do Meet continua o mesmo.
- **Cancelar** — Vale para **qualquer reunião futura do contato**, marcada pelo agente ou à mão na Agenda. A confirmação diz _"Reunião de sexta, 04/12, às 14:00, cancelada."_ O cancelamento também avisa os convidados pelo Google.
- **Reunião que não dá para remarcar** — Criada à mão, ou de um tipo já removido: o agente diz ao contato que um atendente vai ajudar a mudar o horário. Ela ainda pode ser cancelada.

> **Se o cancelamento falhar, a conversa vai para um atendente**
>
> Se o Google falhar, ou a reunião já não estiver na agenda ou no contato, o contato recebe _"Não consegui cancelar agora. Vou pedir para um atendente verificar."_, a reunião **continua marcada** e o agente pede atendimento humano (ele sai da conversa, como em "Pedir atendimento humano"). Se alguém já tinha excluído a reunião, o contato só recebe a confirmação do cancelamento.

## O que o atendente vê

**No chat**, depois de cada ação que deu certo, uma linha de sistema entre as mensagens:

- _"Reunião marcada por Atendente Teste para sexta, 04/12, às 14:00, com Ana Souza"_;
- _"Reunião remarcada por {agente} para ..., com ..."_;
- _"Reunião de sexta, 04/12, às 14:00, cancelada por Atendente Teste"_.

A linha de reunião **marcada** ou **remarcada** é um link: clique para abrir a reunião na [Agenda](https://docs.convergefy.com.br/kb/agenda.md), já no painel do evento. A de **cancelada** é só texto, porque não há mais evento para abrir.

**Na Agenda**, a reunião mostra **"Agendado por {nome do agente}"** nos detalhes, o link do Meet com o botão de copiar e o resumo da conversa na descrição. Se o agente for excluído depois, a reunião fica, sem o nome dele.

## Ferramentas do agente

Na aba **"Config. LLM"**, em "Ferramentas", há cinco ferramentas de reunião. Todas só ficam disponíveis com _"o agendamento de reuniões ligado e ao menos um atendente com a agenda do Google conectada"_.

| Ferramenta                    | O que faz                                                                                       |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| Consultar horários de reunião | Consulta os horários livres de quem atende, pela agenda do Google de cada atendente.            |
| Consultar reuniões do contato | Vê as reuniões futuras do contato, para remarcar ou cancelar a certa.                           |
| Marcar reunião                | Marca uma reunião com o contato num horário livre. A confirmação sai sozinha depois de marcada. |
| Remarcar reunião              | Muda o horário de uma reunião do contato para outro horário livre.                              |
| Cancelar reunião              | Cancela uma reunião do contato.                                                                 |

Desligar uma ferramenta tira também a regra correspondente do que o agente sabe fazer, para ele não prometer o que não pode. **"Marcar reunião"** e **"Remarcar reunião"** dependem de "Consultar horários de reunião"; **"Remarcar reunião"** e **"Cancelar reunião"** dependem de "Consultar reuniões do contato". Para o agente só marcar e nunca remarcar nem cancelar, desligue as duas últimas.

## Testar o agente

No painel **"Testar"**, a consulta de horários funciona de verdade, com as reuniões que já estão na Agenda. Como o teste não tem um contato, a lista de reuniões do contato vem vazia e **"Marcar reunião"** responde como se tivesse marcado, **sem criar nenhum evento** e sem convite. Como o teste não tem contato nem conversa, as prioridades não valem: a reunião vai para quem está em "Quem atende".

## Limites

- **Do Google, só o que tem \[convergefy].** O agente não lê os outros compromissos da agenda do Google de cada atendente.
- **Sem agenda, sem reunião.** O agente não marca com quem não conectou a agenda do Google, nem com quem teve a conexão desconectada.
- **A resposta ao convite não volta.** Se o atendente recusar o convite no Google, o Convergefy não fica sabendo.
- **O Meet nunca impede a reunião.** Se o Google falhar ao criar a sala, a reunião sai sem link.
- **Vale o que está publicado.** Mudou a aba Agenda? Salve e publique para as conversas passarem a usar.

## Erros e avisos esperados

- “Adicione ao menos um tipo de reunião.” — "Marcar reuniões" está ligado, mas não há nenhum tipo. Resolver: clique em Adicionar tipo, ou desligue Marcar reuniões.
- “Informe o nome.” — um tipo está sem nome. Resolver: escreva o nome do tipo.
- “Com mais de um tipo, diga quando usar este.” — há vários tipos e um deles está sem o campo, que é o que o agente lê para escolher. Resolver: preencha Quando usar em cada tipo.
- “Escolha ao menos um horário para este tipo.” — a grade do tipo está vazia. Resolver: adicione um dia e uma faixa de horário na grade.
- “Escolha quem atende.” — falta a pessoa, ou ela foi removida da empresa. Resolver: escolha o membro, o departamento ou o grupo do tipo.
- “Escolha ao menos dois membros para o rodízio.” — o "Rodízio entre membros" tem menos de dois. Resolver: inclua mais um membro, ou troque para Um membro.
- “Escolha uma das opções.” — o valor não é um dos aceitos. Resolver: escolha um valor da lista em Antecedência mínima ou Agendar até.
- “Não consegui concluir agora. Pode me dizer outro horário que funcione para você?” — mensagem que o contato recebe quando o horário foi tomado ou o Google falhou ao marcar ou remarcar. Resolver: nada a fazer: o agente oferece outro horário.
- “Não consegui cancelar agora. Vou pedir para um atendente verificar.” — mensagem que o contato recebe quando o cancelamento não deu certo. A conversa vai para os atendentes. Resolver: cancele a reunião pela Agenda e responda o contato.
