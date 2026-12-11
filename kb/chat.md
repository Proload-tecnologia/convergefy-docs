# Atendimento / Chat

O Chat é a tela onde a equipe conversa com os clientes pelo WhatsApp, em tempo real. Cada conversa fica ligada a um contato e a uma conexão, e passa por três fases até o atendimento terminar.

Na Central de Ajuda: https://docs.convergefy.com.br/#/chat

## Em resumo

O Chat é onde a equipe fala com os clientes pelo WhatsApp. Você chega por **Barra lateral → Chat** (ícone de balão). "Conversas" e "Grupos" são os seletores no topo da lista, não o título da página.

Toda conversa está ligada a um contato e a uma conexão. Para enviar ou receber mensagens é preciso ter pelo menos uma **conexão ativa** (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)). Qualquer membro atende, mas quais conversas cada pessoa vê depende do dono da conversa, do departamento e das permissões (veja "Quem enxerga cada conversa").

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo ou na página indicada.

| O que você vê                                                                                                            | O que fazer                                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "{nome} é responsável por essa conversa" no lugar da conversa (ou "Esta conversa está restrita")                         | A conversa é de outro atendente. Peça a transferência: o atendente responsável (ou quem pode ver todas as conversas) transfere o atendimento para você. Detalhes em [Permissões de acesso ao atendimento](https://docs.convergefy.com.br/kb/chat-configuracoes.md). |
| "Todos os atendimentos deste contato estão sendo conduzidos por outros atendentes. Você não tem acesso para abrir aqui." | Peça a transferência ao colega responsável, ou a alguém que pode ver todas as conversas.                                                                                                                                                                                                            |
| "Você não tem permissão para fazer isso."                                                                                | A conversa é de outra pessoa ou de uma conexão que você não acessa: peça transferência ou apoio de quem pode ver todas.                                                                                                                                                                             |
| Conversa que não aparece na lista, ou com o conteúdo "Conteúdo restrito"                                                 | É uma conversa de uma conexão que você não pode acessar. As conexões de cada membro são definidas em [Aba "Conexões"](https://docs.convergefy.com.br/kb/equipe-permissoes.md).                                                                                                             |
| Cabeçalho com "{nome da conexão} · removida" e caixa de digitação bloqueada                                              | A conexão da conversa foi apagada. No modo único, recadastre o número (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)). No modo múltiplo, use o seletor para ir a outra conversa do cliente, em outro número.                                                                            |
| Não aparece o seletor "Grupos"                                                                                           | Ele só aparece quando alguma conexão WhatsApp Web da empresa atende grupos (opção da aba "Grupos" da conexão). Veja [Grupos](https://docs.convergefy.com.br/kb/chat-grupos.md).                                                                                                                         |
| Mensagem que falhou ao enviar                                                                                            | Veja [Status de envio no balão](https://docs.convergefy.com.br/kb/chat-status.md).                                                                                                                                                                                             |

### O dia a dia em quatro passos

1. **Abrir** — Na aba Aguardando, clique na conversa do cliente que ninguém respondeu ainda.
2. **Responder** — Escreva e envie. Ao enviar, você vira o dono da conversa, e ela vai para Em Atendimento. Veja como em [Enviar mensagens](https://docs.convergefy.com.br/kb/chat-mensagens.md).
3. **Transferir, se for de outra equipe** — Clique em **"Transferir"** no cabeçalho e escolha o departamento ou o atendente.
4. **Finalizar** — Clique em **"Finalizar"**. A conversa vai para Finalizados.

**Conceitos rápidos**

- **Lead / contato** — A pessoa do outro lado da conversa (ver [Contatos](https://docs.convergefy.com.br/kb/contatos.md)).
- **Dono do atendimento** — O atendente que assumiu a conversa. Ela é dele até ser transferida ou finalizada.
- **Conexão** — O número de WhatsApp por onde a mensagem sai e entra (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)). Pode ser WhatsApp Web (liga por QR Code) ou API Oficial.
- **API Oficial** — O WhatsApp Business da Meta, também chamado WABA. Exige conta na Meta (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)).
- **Nota interna** — Recado só para a equipe, registrado na conversa. Não vai ao cliente.
- **Template** — Modelo de mensagem aprovado pela Meta, usado só em conexões da API Oficial.

## Como funciona o atendimento

### As três fases de um atendimento

Toda conversa está em uma de três situações, por isso a lista tem três abas:

- **Aguardando**: o cliente falou e ninguém respondeu ainda. Está na fila. Entra aqui quando o cliente escreve pela primeira vez, quando um cliente com conversa finalizada volta a escrever ou quando a conversa é transferida.
- **Em Atendimento**: alguém assumiu e está cuidando. Entra aqui quando alguém envia uma mensagem numa conversa que não estava em atendimento ou clica em "Reabrir" numa finalizada.
- **Finalizados**: atendimento encerrado. Entra aqui quando alguém clica em "Finalizar".

Conversa já em atendimento continua assim quando o cliente manda mais mensagens.

**Contagem de não lidas e linhas do histórico**

As abas Aguardando e Em Atendimento mostram um número que segue o filtro rápido escolhido: em "Tudo", o total de conversas da aba; em "Não lidas", as conversas com mensagem não lida (ou marcadas como não lidas); em "Não respondidas", as conversas cuja última mensagem é do cliente. Os botões "Não lidas" e "Não respondidas" também mostram o número, somando as duas abas. A conta é por conversa: uma conversa com dez não lidas conta 1. Acima de 99 aparece "99+", zero não mostra número, e o número respeita os filtros ligados.

O histórico registra cada mudança numa linha cinza, por exemplo:

- _"Aguardando -> Atendimento, para Maria"_: alguém respondeu e assumiu.
- _"Atendimento -> Aguardando, de João, para departamento Vendas"_: foi transferido.
- _"Atendimento -> Finalizado, para Maria"_: foi encerrado por quem atendia.

Cada linha traz a situação anterior e a nova, e, quando se aplica, de quem, para quem e por quem foi feita. As partes que não se aplicam somem. Se a distribuição automática entregou a conversa, a linha termina com _", por distribuição automática"_. Se a conversa reabriu sozinha porque o cliente voltou a escrever, aparece só _"Finalizado -> Aguardando"_.

Quando um [agente de IA](https://docs.convergefy.com.br/kb/agentes-ia-reunioes.md) marca, remarca ou cancela uma reunião, entra também uma linha, por exemplo _"Reunião marcada por Atendente Teste para sexta, 04/12, às 14:00, com Ana Souza"_. Ela é um link que abre a reunião na [Agenda](https://docs.convergefy.com.br/kb/agenda.md), menos a de cancelamento, que é só texto.

### Quem assume e quem vê (o "dono" da conversa)

Ao enviar uma mensagem, **você vira o dono** da conversa, até ela ser transferida ou finalizada. Assim dois atendentes não respondem o mesmo cliente ao mesmo tempo. Escrever uma nota interna não assume a conversa.

**Quem enxerga cada conversa**

- Quem pode ver todas vê todas, inclusive as de outro atendente. São os administradores e quem tem o nível Supervisor ou Administrar na área Atendimento (o que cada nível libera está em [Aba "Acesso"](https://docs.convergefy.com.br/kb/equipe-permissoes.md)).
- Os demais veem as conversas que assumiram, as sem dono (na fila) dos departamentos a que pertencem e as sem dono e sem departamento.
- Conversa de outro atendente não aparece para quem não pode ver todas. Se você abrir o contato por outra tela, pode ver _"Todos os atendimentos deste contato estão sendo conduzidos por outros atendentes."_ (ver [Permissões de acesso ao atendimento](https://docs.convergefy.com.br/kb/chat-configuracoes.md)).
- Há um segundo filtro, independente do dono: conversa de uma conexão que você não pode acessar não aparece na lista, ou aparece com o conteúdo _"Conteúdo restrito"_. As conexões de cada membro são definidas em [Aba "Conexões"](https://docs.convergefy.com.br/kb/equipe-permissoes.md).

Transferir manda a conversa para a fila (Aguardando) de um departamento ou de um atendente, útil quando o assunto é de outra equipe.

Finalizar e Reabrir são reversíveis. Finalizar arquiva em Finalizados. Se o cliente escrever de novo, a conversa reabre sozinha em Aguardando, por padrão com o mesmo atendente e departamento de antes (ajuste em [Configurações de atendimento](https://docs.convergefy.com.br/kb/chat-configuracoes.md)). Já o botão "Reabrir" faz você assumir a conversa, que vai direto para Em Atendimento.

A reabertura pelo cliente conta como início de atendimento: automações com gatilho de mensagem configurado para rodar só no início do atendimento disparam de novo (ver [Automações](https://docs.convergefy.com.br/kb/automacoes.md)).

### Um número ou vários: modo único × múltiplo

A empresa funciona em um de dois modos. Não há tela para trocar: o modo é definido para a empresa (empresas novas nascem no múltiplo). Você o percebe no seletor de conexão do cabeçalho da conversa.

- **Único**: cada contato tem uma só conversa, e você escolhe de qual número enviar cada mensagem, no seletor do cabeçalho. Faz sentido com um número, ou quando tanto faz por qual responder.
- **Múltiplo**: cada contato pode ter uma conversa por número. A conversa fica presa ao número por onde o cliente falou, e o seletor alterna entre as conversas do mesmo cliente. Faz sentido com vários números (lojas, filiais) e históricos separados por linha.

> **Se a conexão da conversa for apagada**
>
> O envio fica bloqueado, a caixa de digitação desativa e o cabeçalho mostra "{nome da conexão} · removida" no lugar do seletor. No modo único, recadastre o número (ver [Conexões](https://docs.convergefy.com.br/kb/conexoes.md)). No modo múltiplo, use o seletor para ir a outra conversa do cliente, em outro número.

## A tela em 3 colunas

- **Lista de conversas (esquerda)** — Seletor "Conversas" / "Grupos", botão "Nova Conversa", busca, abas e filtros.
- **Sala da conversa (centro)** — Cabeçalho do cliente, histórico e caixa de digitação. Mensagens seguidas do mesmo remetente, pela mesma conexão e no mesmo minuto ficam agrupadas: nome e canal saem na primeira bolha, horário e status de envio na última.
- **Painel do contato (direita)** — O contato, a origem dele, os negócios, as notas internas e os agendamentos. Arraste a borda esquerda para redimensionar. O botão de painel no cabeçalho ("Ocultar informações do contato" / "Mostrar informações do contato") esconde e mostra a coluna.

**Lista de conversas (esquerda) em detalhe**

- Botão "Nova Conversa". Com a coluna estreita, aparece só o +.
- "Conversas" e, se a empresa usa grupos, "Grupos". Com grupos, "Conversas" mostra a contagem de não lidas e "Grupos" só um ponto vermelho. A contagem do topo ignora os filtros; a das abas não.
- Busca _"Buscar cliente..."_. Abaixo das conversas achadas, a seção "Iniciar nova conversa" lista contatos sem conversa. Clicar num deles abre "Abrir conversa com {nome}?" (_"A conversa abre aqui e entra em Em Atendimento quando você enviar a primeira mensagem."_) e o botão "Confirmar". No modo múltiplo, a janela também pede a conexão. A conversa abre vazia e só entra na lista na primeira ação, como na "Nova Conversa" (veja abaixo).
- Abas "Aguardando", "Em Atendimento" e "Finalizados". Só as duas primeiras mostram contagem.
- Filtros rápidos "Tudo", "Não lidas" e "Não respondidas" (este some em Grupos). Os dois últimos mostram quantas conversas há em cada um; em Grupos, sem número.
- Conversas fixadas ficam no topo, sob o título "Fixadas" (ver _Fixar conversas no topo_, abaixo).
- Botão de filtro, com "Departamento", "Atendentes", "Conexão", "Origem", "Período" e "Tags":
  - "Atendentes" só aparece para quem pode ver todas as conversas. Quem não pode vê, em "Departamento", só os seus.
  - Em "Atendentes" dá para marcar mais de um (ou "Selecionar todos"). A lista mostra as conversas de qualquer um dos marcados, e o número ao lado de "Atendentes" diz quantos estão marcados.
  - "Conexão" lista só as conexões que você acessa.
  - "Origem" inclui "Não rastreados" (contatos sem origem de anúncio ou link).
  - "Período" filtra por "Início da conversa" ou "Última mensagem".
- Engrenagem ao lado do filtro: "Configurações de atendimento" (ver [Configurações e permissões](https://docs.convergefy.com.br/kb/chat-configuracoes.md)). Não aparece em Grupos.
- Cada card mostra avatar, nome, data, prévia da última mensagem e a contagem de não lidas (ver [Tempo real](https://docs.convergefy.com.br/kb/tempo-real.md)).
- Conversa aberta pela resposta de um formulário da Meta entra na lista mesmo sem mensagem, sem prévia, e aparece na hora para quem acessa a conexão. Sem mensagem, a data dela é a da abertura. Veja [Configurar Meta Ads](https://docs.convergefy.com.br/kb/meta-ads-configurar.md).
- Contato com origem rastreada ganha um ícone antes do nome: Meta Ads, Google Ads ou Outras origens (link com UTM, a marcação de campanha no endereço, sem anúncio). Sem rastreio, sem ícone. Se veio por formulário de anúncio, o ícone leva a etiqueta "Form". Só em conversa individual.
- Lista vazia ou busca sem resultado: "Nenhuma conversa encontrada."
- Marcar como lida ou não lida e fixar: botão direito no card (computador) ou dedo pressionado (celular), depois "Marcar como não lida" / "Marcar como lida". A marcada à mão conta no filtro "Não lidas". No mesmo menu: "Fixar conversa" / "Desafixar conversa".
- Esc fecha a conversa aberta (só no computador). O cabeçalho lembra: _"Pressione Esc para fechar a conversa"_.

**Painel do contato (direita) em detalhe**

O painel começa pela foto, nome, telefone (com "Copiar telefone") e tags. Clique no nome ou telefone para editar no lugar: Enter ou clicar fora salva, Esc cancela. Nas tags, o botão "Tag" abre o seletor (ver [Marcar tags pelo painel](https://docs.convergefy.com.br/kb/chat-painel.md)), o × de cada tag a remove e o "+N" mostra as que não couberam.

Editar o contato e usar "Tag" exigem o nível Editar na área Contatos. Com ele, contato sem nome mostra "Adicionar nome" e campo vazio mostra "Adicionar". Sem ele, campo vazio mostra "Não informado".

A seta à direita ("Mostrar dados do contato") abre E-mail, CPF/CNPJ, Endereço, ID Externo e os campos personalizados da empresa. Clique no valor para editar; o botão de copiar fica à direita.

Abaixo vêm as seções:

- "Origem do contato": de onde o contato veio (anúncio da Meta, do Google ou link com UTM) e as respostas de formulário de anúncio. Só aparece se houver. Detalhes em [Rastreamento](https://docs.convergefy.com.br/kb/meta-ads.md).
- "Negócios": um card por negócio (ver [Os negócios no painel](https://docs.convergefy.com.br/kb/chat-painel.md)). Ao lado do título, o total em reais; no mouse: _"Soma dos negócios em aberto e dos ganhos deste contato. Negócios perdidos não entram na conta."_ Some se for zero.
- "Notas internas": da mais recente para a mais antiga. Nota longa mostra três linhas e "Ver mais". Sem nota: _"Nenhuma nota interna"_.
- "Agendamentos": cada mensagem programada com quando sai (_"Hoje às 18:00"_, _"Amanhã às 09:30"_), quanto falta (_"em 2 h"_) e o tipo (Mensagem, Nota interna, Mídia, Mensagem rápida ou Template). Sem agendamento: _"Nenhum agendamento"_.
- "Reuniões": _"Marque uma reunião na Agenda com este contato. Ela vai para a agenda do Google do responsável."_ O botão **"Agendar reunião"** abre o formulário de evento já com o contato. Veja [Agenda](https://docs.convergefy.com.br/kb/agenda.md).

Notas e agendamentos só carregam quando você abre a seção. A largura do painel fica salva no navegador.

Editar aqui ou na página [Contatos](https://docs.convergefy.com.br/kb/contatos.md) dá no mesmo: é o mesmo contato. Aqui você ajusta sem sair da conversa.

### Fixar conversas no topo

Cada atendente pode fixar até **3 conversas** e **3 grupos** no topo da própria lista. A fixação é só sua: os colegas não veem.

1. **Fixar** — Botão direito no card (no celular, dedo pressionado) e **"Fixar conversa"** (num grupo, **"Fixar grupo"**).
2. **Onde fica** — As fixadas sobem para o bloco "Fixadas", no topo, com a contagem à direita (ex.: _"2 de 3"_). Com filtros ligados, a conta mostra só as fixadas que passam no filtro. A mais recente fica primeiro, e o card ganha um alfinete.
3. **Desafixar** — No mesmo menu, **"Desafixar conversa"** (ou "Desafixar grupo").

- A fixada aparece nas três abas. Fora da aba da fase dela, o card mostra a fase no canto: "Aguardando", "Em atendimento" ou "Finalizado".
- O bloco respeita os filtros ligados e some enquanto há texto na busca.
- Conversa que você deixou de ver libera a vaga: por exemplo, transferida para outro atendente ou para um departamento do qual você não faz parte (para quem não pode ver todas), de uma conexão que você não acessa, ou excluída.

* “Você pode fixar até 3 conversas. Desafixe uma para fixar esta.” — já há 3 conversas fixadas. Resolver: desafixe uma das três e fixe de novo.
* “Você pode fixar até 3 grupos. Desafixe um para fixar este.” — já há 3 grupos fixados. Resolver: desafixe um dos três grupos e fixe de novo.

### Fotos dos contatos

Nas conversas de WhatsApp, a foto do contato vem do WhatsApp Web: a Convergefy busca quando o contato manda a primeira mensagem e atualiza quando ele troca de foto. Contato só da API Oficial não traz foto, a menos que a mesma pessoa já tenha foto por outra conexão. Sem foto, o avatar mostra as iniciais do nome. Com muitos contatos novos ao mesmo tempo, as fotos podem levar algumas horas para aparecer.

## Iniciar uma nova conversa

1. **Abrir** — Clique em **"Nova Conversa"**: _"Inicie uma nova conversa com um contato novo ou existente."_
2. **Escolher o contato** — Busque um contato (_"Buscar por nome ou telefone..."_) ou use **"Novo Lead"** (_"Criar um novo contato e iniciar conversa"_), que pede Nome, Telefone (obrigatório) e E-mail (Opcional).
3. **Confirmar** — Aparece _"Iniciar conversa com {contato}?"_, com _"A conversa abre aqui e entra em Em Atendimento quando você enviar a primeira mensagem."_ Sucesso: "Conversa iniciada com sucesso!". Pelo caminho de contato novo: "Tudo pronto! Sua nova conversa foi criada."

**Novo Lead: telefone que já existe e quem vê a opção**

Se o telefone já é de um contato, aparece _"Esse telefone já é do contato {nome}."_ com "Abrir conversa", que leva à confirmação da conversa com ele; o "Criar Conversa" fica desabilitado.

O "Novo Lead" só aparece para quem tem o nível Editar na área Contatos; sem ele, a janela diz _"Inicie uma nova conversa com um contato existente."_

Depois de confirmar, a conversa abre vazia, mas ainda **não aparece na lista**. Ela entra na lista com a primeira ação, como enviar uma mensagem, assumir, transferir ou finalizar. Se você fechar sem fazer nada, ela não fica na lista.

**Por que entra em 'Em Atendimento' (e não em 'Aguardando')**

Quem inicia a conversa é você: ao enviar a primeira mensagem, já é o dono e ela entra em "Em Atendimento". Não há fila a esperar. Se a primeira ação for transferir, ela vai para "Aguardando" com o destino escolhido; se for finalizar, vai para "Finalizados".

Escolher a conexão: no modo múltiplo a janela sempre pede o número. No modo único só pede quando o contato ainda não tem mensagem; com histórico, a conversa abre no número da última mensagem e você troca no seletor do cabeçalho ao enviar.

## O cabeçalho da conversa

No topo da sala aparecem o cliente, a conexão usada (com a bolinha de status) e as ações:

- **Seletor de conexão** — Fica no cabeçalho, não na barra de digitação. No modo único, escolhe de qual número a mensagem sai. No modo múltiplo, alterna entre as conversas do cliente.
- **Finalizar** — Encerra a conversa e a leva para Finalizados. Enquanto processa: _"Finalizando..."_.
- **Reabrir** — Aparece no lugar de "Finalizar" numa conversa finalizada (_"Reabrindo..."_). Você assume a conversa, que vai para Em Atendimento.
- **Transferir** — Passa o atendimento a outro atendente ou departamento (ver "Transferir e encaminhar" em [Enviar mensagens](https://docs.convergefy.com.br/kb/chat-mensagens.md)).
- **Automações da conversa** — O botão fica sempre no cabeçalho. Com automação rodando, vira "1 automação em execução" / "{N} automações em execução", com bolinha verde pulsando. Ao clicar, o painel "Automações da conversa" lista _"As que rodaram ou estão rodando com este contato, tenham começado sozinhas ou pela mão de alguém."_, com filtros de período e status. No modo múltiplo o botão conta só as automações daquele número, então conversas do mesmo cliente podem mostrar números diferentes.

No canto superior direito das mensagens fica o botão do agente de IA: "Atribuir agente responsável" coloca um agente para responder a conversa, e com agente ele mostra o nome e o que o agente está fazendo. Mandar mensagem tira o agente da conversa. Veja [O agente nas conversas](https://docs.convergefy.com.br/kb/agentes-ia-conversas.md).
