# Contatos (Leads): Importar e exportar

Traga contatos de uma planilha (csv, xlsx ou ods) e leve a sua lista de contatos para uma planilha, com o recorte da busca e dos filtros.

Na Central de Ajuda: https://docs.convergefy.com.br/#/contatos-importar

## Em resumo

Na tela de [Contatos](https://docs.convergefy.com.br/kb/contatos.md), o botão **"Importar"** traz contatos de uma planilha e o **"Exportar"** leva os contatos para uma planilha. Importar exige o nível Editar em Contatos; exportar, todo membro pode.

### Algo deu errado?

Procure o que você está vendo e siga a coluna da direita. O detalhe de cada caso está mais abaixo.

| O que você vê                                                                                         | O que fazer                                                                                        |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| "Máximo de 10000 linhas por importação. Divida o arquivo."                                            | Separe a planilha em arquivos menores.                                                             |
| Importação com estado "Falhou"                                                                        | Use "Reprocessar" na linha, ou baixe o relatório de erros para corrigir a planilha.                |
| Algumas linhas não entraram na importação                                                             | No menu de três pontinhos da linha, use "Baixar relatório de erros", corrija a planilha e reenvie. |
| "Telefone inválido ou ausente. Número internacional deve ser marcado com +." no relatório             | Escreva o `+` e o código do país nos números de fora do Brasil.                                    |
| "Atendente principal não encontrado: nenhum membro ativo desta empresa tem este e-mail." no relatório | Use, na planilha, o e-mail de um membro ativo da empresa, não o nome.                              |
| A exportação parou no meio                                                                            | Use "Baixar parcial" ou "Tentar de novo".                                                          |
| "Nenhum contato no filtro atual. Ajuste a busca ou os filtros para exportar."                         | O recorte está vazio. Ajuste a busca ou os filtros.                                                |

## Importar contatos de uma planilha

O botão **"Importar"** abre um painel lateral com o histórico das 20 importações mais recentes ("Importar contatos"). Clique em **"Nova importação"**. São três passos.

> **Contato que já existe é atualizado**
>
> Telefone que já existe atualiza o contato, sem duplicar. Os campos mapeados sobrescrevem os atuais, célula vazia não apaga nada e as tags da importação são somadas às dele. Telefone repetido na planilha: só a primeira linha entra, as outras contam como duplicadas.

> **Não precisa de planilha modelo**
>
> Suba a sua planilha, como está, e diga no passo seguinte qual coluna é o quê. A Convergefy adivinha (coluna "Celular" vira Telefone, "E-mail" vira E-mail…) e você ajusta o que errou.

1. **Subir o arquivo** — Arraste a planilha ou clique para escolher. A área diz _"csv, xlsx, ods · máximo 10.000 linhas"_; txt também vale. O arquivo pode ter até 20 MB e só a primeira aba é lida. Mostra _"Lendo a planilha…"_ enquanto lê.
2. **Mapear as colunas** — Em "Mapeamento de colunas", cada "Coluna da planilha" vira um "Campo no Convergefy", com exemplos (_"Ex.: …"_). Exatamente uma coluna vira Telefone. O que não quiser trazer fica em "Ignorar". Em "Tags a aplicar (opcional)", escolha etiquetas para todos os contatos da importação. "Redefinir" refaz o palpite; **"Continuar"** só habilita com o mapeamento válido.
3. **Confirmar e importar** — O resumo mostra "Arquivo", "Colunas mapeadas", "Tags a aplicar" (se houver) e "Automações", com a caixa "Disparar automações" (veja abaixo). Clique em **"Importar contatos"**: _"Importação iniciada. Ela roda em segundo plano."_ Pode fechar o painel.

O contador do passo 2 avisa _"{X} de {Y} colunas mapeadas. Telefone é obrigatório."_

**Limite de linhas**

As 10.000 linhas contam só as que têm dados. Somando as vazias, o limite é de 20.000 linhas lidas.

**Regras da planilha**

- **Destinos das colunas:** Telefone (obrigatório), Nome, E-mail, Documento, Endereço, ID externo, Atendente principal (e-mail) e os campos personalizados, cada um com uma coluna. Colunas sem nome são descartadas; duas colunas com o mesmo nome impedem a importação.
- **Telefone brasileiro** vale como estiver, com ou sem código do país, parênteses, hífen ou espaço: `(11) 98765-4321`, `11987654321` e `+55 11 98765-4321` são o mesmo contato.
- **Telefone de outro país** precisa do `+` (ex.: `+1 212 555-1234`); sem ele, é tratado como brasileiro. Se a planilha apagar o `+`, escreva um apóstrofo antes: `'+1 212 555-1234`. O apóstrofo não é gravado, só faz a célula virar texto.
- **Atendente principal:** use o e-mail do membro, não o nome. A tela avisa: _"A coluna deve conter o e-mail do membro da empresa no Convergefy — não o nome. Linhas com e-mail que não corresponda a um membro ativo não são importadas."_ A linha vai para o relatório de erros e o contato não entra.
- **Campos personalizados:** o valor tem que combinar com o tipo, senão a linha vai para o relatório de erros. Número: numérico. Data: `AAAA-MM-DD` (ex.: `2026-12-31`), não `31/12/2026`; para outro formato, use um campo Texto. Seleção única: igual a uma das opções.

**Por que uma linha não entra**

Os motivos mais comuns no relatório de erros:

- _"Telefone inválido ou ausente. Número internacional deve ser marcado com +."_
- _"Telefone duplicado no arquivo."_
- _"Linha sem dados nas colunas mapeadas."_
- _"Atendente principal não encontrado: nenhum membro ativo desta empresa tem este e-mail."_
- _"Valor excede o limite de 255 caracteres."_ (Nome, E-mail ou Documento.)

### Disparar automações na importação

> **Cuidado com bases grandes**
>
> Milhares de contatos com a caixa marcada podem disparar milhares de automações de uma vez.

A caixa "Disparar automações" (_"Os contatos desta importação disparam as automações."_) vem desmarcada: assim, nenhuma automação é acionada. Marcada:

- cada contato novo conta como contato criado e pode acionar automações com esse gatilho;
- cada tag da importação que o contato ainda não tinha conta como tag adicionada e pode acionar automações com esse gatilho (ver [Automações](https://docs.convergefy.com.br/kb/automacoes.md)).

Quem já existia não conta como contato criado, e quem já tinha a tag não a recebe de novo. Por isso, importar a mesma planilha outra vez não repete essas automações para esses contatos.

**Sobre o cancelamento**

O cancelamento é conferido a cada 500 linhas (50 com a caixa marcada) e pode demorar alguns instantes.

### Acompanhar a importação

Roda em segundo plano; com uma em andamento, o botão "Importar" ganha um pontinho pulsando. No histórico, cada linha mostra o progresso (_"{X}% de {Y} linhas"_) e o estado:

- **Na fila** (gray) — aguardando começar.
- **Processando** (blue) — importando as linhas.
- **Concluída** (green) — terminou. Resumo (ex.: _"{n} importados · {n} com erro · {n} duplicadas"_); "com erro" e "duplicadas" só aparecem se houver.
- **Falhou** (red) — a importação não completou. A linha mostra o motivo. Como resolver: use “Reprocessar” na linha, ou baixe o relatório de erros para corrigir a planilha.
- **Cancelada** (gray) — você interrompeu. Os contatos já importados ficam.

O resultado chega no sino de notificações, não em um aviso que some (ver [Notificações](https://docs.convergefy.com.br/kb/notificacoes.md)).

Na linha aparecem "Cancelar" (em andamento: _"Cancelar importação?"_ / _"Os contatos já importados serão mantidos."_) e "Reprocessar" (se falhou; não duplica contatos). O menu de três pontinhos traz:

- **Baixar relatório de erros** — Só aparece se houve linhas com erro ou duplicadas. Baixa um csv com linha, tipo, motivo e valores, para corrigir e reenviar.
- **Baixar planilha original** — O arquivo que você subiu. Fica guardado enquanto o registro estiver no histórico.
- **Excluir** — Remove o registro e a planilha original: _"Isto remove apenas o registro. Os contatos importados não são apagados."_ Indisponível na fila ou processando.

## Exportar contatos

"Exportar" leva para uma planilha o recorte da tela: tudo que casa com a busca e os filtros, inclusive as outras páginas. Marcar contatos na tabela serve só para excluir em massa; a exportação sempre leva o recorte inteiro.

> **Não feche a aba durante a exportação**
>
> Fechar ou atualizar a aba recomeça do zero. Se parar no meio, dá para "Baixar parcial" (o arquivo leva `-parcial` no nome) ou "Tentar de novo".

1. **Escolher as informações** — Clique em **"Exportar"**. Abre "Exportar contatos" com _"{N} contatos no filtro atual."_ e os grupos de informação (veja abaixo). Tudo vem marcado; cada grupo tem "Marcar todos" / "Desmarcar todos", e a escolha fica lembrada.
2. **Exportar** — Clique em **"Exportar"** de novo. O CSV (`contatos-AAAA-MM-DD-HHMM.csv`) é gerado no seu computador: _"Você pode continuar usando o sistema, mas fechar a aba recomeça a exportação do zero."_ O botão mostra _"Exportando X%"_; clique nele para reabrir o progresso, onde há "Cancelar".
3. **Baixar** — No fim aparece _"{N} contatos exportados."_ com "Baixar novamente", caso o download não tenha começado sozinho.

**Quais informações entram no arquivo**

- **Contato:** nome, telefone, e-mail, CPF/CNPJ, endereço, tags, ID externo.
- **Atendimento:** "Atendente responsável" (que é o atendente principal), "Criado em", "Atualizado em".
- **Negócios:** quantidade e valor por situação, ex.: "Negócios em aberto (qtd)" e "Negócios em aberto (R$)", o mesmo para ganhos e perdidos.
- **Origem do contato** e **Campos personalizados**.

**Como o arquivo é formatado**

O CSV abre direto no Excel em português. Ele usa `;` como separador, separa as tags de uma célula com `|` e traz os valores de negócios em reais, com vírgula e sem "R$" (ex.: `1250,50`).

> **Filtro vazio não exporta**
>
> Sem ninguém no recorte, a tela avisa _"Nenhum contato no filtro atual. Ajuste a busca ou os filtros para exportar."_ e o botão fica desativado.

## Erros e mensagens esperados

- “Não foi possível ler a planilha. Confira se o arquivo não está corrompido.” — arquivo ilegível. Resolver: salve de novo como csv, xlsx ou ods e reenvie.
- “Máximo de 10000 linhas por importação. Divida o arquivo.” — passou do limite de linhas. Resolver: separe em arquivos menores.
- “A planilha tem linhas vazias demais. Remova as linhas em branco e tente novamente.” — muitas linhas sem dado. Resolver: apague as linhas em branco e reenvie.
- “A planilha não tem linhas de dados para importar.” — só o cabeçalho foi encontrado. Resolver: inclua ao menos uma linha abaixo do cabeçalho.
- “Mapeie exatamente uma coluna para telefone.” — nenhuma coluna, ou mais de uma, como telefone. Resolver: aponte uma (e só uma) coluna para Telefone.
- “Cada campo só pode ser mapeado por uma coluna.” — duas colunas no mesmo campo. Resolver: deixe uma coluna por destino; as demais, “Ignorar”.
- “A planilha mudou ou tem colunas com nomes repetidos. Envie o arquivo de novo.” — colunas com o mesmo nome, ou o arquivo deixou de valer. Resolver: renomeie as colunas repetidas e suba a planilha de novo.
- “Não foi possível iniciar a importação.” — falha ao iniciar. Resolver: confirme de novo; se persistir, confira a internet e reabra a importação.
- “Só dá para cancelar uma importação pendente ou em andamento.” — importação que já terminou. Resolver: veja o estado no histórico: o que já terminou não cancela.
- “Só dá para reprocessar uma importação que falhou.” — importação que não falhou. Resolver: use “Reprocessar” só em linhas “Falhou”.
- “Cancele a importação antes de excluir.” — importação na fila ou processando. Resolver: clique em “Cancelar” e depois exclua.
- “Não foi possível baixar o arquivo.” — falha ao baixar a planilha ou o relatório. Resolver: tente de novo; se persistir, recarregue.
