# Atendimento / Chat: Negócios e tags no painel

No painel do contato, à direita da conversa, você acompanha e move os negócios do cliente e marca as tags dele sem sair do Chat.

Na Central de Ajuda: https://docs.convergefy.com.br/#/chat-painel

## Em resumo

O painel do contato fica à direita da conversa no [Chat](https://docs.convergefy.com.br/kb/chat.md). Além dos dados do contato, ele traz a seção "Negócios", com os negócios do cliente em todos os funis, e o botão "Tag" (só para quem tem Editar em Contatos). Esta página explica como usar os dois sem sair da conversa.

Atenção: excluir uma tag pelo seletor a tira de **todos** os contatos, não só deste.

### Algo deu errado?

| O que você vê                                                      | O que fazer                                                                                                                                                                                                 |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Os cards de negócio estão só para consulta                         | Mover, editar e finalizar exigem Operar ou Administrar em Funis. Peça a um Administrador.                                                                                                                   |
| Não aparece o botão "Tag"                                          | Marcar tags exige Editar em Contatos.                                                                                                                                                                       |
| Ao avançar, voltar ou clicar na trilha, abre "Mover para ‹etapa›?" | A etapa envia evento de conversão. Confirme em "Mover e enviar" ou cancele. Veja [Confirmação de conversão](https://docs.convergefy.com.br/kb/funis-negocios.md). |
| Ao mover um negócio finalizado, abre "Reabrir o negócio?"          | Ele está numa coluna de desfecho. Escolha se reabre ou mantém o desfecho.                                                                                                                                   |

## Os negócios no painel

Cada negócio vira um card com produto, valor, funil e etapa, com a posição no funil (ex.: "3/7"). A faixa do topo tem a cor da etapa (verde no Ganho, vermelha na Perda, cinza no Desqualificado). As abas "Todos", "Abertos", "Ganhos", "Perdas" e "Desqualificados" filtram os cards e mostram quantos há em cada. A lista abre em "Abertos", ou em "Todos" se não houver negócio aberto.

Um negócio finalizado pode ser reaberto, e o desfecho pode ser trocado. As regras de Ganho, Perda e Desqualificado (inclusive o que muda depois de marcar) estão em [Ganhar ou perder um negócio](https://docs.convergefy.com.br/kb/funis-desfechos.md) e valem igual aqui.

1. **Avançar ou voltar uma etapa** — No card aberto, **"Avançar para ‹próxima etapa›"** move o negócio, e a seta "Voltar para ‹etapa anterior›" volta uma etapa. Se a etapa de destino envia evento de conversão, os dois pedem confirmação antes (ver [Confirmação de conversão](https://docs.convergefy.com.br/kb/funis-negocios.md)); se o negócio está numa coluna de desfecho, abre antes "Reabrir o negócio?". Na última etapa o botão vira "Concluir como Ganho", com a mesma confirmação do Ganho.
2. **Ir direto para uma etapa** — No computador, a trilha do card aberto tem um pedaço por etapa; clicar move o negócio para ela, com as mesmas confirmações do avançar. No celular a trilha não aparece: use o botão de avançar.
3. **Marcar o desfecho** — Três ícones, com o nome ao passar o mouse: o troféu (**"Marcar como ganho"**), o x (**"Marcar como perda"**) e o círculo cortado (**"Desqualificar"**). Cada um abre uma confirmação. Os detalhes das janelas estão logo abaixo.

**As janelas de Ganho e de Perda**

As confirmações são as mesmas do Funil (textos em [Ganhar ou perder um negócio](https://docs.convergefy.com.br/kb/funis-desfechos.md)); no ganho dá para conferir o "Valor da venda" e a "Data da venda". O negócio finalizado mostra o selo do desfecho com _"Concluído em"_ e a data (no ganho, _"Vendido em"_ e a data da venda), e os três ícones continuam lá: o atual fica marcado e os outros viram **"Trocar para ganho"**, **"Trocar para perda"** e **"Trocar para desqualificado"**.

Só um card fica aberto por vez: clique num fechado para abrir e na seta para recolher. Fechado, o card em andamento mostra uma trilha pequena com a posição no funil, e o finalizado mostra o selo do desfecho (Ganho, Perda ou Desqualificado).

**Editar, mover e excluir um negócio**

Em negócio em andamento, produto e valor editam no próprio card: clique no produto para buscar ou criar outro e no valor para digitar um novo (Enter salva, Esc cancela). Sem produto, o card aberto mostra "Vincular produto" e o recolhido, "Sem produto". O menu ⋯ tem "Editar", "Mover negócio" e "Excluir". Em negócio finalizado, o menu também traz "Reabrir": numa etapa comum o negócio volta a ficar em aberto onde está (se a lista está numa aba de desfecho, aparece _"Negócio reaberto. Ele está na aba Abertos."_); numa coluna de desfecho, abre "Reabrir o negócio" para escolher a etapa de volta. A trilha continua movendo a etapa. Mover de etapa pode iniciar automações da etapa de destino, como no [Funil](https://docs.convergefy.com.br/kb/funis.md).

As ações de negócio exigem o nível Operar ou Administrar na área Funis. Sem ele, os cards ficam só para consulta.

No celular o painel fica atrás do ícone do contato, então o cabeçalho ganha o botão "Negócios", que abre uma gaveta só com os negócios do contato.

## Marcar tags pelo painel

O botão "Tag" abre o seletor. O campo "Buscar ou criar tag" ("Buscar tag" para quem não gerencia tags) filtra a lista enquanto você digita. **Marque a caixinha** para vincular a tag ao contato e desmarque para tirar. Enter marca a tag de mesmo nome; se não existe, cria uma nova com a cor escolhida ("Criar "‹texto›"").

> **Excluir uma tag a tira de todos os contatos**
>
> Cada tag da lista mostra, sempre visíveis, os ícones de editar (nome e cor) e de excluir (confirma na linha: _"Excluir "‹nome›"?"_). Excluir tira a tag de todos os contatos.

Criar, editar e excluir exigem Administrar em Cadastros; marcar e desmarcar, Editar em Contatos.
