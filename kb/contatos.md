# Contatos (Leads)

Contatos (ou leads) são os clientes da sua empresa. Cada conversa no Chat e cada negócio no Funil está ligado a um contato. Aqui você cadastra, edita, filtra e organiza essas pessoas.

Na Central de Ajuda: https://docs.convergefy.com.br/#/contatos

## Em resumo

Os **contatos** são as pessoas (ou empresas) com quem você fala. Cada conversa no Chat e cada negócio no Funil aponta para um contato. O telefone identifica o contato e permite falar com ele por WhatsApp.

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo.

| O que você vê                                                                                                   | O que fazer                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| "Já existe um contato com esse telefone: {nome}." e o "Salvar" desabilitado                                     | Não é erro: o telefone já tem dono. Clique em "Ver contato" para abrir o contato que existe.                                 |
| Não aparecem "Importar", "Novo Contato" ou a lixeira                                                            | Falta o nível Editar em Contatos. Peça a um Administrador.                                                                   |
| Problema ao importar ou exportar uma planilha                                                                   | Veja [Importar e exportar](https://docs.convergefy.com.br/kb/contatos-importar.md).                                              |
| Não aparecem as caixinhas de seleção nas linhas                                                                 | Selecionar contatos para excluir em massa exige o nível Administrar em Contatos (Editar não basta). Peça a um Administrador. |
| "A quantidade mudou: agora são {N} contatos nessa seleção. Nada foi excluído. Confira a lista e tente de novo." | Entrou ou saiu contato do filtro enquanto você confirmava. Feche o diálogo, confira a lista e refaça a exclusão.             |
| Notificação "Exclusão de contatos interrompida"                                                                 | Parte dos contatos pode ter sido excluída. Confira a lista e repita a exclusão com o que sobrou.                             |
| "Nenhum lead encontrado."                                                                                       | Ajuste a busca ou limpe os filtros. "Lead" é o mesmo que contato.                                                            |

Acesse por **barra lateral → Contatos**. O subtítulo, _"Gerencie seus contatos e oportunidades de negócio."_, traz o total (ex.: _"(3321 resultados)"_). À esquerda ficam a busca "Buscar contatos..." e o filtro. À direita ficam estes botões, que aparecem conforme o seu nível de acesso:

- "Campos personalizados";
- "Importar" (traz contatos de uma planilha; ver [Importar e exportar](https://docs.convergefy.com.br/kb/contatos-importar.md));
- "Exportar" (leva contatos para uma planilha; mesma página);
- "Novo Contato".

No celular, os três primeiros viram só ícone.

| O que você quer fazer                                                                                         | Nível necessário em Contatos |
| ------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Ver a lista, abrir o painel do contato (inclusive a aba "Rastreio") e usar "Exportar"                         | **Ver**, que todo membro tem |
| "Novo Contato", "Importar", renomear, editar dados e tags, definir o atendente principal e excluir um contato | **Editar**                   |
| "Campos personalizados", a aba "Configurações" do contato (bloqueio de mensagens) e excluir contatos em massa | **Administrar**              |

Cada nível inclui os de baixo, e o administrador da empresa tem todos. O nível fica na aba "Acesso" do membro (ver [Equipe e permissões](https://docs.convergefy.com.br/kb/equipe-permissoes.md)). Sem Editar, o painel abre só para leitura e somem "Importar", "Novo Contato" e a lixeira. Sem Administrar, não aparecem as caixinhas de seleção das linhas.

**Conceitos rápidos**

- **Contato / Lead** — Dois nomes para a mesma coisa: a pessoa (ou empresa) cliente.
- **Tag** — Etiqueta colorida (ver [Tags e Departamentos](https://docs.convergefy.com.br/kb/tags-departamentos.md)).
- **ID Externo** — Identificador opcional para casar o contato com outro sistema seu, como o código do cliente no ERP (o sistema de gestão da empresa) ou na loja.

## Preciso cadastrar todo mundo na mão?

**Não.** Quando um cliente manda mensagem para um número seu, a Convergefy cria o contato sozinha, com o nome do perfil do WhatsApp. Se o perfil não tiver nome, o telefone vira o nome.

> **Quando cadastrar à mão**
>
> Só para falar primeiro com quem ainda não te escreveu ou pré-organizar a base (tags, dados, ID externo) antes do contato chegar. Para muita gente de uma vez, use "Importar" (ver [Importar e exportar](https://docs.convergefy.com.br/kb/contatos-importar.md)).

## A lista de contatos

A tabela mostra 20 contatos por página.

| Coluna              | O que mostra                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nome                | Avatar (com a foto do contato, quando houver) e nome. Sem nome, mostra o telefone. Entre os dois, o logotipo da origem do contato (Meta, Google ou um globo para outras origens); passe o mouse para ver o nome, ex.: _"Meta Ads"_. Quem chegou por formulário de anúncio tem também a etiqueta "Form", e a dica vira _"Meta Ads · Formulário"_. Contato sem origem rastreada não mostra logotipo. |
| Contato             | Telefone formatado e, abaixo, o e-mail.                                                                                                                                                                                                                                                                                                                                                            |
| Negócios            | Negócios do contato em todos os funis: "Total" (só a quantidade) e "Em aberto", "Ganho" e "Perda", cada um com valor em R$ e quantidade (ex.: _"1 negócio"_).                                                                                                                                                                                                                                      |
| ID Externo          | O identificador externo, ou "—".                                                                                                                                                                                                                                                                                                                                                                   |
| Tags                | As etiquetas coloridas, ou "—".                                                                                                                                                                                                                                                                                                                                                                    |
| Atendente principal | Avatar e nome, ou "—". O ícone de informação explica o campo.                                                                                                                                                                                                                                                                                                                                      |
| Criado em           | A data de cadastro.                                                                                                                                                                                                                                                                                                                                                                                |
| Ações               | Lixeira para excluir (só com Editar). Para ver ou editar, clique na linha.                                                                                                                                                                                                                                                                                                                         |

Com o nível Administrar, a tabela ganha também uma coluna de caixinhas à esquerda, para excluir vários contatos de uma vez (veja _Excluir vários contatos de uma vez_).

## Criar um contato

Clique em **"Novo Contato"**. Abre um painel lateral: _"Preencha os dados do contato abaixo."_

1. **Preencher os dados** — O único campo obrigatório é o Telefone, e o botão "Salvar" só habilita com ele preenchido. Se a empresa tem campos personalizados, eles aparecem numa seção "Campos personalizados".
2. **Salvar** — Clique em **"Salvar"** (mostra _"Salvando..."_). Aparece "Contato criado com sucesso!"

- **Telefone \*** — _"Ex: +55 (11) 99999-9999"_. Obrigatório (é por ele que o WhatsApp encontra a pessoa) e precisa ser válido.
- **Nome** — _"Nome do contato"_. Opcional, até 255 caracteres.
- **E-mail** — _<email@exemplo.com>_. Opcional, com formato válido, até 255 caracteres.
- **Documento (CPF/CNPJ)** — _"Apenas números"_. Opcional. Atenção: o sistema pode gravar o número diferente do digitado, sem avisar (veja "Limites e regras").
- **Tags** — Clique nas etiquetas para marcar ou desmarcar. O campo só aparece se a empresa já tem tags.
- **Endereço** — _"Endereço completo"_. Opcional, até 500 caracteres.
- **ID Externo** — _"ID externo (opcional)"_.
- **Atendente principal** — Opcional. Vem com _"Sem atendente principal"_.

> **Telefone que já existe não duplica**
>
> Ao digitar um telefone que já pertence a um contato, aparece logo abaixo do campo _"Já existe um contato com esse telefone: {nome}."_ com o botão "Ver contato", e o "Salvar" fica desabilitado. Isso não é erro. "Ver contato" fecha o cadastro e abre o painel do contato que já existe, onde dá para editar ou excluir.

Quando o mesmo telefone chega por mensagem recebida ou por importação, o contato existente é reaproveitado (a importação atualiza os campos da planilha).

## Atendente principal

É o membro que você marca como referência de um contato: um dado do contato, não da conversa. Serve para automações e pode ser o público de uma campanha de [Disparo em massa](https://docs.convergefy.com.br/kb/disparo-em-massa.md).

> **Não é quem atende a conversa**
>
> _"Serve de referência para automações. Não altera quem está atendendo as conversas deste contato."_ Não muda o responsável de nenhuma conversa, não distribui atendimento e não esconde nada de ninguém. O texto aparece no ícone de informação ao lado do campo.

Todo membro vê o campo; editar exige Editar. Ele aparece:

- no "Novo Contato";
- na coluna e no filtro da lista;
- na importação ("Atendente principal (e-mail)");
- no painel do contato.

No painel, um botão abaixo do nome mostra o atendente ou _"Sem atendente principal"_ ("Definir atendente principal" se vazio, "Alterar atendente principal" se preenchido). Para limpar, escolha _"Sem atendente principal"_. Salva sozinho, com _"Contato atualizado com sucesso."_

## Ver e editar um contato

Clique na linha do contato para abrir o painel lateral. No topo ficam o nome (lápis para renomear), o atendente principal e _"Criado em {data}"_. O "+" ao lado do nome adiciona tags; o × que surge ao passar o mouse sobre uma tag a remove.

A edição é direto no lugar, sem "Salvar": cada campo salva ao confirmar (Enter ou clique fora), com _"Contato atualizado com sucesso."_ Sem Editar, o painel é só leitura e campos vazios mostram _"Não informado"_.

> **As abas do painel**
>
> "Informações" (os dados abaixo) aparece sempre que há abas. "Rastreio" aparece se o contato tem origem rastreada ou respostas de formulário de anúncio da Meta, para todos os membros. "Configurações" (bloqueio de mensagens) aparece só com Administrar. Sem nenhuma delas, só os dados.

- **Informações de Contato** — Telefone, E-mail, CPF/CNPJ, Endereço e ID Externo. Clique no lápis para editar; onde está vazio aparece "Adicionar".
- **Campos personalizados** — Logo abaixo, se a empresa tiver, preenchidos do mesmo jeito.

> **A aba “Rastreio”**
>
> Traz a seção "Origem do contato": a plataforma (Meta Ads, Google Ads ou Outra origem), o anúncio e a campanha do clique que trouxe o contato, os "Detalhes da origem" (com as UTMs, os códigos que marcam de onde veio o clique) e as respostas de formulário. É a mesma seção do painel do Chat. Quando a origem é "Meta Ads" sem anúncio identificado, quem tem Editar em Contatos vê **"Informar ID do anúncio manualmente"** (ver [Informar o anúncio manualmente](https://docs.convergefy.com.br/kb/meta-ads.md)). Detalhes em [Rastreamento](https://docs.convergefy.com.br/kb/meta-ads.md).

O painel direito da conversa no [Chat](https://docs.convergefy.com.br/kb/chat.md) edita o mesmo contato: mudou num lugar, vale no outro.

## Campos personalizados

Crie campos próprios (cargo, empresa, aniversário…). Eles aparecem em todos os contatos, na lista e no painel do Chat.

> **Quem gerencia os campos**
>
> O botão "Campos personalizados" só aparece com Administrar. Quem tem Editar preenche os valores, mas não cria nem apaga campos.

### Criar e organizar

> **O tipo não muda depois de criado**
>
> _"O tipo não pode ser alterado após a criação."_ Para outro tipo, crie um campo novo.

O botão abre um painel lateral: _"Crie campos para enriquecer seus contatos. Arraste para reordenar."_ Cada campo mostra o nome e o selo do tipo (_Texto_, _Número_, _Data_ ou _Seleção_). O lápis (editar) e a lixeira ficam sempre visíveis na linha.

1. **Novo campo** — Clique em **"Novo campo"**. Informe o Nome (_"Ex: Cargo, Empresa, Aniversário"_, sem repetir um nome já usado) e o Tipo.
2. **Opções (só para “Seleção única”)** — Aparece o bloco "Opções": clique em "Adicionar opção" para cada escolha. É preciso ao menos uma (_"Adicione ao menos uma opção."_) e nenhuma pode ficar em branco (_"A opção não pode ficar em branco."_).
3. **Salvar** — Clique em **"Salvar"**. Para reordenar, arraste pela alça (⋮⋮).

Os tipos são Texto (livre), Número, Data (com hora) e Seleção única (lista de opções fixas; o contato recebe uma).

### Preencher e excluir

> **Excluir um campo não tem volta**
>
> Apagar um campo remove o valor dele de todos os contatos e não pode ser desfeito. A lixeira pede confirmação: _"Excluir campo?"_ / _"Isso remove o campo e seu valor de todos os contatos. Não dá para desfazer."_

O valor é preenchido por contato: no "Novo Contato" ou no painel do contato (na lista ou no Chat). Onde está vazio aparece "Adicionar"; nos campos de data e de seleção dá para "Limpar valor".

## Bloquear as mensagens de um contato

> **As mensagens bloqueadas não voltam**
>
> O que chega com o bloqueio ligado é perdido para sempre; desligar não recupera nada.

Na aba "Configurações" do painel (nível Administrar) fica "Bloquear mensagens recebidas": _"Para contatos que trafegam dado sensível. As mensagens que ele enviar não são armazenadas."_

Ligado, tudo que o contato enviar é bloqueado na chegada e descartado: não entra no Chat, não notifica ninguém, não dispara automações e não registra origem de anúncio/UTM. O envio para ele continua funcionando e o histórico existente é preservado.

Ligar pede confirmação ("Bloquear as mensagens deste contato?", ação "Bloquear mensagens"). Com o bloqueio ativo, o cabeçalho ganha o selo "Bloqueado", visível para todos os membros.

> **“Bloquear” aqui = descartar o que ele envia**
>
> Não é um bloqueio do WhatsApp e não impede você de enviar mensagens para ele.

## Filtrar e encontrar contatos

A busca "Buscar contatos..." procura por nome, e-mail, ID externo, telefone ou documento. O botão de filtro abre "Filtrar por" (com "Limpar") e combina seis critérios:

- **Departamentos** — Contatos com conversa no departamento. Escolha um; clicar de novo limpa.
- **Atendente principal** — Pelo atendente principal do contato, não por quem atende a conversa. Tem busca por nome e a opção "Sem atendente principal" no topo (some enquanto você digita). Escolha um.
- **Status** — "Aguardando", "Em atendimento" ou "Finalizado". Escolha um.
- **Tags** — Dá para marcar várias: traz quem tem ao menos uma.
- **Origem** — De onde veio o contato, pelo clique mais recente: "Meta Ads", "Google Ads", "Outras origens" ou "Não rastreados" (contatos sem nenhuma origem registrada). Escolha um. Detalhes da origem em [Rastreamento](https://docs.convergefy.com.br/kb/meta-ads.md).
- **Criado em** — Um período de cadastro, com "De" e "Até" (data e hora, os dois horários incluídos). Serve para isolar os contatos de uma importação (ver [Importar e exportar](https://docs.convergefy.com.br/kb/contatos-importar.md)): use a coluna "Criado em" para achar o primeiro e o último contato dela.

O filtro por quem atende a conversa não existe aqui; fica no [Chat](https://docs.convergefy.com.br/kb/chat.md).

> **“Status” é o da conversa, não do cadastro**
>
> Um contato não fica "aguardando" como pessoa: é a conversa que está aguardando, em atendimento ou finalizada (ver [Atendimento / Chat](https://docs.convergefy.com.br/kb/chat.md)). O contato aparece se ao menos uma conversa dele está no estado escolhido.

A paginação fica acima da tabela: _"Página X de Y"_ à esquerda e as páginas numeradas, com "…" e setas, à direita.

## Limites e regras

> Telefone é o único campo obrigatório. Nome, e-mail e documento aceitam até 255 caracteres; endereço, até 500. O documento só é conferido na edição pelo painel (11 dígitos de CPF ou 14 de CNPJ). Em qualquer caminho o sistema recalcula os dois dígitos verificadores (os dois últimos, que ele calcula sozinho), então um número errado pode ser gravado diferente do digitado, sem aviso.

## Excluir um contato

> **Excluir apaga também as conversas e os negócios dele**
>
> Somem junto, de forma permanente, todo o histórico de conversa no Chat, todos os negócios do Funil e as mensagens agendadas do contato. Para só tirar da lista, prefira remover as tags.

Exige Editar. Use a lixeira da coluna "Ações" ou o botão "Excluir contato" no rodapé do painel. A confirmação "Excluir contato" diz: _"Tem certeza que deseja excluir o contato {nome}? Esta ação não pode ser desfeita."_ Depois aparece _"Contato excluído com sucesso!"_

### Excluir vários contatos de uma vez

> **Não tem volta, e leva muito mais que o contato**
>
> Junto com cada contato saem as conversas e mensagens, os negócios e o histórico deles, as mensagens agendadas e as respostas de formulário da Meta. Também saem os registros de anúncio e de disparo em massa ligados a eles, e os números dessas campanhas mudam. Antes de confirmar, confira o filtro e a quantidade.

Exige o nível **Administrar** em Contatos (o Administrador da empresa também tem). Editar não basta: sem Administrar, as caixinhas nem aparecem.

1. **Marcar os contatos** — Use a caixinha de cada linha ou a do cabeçalho ("Selecionar os contatos desta página"). Trocar o filtro ou a página zera a seleção.
2. **Escolher o alcance** — Aparece uma barra acima da tabela: _"{N} contatos selecionados"_ (ou _"1 contato selecionado"_), com "Limpar seleção" e "Excluir". Com a página inteira marcada e mais contatos no filtro, surge o link _"Selecionar todos os {N} do filtro"_: ele passa a seleção para todos os contatos do filtro, em todas as páginas (_"Todos os {N} contatos do filtro selecionados"_). Sem nenhum filtro, são todos os contatos da empresa.
3. **Confirmar** — Clique em "Excluir". O diálogo "Excluir {N} contatos?" repete o aviso acima. Digite a quantidade no campo _"Para confirmar, digite {N}"_: o botão "Excluir {N} contatos" só habilita com o número certo. "Cancelar" desiste.
4. **Esperar o aviso** — A exclusão roda em segundo plano. Aparece _"Excluindo {N} contatos. Você recebe um aviso quando terminar."_ e, no fim, o sino de notificações traz "Contatos excluídos" (_"{N} contatos excluídos."_, ou _"1 contato excluído."_). Se parar no meio, a notificação é "Exclusão de contatos interrompida": _"Parte dos contatos pode ter sido excluída. Confira a lista de contatos e tente de novo com o que sobrou."_

**Quando a quantidade muda no meio do caminho**

Ao confirmar, o sistema confere se a quantidade ainda é a que você digitou. Se um contato novo entrou no filtro (ou saiu dele) nesse intervalo, nada é excluído e o diálogo mostra _"A quantidade mudou: agora são {N} contatos nessa seleção. Nada foi excluído. Confira a lista e tente de novo."_ O botão "Excluir" some e "Cancelar" vira "Fechar": reabra a exclusão com a nova contagem.

## Erros e mensagens esperados

- “O telefone é obrigatório” — salvou sem telefone. Resolver: preencha o Telefone.
- “Telefone inválido. Verifique o número informado.” — número inválido. Resolver: confira DDD e dígitos, com DDI (ex.: +55 (11) 99999-9999).
- “Digite um e-mail válido” — formato inválido. Resolver: use nome\@dominio.com ou deixe em branco.
- “Informe um CPF (11 dígitos) ou CNPJ (14 dígitos), ou deixe em branco.” — dígitos que não são de CPF/CNPJ. Resolver: corrija o número ou apague o campo.
- “Não foi possível criar o contato.” — falha ao criar. Resolver: tente de novo; se persistir, confira a internet e recarregue.
- “Não foi possível salvar o nome.” — falha ao salvar o nome. Resolver: tente de novo; se persistir, recarregue e reabra o contato.
- “Não foi possível salvar as informações de contato.” — falha ao salvar telefone, e-mail, documento, endereço ou ID externo. Resolver: tente de novo; se persistir, recarregue.
- “Não foi possível salvar os campos personalizados.” — falha ao salvar um campo personalizado. Resolver: preencha de novo. No cadastro, se vier junto com “Contato criado com sucesso!”, o contato existe: abra-o e preencha os campos.
- “Não foi possível salvar o atendente principal.” — falha ao salvar. Resolver: escolha de novo; se persistir, recarregue.
- “Não foi possível excluir o contato.” — falha ao excluir. Resolver: tente de novo; se persistir, recarregue.
- “Não foi possível atualizar as tags do contato.” — falha ao alterar as tags. Resolver: tente de novo; se persistir, recarregue.
- “Nenhum lead encontrado.” — lista vazia ou busca sem resultado. A tela diz "lead", que é o mesmo que contato. Resolver: ajuste a busca ou limpe os filtros.
- “Já existe um campo com esse nome.” — nome já usado por outro campo. Resolver: escolha outro nome.
- “Revise as opções da lista: nenhuma pode ficar vazia.” — opção vazia ou longa demais no campo de seleção única. Resolver: preencha ou remova as opções em branco.
- “Não foi possível salvar a configuração.” — falha ao salvar o bloqueio. Resolver: tente de novo; se persistir, recarregue e reabra o contato.
