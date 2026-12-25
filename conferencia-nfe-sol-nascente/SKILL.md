---
name: conferencia-nfe-sol-nascente
description: Use para conferir as NF-e emitidas pela Sol Nascente Papéis e pela Fibra Papéis contra o pedido do TeamDesk (cliente, itens, preços, frete CIF/FOB, transportadora, peso, IBS/CBS, duplicatas × faturas/boletos), seja na varredura automática do Google Drive (de hora em hora, com e-mail por nota) ou quando o usuário enviar um XML de nota; e para a auditoria periódica das faturas dos pedidos faturados (terças e sextas, relatório com reincidências e exceções pedidas pela equipe, que contam como OK).
---

# Conferência de NF-e: Sol Nascente Papéis

Confere cada nota fiscal transmitida pelo Campus contra o pedido correspondente no TeamDesk (banco 72265) e aponta divergências antes que virem problema na entrega ou na cobrança. **Só lê**: nunca altera o TeamDesk, o Campus nem os XMLs. Correções no TeamDesk só pela skill `teamdesk-sol-nascente`, com pedido explícito do usuário.

## De onde vêm as notas

O servidor de emissão (10.1.1.251) envia a cada 15 min os XMLs transmitidos pelo Campus para o Google Drive (script `enviar_nfe_gdrive.ps1`, Agendador de Tarefas; versão e instalação na seção **Envio dos XMLs ao Drive (servidor)** mais abaixo):

```
Meu Drive/SolNascente/NFe/                 id 1NiCVjfZoy5n89VOdgSTCalnqvEXg2SXO
  FIBRA/AAAAMM/*.xml                       (uma pasta por empresa emissora e por mês)
  <MATRIZ|FILIAL>/AAAAMM/*.xml             (quando forem incluídas no script do servidor)
  Conferencias/                            id 1TPXqrmkADHr0QPLDVVn1ICXrweGSqqwq  (relatórios desta skill)
```

- O nome do XML é a chave de acesso de 44 dígitos + `-nfe.xml`. Arquivos de evento (cancelamento, carta de correção) também podem aparecer.
- Os XMLs foram criados pelo app do Google Drive do servidor: o conector **só lê** esses arquivos (não move, não renomeia, não apaga). Não tente.
- **Controle do que já foi conferido:** cada nota conferida ganha um relatório em `Conferencias/` com o nome `AAAA-MM-DD NF <nº> <EMPRESA> - <OK|ATENCAO|DIVERGENCIA>[ AGUARDANDO NF][ AGUARDANDO FATURAS] - <chave>.md`. Nota cuja chave já aparece no título de um relatório está conferida, **exceto** se o relatório diz `AGUARDANDO NF` (reconferida a cada agendamento) ou `AGUARDANDO FATURAS` com o prazo das faturas já passado (ver rotina, passo 3). Para reconferir uma nota, o usuário apaga o relatório dela.
- **Nº da NF no pedido do TeamDesk:** os campos "Nota Fiscal" e "Faturado em" do pedido são digitados depois da emissão. Vazios significam "ainda não digitado": até as **18h (Brasília) do próximo dia útil** é só ℹ️ e o relatório leva `AGUARDANDO NF`; a nota volta em todo agendamento até o campo aparecer (ou o prazo passar, quando vira ⚠️).
- **Pedido de saldo:** quando falta material, o pedido principal é alterado para menos itens e se cria um **pedido de saldo** (campo "Pedido Pai" = principal; a OC costuma vir marcada "(SALDO)") com o restante. O principal é entregue primeiro e o saldo depois, completando o que a OC pediu. Por isso a OC de um pedido de saldo é a mesma do principal e a quantidade da OC é maior que a de cada pedido: isso é normal. Nota de saldo aparece com ℹ️ "Pedido de saldo".
- **Faturas (boletos) no TeamDesk:** entram no fim do dia da emissão (por volta das 18h) ou no próximo dia útil. Por isso a nota emitida hoje normalmente ainda não tem fatura: até as **18h (Brasília) do próximo dia útil** após a emissão, falta de fatura é só ℹ️ "aguardando faturas"; depois disso, a nota é reconferida e a falta vira ❌.

## Preparação

1. **TeamDesk:** salve o bloco `teamdesk.py` da skill `teamdesk-sol-nascente` no diretório de trabalho (se a skill não estiver disponível, pegue-o no repositório público `https://github.com/ccardozo29-dev/SkillsSN`, arquivo `teamdesk-sol-nascente/SKILL.md`). `TEAMDESK_TOKEN` está no documento privado do Projeto `claude/credenciais.md` (`project_read`) ou no prompt da tarefa agendada. Carregue em variável de ambiente; nunca grave o token em arquivo nem o repita na resposta.
2. Salve o bloco `conferir_nfe.py` (no fim desta skill) no mesmo diretório. Dependências (padrão em toda sessão da Sol Nascente): `pip install --break-system-packages -q requests pdfplumber brazilfiscalreport`.

## Rotina de varredura (tarefa agendada ou "confira as notas novas")

1. **Notas no Drive** (as duas buscas, sempre, e junte os resultados sem repetir):
   a. **Pasta a pasta (principal):** liste as pastas das empresas com `parentId = '1NiCVjfZoy5n89VOdgSTCalnqvEXg2SXO' and mimeType = 'application/vnd.google-apps.folder'` (FIBRA, SOLMTZ, SOLFILIAL...; ignore `Conferencias`). Em cada uma, ache as pastas do mês atual e, até o dia 10, também do mês anterior (`parentId = '<pasta da empresa>' and title = 'AAAAMM'`). Liste cada pasta de mês com `parentId = '<pasta do mês>' and title contains '.xml' and modifiedTime > '<hoje − 10 dias>T00:00:00Z'`.
   b. **Árvore inteira (conferência):** `'1NiCVjfZoy5n89VOdgSTCalnqvEXg2SXO' in ancestors and title contains '.xml' and modifiedTime > '<hoje − 10 dias>T00:00:00Z'`.
   Motivo: em 09/12/2026 a busca por `ancestors` parou de devolver os XMLs novos (13 notas de 07 a 09/12 ficaram de fora por dias), enquanto a busca por `parentId` achava todos. Use `excludeContentSnippets: true` e siga o `nextPageToken` até acabar em todas as buscas (elas devolvem poucas linhas por página).
   **Conferência de lacunas:** a numeração de cada empresa é sequencial. Se faltar um número entre a menor e a maior nota encontradas, ou se o TeamDesk tiver pedido com "Nota Fiscal" maior que a última nota do Drive, procure esse XML pelo título (`title contains '<chave parcial>'` ou pela pasta do mês) antes de concluir; se não estiver no Drive, avise na resposta (o script de cópia do servidor pode ter falhado).
2. **Já conferidas:** `search_files` com `parentId = '1TPXqrmkADHr0QPLDVVn1ICXrweGSqqwq' and modifiedTime > '<hoje − 15 dias>T00:00:00Z'`, todas as páginas. Junte as chaves (44 dígitos) dos títulos.
3. **Novas** = XMLs cuja chave (44 dígitos do título) não está entre as conferidas.
   **A reconferir** = (a) notas cujo relatório mais novo tem `AGUARDANDO NF` no título: reconferidas **em todo agendamento**; (b) notas cujo relatório mais novo tem `AGUARDANDO FATURAS` e cujo prazo já passou: 18h (Brasília) do próximo dia útil depois da data do título (`prazo_faturas(data)` no script; sábado e domingo não contam, feriados não são considerados). Entram no lote junto com as novas.
   **Reconferência sem novidade:** se o relatório gerado na reconferência tem exatamente o mesmo nome do relatório antigo (mesmo resultado e mesmas pendências), **não mande e-mail e não publique nada**: a nota continua aguardando e volta na próxima rodada. Se todas as notas do lote forem assim e não houver nota nova, a resposta é só "Nenhuma nota nova".
   Nenhuma nova e nenhuma a reconferir: encerre dizendo só "Nenhuma nota nova" (sem relatório, sem notificação).
   A busca do Drive pode demorar alguns minutos para mostrar um XML recém-copiado: se for dia útil em horário de faturamento e a busca vier vazia, repita uma vez com `orderBy: modifiedTime desc` antes de concluir que não há nota nova.
4. Para cada nota do lote: `download_file_content` (o conector salva o arquivo e informa o caminho); copie para o diretório de trabalho com o nome original.
5. Rode `python3 conferir_nfe.py <xmls...> --json resultado.json --relatorios rel/ --emails emails.json`.
6. **Leia os resultados antes de publicar.** O script faz as contas; o julgamento é seu. Para cada ❌ e ⚠️, confirme se faz sentido. Se for falso alarme evidente (ex.: transportadora com nome abreviado diferente, número de pedido digitado com espaço ou com outro erro de digitação óbvio que o script não leu), confira no TeamDesk, ajuste o relatório e o e-mail explicando, e anote a regra a melhorar na resposta final. Erro de digitação evidente nas observações não é problema da nota: você é uma IA e deve entender a intenção (ex.: "23551 2 3491" = pedidos 23551 e 23491). Não esconda divergência real.
7. **E-mail, uma mensagem por nota:** para cada item de `emails.json`, `send_message` (Gmail) com
   `to: ["claudio@solnascentepapeis.com.br"]`, `subject` = campo `assunto`, `htmlBody` = campo `html`, `body` = campo `texto`.
   Assunto no padrão `NF: <nº> / PEDIDO: <nº do pedido> / VERIFICAÇÃO OK` (sem ❌ nem ⚠️) ou `NF: <nº> / PEDIDO: <nº do pedido> / CHECAR OBSERVAÇÕES` (qualquer ❌ ou ⚠️, e notas canceladas). Pedido = número curto das observações da nota (ex. `23367`); **nota com vários pedidos: `PEDIDOS: 23439, 23406`** (todos, separados por vírgula); sem pedido: `PEDIDO: NÃO IDENTIFICADO`. Nota ainda sem faturas no prazo: o assunto termina em `/ AGUARDANDO FATURAS`; nº da NF ainda não digitado no pedido: `/ AGUARDANDO NF NO PEDIDO`. Se você ajustou um relatório no passo 6, ajuste também o e-mail dele.
8. **Publique** o relatório da nota em `Conferencias/` **depois** que o e-mail dela foi enviado: `create_file` com `parentId 1TPXqrmkADHr0QPLDVVn1ICXrweGSqqwq`, `title` = nome do arquivo gerado (campo `relatorio` do `emails.json`), conteúdo = o arquivo, `contentMimeType: text/markdown`, `disableConversionToGoogleType: true`. O relatório marca a nota como feita: se o e-mail falhar, não publique (a nota volta na próxima hora).
   Nota reconferida (passo 3) com resultado novo: depois de publicar o relatório novo, mande o antigo (`AGUARDANDO ...`) para a lixeira com `trash_file` (foi criado por este conector, então pode). Se a lixeira falhar, deixe: vale o relatório mais novo da chave.
9. **Resposta final** (é o que o usuário recebe da tarefa): uma linha por nota com ✅/⚠️/❌, NF, cliente, pedido(s) e o problema em poucas palavras (nota aguardando faturas: diga até quando); depois o detalhe só das divergências e atenções. Sem JSON e sem as linhas ✅.

Falha de acesso (TeamDesk fora, token inválido, Drive indisponível): não publique relatório das notas afetadas (assim elas voltam na próxima hora) e diga na resposta o que falhou.

## Nota em PDF (DANFE)

Pedido da nota "em PDF" ("me envia a NF da Tex Cotton em PDF"): ache o XML no Drive (pasta da empresa e do mês, por número da NF, cliente ou pedido; o TeamDesk diz qual NF saiu para o cliente), gere a DANFE com o `danfe.py` da skill `saitama-sol-nascente` (`brazilfiscalreport`, só XML com `protNFe`), abra a imagem da página (`pdftoppm -r 60 -png`) para conferir e envie o PDF (`DANFE NF <nº> - <cliente>.pdf`). XML não encontrado: não montar DANFE de outra fonte. Caso real: NF 21099 (Tex Cotton), 09/12/2026.

## Conferência de um XML avulso (usuário anexou a nota)

Rode `python3 conferir_nfe.py <arquivo.xml>` e responda com o relatório. Não publique no Drive, a menos que o usuário peça.

## Auditoria periódica das faturas (tarefa agendada: terças e sextas, 11h)

Pedido do usuário (17/12/2026): duas vezes por semana, auditar as faturas (boletos) dos **pedidos faturados nos últimos 10 dias** no TeamDesk e mandar **um relatório só**, por e-mail, para `claudio@solnascentepapeis.com` com cópia para `mirian.silva@solnascentepapeis.com`. Problema que já apareceu num relatório anterior e continua aparecendo é **destacado como "já reportado e não corrigido"**, com a data do primeiro reporte. Só lê o TeamDesk.

O que confere (script `auditoria_faturas.py`, no fim desta skill; agrupa os pedidos pela NF):
- pago antecipado + faturas = total dos pedidos da nota; diferença de centavos, até R$ 1,00, é OK;
- nota sem fatura: OK se o valor pago cobre o total; "aguardando" até as 18h do próximo dia útil após o faturamento; depois disso ❌ (ou ⚠️ "pagamento sem registro" quando a condição é à vista, PIX ou no embarque);
- banco emissor conforme "Faturar por" (FIBRA → BB - FIBRA; Sol Nascente → BB - MATRIZ); condição com RECIBO → emissor RECIBO;
- número de parcela repetido, vencimento vazio ou antes do faturamento, fatura sem o número da NF;
- vencimentos × condição (folga de 3 dias; vale qualquer condição dos pedidos da nota; Aniger: OC em 35 dias e fatura em 28 é o acordo; valor abaixo de R$ 100 em parcela única é aceito);
- pedidos com total zero (amostra, reposição, estoque) ficam fora;
- **exceções pedidas pela equipe** ficam fora (ver abaixo).

**Exceções (situações a ignorar)** (regra do usuário, 25/12/2026; caso NF 7162 e 7163, JM Gerenciadora de Hotelaria Guaratuba, pagamento no embarque): alguém da equipe pode pedir que uma situação seja ignorada, por qualquer motivo (acordo com o cliente, pagamento combinado fora do sistema, caso já resolvido por fora). A situação ignorada **passa a contar como OK**: não entra nas pendências, não é "já reportado e não corrigido", não entra na seção manual de "fora da janela" e não vira "corrigido". Aparece só numa linha cinza no fim do relatório, "Ignorados a pedido (contam como OK)", com o motivo, quem pediu e a data, para ninguém esquecer que existe a exceção.
- Ficam no Drive, na mesma pasta `Auditoria-Faturas`, em `AAAA-MM-DD Auditoria faturas - excecoes.json`. O conector não edita arquivos: cada mudança publica um arquivo **novo com a lista inteira** (a anterior mais a nova); vale o mais novo. Formato:
  ```json
  {"excecoes": [
    {"nf": "7163", "tipo": "", "ref": "", "motivo": "pagamento no embarque combinado com o cliente",
     "pedido_por": "claudio.cardozo@solnascentepapeis.com", "data": "25/12/2026"}
  ]}
  ```
  `nf` = número da nota (vale também quando ela vem junto com outra, como 21085/21086). `tipo` e `ref` vazios = **a nota inteira** ("ignora essa NF"); `tipo` preenchido = só aquele problema da nota (`sem_fatura`, `pagto_sem_registro`, `soma`, `emissor`, `prazo`, `parcela_repetida`, `sem_vencimento`, `vencimento_antes`, `numero_fatura`, `antecipado_com_fatura`, `sem_nf`), quando o pedido for só sobre ele ("ignora o prazo da NF 7100"); `ref` = só aquela fatura.
  - Quem registra: o próprio usuário numa conversa ou o Saitama, quando alguém da equipe responde ao relatório pedindo para ignorar (skill `saitama-sol-nascente`, "Pedido para ignorar uma situação da auditoria"). Nada muda no TeamDesk.
  - Para desfazer, publicar uma lista nova sem a exceção.

Histórico entre rodadas: pasta do Drive `SolNascente/Auditoria-Faturas` (id `1D51BQ3QhwogdkoHtAO0HtHR9mf276Avp`). Cada rodada publica `AAAA-MM-DD Auditoria faturas - estado.json` (lista dos problemas com `id`, data do primeiro reporte e nº de relatórios) e `AAAA-MM-DD Auditoria faturas.md` (o relatório). O conector não edita arquivos: sempre um arquivo novo por rodada.

Rotina:
1. Preparação normal (teamdesk.py + TEAMDESK_TOKEN) e salve o bloco `auditoria_faturas.py` no diretório de trabalho.
2. Estado anterior: `search_files` com `parentId = '1D51BQ3QhwogdkoHtAO0HtHR9mf276Avp' and title contains 'estado.json'`, `orderBy: modifiedTime desc`; baixe o mais novo com `download_file_content` e salve como `anterior.json`. Nenhum: primeira rodada, rode sem `--anterior`. Do mesmo jeito, o `excecoes.json` mais novo (`title contains 'excecoes.json'`), salvo como `excecoes.json`; nenhum: rode sem `--excecoes`.
3. `python3 auditoria_faturas.py --dias 10 [--anterior anterior.json] [--excecoes excecoes.json] --estado estado.json --html relatorio.html --texto relatorio.txt` (a última linha traz `ASSUNTO: ...`).
4. Revise os ❌ e ⚠️ (falso alarme evidente: confira no TeamDesk e ajuste o relatório, dizendo o que mudou na resposta final). Se acrescentar à mão algum problema que já saiu da janela ("já reportado e não corrigido – fora da janela"), **não inclua os que estão nas exceções**.
5. E-mail **único**: Gmail `send_message`, `to: ["claudio@solnascentepapeis.com"]`, `cc: ["mirian.silva@solnascentepapeis.com"]`, `subject` = o ASSUNTO, `htmlBody` = relatorio.html, `body` = relatorio.txt. Mande mesmo quando estiver tudo OK (assunto "... / TUDO OK").
6. Só depois do e-mail enviado, publique na pasta `Auditoria-Faturas` o `estado.json` (`contentMimeType: application/json`) e o relatório em texto (`text/markdown`), ambos com `disableConversionToGoogleType: true`. Se o e-mail falhar, não publique o estado (a próxima rodada compara com o último relatório que de fato saiu).
7. Resposta final: o assunto e uma linha por pendência, reincidentes primeiro.

## O que o script confere

Resultados: ✅ OK · ⚠️ atenção (provável certo, ou cadastro a corrigir; olhar humano) · ❌ divergência · ℹ️ informação.

**Nota (só o XML)**
- Autorizada pela SEFAZ (cStat 100), ambiente de produção, finalidade normal.
- Cada item: quantidade × preço = valor; NCM com 8 dígitos; soma dos itens, frete rateado e total da nota fecham.
- CFOP coerente com o destino (5 interna, 6 interestadual, 7 exterior) e indicador de destino × UFs.
- Duplicatas somam o total; nenhum vencimento antes da emissão; fatura (cobr) = total.
- Pagamentos somam o total; forma de pagamento improvável numa venda da empresa (vales 10–13, crédito loja, fidelidade) é ❌ (caso real: NF 7096 com 13 "vale combustível").
- Peso líquido ≤ bruto; peso e volumes informados; transportadora informada quando há frete.
- Número do pedido nas informações complementares ("PEDIDO 23367 B/D"), **inclusive vários pedidos** ("PEDIDO 23535 23558 23499", "PEDIDOS 23001, 23002 e 23003", "PEDIDO 23111/23112"). **Espaço digitado por engano** no meio do número ("PEDIDO 23541 23442 23551 2 3491") não é problema: os pedaços são juntados (23491) e aparecem só como ℹ️ (caso real: NF 21088). Sem pedido: ❌ (não dá para ligar ao TeamDesk). Também lê OC e cotação de frete, quando houver.
- Duas notas do mesmo lote citando o mesmo pedido: ❌ "possível nota em duplicidade" nas duas (caso real: NF 21080 e 21081, pedido 23554).
- Arquivo de cancelamento: ⚠️ para conferir se o pedido foi ajustado.

**IBS/CBS (reforma tributária, notas emitidas a partir de 2026)**
- Cada item tem o grupo IBS/CBS e a nota tem os totais (IBSCBSTot); faltando: ⚠️.
- cClassTrib começa pelo CST (ex. CST 000 → 000001); CST diferente de 000 (redução, isenção, diferimento) vai como ℹ️ para conferir o enquadramento.
- Alíquotas do ano na tributação integral (tabela `ALIQ_IBSCBS`; 2026: CBS 0,9%, IBS estadual 0,1%, IBS municipal 0%). Diferente: ❌. Ano sem alíquota cadastrada: confere só as contas.
- Valor = base × alíquota em CBS, IBS estadual e municipal; IBS = estadual + municipal; soma dos itens = totais da nota. Diferença: ❌.
- Base de cálculo = produtos + frete + seguro + outras despesas − desconto − ICMS/PIS/COFINS (LC 214/2025, art. 12; NT 2025.002). Base sem o frete cobrado na nota: ⚠️ (ajustar no Campus e confirmar com a contabilidade); outra diferença: ⚠️.
- **Fibra (Simples Nacional, CRT 1) fica no Simples:** IBS/CBS pagos no DAS, **sem** regime regular (`SIMPLES_REGIME_REGULAR = False`). A nota da Fibra não é conferida pelas alíquotas 0,1% / 0,9%, e sim pelo grupo próprio do Simples (`gTribSN` com `gIBSSN`/`gCBSSN` e `cAtivSN`, NT 2026.005):
  - Grupo do regime normal (`gIBSCBS`) na nota da Fibra: ℹ️ até 13/12/2026 (o grupo do Simples ainda não está em produção), ⚠️ de 14/12/2026 a 28/02/2027 (ajustar o Campus), ❌ a partir de 01/03/2027 (obrigação do Simples na NF-e). Nota declarando regime regular (`tpRegimeIBSCBS = 1`): ⚠️/❌ pelo mesmo motivo.
  - Com `gTribSN`: contas valor = (produto + frete + seguro + outras − desconto) × alíquota efetiva (diferença: ⚠️), `cAtivSN` presente, total do Simples em `IBSCBSTot` (ausente: ⚠️, rejeição 1275) e soma dos itens = total (❌). A alíquota efetiva do DAS não é conferida, só as contas.
  - Sem IBS/CBS: ℹ️ até 28/02/2027; ⚠️ a partir de 01/03/2027.

**Pedido no TeamDesk** (chave `I<AAAAMM>-<nº>`, achada pelo fim do número)
- **Nota com vários pedidos:** busca todos e confere a nota contra a **soma** deles (`juntar_pedidos`): itens de todos os pedidos, totais, frete, valor pago, peso sugerido e faturas somados. Situação, "Nota Fiscal" e "Faturado em" são conferidos em cada pedido. Faturar por, tipo de frete, transportadora, condição, pagamento ou cobrar frete diferentes entre os pedidos: ⚠️ (conferido pelo primeiro). Volumes somados que não batem com a nota: só ℹ️ (os volumes costumam ser consolidados). Pedido não encontrado: ❌ e a comparação de itens/totais não é feita.
- Existe, é único e está NORMAL.
- Campo "Nota Fiscal" = nº da NF; "Faturado em" = data de emissão. **Pedido que gerou mais de uma nota:** o campo é numérico, então os números vão juntos separados por um 0 ("21085021086" = NF 21085 e 21086, caso real do pedido 23410): não é erro de digitação; a nota confere se for uma delas (`nfs_do_pedido`). Vazios = ainda não digitados: ℹ️ e `AGUARDANDO NF` até as 18h do próximo dia útil (a nota é reconferida em todo agendamento), ⚠️ depois disso. Número de outra nota: ❌. OC e cotação de frete batem.
- Pedido de saldo ("Pedido Pai" preenchido ou OC com "SALDO"): ℹ️ com o pedido principal.
- Emitente: Fibra / Sol Nascente Matriz (Itajaí) / Filial (NH) conforme "Faturar por".
- Cliente: CNPJ (mesma raiz com final diferente = filial errada, ❌), IE (comparada só pelos dígitos: pontuação e zeros à esquerda não contam; número de dígitos diferente = cadastro do TeamDesk digitado errado, ⚠️), razão social, CEP e cidade.
- Itens: casados por nome/formato (nomes iguais não são exigidos: OC, pedido e nota usam nomes diferentes, mas parecidos). **Descrição** (`comparar_nomes`): **ano** — nota com nome genérico (sem ano) e pedido com ano ("MAEVE 14X80 CM 20GRM" × "MAEVE 2025 14X80") é OK; se a nota traz o ano, o pedido precisa ter o mesmo ano, senão ❌. **Gramatura** só num dos lados é OK; nos dois e diferente: ❌. **Formato** (14X80; ordem não importa) nos dois e diferente: ❌. Fora isso, nomes pouco parecidos (sem ano, gramatura, formato e unidades): ⚠️. quantidade, unidade (UND = UNIDADE, MIL = MILHEIRO, **RES = RESMA**), preço unitário (até R$ 0,01). **1 RESMA = 400 unidades (folhas)** e 1 MILHEIRO = 1000: nota em UN e pedido em RESMA (ou o contrário) é convertida e comparada (ℹ️ mostrando a conversão), sem alerta de unidade, subtotal e NCM. Item a mais ou a menos: ❌ (faturamento parcial: conferir saldo).
- Totais: produtos, frete (Cobrar Frete SIM = valor do "R$ Frete"; NÃO = zero na nota), total da nota = Total Pedido.
- **Frete CIF/FOB** (sempre conferido): "Tipo de Frete" do pedido (ou o padrão do cliente) × modalidade da nota. CIF = modFrete 0, FOB = 1; transporte próprio (3/4) é ⚠️; pedido sem tipo é ⚠️; trocado é ❌. Frete cobrado na nota em pedido FOB: ⚠️.
- **Transportadora** (sempre conferida): "Transportadora" do pedido (ou a padrão do cliente) × transportadora da nota, por nome (aceita abreviação: "BRASPRESS" = "BRASPRESS TRANSP URGENTES LTDA"). Diferente: ❌. Pedido com transportadora e nota sem: ❌.
  - **Apelidos** (tabela `TRANSPORTADORA_APELIDOS`): **"CIF NH" = "BATISTENSE" = SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA** (Batistense é o nome fantasia da Souza & Clemes; CIF NH é a rota CIF até Novo Hamburgo feita por ela). Apelidos novos que o usuário informar entram nessa tabela.
  - Retirada pelo cliente só quando o próprio campo Transportadora diz isso ("O PRÓPRIO", "RETIRA"), ou quando ele está vazio e "Coleta por" é "O PRÓPRIO": aí nota sem transportadora é OK Nota com "O PRÓPRIO" no lugar da transportadora também é OK (caso real: NF 7122). "Coleta por: O PRÓPRIO" junto com uma transportadora (ex. "CIF NH") **não** é retirada. "Coleta por" com outra transportadora (ex. "LS CARGAS") aparece como ℹ️ (coleta / redespacho).
- Volumes; peso bruto × etiquetas ("5 COM 4 - 10 KG" = 50 kg) ou peso sugerido (tolerância 10%).
- **Financeiro:** valor pago antecipado + soma das faturas (boletos) = total da nota. **Faturas ainda não lançadas** (nenhuma fatura no pedido e o prazo ainda não passou: 18h do próximo dia útil após a emissão): ℹ️ "aguardando faturas", sem ❌; o relatório recebe `AGUARDANDO FATURAS` no nome e a nota é reconferida depois do prazo, quando a falta vira ❌. Cada fatura casa com uma duplicata de mesmo valor e vencimento. **Valores próximos são OK** (regra de 17/12/2026): diferença de centavos, até R$ 1,00 (`TOL_FIN`), entre pago + faturas e o total, entre fatura e duplicata ou no total devido não é alerta, só fica anotada no detalhe. Duplicatas sem fatura precisam somar o valor pago antecipado. Prazos das duplicatas × "Condições" (até 3 dias de folga para dia útil). **Banco emissor de cada boleto** (campo Emissor da fatura) conforme o "Faturar por" do pedido: FIBRA → `BB - FIBRA`; SOL NASCENTE (matriz ou filial) → `BB - MATRIZ`. Qualquer outro emissor é ❌ (o dinheiro cairia na conta da outra empresa). **Exceção RECIBO** (regra de 17/12/2026): quando a "Condições" do pedido diz RECIBO, não se gera boleto bancário e só se aguarda o depósito em conta; aí a fatura lançada como `RECIBO` é ✅, e fatura com outro emissor é ⚠️. Pedido em cartão sem forma 03, ou com boleto sem forma 15: ⚠️. Situação da fatura (ex.: "Aguardando remessa") vai como ℹ️.

Regras novas que o usuário pedir entram no script e nesta lista (e sobem a versão).

## Envio dos XMLs ao Drive (servidor)

Script `enviar_nfe_gdrive.ps1` do servidor de emissão (10.1.1.251), guardado aqui para referência (pedido do usuário, 09/12/2026). Não tem credencial: a autorização do Google fica só no `rclone.conf` do servidor, que **nunca** vem para este repositório (é público).

**Histórico**
- v2 (até 12/2026): `robocopy` para `G:\Meu Drive\SolNascente\NFe`, e o Google Drive para computador subia os arquivos. Já recuperava paradas (o robocopy compara origem × destino desde `$APartirDe` = 20261201), mas dependia do `G:`, ou seja, do Google Drive aberto numa sessão de usuário logada; falhas só iam para o log do servidor; cópia interrompida podia ficar pela metade para sempre (`/XO /XN`).
- v3 (09/12/2026): `rclone copy` direto pela API do Google Drive. Não depende de `G:` nem de sessão aberta; compara pelo MD5 (reenvia arquivo diferente ou incompleto); janela móvel de `$JanelaDias` (30) dias; uma linha no log por execução (`ok FIBRA=2 SOLMTZ=0 ...`); uma execução por vez (mutex); `-Teste` simula sem enviar (`--dry-run`).

**Instalação da v3 (uma vez, no servidor)**
1. rclone: `C:\Backup\rclone\rclone.exe` (baixado de rclone.org/downloads, Windows Intel/AMD 64 bit).
2. Projeto próprio no Google Cloud (console.cloud.google.com), logado com ccardozo29@gmail.com: criar projeto `SolNascente-rclone`; em *APIs e serviços > Biblioteca*, ativar **Google Drive API**; em *Google Auth Platform* (tela de consentimento OAuth): tipo **Externo**, nome do app, e-mails; em *Público-alvo*, **Publicar app** (status "Em produção": no modo "Teste" a autorização vence a cada 7 dias); em *Clientes*, criar **ID do cliente OAuth** do tipo **App para computador** e copiar o ID e a chave secreta.
3. Remoto do rclone (no PowerShell do servidor, com navegador):
   `C:\Backup\rclone\rclone.exe config --config C:\Backup\rclone\rclone.conf` → `n` (novo) → nome `gdrive` → tipo `drive` → `client_id` e `client_secret` do passo 2 → scope `1` (drive, acesso total: o `drive.file` não enxerga as pastas já existentes e criaria pastas duplicadas) → `service_account_file` vazio → configuração avançada `n` → auto config `y` (abre o navegador: entrar com ccardozo29@gmail.com; no aviso "O Google não verificou este app", *Avançado > Acessar*) → shared drive `n` → `y`.
   Proteger a pasta `C:\Backup\rclone` (o `rclone.conf` tem o token): só administradores e o usuário da tarefa.
4. Conferir o acesso: `C:\Backup\rclone\rclone.exe --config C:\Backup\rclone\rclone.conf lsd gdrive:SolNascente/NFe` deve listar FIBRA, SOLMTZ e SOLFILIAL.
5. Teste sem enviar: `powershell -NoProfile -ExecutionPolicy Bypass -File <pasta do script>\enviar_nfe_gdrive.ps1 -Teste`. Como as notas já estão no Drive, o esperado é `teste ok FIBRA=0 SOLMTZ=0 ...` (ou só as notas das últimas horas). Se listar notas antigas que já estão no Drive, **parar**: o envio criaria duplicadas (o Drive aceita dois arquivos com o mesmo nome).
6. Trocar o script (guardar o v2 como `enviar_nfe_gdrive_v2.ps1`) e, no Agendador de Tarefas: **Executar estando o usuário conectado ou não**; ação `powershell.exe` com argumentos `-NoProfile -ExecutionPolicy Bypass -File "<pasta>\enviar_nfe_gdrive.ps1"`; usuário com acesso a `C:\CAMPUS` e `C:\Backup\rclone`.
7. Depois da troca, nenhum outro processo pode gravar XML em `G:\Meu Drive\SolNascente\NFe` (duplicaria). O Google Drive para computador pode continuar instalado.

Códigos de saída: 0 ok · 1 falha do rclone (detalhe no log) · 2 rclone ou `rclone.conf` não encontrado · 3 nenhuma empresa no Campus. Log: `<pasta do script>\log\envio_AAAAMM.log`.

```powershell
<#
  enviar_nfe_gdrive.ps1  -  Sol Nascente Papeis  (v3 - rclone / API do Google Drive)
  Envia os XMLs de NF-e transmitidos pelo Campus direto para o Google Drive,
  pela API (rclone), sem depender do Google Drive para computador nem do G:.
  O Claude confere as notas a partir de la.

  Origem : C:\CAMPUS\FIREBIRD\<EMPRESA>\nfe\lotes\transmitidos\AAAAMM\*.xml
           (toda pasta de empresa do Campus que tiver nfe\lotes\transmitidos)
  Destino: Meu Drive\SolNascente\NFe\<EMPRESA>\AAAAMM\*.xml  (remoto "gdrive:")

  - So copia (sem regra de negocio; a conferencia fica na skill do Claude).
  - A cada execucao compara os ultimos $JanelaDias dias do Campus com o Drive e
    envia o que falta ou esta diferente (compara pelo MD5): se o servidor ficar
    parado alguns dias, a proxima execucao recupera tudo, e um arquivo que subiu
    pela metade e reenviado.
  - Nunca apaga nada, nem no Campus nem no Drive.
  - Teste sem enviar nada:  powershell -File enviar_nfe_gdrive.ps1 -Teste
#>
param([switch]$Teste)

# ======================= CONFIGURACAO =======================

# rclone e o arquivo de configuracao dele (com a autorizacao do Google)
$Rclone     = 'C:\Backup\rclone\rclone.exe'
$RcloneConf = 'C:\Backup\rclone\rclone.conf'

# Pasta de destino no Google Drive (remoto "gdrive" criado no rclone config)
$Destino    = 'gdrive:SolNascente/NFe'

# Raiz das empresas do Campus: cada subpasta com nfe\lotes\transmitidos e uma empresa
$CampusRaiz = 'C:\CAMPUS\FIREBIRD'

# Empresas a ignorar (nome da pasta do Campus). Ex.: $Ignorar = @('TESTE')
$Ignorar    = @()

# Quantos dias para tras conferir a cada execucao (recupera paradas de ate esse tempo)
$JanelaDias = 30

# ============================================================

$Base   = $PSScriptRoot
$LogDir = Join-Path $Base 'log'
New-Item -ItemType Directory -Force -Path $LogDir | Out-Null
$Log    = Join-Path $LogDir ('envio_{0:yyyyMM}.log' -f (Get-Date))

function Write-Log([string]$msg) {
    $linha = '{0:yyyy-MM-dd HH:mm:ss}  {1}' -f (Get-Date), $msg
    Add-Content -Path $Log -Value $linha -Encoding UTF8
    Write-Host $linha
}

# Uma execucao por vez (se a anterior ainda estiver rodando, esta sai sem fazer nada)
$mutex = New-Object System.Threading.Mutex($false, 'Global\SolNascente_enviar_nfe_gdrive')
if (-not $mutex.WaitOne(0)) {
    Write-Log 'aviso  execucao anterior ainda em andamento; esta foi ignorada'
    exit 0
}

try {
    if (-not (Test-Path $Rclone))     { Write-Log "ERRO  rclone nao encontrado: $Rclone"; exit 2 }
    if (-not (Test-Path $RcloneConf)) { Write-Log "ERRO  configuracao do rclone nao encontrada: $RcloneConf"; exit 2 }

    # Descobre as empresas: C:\CAMPUS\FIREBIRD\<EMPRESA>\nfe\lotes\transmitidos
    $Empresas = [ordered]@{}
    Get-ChildItem -Path $CampusRaiz -Directory -ErrorAction SilentlyContinue | ForEach-Object {
        $pasta = Join-Path $_.FullName 'nfe\lotes\transmitidos'
        if ((Test-Path $pasta) -and ($Ignorar -notcontains $_.Name)) {
            $Empresas[$_.Name] = $pasta
        }
    }
    if ($Empresas.Count -eq 0) {
        Write-Log "ERRO  Nenhuma pasta nfe\lotes\transmitidos encontrada em $CampusRaiz"
        exit 3
    }

    $falhou = $false
    $resumo = @()

    foreach ($emp in $Empresas.Keys) {
        $origem = $Empresas[$emp]
        $alvo   = "$Destino/$emp"

        # copy        = so envia; nunca apaga no destino
        # --checksum  = compara pelo MD5 (arquivo pela metade ou diferente e reenviado)
        # --max-age   = so arquivos dos ultimos $JanelaDias dias
        # --min-age 2m = ignora arquivo que o Campus ainda pode estar gravando
        $rcArgs = @('copy', $origem, $alvo,
                  '--config', $RcloneConf,
                  '--include', '*.xml',
                  '--max-age', "$($JanelaDias)d",
                  '--min-age', '2m',
                  '--checksum',
                  '--retries', '3', '--low-level-retries', '10',
                  '--log-level', 'INFO', '--stats', '0')
        if ($Teste) { $rcArgs += '--dry-run' }

        $saida  = & $Rclone @rcArgs 2>&1 | ForEach-Object { "$_" }
        $codigo = $LASTEXITCODE

        $enviados = @($saida | Where-Object { $_ -match ': (Copied|Skipped copy)' })
        foreach ($l in $enviados) {
            $arq = ($l -replace '^.*?(INFO|NOTICE)\s*:\s*', '')
            Write-Log ("{0}  {1}  {2}" -f ($(if ($Teste) { 'teste' } else { 'enviado' }), $emp, $arq))
        }
        foreach ($l in @($saida | Where-Object { ($_ -match 'ERROR|NOTICE') -and ($_ -notmatch 'Skipped copy') })) {
            Write-Log "      $emp  $l"
        }
        if ($codigo -ne 0) {
            Write-Log "ERRO  rclone $emp terminou com codigo $codigo"
            $falhou = $true
        }
        $resumo += ('{0}={1}' -f $emp, $enviados.Count)
    }

    # Uma linha por execucao, mesmo sem nota nova: mostra no log que o script rodou
    Write-Log ('{0}  {1}' -f ($(if ($falhou) { 'FALHA' } elseif ($Teste) { 'teste ok' } else { 'ok' }), ($resumo -join '  ')))

    if ($falhou) { exit 1 } else { exit 0 }
}
finally {
    $mutex.ReleaseMutex()
    $mutex.Dispose()
}
```

## conferir_nfe.py
```python
"""Conferência de NF-e da Sol Nascente Papéis × pedido do TeamDesk (somente leitura).

Requer teamdesk.py (skill teamdesk-sol-nascente) no mesmo diretório e TEAMDESK_TOKEN no ambiente.

    python3 conferir_nfe.py nota1.xml [nota2.xml ...] [--json saida.json] [--relatorios pasta/] [--emails emails.json]

    import conferir_nfe as cn
    r = cn.conferir('nota.xml')       # dict com nota, pedido, verificações e veredito
    print(cn.relatorio(r))            # texto em markdown
"""
import json, re, sys, unicodedata
import xml.etree.ElementTree as ET
from datetime import date, datetime, timedelta

import teamdesk as td

NS = {'n': 'http://www.portalfiscal.inf.br/nfe'}
TOL = 0.02   # tolerância de arredondamento em R$
# Financeiro (pago antecipado, faturas, duplicatas, total devido): diferenças pequenas, de centavos,
# são OK (regra do usuário, 17/12/2026).
TOL_FIN = 1.00

OK, ATENCAO, ERRO, INFO = 'OK', 'ATENÇÃO', 'ERRO', 'INFO'
ICONE = {OK: '✅', ATENCAO: '⚠️', ERRO: '❌', INFO: 'ℹ️'}

# Forma de pagamento da NF-e (tag tPag)
TPAG = {'01': 'Dinheiro', '02': 'Cheque', '03': 'Cartão de crédito', '04': 'Cartão de débito',
        '05': 'Crédito loja', '10': 'Vale alimentação', '11': 'Vale refeição', '12': 'Vale presente',
        '13': 'Vale combustível', '15': 'Boleto bancário', '16': 'Depósito bancário',
        '17': 'PIX', '18': 'Transferência / carteira digital', '19': 'Fidelidade / cashback',
        '20': 'PIX estático', '21': 'Crédito em loja', '22': 'Pagamento eletrônico não informado',
        '90': 'Sem pagamento', '99': 'Outros'}
TPAG_IMPROVAVEL = {'05', '10', '11', '12', '13', '19', '21'}   # não fazem sentido numa venda B2B
TPAG_ANTECIPADO = {'01', '16', '17', '18', '20'}

MODFRETE = {'0': 'CIF (por conta do emitente)', '1': 'FOB (por conta do destinatário)',
            '2': 'Por conta de terceiros', '3': 'Transporte próprio do remetente',
            '4': 'Transporte próprio do destinatário', '9': 'Sem frete'}

# Empresas emissoras: trecho do campo "Faturar por" do pedido → como reconhecer o emitente da NF
EMPRESAS = [
    ('FIBRA', lambda nome, mun: 'FIBRA' in nome),
    ('MATRIZ', lambda nome, mun: 'SOL NASCENTE' in nome and 'ITAJAI' in mun),
    ('FILIAL', lambda nome, mun: 'SOL NASCENTE' in nome and 'ITAJAI' not in mun),
]
# Banco emissor dos boletos (campo Emissor da Fatura) conforme a empresa do "Faturar por" do pedido:
# Fibra → BB - FIBRA; Sol Nascente (matriz ou filial) → BB - MATRIZ.
EMISSOR_FATURA = {'FIBRA': 'BB - FIBRA', 'MATRIZ': 'BB - MATRIZ', 'FILIAL': 'BB - MATRIZ'}

# Reforma tributária (LC 214/2025): alíquotas de IBS/CBS por ano de emissão, em %.
# 2026 é o ano de teste (CBS 0,9%, IBS estadual 0,1%, IBS municipal 0%). Anos futuros entram aqui quando
# as alíquotas forem fixadas; ano sem alíquota cadastrada só confere as contas, não a alíquota.
ALIQ_IBSCBS = {2026: dict(CBS=0.9, IBSUF=0.1, IBSMun=0.0)}
INICIO_IBSCBS = date(2026, 1, 1)

# Emitente do Simples Nacional (CRT 1: a Fibra). A Fibra FICA NO SIMPLES para o IBS/CBS (pagos no DAS, sem
# opção pelo regime regular; informado pelo usuário em 03/12/2026). Na NF-e o Simples usa o grupo próprio
# gTribSN (gIBSSN/gCBSSN, alíquota efetiva) da NT 2026.005, e não o gIBSCBS do regime normal (0,1% / 0,9%).
# Se um dia a Fibra optar pelo regime regular, troque para True: a nota passa a ser conferida como a da Sol Nascente.
SIMPLES_REGIME_REGULAR = False
INICIO_GRUPO_SN = date(2026, 12, 14)   # campos da NT 2026.005 em produção na NF-e
OBRIG_IBSCBS_SN = date(2027, 3, 1)     # obrigação do Simples na NF-e (Ato Conjunto RFB/CGIBS nº 4/2026, red. Ato nº 7)

UNIDADES = {'UN': 'UN', 'UND': 'UN', 'UNID': 'UN', 'UNIDADE': 'UN', 'FL': 'UN', 'FLS': 'UN', 'FOLHA': 'UN',
            'FOLHAS': 'UN', 'PC': 'UN', 'PCT': 'PCT',
            'MIL': 'MIL', 'MILH': 'MIL', 'MILHEIRO': 'MIL', 'KG': 'KG', 'RESMA': 'RESMA', 'RES': 'RESMA', 'RS': 'RESMA',
            'CX': 'CX', 'CX 40': 'CX', 'CX 60': 'CX', 'FARDO': 'FARDO', 'FD': 'FARDO', 'MT': 'M', 'M': 'M'}


# Quantas unidades (folhas) cabem em cada unidade: 1 RESMA = 400 folhas; 1 MILHEIRO = 1000.
UNIDADES_EM_FOLHAS = {'UN': 1, 'RESMA': 400, 'MIL': 1000}

# Nome usado no pedido (campo Transportadora) → nomes da transportadora na nota.
# "CIF NH" é a rota CIF até Novo Hamburgo, feita pela Souza & Clemes.
# "BATISTENSE" é o nome fantasia da Souza & Clemes.
TRANSPORTADORA_APELIDOS = {
    'CIF NH': ['SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA', 'SOUZA CLEMES', 'BATISTENSE'],
    'BATISTENSE': ['SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA', 'SOUZA CLEMES', 'BATISTENSE'],
    'SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA': ['SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA', 'SOUZA CLEMES', 'BATISTENSE'],
}
RETIRADA = ('O PROPRIO', 'CLIENTE RETIRA', 'RETIRA', 'RETIRADA')

# Faturas (boletos) da nota entram no TeamDesk no fim do dia da emissão (por volta das 18h)
# ou no próximo dia útil. Até as 18h do próximo dia útil, nota sem fatura é só "aguardando".
HORA_FATURAS = 18
FUSO_BRASILIA = -3

# ----------------------------------------------------------------- utilidades
def norm(s):
    s = unicodedata.normalize('NFKD', str(s or '')).encode('ascii', 'ignore').decode()
    return re.sub(r'\s+', ' ', re.sub(r'[^A-Z0-9 ]', ' ', s.upper())).strip()


def dig(s):
    return re.sub(r'\D', '', str(s or ''))


def num(s):
    try:
        return float(s)
    except (TypeError, ValueError):
        return None


def nfs_do_pedido(valor, nnf):
    """Notas gravadas no campo numérico "Nota Fiscal" do pedido.

    Pedido que gerou mais de uma nota leva os números juntos, separados por um 0
    (ex. 21085021086 = NF 21085 e NF 21086). Devolve (lista de números lidos, a nota confere?)."""
    v = num(valor)
    s = str(int(v)) if v is not None else dig(valor)
    n = str(int(dig(nnf) or 0))
    if not s:
        return [], False
    if s == n:
        return [n], True
    L = len(n)
    k, resto = divmod(len(s) + 1, L + 1)
    if L and k >= 2 and resto == 0 and all(s[i * (L + 1) + L] == '0' for i in range(k - 1)):
        partes = [s[i * (L + 1):i * (L + 1) + L] for i in range(k)]
        return partes, n in partes
    if s.startswith(n + '0') or s.endswith('0' + n) or ('0' + n + '0') in s:
        return [s], True
    return [s], False


def brl(v):
    if v is None:
        return '—'
    return 'R$ ' + f'{v:,.2f}'.replace(',', 'X').replace('.', ',').replace('X', '.')


def pct(v):
    return '—' if v is None else f'{v:g}'.replace('.', ',') + '%'


def dbr(d):
    return d.strftime('%d/%m/%Y') if d else '—'


def dt(s):
    if not s:
        return None
    try:
        return datetime.fromisoformat(str(s)[:10]).date()
    except ValueError:
        return None


def agora_brasilia():
    from datetime import timezone
    return datetime.now(timezone(timedelta(hours=FUSO_BRASILIA))).replace(tzinfo=None)


def proximo_dia_util(d):
    d += timedelta(days=1)
    while d.weekday() >= 5:      # sábado/domingo (feriados não são considerados)
        d += timedelta(days=1)
    return d


def prazo_faturas(emissao):
    """Momento (horário de Brasília) a partir do qual a falta de fatura vira divergência."""
    return datetime.combine(proximo_dia_util(emissao), datetime.min.time()).replace(hour=HORA_FATURAS)


def igual(a, b, tol=TOL):
    return a is not None and b is not None and abs(a - b) <= tol


def parecido(a, b):
    """Semelhança simples por palavras (0 a 1)."""
    pa, pb = set(norm(a).split()), set(norm(b).split())
    if not pa or not pb:
        return 0.0
    return len(pa & pb) / len(pa | pb)


# ----------------------------------------------------------------- leitura do XML
def _achar(base, nome):
    """Primeiro elemento com esse nome (sem namespace) em qualquer nível abaixo de base."""
    if base is None:
        return None
    for e in base.iter():
        if isinstance(e.tag, str) and e.tag.rsplit('}', 1)[-1] == nome:
            return e
    return None


def _texto(base, nome):
    e = _achar(base, nome)
    return e.text.strip() if e is not None and e.text else None


def pedidos_das_obs(texto, juntados=None):
    """Todos os pedidos citados: 'PEDIDO 23535 23558 23499 C/C' → ['23535', '23558', '23499'].

    Espaço digitado por engano no meio do número não é problema: 'PEDIDO 23541 23442 23551 2 3491' → o '2 3491'
    é lido como 23491 (pedaços menores que o tamanho dos outros números são juntados). Cada junção vai para
    a lista `juntados` como ('2 3491', '23491'), para aparecer como informação no relatório."""
    out = []
    for m in re.finditer(r'PEDIDOS?\s*N?[ºO°.]?\s*:?\s*((?:\d{1,6}\b(?:\s*(?:,|;|/|&|-|\bE\b)?\s*)?)+)', texto or '', re.I):
        grupos = re.findall(r'\d+', m[1])
        cheios = [len(x) for x in grupos if len(x) >= 4]
        if not cheios:
            continue
        tam = max(set(cheios), key=cheios.count)       # tamanho normal do número de pedido (hoje 5 dígitos)
        buf, pedacos = '', []
        for x in grupos:
            if len(x) >= tam:
                buf, pedacos = '', []                   # pedaço solto antes de um número inteiro: ignora
                if len(x) <= 6 and x not in out:
                    out.append(x)
                continue
            buf += x
            pedacos.append(x)
            if len(buf) >= tam:
                if len(buf) == tam and len(pedacos) > 1 and buf not in out:
                    out.append(buf)
                    if juntados is not None:
                        juntados.append((' '.join(pedacos), buf))
                elif len(buf) == tam and buf not in out:
                    out.append(buf)
                buf, pedacos = '', []
    return out


def ler_nfe(caminho):
    raiz = ET.parse(caminho).getroot()
    tag = raiz.tag.split('}')[-1]
    if tag in ('procEventoNFe', 'evento', 'retEnvEvento'):
        g = lambda p: (raiz.find(p, NS).text if raiz.find(p, NS) is not None else None)
        return dict(tipo='evento', chave=g('.//n:chNFe'), evento=g('.//n:descEvento') or g('.//n:tpEvento'),
                    justificativa=g('.//n:xJust') or g('.//n:xCorrecao'), cStat=g('.//n:retEvento//n:cStat'),
                    data=g('.//n:dhEvento'), arquivo=caminho)
    inf = raiz.find('.//n:infNFe', NS)
    if inf is None:
        return dict(tipo='desconhecido', arquivo=caminho, raiz=tag)

    def t(p, base=inf):
        e = base.find(p, NS)
        return e.text.strip() if e is not None and e.text else None

    def end(base):
        return dict(xLgr=t('n:xLgr', base), nro=t('n:nro', base), xCpl=t('n:xCpl', base),
                    xBairro=t('n:xBairro', base), xMun=t('n:xMun', base), UF=t('n:UF', base), CEP=t('n:CEP', base))

    emit, dest = inf.find('n:emit', NS), inf.find('n:dest', NS)
    itens = []
    for det in inf.findall('n:det', NS):
        p = det.find('n:prod', NS)
        imp = det.find('n:imposto', NS)

        def soma_imp(tag):
            return round(sum(num(e.text) or 0 for e in imp.iter('{%s}%s' % (NS['n'], tag))), 2) if imp is not None else 0.0

        ib = imp.find('n:IBSCBS', NS) if imp is not None else None
        ibscbs = None
        if ib is not None:
            ibscbs = dict(CST=t('n:CST', ib), cClassTrib=t('n:cClassTrib', ib),
                          vBC=num(t('n:gIBSCBS/n:vBC', ib)),
                          pIBSUF=num(t('n:gIBSCBS/n:gIBSUF/n:pIBSUF', ib)), vIBSUF=num(t('n:gIBSCBS/n:gIBSUF/n:vIBSUF', ib)),
                          pIBSMun=num(t('n:gIBSCBS/n:gIBSMun/n:pIBSMun', ib)), vIBSMun=num(t('n:gIBSCBS/n:gIBSMun/n:vIBSMun', ib)),
                          vIBS=num(t('n:gIBSCBS/n:vIBS', ib)),
                          pCBS=num(t('n:gIBSCBS/n:gCBS/n:pCBS', ib)), vCBS=num(t('n:gIBSCBS/n:gCBS/n:vCBS', ib)),
                          gIBSCBS=ib.find('n:gIBSCBS', NS) is not None)
        # grupo do Simples Nacional (NT 2026.005): gTribSN com gIBSSN/gCBSSN; procurado por nome, onde estiver
        sn = None
        gsn = _achar(det, 'gTribSN')
        if gsn is not None:
            sn = dict(pIBSSN=num(_texto(gsn, 'pIBSSN')), vIBSSN=num(_texto(gsn, 'vIBSSN')),
                      pCBSSN=num(_texto(gsn, 'pCBSSN')), vCBSSN=num(_texto(gsn, 'vCBSSN')))
        itens.append(dict(n=det.get('nItem'), cProd=t('n:cProd', p), xProd=t('n:xProd', p), NCM=t('n:NCM', p),
                          CFOP=t('n:CFOP', p), uCom=t('n:uCom', p), qCom=num(t('n:qCom', p)),
                          vUnCom=num(t('n:vUnCom', p)), vProd=num(t('n:vProd', p)),
                          vFrete=num(t('n:vFrete', p)) or 0.0, vDesc=num(t('n:vDesc', p)) or 0.0,
                          vSeg=num(t('n:vSeg', p)) or 0.0, vOutro=num(t('n:vOutro', p)) or 0.0,
                          # tributos que saem da base do IBS/CBS (ICMS, FCP, PIS, COFINS)
                          vDeduzBase=round(soma_imp('vICMS') + soma_imp('vFCP') + soma_imp('vICMSUFDest')
                                           + soma_imp('vFCPUFDest') + soma_imp('vPIS') + soma_imp('vCOFINS'), 2),
                          vII=soma_imp('vII'), ibscbs=ibscbs, sn=sn, cAtivSN=_texto(det, 'cAtivSN')))
    tot = inf.find('n:total/n:ICMSTot', NS)
    totais = {k: num(t('n:' + k, tot)) or 0.0 for k in
              ('vProd', 'vFrete', 'vSeg', 'vDesc', 'vOutro', 'vIPI', 'vST', 'vFCPST', 'vII', 'vIPIDevol', 'vNF')}
    ibt = inf.find('n:total/n:IBSCBSTot', NS)
    ibscbs_tot = None
    if ibt is not None:
        ibscbs_tot = dict(vBC=num(t('n:vBCIBSCBS', ibt)), vIBSUF=num(t('n:gIBS/n:gIBSUF/n:vIBSUF', ibt)),
                          vIBSMun=num(t('n:gIBS/n:gIBSMun/n:vIBSMun', ibt)), vIBS=num(t('n:gIBS/n:vIBS', ibt)),
                          vCBS=num(t('n:gCBS/n:vCBS', ibt)))
    sn_tot = None
    gsn_tot = _achar(ibt, 'gTribSN') if ibt is not None else None
    if gsn_tot is not None:
        sn_tot = dict(vIBSSN=num(_texto(gsn_tot, 'vIBSSN')), vCBSSN=num(_texto(gsn_tot, 'vCBSSN')))
    tr = inf.find('n:transp', NS)
    transp = dict(modFrete=t('n:modFrete', tr), CNPJ=t('n:transporta/n:CNPJ', tr),
                  xNome=t('n:transporta/n:xNome', tr), vol=[])
    for v in tr.findall('n:vol', NS):
        transp['vol'].append(dict(qVol=num(t('n:qVol', v)), esp=t('n:esp', v),
                                  pesoL=num(t('n:pesoL', v)), pesoB=num(t('n:pesoB', v))))
    cobr = inf.find('n:cobr', NS)
    fat, dups = None, []
    if cobr is not None:
        if cobr.find('n:fat', NS) is not None:
            fat = dict(nFat=t('n:fat/n:nFat', cobr), vOrig=num(t('n:fat/n:vOrig', cobr)),
                       vDesc=num(t('n:fat/n:vDesc', cobr)) or 0.0, vLiq=num(t('n:fat/n:vLiq', cobr)))
        for d in cobr.findall('n:dup', NS):
            dups.append(dict(nDup=t('n:nDup', d), dVenc=dt(t('n:dVenc', d)), vDup=num(t('n:vDup', d))))
    pags = []
    for p in inf.findall('n:pag/n:detPag', NS):
        pags.append(dict(tPag=t('n:tPag', p), vPag=num(t('n:vPag', p))))
    infcpl = t('n:infAdic/n:infCpl') or ''
    prot = raiz.find('.//n:protNFe/n:infProt', NS)
    juntados = []
    return dict(
        tipo='nfe', arquivo=caminho, chave=(inf.get('Id') or '')[3:],
        nNF=t('n:ide/n:nNF'), serie=t('n:ide/n:serie'), natOp=t('n:ide/n:natOp'),
        tpNF=t('n:ide/n:tpNF'), finNFe=t('n:ide/n:finNFe'), tpAmb=t('n:ide/n:tpAmb'), idDest=t('n:ide/n:idDest'),
        dhEmi=t('n:ide/n:dhEmi'), emissao=dt(t('n:ide/n:dhEmi')),
        emit=dict(CNPJ=t('n:CNPJ', emit), xNome=t('n:xNome', emit), IE=t('n:IE', emit), CRT=t('n:CRT', emit),
                  **end(emit.find('n:enderEmit', NS))),
        dest=dict(CNPJ=t('n:CNPJ', dest) or t('n:CPF', dest), xNome=t('n:xNome', dest), IE=t('n:IE', dest),
                  indIEDest=t('n:indIEDest', dest), email=t('n:email', dest), **end(dest.find('n:enderDest', NS))),
        tpRegimeIBSCBS=_texto(inf, 'tpRegimeIBSCBS'),
        itens=itens, totais=totais, ibscbs_tot=ibscbs_tot, sn_tot=sn_tot, transp=transp, fat=fat, dups=dups, pags=pags, infCpl=infcpl,
        pedidos=pedidos_das_obs(infcpl, juntados), pedidos_juntados=juntados,
        oc=(re.search(r'\bOC\s*:?\s*([\w\-/]+)', infcpl, re.I) or [None, None])[1],
        cotacao_frete=(re.search(r'COTA[CÇ][AÃ]O DE FRETE\s*:?\s*(\d+)', infcpl, re.I) or [None, None])[1],
        cStat=t('n:cStat', prot) if prot is not None else None,
        xMotivo=t('n:xMotivo', prot) if prot is not None else None,
        nProt=t('n:nProt', prot) if prot is not None else None,
    )


# ----------------------------------------------------------------- TeamDesk
def buscar_pedido(numero):
    """Pedidos cuja chave termina no número (ex. '23367' → 'I202611-23367')."""
    n = dig(numero)
    linhas = td.consultar('Pedido', ['Pedido #'], filtro=f'Right([Pedido #],{len(n)})="{n}"')
    return [l['Pedido #'] for l in linhas if dig(l['Pedido #'].split('-')[-1]) == n]


COLS_PEDIDO = ['Pedido #', 'Empresa', 'Cliente', 'CNPJ', 'CNPJ Padrão', 'I.E.', 'IE Padrão', 'Endereço',
               'Endereço Padrão', 'Cidade Cliente', 'UF Cliente', 'CEP Cliente', 'Faturar por', 'Faturar por padrão',
               'Situação', 'Etapa', 'Nota Fiscal', 'Faturado em', 'Transportadora', 'Transportadora Padrão', 'Tipo de Frete',
               'Tipo de Frete Padrão', 'Cobrar Frete', 'Coleta por',
               'R$ Frete', 'R$ Frete Cobrado', 'Taxas extras', 'Volumes', 'Etiquetas', 'Peso Sugerido', 'Condições',
               'Pagamento', 'Valor pago', 'Confirmado', 'Pagto confirmado em', 'Total Pedido', 'Total Itens',
               'Total Devido', 'OC', 'Cotação Frete', 'Produzido', 'Pedido Pai', 'Saldo']
COLS_ITEM = ['Id', 'Nome', 'Produto', 'Formato', 'Substrato', 'Qtd', 'Unid', 'Valor', 'Sub Total', 'NCM', 'Peso',
             'Peso sugerido', 'Obs']
COLS_FATURA = ['Id', 'Fatura #', 'Vencimento', 'Valor', 'Emissor', 'Pago em', 'Situação', 'Cobrança', 'Vcto Original']


def _consultar_tolerante(tabela, colunas, **kw):
    """Consulta; se alguma coluna não existir, tenta de novo sem ela."""
    cols = list(colunas)
    while True:
        try:
            return td.consultar(tabela, cols, **kw)
        except td.ErroTeamDesk as e:
            ruim = next((c for c in cols if f"'{c}'" in str(e) or f'"{c}"' in str(e) or f'[{c}]' in str(e)), None)
            if not ruim:
                raise
            cols.remove(ruim)


def dados_pedido(chave):
    q = chave.replace('"', '""')
    ped = _consultar_tolerante('Pedido', COLS_PEDIDO, filtro=f'[Pedido #]="{q}"')
    itens = _consultar_tolerante('Item', COLS_ITEM, filtro=f'[Pedido]="{q}"')
    fats = _consultar_tolerante('Fatura', COLS_FATURA, filtro=f'[Pedido]="{q}"')
    return dict(chave=chave, pedido=ped[0] if ped else None, itens=itens, faturas=fats)


SOMAR = ('Total Pedido', 'Total Itens', 'Total Devido', 'R$ Frete', 'R$ Frete Cobrado', 'Taxas extras',
         'Valor pago', 'Peso Sugerido')


def juntar_pedidos(dps):
    """Une vários pedidos faturados na mesma nota: soma valores, junta itens e faturas."""
    if len(dps) == 1:
        dp = dict(dps[0])
        dp['pedidos'] = [dps[0]]
        return dp
    base = dict(dps[0]['pedido'])
    for k in SOMAR:
        vals = [num(d['pedido'].get(k)) for d in dps]
        if any(v is not None for v in vals):
            base[k] = round(sum(v or 0 for v in vals), 2)
    vols = [re.match(r'\s*(\d+)', str(d['pedido'].get('Volumes') or '')) for d in dps]
    base['Volumes'] = f"{sum(int(v[1]) for v in vols)} (soma)" if all(vols) else None
    base['Etiquetas'] = None                      # etiquetas são por pedido: usa a soma do peso sugerido
    base['Confirmado'] = all(d['pedido'].get('Confirmado') or not num(d['pedido'].get('Valor pago'))
                             for d in dps) or None
    for k in ('Condições', 'Pagamento', 'Tipo de Frete', 'Transportadora', 'Cobrar Frete', 'Faturar por', 'OC'):
        vals = {str(d['pedido'].get(k) or '').strip() for d in dps} - {''}
        if len(vals) > 1 and k == 'OC':
            base[k] = None                            # várias OCs: a da nota não é comparada
    return dict(chave=', '.join(d['chave'] for d in dps), pedido=base,
                itens=[i for d in dps for i in d['itens']], faturas=[f for d in dps for f in d['faturas']],
                pedidos=dps)


# ----------------------------------------------------------------- verificações
class Conferencia:
    def __init__(self):
        self.linhas = []

    def add(self, grupo, item, status, nf='', teamdesk='', detalhe=''):
        self.linhas.append(dict(grupo=grupo, item=item, status=status, nf=nf, teamdesk=teamdesk, detalhe=detalhe))


def conferir_nota_isolada(n, c):
    """Coerência interna do XML (não depende do TeamDesk)."""
    g = 'Nota'
    c.add(g, 'Autorização SEFAZ', OK if n['cStat'] == '100' else ERRO,
          f"{n['cStat']} – {n['xMotivo']}" if n['cStat'] else 'sem protocolo',
          detalhe='' if n['cStat'] == '100' else 'Nota sem autorização de uso: não deve circular.')
    if n['tpAmb'] != '1':
        c.add(g, 'Ambiente', ERRO, 'homologação', detalhe='Nota emitida em ambiente de teste.')
    if n['finNFe'] != '1':
        c.add(g, 'Finalidade', INFO, {'2': 'complementar', '3': 'ajuste', '4': 'devolução'}.get(n['finNFe'], n['finNFe']))

    tot, itens = n['totais'], n['itens']
    for it in itens:
        conta = round((it['qCom'] or 0) * (it['vUnCom'] or 0), 2)
        if not igual(conta, it['vProd']):
            c.add(g, f"Item {it['n']}: qtd × preço", ERRO, f"{it['qCom']} × {it['vUnCom']} = {brl(conta)}",
                  detalhe=f"Valor do item na nota: {brl(it['vProd'])}")
        if not it['NCM'] or len(dig(it['NCM'])) != 8:
            c.add(g, f"Item {it['n']}: NCM", ERRO, it['NCM'] or 'vazio')
    soma_itens = round(sum(i['vProd'] or 0 for i in itens), 2)
    soma_frete = round(sum(i['vFrete'] for i in itens), 2)
    c.add(g, 'Soma dos itens', OK if igual(soma_itens, tot['vProd']) else ERRO, brl(soma_itens),
          detalhe='' if igual(soma_itens, tot['vProd']) else f"Total de produtos declarado: {brl(tot['vProd'])}")
    if not igual(soma_frete, tot['vFrete']):
        c.add(g, 'Frete rateado nos itens', ERRO, brl(soma_frete), detalhe=f"Frete total: {brl(tot['vFrete'])}")
    calc = round(tot['vProd'] - tot['vDesc'] + tot['vFrete'] + tot['vSeg'] + tot['vOutro'] + tot['vIPI']
                 + tot['vST'] + tot['vFCPST'] + tot['vII'] + tot['vIPIDevol'], 2)
    c.add(g, 'Total da nota', OK if igual(calc, tot['vNF']) else ERRO, brl(tot['vNF']),
          detalhe='' if igual(calc, tot['vNF']) else f'Soma das parcelas do total dá {brl(calc)}')

    # CFOP × destino
    esperado = {'1': '5', '2': '6', '3': '7'}.get(n['idDest'])
    errados = [i['CFOP'] for i in itens if esperado and not str(i['CFOP']).startswith(esperado)]
    if errados:
        c.add(g, 'CFOP × destino', ERRO, ', '.join(errados),
              detalhe=f"Operação {'interna' if esperado == '5' else 'interestadual' if esperado == '6' else 'exterior'}: CFOP deveria começar com {esperado}.")
    if n['emit']['UF'] and n['dest']['UF']:
        inter = n['emit']['UF'] != n['dest']['UF']
        if inter != (n['idDest'] == '2') and n['idDest'] != '3':
            c.add(g, 'Indicador de destino', ERRO, f"idDest {n['idDest']}",
                  detalhe=f"Emitente {n['emit']['UF']} → destinatário {n['dest']['UF']}.")

    # Cobrança e pagamento
    vnf = tot['vNF']
    if n['dups']:
        sd = round(sum(d['vDup'] or 0 for d in n['dups']), 2)
        c.add(g, 'Duplicatas × total', OK if igual(sd, vnf) else ERRO,
              ' + '.join(brl(d['vDup']) for d in n['dups']) + f' = {brl(sd)}',
              detalhe='' if igual(sd, vnf) else f'Total da nota: {brl(vnf)}')
        antes = [d for d in n['dups'] if d['dVenc'] and n['emissao'] and d['dVenc'] < n['emissao']]
        if antes:
            c.add(g, 'Vencimentos', ERRO, ', '.join(dbr(d['dVenc']) for d in antes), detalhe='Vencimento antes da emissão.')
        if n['fat'] and not igual(n['fat']['vLiq'], vnf):
            c.add(g, 'Fatura (cobr/fat)', ERRO, brl(n['fat']['vLiq']), detalhe=f'Total da nota: {brl(vnf)}')
    sp = round(sum(p['vPag'] or 0 for p in n['pags']), 2)
    formas = ', '.join(f"{p['tPag']} {TPAG.get(p['tPag'], '?')}" for p in n['pags'])
    if n['pags'] and not igual(sp, vnf) and not any(p['tPag'] == '90' for p in n['pags']):
        c.add(g, 'Pagamento × total', ERRO, f'{formas}: {brl(sp)}', detalhe=f'Total da nota: {brl(vnf)}')
    for p in n['pags']:
        if p['tPag'] in TPAG_IMPROVAVEL:
            c.add(g, 'Forma de pagamento', ERRO, f"{p['tPag']} – {TPAG[p['tPag']]}",
                  detalhe='Forma de pagamento improvável numa venda da empresa: provável erro de digitação '
                          '(boleto é 15, PIX é 17).')
        if p['tPag'] == '90' and n['natOp'] and 'VENDA' in n['natOp'].upper():
            c.add(g, 'Forma de pagamento', ERRO, '90 – Sem pagamento', detalhe='Nota de venda sem pagamento.')
    # Transporte
    vols = n['transp']['vol']
    if n['transp']['modFrete'] in ('0', '1', '2') and not n['transp']['xNome']:
        c.add(g, 'Transportadora', ATENCAO, 'não informada', detalhe='Frete contratado sem transportadora na nota.')
    for v in vols:
        if v['pesoL'] and v['pesoB'] and v['pesoB'] + 1e-6 < v['pesoL']:
            c.add(g, 'Peso', ERRO, f"líquido {v['pesoL']} kg > bruto {v['pesoB']} kg")
    if not vols or not any((v['pesoB'] or 0) > 0 for v in vols):
        c.add(g, 'Peso / volumes', ATENCAO, 'não informado')
    if not n['pedidos']:
        c.add(g, 'Pedido nas observações', ERRO, 'não encontrado',
              detalhe='Sem "PEDIDO nnnnn" nas informações complementares: não dá para ligar ao TeamDesk.')


def conferir_ibscbs(n, c):
    """IBS/CBS da reforma tributária (NT 2025.002): grupo presente, CST × cClassTrib, alíquota do ano,
    contas por item, totais e base de cálculo (inclui o frete cobrado na nota)."""
    g = 'IBS/CBS'
    if not n['emissao'] or n['emissao'] < INICIO_IBSCBS:
        return
    if n['emit']['CRT'] == '1' and not SIMPLES_REGIME_REGULAR:
        return conferir_ibscbs_simples(n, c)
    itens, tot = n['itens'], n['ibscbs_tot']
    sem = [i['n'] for i in itens if not i['ibscbs']]
    if sem:
        c.add(g, 'Grupo IBS/CBS nos itens', ATENCAO, 'ausente no item ' + ', '.join(sem),
              detalhe='Desde 2026 a nota deve destacar IBS e CBS em cada item (NT 2025.002). Conferir a configuração do Campus.')
    if tot is None:
        c.add(g, 'Totais IBS/CBS', ATENCAO, 'grupo IBSCBSTot ausente')
    com = [i for i in itens if i['ibscbs']]
    if not com:
        return
    aliq = ALIQ_IBSCBS.get(n['emissao'].year)
    problemas = 0
    for i in com:
        x = i['ibscbs']
        rot = f"Item {i['n']}"
        if not x['cClassTrib'] or not x['CST'] or not x['cClassTrib'].startswith(x['CST']):
            c.add(g, f'{rot}: CST × cClassTrib', ERRO, f"CST {x['CST']} / cClassTrib {x['cClassTrib']}",
                  detalhe='Os 3 primeiros dígitos do cClassTrib devem ser o CST.')
            problemas += 1
        if x['CST'] != '000':
            c.add(g, f'{rot}: enquadramento', INFO, f"CST {x['CST']} / cClassTrib {x['cClassTrib']}",
                  detalhe='Não é tributação integral (000): conferir se o benefício se aplica a este produto.')
        elif aliq:
            difs = [f"{nome} {x[k]}% (esperado {aliq[a]}%)" for nome, k, a in
                    (('CBS', 'pCBS', 'CBS'), ('IBS UF', 'pIBSUF', 'IBSUF'), ('IBS mun.', 'pIBSMun', 'IBSMun'))
                    if x[k] is None or abs(x[k] - aliq[a]) > 0.00005]
            if difs:
                c.add(g, f'{rot}: alíquotas', ERRO, '; '.join(difs),
                      detalhe=f"Alíquotas de {n['emissao'].year} para tributação integral.")
                problemas += 1
        # contas: valor = base × alíquota
        for nome, pk, vk in (('CBS', 'pCBS', 'vCBS'), ('IBS UF', 'pIBSUF', 'vIBSUF'), ('IBS mun.', 'pIBSMun', 'vIBSMun')):
            if x['vBC'] is not None and x[pk] is not None:
                conta = round(x['vBC'] * x[pk] / 100, 2)
                if not igual(conta, x[vk] or 0, 0.01):
                    c.add(g, f'{rot}: valor {nome}', ERRO, brl(x[vk]),
                          detalhe=f"{brl(x['vBC'])} × {x[pk]}% = {brl(conta)}")
                    problemas += 1
        if not igual(round((x['vIBSUF'] or 0) + (x['vIBSMun'] or 0), 2), x['vIBS'] or 0, 0.01):
            c.add(g, f'{rot}: IBS = UF + município', ERRO, brl(x['vIBS']),
                  detalhe=f"{brl(x['vIBSUF'])} + {brl(x['vIBSMun'])}")
            problemas += 1
        # base de cálculo: valor da operação, com frete/seguro/outras despesas, sem desconto e sem ICMS/PIS/COFINS
        base = round(i['vProd'] + i['vFrete'] + i['vSeg'] + i['vOutro'] + i['vII'] - i['vDesc'] - i['vDeduzBase'], 2)
        if x['vBC'] is not None and not igual(x['vBC'], base, 0.01):
            if i['vFrete'] and igual(x['vBC'], round(base - i['vFrete'], 2), 0.01):
                c.add(g, f'{rot}: base de cálculo', ATENCAO, f"{brl(x['vBC'])} (sem o frete)",
                      teamdesk='', detalhe=f"O frete cobrado na nota ({brl(i['vFrete'])}) faz parte do valor da operação "
                      f"(LC 214/2025, art. 12) e deveria entrar na base: esperado {brl(base)}. Ajustar no Campus "
                      'e confirmar com a contabilidade.')
            else:
                c.add(g, f'{rot}: base de cálculo', ATENCAO, brl(x['vBC']),
                      detalhe=f"Esperado {brl(base)} (produtos + frete + seguro + outras − desconto − ICMS/PIS/COFINS).")
            problemas += 1
    # totais
    if tot is not None:
        for nome, k in (('base', 'vBC'), ('IBS UF', 'vIBSUF'), ('IBS mun.', 'vIBSMun'), ('IBS', 'vIBS'), ('CBS', 'vCBS')):
            soma = round(sum(i['ibscbs'][k] or 0 for i in com), 2)
            if not igual(soma, tot[k] or 0, 0.01):
                c.add(g, f'Total {nome}', ERRO, brl(tot[k]), detalhe=f'Soma dos itens: {brl(soma)}')
                problemas += 1
    if not problemas and not sem:
        x = com[0]['ibscbs']
        vibs = tot['vIBS'] if tot else sum(i['ibscbs']['vIBS'] or 0 for i in com)
        vcbs = tot['vCBS'] if tot else sum(i['ibscbs']['vCBS'] or 0 for i in com)
        c.add(g, 'IBS/CBS', OK, f"CST {x['CST']} · IBS {brl(vibs)} ({pct(x['pIBSUF'])} UF) · CBS {brl(vcbs)} ({pct(x['pCBS'])})",
              detalhe='' if aliq else f"Alíquotas de {n['emissao'].year} não cadastradas na skill: conferidas só as contas.")


def conferir_ibscbs_simples(n, c):
    """Emitente do Simples (Fibra) que fica no Simples: IBS/CBS no DAS, grupo gTribSN da NT 2026.005.
    Até 13/12/2026 o grupo do Simples não existe em produção; obrigação na NF-e a partir de 01/03/2027."""
    g = 'IBS/CBS (Simples)'
    em, itens = n['emissao'], n['itens']
    obrig = em >= OBRIG_IBSCBS_SN
    regra = ('A Fibra fica no Simples Nacional: IBS e CBS são pagos no DAS, sem regime regular. Na NF-e o Simples '
             'usa o grupo próprio (gTribSN, NT 2026.005, em produção desde 14/12/2026), com a alíquota efetiva do DAS, '
             'e não o IBS 0,1% / CBS 0,9% do regime normal. Obrigatório na NF-e a partir de 01/03/2027.')
    normal = [i['n'] for i in itens if i['ibscbs'] and i['ibscbs'].get('gIBSCBS')]
    com_sn = [i for i in itens if i['sn']]
    if n['tpRegimeIBSCBS'] == '1':
        c.add(g, 'Regime do IBS/CBS', ERRO if em >= INICIO_GRUPO_SN else ATENCAO, 'regime regular (tpRegimeIBSCBS = 1)',
              detalhe=regra + ' A nota declara opção pelo regime regular: ajustar a configuração do Campus.')
    if normal:
        if em < INICIO_GRUPO_SN:
            st, acao = INFO, 'O grupo do Simples ainda não está em produção: sem problema por enquanto, mas o Campus precisa ser ajustado até 14/12/2026.'
        elif not obrig:
            st, acao = ATENCAO, 'Ajustar a configuração do Campus para o grupo do Simples (obrigatório a partir de 01/03/2027).'
        else:
            st, acao = ERRO, 'Ajustar a configuração do Campus para o grupo do Simples.'
        c.add(g, 'Grupo usado', st, f"regime normal (gIBSCBS) no item {', '.join(normal)}", detalhe=regra + ' ' + acao)
    sem = [i['n'] for i in itens if not i['sn'] and not (i['ibscbs'] and i['ibscbs'].get('gIBSCBS'))]
    if not com_sn:
        if not normal:
            c.add(g, 'IBS/CBS', ATENCAO if obrig else INFO, 'não destacados',
                  detalhe=regra + ('' if obrig else ' Ainda não obrigatório nesta data.'))
        return
    problemas = 0
    if sem and obrig:
        c.add(g, 'Grupo do Simples nos itens', ATENCAO, 'ausente no item ' + ', '.join(sem), detalhe=regra)
        problemas += 1
    sem_ativ = [i['n'] for i in com_sn if not i['cAtivSN']]
    if sem_ativ:
        c.add(g, 'Atividade do Simples (cAtivSN)', ATENCAO, 'ausente no item ' + ', '.join(sem_ativ),
              detalhe='A NT 2026.005 pede a atividade do Simples em cada item com o grupo gTribSN.')
        problemas += 1
    # contas: valor = valor do item × alíquota efetiva (base = produto + frete + seguro + outras − desconto)
    for i in com_sn:
        x = i['sn']
        base = round(i['vProd'] + i['vFrete'] + i['vSeg'] + i['vOutro'] - i['vDesc'], 2)
        for nome, pk, vk in (('IBS', 'pIBSSN', 'vIBSSN'), ('CBS', 'pCBSSN', 'vCBSSN')):
            if x[pk] is not None and x[vk] is not None:
                conta = round(base * x[pk] / 100, 2)
                if not igual(conta, x[vk], 0.02):
                    c.add(g, f"Item {i['n']}: valor {nome}", ATENCAO, brl(x[vk]),
                          detalhe=f"{brl(base)} × {pct(x[pk])} = {brl(conta)}. Conferir a base usada pelo Campus com a contabilidade.")
                    problemas += 1
    st = n['sn_tot']
    if st is None:
        c.add(g, 'Total do Simples (gTribSN em IBSCBSTot)', ATENCAO, 'ausente',
              detalhe='Item com gTribSN e nota sem o total do Simples é rejeitado pela SEFAZ (rejeição 1275).')
        problemas += 1
    else:
        for nome, k in (('IBS', 'vIBSSN'), ('CBS', 'vCBSSN')):
            soma = round(sum(i['sn'][k] or 0 for i in com_sn), 2)
            if not igual(soma, st[k] or 0, 0.01):
                c.add(g, f'Total {nome} do Simples', ERRO, brl(st[k]), detalhe=f'Soma dos itens: {brl(soma)}')
                problemas += 1
    if not problemas and not normal:
        x = com_sn[0]['sn']
        vibs = sum(i['sn']['vIBSSN'] or 0 for i in com_sn)
        vcbs = sum(i['sn']['vCBSSN'] or 0 for i in com_sn)
        c.add(g, 'IBS/CBS do Simples', OK, f"IBS {brl(vibs)} ({pct(x['pIBSSN'])}) · CBS {brl(vcbs)} ({pct(x['pCBSSN'])})",
              detalhe='Alíquota efetiva do DAS: a skill confere as contas e os totais, não a alíquota.')


def _empresa_emitente(n):
    nome, mun = norm(n['emit']['xNome']), norm(n['emit']['xMun'])
    return next((k for k, f in EMPRESAS if f(nome, mun)), None)


def _empresa_pedido(texto):
    t = norm(texto)
    if 'FIBRA' in t:
        return 'FIBRA'
    if 'FILIAL' in t or ' NH' in f' {t}':
        return 'FILIAL'
    if 'MATRIZ' in t or 'ITJ' in t:
        return 'MATRIZ'
    return None


# ----------------------------------------------------------------- nomes de produto
# Os nomes do produto na OC, no pedido e na nota são diferentes, mas parecidos. Regras do usuário (04/12/2026):
# - Ano: nota com o nome genérico (sem ano) e pedido com ano ("MAEVE" × "MAEVE 2025") está certo. Se a nota
#   traz o ano, o pedido precisa trazer o mesmo ano.
# - Gramatura: pode aparecer só num dos lados ("20GRM"); só é problema se aparece nos dois e é diferente.
# - Formato (ex. 14X80): quando aparece nos dois lados, precisa ser o mesmo.
RE_ANO = re.compile(r'\b(20[1-4]\d)\b')
RE_GRAM = re.compile(r'\b(\d{1,3}(?:[.,]\d+)?)\s*(?:G|GR|GRS|GRM|GRAMAS?|GM|G/M2|G/M²|GSM)\b', re.I)
RE_FORMATO = re.compile(r'(\d+(?:[.,]\d+)?)\s*X\s*(\d+(?:[.,]\d+)?)', re.I)
PALAVRAS_NEUTRAS = {'CM', 'MM', 'M', 'G', 'GR', 'GRM', 'GRS', 'GM', 'GRAMAS', 'GRAMA', 'GSM', 'M2', 'DE', 'DA', 'DO', 'COM', 'X'}


def _anos(s):
    return set(RE_ANO.findall(str(s or '')))


def _gramaturas(s):
    return {float(g.replace(',', '.')) for g in RE_GRAM.findall(str(s or '').upper())}


def _formatos(s):
    return {tuple(sorted(float(x.replace(',', '.')) for x in f)) for f in RE_FORMATO.findall(str(s or ''))}


def _nucleo(s):
    """Nome sem ano, gramatura, formato e unidades: o que sobra para comparar."""
    t = str(s or '').upper()
    t = RE_FORMATO.sub(' ', RE_GRAM.sub(' ', RE_ANO.sub(' ', t)))
    return ' '.join(w for w in norm(t).split() if w not in PALAVRAS_NEUTRAS and not w.isdigit())


def comparar_nomes(nome_nf, nome_td):
    """(status, detalhe) da descrição da nota × nome do item do pedido (nome + formato)."""
    anos_nf, anos_td = _anos(nome_nf), _anos(nome_td)
    if anos_nf and anos_nf != anos_td:
        return ERRO, (f"Ano do produto na nota ({', '.join(sorted(anos_nf))}) "
                      + (f"diferente do pedido ({', '.join(sorted(anos_td))})." if anos_td else 'e não no pedido.'))
    g_nf, g_td = _gramaturas(nome_nf), _gramaturas(nome_td)
    if g_nf and g_td and not (g_nf & g_td):
        return ERRO, f"Gramatura diferente: nota {', '.join(f'{g:g}' for g in sorted(g_nf))} g × pedido {', '.join(f'{g:g}' for g in sorted(g_td))} g."
    f_nf, f_td = _formatos(nome_nf), _formatos(nome_td)
    if f_nf and f_td and not (f_nf & f_td):
        fmt = lambda fs: ', '.join('X'.join(f'{x:g}' for x in f) for f in sorted(fs))
        return ERRO, f'Formato diferente: nota {fmt(f_nf)} × pedido {fmt(f_td)}.'
    if parecido(_nucleo(nome_nf), _nucleo(nome_td)) < 0.3:
        return ATENCAO, 'Descrições pouco parecidas: confirmar que é o mesmo produto.'
    return OK, ''


def _nome_item(t):
    return f"{t.get('Nome') or ''} {t.get('Formato') or ''}".strip()


def _casar_itens(itens_nf, itens_td):
    """Pares (item NF, item pedido) por semelhança de nome e formato; sobras de cada lado."""
    if len(itens_nf) == 1 and len(itens_td) == 1:
        return [(itens_nf[0], itens_td[0])], [], []
    livres, pares = list(itens_td), []

    def nota(i, t):
        f_nf, f_td = _formatos(i['xProd']), _formatos(_nome_item(t))
        mesmo_fmt = 1.0 if f_nf and f_td and f_nf & f_td else (-1.0 if f_nf and f_td else 0)
        return (parecido(_nucleo(i['xProd']), _nucleo(_nome_item(t))) + mesmo_fmt
                + (0.5 if igual(i['qCom'], num(t.get('Qtd')), 0.0001) else 0))

    for i in itens_nf:
        melhor = max(livres, key=lambda t: nota(i, t), default=None)
        if melhor is not None and (parecido(i['xProd'], _nome_item(melhor)) >= 0.3 or nota(i, melhor) >= 1.0):
            pares.append((i, melhor))
            livres.remove(melhor)
    usados = {id(p[0]) for p in pares}
    return pares, [i for i in itens_nf if id(i) not in usados], livres


def _dias_condicao(texto):
    """'50% A VISTA 50% 28DD' → [0, 28]; '28/35/42 DDL' → [28, 35, 42]. None se não entender."""
    t = norm(re.sub(r'\d+(?:[.,]\d+)?\s*%', ' ', str(texto or '')))
    if not t:
        return None
    dias = []
    for tok in re.findall(r'A VISTA|ANTECIPADO|\d+(?: \d+)*(?= ?D)', t):
        if tok in ('A VISTA', 'ANTECIPADO'):
            dias.append(0)
        else:
            dias += [int(x) for x in tok.split()]
    if not dias:   # só números: '28/49/56/72'
        nums = [int(x) for x in re.findall(r'\d+', t)]
        dias = nums if nums and all(x <= 365 for x in nums) else []
    return dias or None


def conferir_pedido(n, dp, c):
    p, itens, fats = dp['pedido'], dp['itens'], dp['faturas']
    vnf = n['totais']['vNF']

    # ---- identificação do(s) pedido(s): cada pedido da nota é conferido aqui
    g = 'Pedido'
    varios = len(dp.get('pedidos') or []) > 1
    # "Nota Fiscal" / "Faturado em" vazios: ainda não digitados no TeamDesk. Até o mesmo prazo das faturas
    # (18h do próximo dia útil) é só "aguardando NF" e a rotina reconfere a nota a cada agendamento.
    prazo_nf = prazo_faturas(n['emissao']) if n['emissao'] else None
    no_prazo = prazo_nf is not None and agora_brasilia() < prazo_nf
    dp['aguardando_nf'] = None
    for d in dp.get('pedidos') or [dp]:
        pp = d['pedido']
        suf = f" ({d['chave']})" if varios else ''
        sit = pp.get('Situação')
        c.add(g, f'Situação{suf}', OK if sit == 'NORMAL' else ERRO, teamdesk=sit or '—',
              detalhe='' if sit == 'NORMAL' else 'Nota emitida para pedido que não está NORMAL.')
        pai = pp.get('Pedido Pai')
        if pai or 'SALDO' in norm(pp.get('OC')):
            c.add(g, f'Pedido de saldo{suf}', INFO, '', f'pedido principal {pai}' if pai else 'OC marcada como SALDO',
                  'Saldo: o pedido principal foi reduzido (faltou material) e este completa o restante da OC; '
                  'é entregue depois do principal.')
        nfp = pp.get('Nota Fiscal')
        if nfp in (None, ''):
            if no_prazo:
                dp['aguardando_nf'] = prazo_nf
                c.add(g, f'Nº da NF no pedido{suf}', INFO, n['nNF'], 'ainda não digitado',
                      f'Reconferido no próximo agendamento (vira atenção depois de {prazo_nf:%d/%m/%Y %H:%M}).')
            else:
                c.add(g, f'Nº da NF no pedido{suf}', ATENCAO, n['nNF'], 'vazio', 'Campo "Nota Fiscal" do pedido não preenchido.')
        else:
            lidas, confere = nfs_do_pedido(nfp, n['nNF'])
            if confere and len(lidas) > 1:
                c.add(g, f'Nº da NF no pedido{suf}', OK, n['nNF'], ' e '.join(lidas),
                      'Pedido com mais de uma nota: números gravados juntos, separados por 0 '
                      f'({str(int(num(nfp) or 0))}).')
            else:
                c.add(g, f'Nº da NF no pedido{suf}', OK if confere else ERRO, n['nNF'],
                      ' e '.join(lidas) or str(int(num(nfp) or 0)),
                      '' if confere else 'O pedido aponta para outra nota.')
        fe = dt(pp.get('Faturado em'))
        if not fe:
            if no_prazo:
                dp['aguardando_nf'] = prazo_nf
                c.add(g, f'Faturado em{suf}', INFO, dbr(n['emissao']), 'ainda não digitado')
            else:
                c.add(g, f'Faturado em{suf}', ATENCAO, dbr(n['emissao']), 'vazio')
        elif fe != n['emissao']:
            c.add(g, f'Faturado em{suf}', ATENCAO, dbr(n['emissao']), dbr(fe), 'Data de faturamento diferente da emissão.')
    if varios:
        for k in ('Faturar por', 'Tipo de Frete', 'Transportadora', 'Condições', 'Pagamento', 'Cobrar Frete'):
            vals = {str(d['pedido'].get(k) or '').strip() for d in dp['pedidos']} - {''}
            if len(vals) > 1:
                c.add(g, f'{k} diferente entre os pedidos', ATENCAO, '', ' × '.join(sorted(vals)),
                      'Pedidos juntados na mesma nota com valores diferentes: conferido pelo primeiro.')
    if n['oc'] and p.get('OC') and dig(n['oc']) != dig(p.get('OC')):
        c.add(g, 'OC do cliente', ATENCAO, n['oc'], p.get('OC'))
    if n['cotacao_frete'] and p.get('Cotação Frete') and dig(n['cotacao_frete']) != dig(p.get('Cotação Frete')):
        c.add(g, 'Cotação de frete', ATENCAO, n['cotacao_frete'], p.get('Cotação Frete'))

    # ---- emitente
    g = 'Emitente'
    fp = p.get('Faturar por') or p.get('Faturar por padrão')
    emp_nf, emp_td = _empresa_emitente(n), _empresa_pedido(fp)
    c.add(g, 'Empresa que faturou', OK if emp_nf and emp_nf == emp_td else ERRO if emp_td else ATENCAO,
          f"{n['emit']['xNome']} ({n['emit']['xMun']})", fp or 'vazio',
          '' if emp_nf == emp_td else 'Nota emitida por empresa diferente da indicada no pedido.')

    # ---- cliente
    g = 'Cliente'
    cnpj_td = dig(p.get('CNPJ') or p.get('CNPJ Padrão'))
    cnpj_nf = dig(n['dest']['CNPJ'])
    if not cnpj_td:
        c.add(g, 'CNPJ/CPF', ATENCAO, cnpj_nf, 'vazio no pedido')
    else:
        st = OK if cnpj_td == cnpj_nf else ERRO
        det = '' if st == OK else ('Mesma empresa, outro estabelecimento (filial).' if cnpj_td[:8] == cnpj_nf[:8]
                                   else 'Nota emitida para outro CNPJ.')
        c.add(g, 'CNPJ/CPF', st, cnpj_nf, cnpj_td, det)
    # IE comparada só pelos dígitos (pontuação ignorada) e sem zeros à esquerda (regra do usuário, 09/12/2026):
    # "025.848.750-0" × "258487500" é a mesma IE.
    ie_td, ie_nf = dig(p.get('I.E.') or p.get('IE Padrão')), dig(n['dest']['IE'])
    if ie_td or ie_nf:
        if ie_td.lstrip('0') == ie_nf.lstrip('0'):
            st, det = OK, ''
        elif not ie_td:
            st, det = ATENCAO, 'IE vazia no pedido.'
        elif ie_nf and len(ie_td) != len(ie_nf):
            st, det = ATENCAO, (f'IE do pedido com {len(ie_td)} dígitos e a da nota com {len(ie_nf)}: '
                                'provável erro de digitação no cadastro do TeamDesk (conferir no SINTEGRA).')
        else:
            st, det = ERRO, 'Inscrição estadual diferente.'
        c.add(g, 'Inscrição estadual', st,
              n['dest']['IE'] or ('isento/não contribuinte' if n['dest']['indIEDest'] in ('2', '9') else 'vazia'),
              p.get('I.E.') or p.get('IE Padrão') or 'vazia', det)
    nome_td = p.get('Empresa') or ''
    if parecido(nome_td, n['dest']['xNome']) < 0.5:
        c.add(g, 'Razão social', ATENCAO, n['dest']['xNome'], nome_td, 'Nomes diferentes: conferir se é o mesmo cliente.')
    else:
        c.add(g, 'Razão social', OK, n['dest']['xNome'], nome_td)
    end_td = ' '.join(str(p.get(k) or '') for k in ('Endereço', 'Endereço Padrão', 'CEP Cliente'))
    cep_nf = dig(n['dest']['CEP'])
    if cep_nf and cep_nf in dig(end_td):
        c.add(g, 'Endereço (CEP / cidade)', OK, f"{n['dest']['xMun']}/{n['dest']['UF']}, CEP {cep_nf}")
    else:
        mun_ok = norm(n['dest']['xMun']) in norm(end_td + ' ' + str(p.get('Cidade Cliente') or ''))
        c.add(g, 'Endereço (CEP / cidade)', ATENCAO,
              f"{n['dest']['xLgr']}, {n['dest']['nro']} – {n['dest']['xMun']}/{n['dest']['UF']}, CEP {cep_nf}",
              (p.get('Endereço') or p.get('Endereço Padrão') or '—').replace('\n', ' '),
              'CEP da nota não aparece no endereço do pedido' + ('' if mun_ok else ' e a cidade também não confere') + '.')

    # ---- itens
    g = 'Itens'
    pares, sobra_nf, sobra_td = _casar_itens(n['itens'], itens)
    for i, t in pares:
        rot = f"{i['xProd']}"
        qtd_td, pr_td, sub_td = num(t.get('Qtd')), num(t.get('Valor')), num(t.get('Sub Total'))
        u_nf, u_td = UNIDADES.get(norm(i['uCom']), norm(i['uCom'])), UNIDADES.get(norm(t.get('Unid')), norm(t.get('Unid')))
        fator = 1.0      # quantas unidades do pedido há em 1 unidade da nota
        if u_nf != u_td:
            if u_nf in UNIDADES_EM_FOLHAS and u_td in UNIDADES_EM_FOLHAS:
                fator = UNIDADES_EM_FOLHAS[u_nf] / UNIDADES_EM_FOLHAS[u_td]
                c.add(g, f'{rot}: unidade', INFO, i['uCom'], t.get('Unid'),
                      f'Convertido: 1 {u_nf} = {fator:g} {u_td} (1 RESMA = 400 folhas).')
            else:
                c.add(g, f'{rot}: unidade', ATENCAO, i['uCom'], t.get('Unid'))
        q_conv = (i['qCom'] or 0) * fator
        p_conv = (i['vUnCom'] or 0) / fator if fator else None
        c.add(g, f'{rot}: quantidade', OK if igual(q_conv, qtd_td, 0.0001) else ERRO,
              f"{i['qCom']:g} {i['uCom']}" + (f' (= {q_conv:g} {t.get("Unid")})' if fator != 1 else ''),
              f"{qtd_td:g} {t.get('Unid')}" if qtd_td is not None else '—')
        c.add(g, f'{rot}: preço unitário', OK if igual(p_conv, pr_td, 0.01) else ERRO,
              brl(i['vUnCom']) + (f' (= {brl(p_conv)}/{t.get("Unid")})' if fator != 1 else ''), brl(pr_td),
              '' if igual(p_conv, pr_td, 0.01) else
              f"Diferença no item: {brl(round((p_conv - (pr_td or 0)) * q_conv, 2))}")
        if sub_td is not None and not igual(i['vProd'], sub_td):
            c.add(g, f'{rot}: subtotal', ERRO, brl(i['vProd']), brl(sub_td))
        ncm_td = dig(t.get('NCM'))
        if ncm_td and ncm_td != dig(i['NCM']):
            c.add(g, f'{rot}: NCM', ERRO, i['NCM'], t.get('NCM'))
        st_nome, det_nome = comparar_nomes(i['xProd'], _nome_item(t))
        if st_nome != OK:
            c.add(g, f'{rot}: descrição', st_nome, i['xProd'], _nome_item(t), det_nome)
    for i in sobra_nf:
        c.add(g, f"{i['xProd']}", ERRO, f"{i['qCom']:g} {i['uCom']} × {brl(i['vUnCom'])}", 'não está no pedido')
    for t in sobra_td:
        c.add(g, f"{t.get('Nome')}", ERRO, 'não está na nota', f"{t.get('Qtd')} {t.get('Unid')} × {brl(num(t.get('Valor')))}",
              'Item do pedido não faturado (se for faturamento parcial, conferir o saldo).')

    # ---- totais e frete
    g = 'Totais'
    tot_itens = num(p.get('Total Itens'))
    if tot_itens is None:
        tot_itens = round(sum(num(t.get('Sub Total')) or 0 for t in itens), 2)
    c.add(g, 'Total dos produtos', OK if igual(tot_itens, n['totais']['vProd']) else ERRO,
          brl(n['totais']['vProd']), brl(tot_itens))
    frete_td = num(p.get('R$ Frete'))
    cobra = norm(p.get('Cobrar Frete'))
    vfrete = n['totais']['vFrete']
    if cobra == 'NAO':
        c.add(g, 'Frete na nota', OK if vfrete == 0 else ERRO, brl(vfrete), 'Cobrar frete: NÃO',
              '' if vfrete == 0 else 'Pedido diz para não cobrar frete, mas a nota cobra.')
    else:
        c.add(g, 'Frete na nota', OK if igual(vfrete, frete_td) else ERRO, brl(vfrete),
              f"{brl(frete_td)} (cobrar frete: {p.get('Cobrar Frete') or '—'})")
    taxas = num(p.get('Taxas extras')) or 0
    if taxas:
        c.add(g, 'Taxas extras do pedido', INFO, brl(n['totais']['vOutro']), brl(taxas))
    tp = num(p.get('Total Pedido'))
    c.add(g, 'Total da nota × total do pedido', OK if igual(tp, n['totais']['vNF']) else ERRO,
          brl(n['totais']['vNF']), brl(tp))

    # ---- transporte: modalidade (CIF/FOB) e transportadora
    g = 'Transporte'
    tf_txt = p.get('Tipo de Frete') or p.get('Tipo de Frete Padrão')
    fonte_tf = '' if p.get('Tipo de Frete') else ' (padrão do cliente)'
    tf = norm(tf_txt)
    mf = n['transp']['modFrete']
    esperado = {'CIF': {'0', '3'}, 'FOB': {'1', '4'}}.get(tf)
    if not esperado:
        c.add(g, 'Tipo de frete (CIF/FOB)', ATENCAO, MODFRETE.get(mf, mf), tf_txt or 'vazio',
              'Pedido sem tipo de frete: não dá para conferir CIF/FOB.')
    elif mf in esperado:
        c.add(g, 'Tipo de frete (CIF/FOB)', OK if mf in ('0', '1') else ATENCAO, MODFRETE.get(mf, mf),
              f'{tf_txt}{fonte_tf}', '' if mf in ('0', '1') else 'Transporte próprio: confirmar.')
    else:
        c.add(g, 'Tipo de frete (CIF/FOB)', ERRO, MODFRETE.get(mf, mf), f'{tf_txt}{fonte_tf}',
              f'Pedido {tf} e nota {"CIF" if mf == "0" else "FOB" if mf == "1" else MODFRETE.get(mf, mf)}: '
              'muda quem paga o frete.')
    if tf == 'FOB' and n['totais']['vFrete'] > 0:
        c.add(g, 'Frete cobrado em pedido FOB', ATENCAO, brl(n['totais']['vFrete']), 'FOB',
              'Em FOB o frete é do cliente; a nota não deveria cobrar frete.')

    tr_txt = p.get('Transportadora') or p.get('Transportadora Padrão')
    fonte_tr = '' if p.get('Transportadora') else ' (padrão do cliente)'
    tr_td, tr_nf = norm(tr_txt), norm(n['transp']['xNome'])
    # retirada pelo cliente: só quando a própria transportadora do pedido diz isso ("Coleta por: O PRÓPRIO"
    # junto com uma transportadora, como "CIF NH", não é retirada)
    retira = tr_td in RETIRADA or (not tr_td and norm(p.get('Coleta por')) in RETIRADA)
    apelidos = [norm(a) for k, v in TRANSPORTADORA_APELIDOS.items() if norm(k) == tr_td for a in v]
    if apelidos and tr_nf:
        bate = any(a in tr_nf or tr_nf in a for a in apelidos)
        c.add(g, 'Transportadora', OK if bate else ERRO, n['transp']['xNome'],
              f'{tr_txt}{fonte_tr} = {TRANSPORTADORA_APELIDOS[next(k for k in TRANSPORTADORA_APELIDOS if norm(k) == tr_td)][0]}',
              '' if bate else 'Nota emitida com transportadora diferente da do pedido.')
    elif retira:
        # nota com "O PRÓPRIO" (ou outra palavra de retirada) como transportadora também é retirada: OK
        ok_ret = not tr_nf or tr_nf in RETIRADA or mf in ('1', '4', '9')
        c.add(g, 'Transportadora', OK if ok_ret else ATENCAO,
              n['transp']['xNome'] or 'não informada', f'{tr_txt or p.get("Coleta por")}{fonte_tr}',
              '' if ok_ret else 'Pedido indica retirada pelo cliente.')
    elif not tr_td:
        c.add(g, 'Transportadora', ATENCAO, n['transp']['xNome'] or 'não informada', 'vazia no pedido')
    elif not tr_nf:
        c.add(g, 'Transportadora', ERRO, 'não informada', f'{tr_txt}{fonte_tr}',
              'Pedido tem transportadora e a nota não informa.')
    else:
        palavras = [w for w in tr_td.split() if len(w) > 2 and w not in
                    ('LTDA', 'TRANSPORTES', 'TRANSPORTE', 'TRANSP', 'EXPRESS', 'LOG', 'CARGAS', 'SERVICOS')]
        bate = tr_td in tr_nf or tr_nf in tr_td or any(w in tr_nf for w in palavras)
        c.add(g, 'Transportadora', OK if bate else ERRO, n['transp']['xNome'], f'{tr_txt}{fonte_tr}',
              '' if bate else 'Nota emitida com transportadora diferente da do pedido.')
    coleta = p.get('Coleta por')
    if coleta and norm(coleta) not in RETIRADA and norm(coleta) != tr_td:
        c.add(g, 'Coleta / redespacho', INFO, '', coleta)
    qvol = sum(v['qVol'] or 0 for v in n['transp']['vol'])
    vol_td = re.match(r'\s*(\d+)', str(p.get('Volumes') or ''))
    if vol_td:
        soma_vol = '(soma)' in str(p.get('Volumes'))
        st = OK if int(vol_td[1]) == int(qvol) else INFO if soma_vol else ATENCAO
        c.add(g, 'Volumes', st, f'{qvol:g}', p.get('Volumes'),
              'Pedidos juntados: os volumes podem ter sido consolidados.' if st == INFO else '')
    pesob = sum(v['pesoB'] or 0 for v in n['transp']['vol'])
    peso_ref, fonte = None, ''
    etq = str(p.get('Etiquetas') or '')
    m = re.search(r'(\d+(?:[.,]\d+)?)\s*KG', etq.upper())
    if m and vol_td:
        peso_ref, fonte = float(m[1].replace(',', '.')) * int(vol_td[1]), f'etiquetas "{etq.strip()}"'
    if peso_ref is None and num(p.get('Peso Sugerido')):
        peso_ref, fonte = num(p.get('Peso Sugerido')), 'peso sugerido do pedido'
    if peso_ref:
        dif = abs(pesob - peso_ref) / peso_ref
        c.add(g, 'Peso bruto', OK if dif <= 0.10 else ATENCAO, f'{pesob:g} kg', f'{peso_ref:g} kg ({fonte})',
              '' if dif <= 0.10 else f'Diferença de {dif:.0%}.')
    else:
        c.add(g, 'Peso bruto', INFO, f'{pesob:g} kg', 'sem referência no pedido')

    # ---- financeiro
    g = 'Financeiro'
    pag = norm(p.get('Pagamento'))
    pago = num(p.get('Valor pago')) or 0.0
    if pago and not p.get('Confirmado'):
        c.add(g, 'Pagamento antecipado', ATENCAO, '', f'{brl(pago)} não confirmado')
    soma_fat = round(sum(num(f.get('Valor')) or 0 for f in fats), 2)
    fecha = round(pago + soma_fat, 2)
    prazo = prazo_faturas(n['emissao']) if n['emissao'] else None
    aguardando = (not fats and not igual(pago, vnf, TOL_FIN) and prazo is not None and agora_brasilia() < prazo)
    dp['aguardando_faturas'] = prazo if aguardando else None
    if aguardando:
        c.add(g, 'Faturas (boletos) no TeamDesk', INFO, brl(round(vnf - pago, 2)) + ' a faturar',
              'ainda não lançadas',
              f'Normal: as faturas entram no fim do dia da emissão (~18h) ou no próximo dia útil. '
              f'Reconferir depois de {prazo:%d/%m/%Y %H:%M}.')
    else:
        c.add(g, 'Pago antecipado + faturas = total da nota', OK if igual(fecha, vnf, TOL_FIN) else ERRO, brl(vnf),
              f'{brl(pago)} + {brl(soma_fat)} = {brl(fecha)}',
              '' if igual(fecha, vnf) else f'Diferença de {brl(round(vnf - fecha, 2))}'
              + (' (centavos: OK).' if igual(fecha, vnf, TOL_FIN) else '.'))
    td_debito = num(p.get('Total Devido'))
    if not aguardando and td_debito is not None and not igual(td_debito, soma_fat, TOL_FIN):
        c.add(g, 'Total devido × faturas', ATENCAO, '', f'devido {brl(td_debito)} × faturas {brl(soma_fat)}')

    # casa cada fatura com uma duplicata (mesmo valor; vencimento mais próximo)
    dups = list(n['dups'])
    for f in sorted(fats, key=lambda f: str(f.get('Vencimento'))):
        v, venc = num(f.get('Valor')), dt(f.get('Vencimento'))
        cand = [d for d in dups if igual(d['vDup'], v)] or [d for d in dups if igual(d['vDup'], v, TOL_FIN)]
        d = min(cand, key=lambda d: abs((d['dVenc'] - venc).days) if d['dVenc'] and venc else 999, default=None)
        rot = f"Fatura {f.get('Fatura #')}"
        if d is None:
            c.add(g, rot, ERRO, 'sem duplicata de mesmo valor', f'{brl(v)} venc. {dbr(venc)}')
            continue
        dups.remove(d)
        obs = []
        if d['dVenc'] != venc:
            obs.append('Vencimento diferente.')
        nota_valor = ''
        if abs((d['vDup'] or 0) - (v or 0)) >= 0.005:   # centavos (até TOL_FIN): OK, só anotado
            nota_valor = f"Diferença de {brl(round(abs(d['vDup'] - v), 2))} entre a fatura e a duplicata (arredondamento: OK)."
        c.add(g, rot, ATENCAO if obs else OK, f"dup {d['nDup']}: {brl(d['vDup'])} venc. {dbr(d['dVenc'])}",
              f'{brl(v)} venc. {dbr(venc)}', ' '.join(obs + ([nota_valor] if nota_valor else [])))
        emp = _empresa_pedido(fp)
        if emp:
            certo = EMISSOR_FATURA[emp]
            recibo = 'RECIBO' in norm(p.get('Condições') or '').upper()
            if recibo and norm(f.get('Emissor')) == norm('RECIBO'):
                # Condição com RECIBO: não se gera boleto, aguarda-se o depósito em conta (regra do usuário, 17/12/2026).
                c.add(g, f'{rot}: banco emissor', OK, 'RECIBO (condição do pedido)', f.get('Emissor'))
            elif recibo:
                c.add(g, f'{rot}: banco emissor', ATENCAO, 'RECIBO (condição do pedido)', f.get('Emissor') or 'vazio',
                      'A condição do pedido diz RECIBO (sem boleto, aguarda depósito), mas a fatura foi lançada com outro emissor.')
            elif norm(f.get('Emissor')) == norm(certo):
                c.add(g, f'{rot}: banco emissor', OK, n['emit']['xNome'], f.get('Emissor'))
            else:
                c.add(g, f'{rot}: banco emissor', ERRO, n['emit']['xNome'], f.get('Emissor') or 'vazio',
                      f'Pedido faturado por {fp}: o boleto deveria ser emitido pelo {certo}.')
        if f.get('Situação'):
            c.add(g, f'{rot}: situação', INFO, '', f.get('Situação'))
    if dups:
        sobra = round(sum(d['vDup'] or 0 for d in dups), 2)
        if pago and igual(sobra, pago, TOL_FIN):
            c.add(g, 'Duplicatas sem fatura', OK, ', '.join(f"{d['nDup']} {brl(d['vDup'])}" for d in dups),
                  f'= valor pago antecipado {brl(pago)}')
        elif aguardando:
            pass        # já registrado acima como "aguardando faturas"
        else:
            c.add(g, 'Duplicatas sem fatura', ERRO, ', '.join(f"{d['nDup']} {brl(d['vDup'])} {dbr(d['dVenc'])}" for d in dups),
                  'nenhuma fatura correspondente', 'Parcela da nota sem boleto no TeamDesk.')

    # condição de pagamento × prazos das duplicatas
    dias = _dias_condicao(p.get('Condições'))
    if dias and n['dups'] and n['emissao'] and len(dias) == len(n['dups']):
        prazos = [(d['dVenc'] - n['emissao']).days for d in sorted(n['dups'], key=lambda d: d['dVenc'])]
        bate = all(abs(a - b) <= 3 for a, b in zip(prazos, sorted(dias)))   # até 3 dias: ajuste de dia útil
        c.add(g, 'Condição × vencimentos', OK if bate else ATENCAO,
              ', '.join(f'{x} d' for x in prazos), p.get('Condições'))
    elif p.get('Condições'):
        c.add(g, 'Condição de pagamento', INFO, f"{len(n['dups'])} duplicata(s)", p.get('Condições'))

    tpags = {x['tPag'] for x in n['pags']}
    if 'TOTAL ANTECIPADO' in pag:
        if not igual(pago, vnf):
            c.add(g, 'Pagamento total antecipado', ERRO, brl(vnf), f'pago {brl(pago)}')
        if '15' in tpags:
            c.add(g, 'Forma de pagamento', ATENCAO, '15 – Boleto', p.get('Pagamento'), 'Pedido pago antecipado, nota declara boleto.')
    elif 'CARTAO' in pag and '03' not in tpags:
        c.add(g, 'Forma de pagamento', ATENCAO, ', '.join(f'{t} – {TPAG.get(t, "?")}' for t in tpags),
              p.get('Pagamento'), 'Pedido em cartão de crédito; a nota não declara cartão (03).')
    elif fats and '15' not in tpags:
        c.add(g, 'Forma de pagamento', ATENCAO, ', '.join(f'{t} – {TPAG.get(t, "?")}' for t in tpags),
              p.get('Pagamento'), 'Pedido com boleto no TeamDesk, mas a nota não declara boleto (15).')


def conferir(caminho):
    n = ler_nfe(caminho)
    if n['tipo'] != 'nfe':
        canc = 'CANCEL' in norm(n.get('evento'))
        return dict(nota=n, pedido=None, verificacoes=[], veredito=ATENCAO if canc else INFO, erros=0,
                    atencoes=1 if canc else 0,
                    resumo=(f"Nota cancelada (chave {n.get('chave')}). Justificativa: {n.get('justificativa') or '—'}. "
                            'Conferir se o pedido foi ajustado (campo Nota Fiscal e faturas).') if canc else
                    f"Arquivo de {n.get('evento') or n['tipo']} (não é NF-e): registrado, sem conferência.")
    c = Conferencia()
    conferir_nota_isolada(n, c)
    conferir_ibscbs(n, c)
    dp = None
    for orig, lido in n.get('pedidos_juntados') or []:
        c.add('Pedido', 'Nº de pedido com espaço nas observações', INFO, f'"{orig}"', f'lido como {lido}',
              'Espaço digitado por engano: não é problema.')
    if n['pedidos']:
        # nota com vários pedidos: confere a nota contra a soma de todos eles
        dps, falhou = [], False
        for num_ped in n['pedidos']:
            chaves = buscar_pedido(num_ped)
            if not chaves:
                c.add('Pedido', 'Pedido no TeamDesk', ERRO, num_ped, 'não encontrado')
                falhou = True
            elif len(chaves) > 1:
                c.add('Pedido', 'Pedido no TeamDesk', ERRO, num_ped, ', '.join(chaves), 'Mais de um pedido com esse número.')
                falhou = True
            else:
                dps.append(dados_pedido(chaves[0]))
                c.add('Pedido', 'Pedido no TeamDesk', OK, num_ped, chaves[0])
        if len(n['pedidos']) > 1:
            c.add('Pedido', 'Pedidos nas observações', INFO, ', '.join(n['pedidos']), f'{len(dps)} encontrado(s)',
                  'Nota com mais de um pedido: itens, totais, peso e faturas conferidos contra a soma dos pedidos.')
        if dps and not falhou:
            dp = juntar_pedidos(dps)
            conferir_pedido(n, dp, c)
    erros = sum(1 for l in c.linhas if l['status'] == ERRO)
    atenc = sum(1 for l in c.linhas if l['status'] == ATENCAO)
    veredito = ERRO if erros else ATENCAO if atenc else OK
    aguard = dp.get('aguardando_faturas') if dp else None
    return dict(nota=n, pedido=dp, verificacoes=c.linhas, veredito=veredito, erros=erros, atencoes=atenc,
                aguardando_faturas=aguard, aguardando_nf=dp.get('aguardando_nf') if dp else None)


# ----------------------------------------------------------------- relatório
def titulo(r):
    n = r['nota']
    if n['tipo'] != 'nfe':
        return f"Evento {n.get('evento')} – chave {n.get('chave')}"
    emp = _empresa_emitente(n) or n['emit']['xNome']
    ped = r['pedido']['chave'] if r.get('pedido') else (', '.join(n['pedidos']) if n['pedidos'] else 'sem pedido')
    rot = 'pedidos' if len(n['pedidos']) > 1 else 'pedido'
    return f"NF {n['nNF']} ({emp}) – {n['dest']['xNome']} – {rot} {ped}"


def resumo_linha(r):
    if r['nota']['tipo'] != 'nfe':
        return r['resumo']
    if r['veredito'] == OK:
        return ('Sem divergências.'
                + (' Nº da NF ainda não digitado no pedido (reconferir no próximo agendamento).' if r.get('aguardando_nf') else '')
                + (' Faturas ainda não lançadas (reconferir depois do prazo).' if r.get('aguardando_faturas') else ''))
    partes = []
    if r['erros']:
        partes.append(f"{r['erros']} divergência(s)")
    if r['atencoes']:
        partes.append(f"{r['atencoes']} ponto(s) de atenção")
    return ', '.join(partes) + '.'


def relatorio(r, completo=True):
    n = r['nota']
    out = [f"## {ICONE[r['veredito']]} {titulo(r)}", '']
    if n['tipo'] != 'nfe':
        return '\n'.join(out + [r['resumo']])
    out.append(f"Emissão {dbr(n['emissao'])} · total {brl(n['totais']['vNF'])} · chave `{n['chave']}`")
    out += ['', f"**Resultado:** {resumo_linha(r)}", '']
    linhas = r['verificacoes'] if completo else [l for l in r['verificacoes'] if l['status'] in (ERRO, ATENCAO)]
    if linhas:
        out += ['| | Grupo | Verificação | Nota | TeamDesk | Observação |', '|---|---|---|---|---|---|']
        ordem = {ERRO: 0, ATENCAO: 1, INFO: 2, OK: 3}
        for l in sorted(linhas, key=lambda l: ordem[l['status']]) if not completo else linhas:
            esc = lambda s: str(s or '').replace('|', '/').replace('\n', ' ')
            out.append(f"| {ICONE[l['status']]} | {l['grupo']} | {esc(l['item'])} | {esc(l['nf'])} | {esc(l['teamdesk'])} | {esc(l['detalhe'])} |")
    return '\n'.join(out)


def nome_relatorio(r):
    """Título do relatório no Drive. A chave no fim é o que marca a nota como conferida."""
    n = r['nota']
    st = {OK: 'OK', ATENCAO: 'ATENCAO', ERRO: 'DIVERGENCIA', INFO: 'INFO'}[r['veredito']]
    if n.get('tipo') == 'nfe':
        emp = _empresa_emitente(n) or 'EMITENTE'
        # "AGUARDANDO NF": nº da NF ainda não digitado no pedido; a rotina reconfere a cada agendamento.
        # "AGUARDANDO FATURAS": a rotina reconfere a nota depois de prazo_faturas(emissão).
        ag = ''.join(f' AGUARDANDO {x}' for x, v in (('NF', r.get('aguardando_nf')),
                                                      ('FATURAS', r.get('aguardando_faturas'))) if v)
        return f"{n['emissao']:%Y-%m-%d} NF {n['nNF']} {emp} - {st}{ag} - {n['chave']}.md"
    chave = n.get('chave') or re.sub(r'\W', '', str(n.get('arquivo')))[-44:]
    return f"{date.today():%Y-%m-%d} {n.get('tipo', 'arquivo').upper()} - {st} - {chave}.md"


def numero_nf(r):
    n = r['nota']
    if n.get('nNF'):
        return n['nNF']
    ch = dig(n.get('chave'))
    return str(int(ch[25:34])) if len(ch) == 44 else (ch or '?')


def numero_pedido(r):
    """Número(s) curto(s) do pedido (ex. '23367' ou '23439, 23406'): das observações da nota ou da chave do TeamDesk."""
    n = r['nota']
    if n.get('pedidos'):
        return ', '.join(n['pedidos'])
    if r.get('pedido') and r['pedido'].get('chave'):
        return r['pedido']['chave'].split('-')[-1]
    return 'NÃO IDENTIFICADO'


def assunto_email(r):
    ok = r['veredito'] in (OK, INFO)
    rot = 'PEDIDOS' if ',' in numero_pedido(r) else 'PEDIDO'
    fim = 'VERIFICAÇÃO OK' if ok else 'CHECAR OBSERVAÇÕES'
    if r.get('aguardando_nf'):
        fim += ' / AGUARDANDO NF NO PEDIDO'
    if r.get('aguardando_faturas'):
        fim += ' / AGUARDANDO FATURAS'
    return f"NF: {numero_nf(r)} / {rot}: {numero_pedido(r)} / {fim}"


def relatorio_html(r):
    """Relatório da nota em HTML enxuto para e-mail (observações primeiro, depois a conferência completa)."""
    from html import escape as e
    n = r['nota']
    cor = {OK: '#1e7d32', ATENCAO: '#b26a00', ERRO: '#c62828', INFO: '#1565c0'}
    h = [f'<h3 style="color:{cor[r["veredito"]]}">{ICONE[r["veredito"]]} {e(titulo(r))}</h3>']
    if n.get('tipo') != 'nfe':
        return ''.join(h) + f'<p>{e(r.get("resumo", ""))}</p>'
    h.append(f'<p>Emissão {dbr(n["emissao"])} · total {brl(n["totais"]["vNF"])}<br>Chave {n["chave"]}</p>'
             f'<p><b>Resultado:</b> {e(resumo_linha(r))}</p>')

    def tabela(linhas):
        t = ['<table border="1" cellpadding="4" cellspacing="0" style="border-collapse:collapse;font-size:13px">'
             '<tr><th></th><th>Grupo</th><th>Verificação</th><th>Nota</th><th>TeamDesk</th><th>Observação</th></tr>']
        for l in linhas:
            t.append('<tr>' + ''.join(f'<td>{x}</td>' for x in
                     (ICONE[l['status']], e(l['grupo']), e(str(l['item'])), e(str(l['nf'] or '')),
                      e(str(l['teamdesk'] or '')), e(str(l['detalhe'] or '')))) + '</tr>')
        return ''.join(t) + '</table>'

    probs = [l for l in r['verificacoes'] if l['status'] in (ERRO, ATENCAO)]
    if probs:
        h.append('<h4>Observações a checar</h4>' + tabela(probs))
    h.append('<h4>Conferência completa</h4>' + tabela(r['verificacoes']))
    h.append('<p style="color:#777;font-size:12px">Conferência automática NF-e × TeamDesk. Somente leitura: nada foi alterado.</p>')
    return ''.join(h)


def relatorio_texto(r):
    """Versão texto simples (sem markdown) para o corpo alternativo do e-mail."""
    n = r['nota']
    out = [titulo(r), '']
    if n.get('tipo') != 'nfe':
        return '\n'.join(out + [r.get('resumo', '')])
    out += [f"Emissão {dbr(n['emissao'])} - total {brl(n['totais']['vNF'])}", f"Resultado: {resumo_linha(r)}", '']
    for l in r['verificacoes']:
        if l['status'] in (ERRO, ATENCAO):
            out.append(f"[{l['status']}] {l['grupo']} - {l['item']}: nota {l['nf'] or '-'} / TeamDesk {l['teamdesk'] or '-'}"
                       + (f" ({l['detalhe']})" if l['detalhe'] else ''))
    return '\n'.join(out)


def marcar_duplicidades(resultados):
    """Duas notas do mesmo lote citando o mesmo pedido: possível nota em duplicidade (❌ nas duas)."""
    por_pedido = {}
    for r in resultados:
        if r['nota'].get('tipo') == 'nfe':
            for ped in r['nota']['pedidos']:
                por_pedido.setdefault(ped, []).append(r)
    for ped, rs in por_pedido.items():
        if len(rs) < 2:
            continue
        nfs = ', '.join(x['nota']['nNF'] for x in rs)
        for r in rs:
            r['verificacoes'].insert(0, dict(
                grupo='Pedido', item='Possível nota em duplicidade', status=ERRO, nf=nfs, teamdesk=f'pedido {ped}',
                detalhe=f'As NF {nfs} citam o mesmo pedido {ped}. Confirmar se uma delas deve ser cancelada '
                        '(o campo "Nota Fiscal" do pedido indica qual vale).'))
            r['erros'] = r.get('erros', 0) + 1
            r['veredito'] = ERRO


def _json_padrao(o):
    if isinstance(o, (date, datetime)):
        return o.isoformat()
    return str(o)


if __name__ == '__main__':
    args = sys.argv[1:]
    saida = None
    if '--json' in args:
        i = args.index('--json')
        saida = args[i + 1]
        del args[i:i + 2]
    pasta_rel = None
    if '--relatorios' in args:
        i = args.index('--relatorios')
        pasta_rel = args[i + 1]
        del args[i:i + 2]
        import os
        os.makedirs(pasta_rel, exist_ok=True)
    arq_emails = None
    if '--emails' in args:
        i = args.index('--emails')
        arq_emails = args[i + 1]
        del args[i:i + 2]
    resultados = []
    for a in args:
        try:
            r = conferir(a)
        except Exception as e:      # uma nota com problema não pode parar as outras
            r = dict(nota=dict(tipo='erro', arquivo=a), verificacoes=[], veredito=ERRO,
                     resumo=f'Falha ao conferir: {e}')
            print(f"## ❌ {a}\n\nFalha ao conferir: {e}\n")
            resultados.append(r)
            continue
        resultados.append(r)
        print(relatorio(r) + '\n')
        if pasta_rel:
            import os
            r['arquivo_relatorio'] = os.path.join(pasta_rel, nome_relatorio(r))
            open(r['arquivo_relatorio'], 'w', encoding='utf-8').write(relatorio(r) + '\n')
    marcar_duplicidades(resultados)
    if pasta_rel:      # regrava os relatórios: a duplicidade só é vista depois de conferir o lote todo
        import os, glob
        for r in resultados:
            if r.get('arquivo_relatorio'):
                if os.path.exists(r['arquivo_relatorio']):
                    os.remove(r['arquivo_relatorio'])
                r['arquivo_relatorio'] = os.path.join(pasta_rel, nome_relatorio(r))
                open(r['arquivo_relatorio'], 'w', encoding='utf-8').write(relatorio(r) + '\n')
    if arq_emails:
        json.dump([dict(nf=numero_nf(r), pedido=numero_pedido(r), arquivo=r['nota'].get('arquivo'), relatorio=r.get('arquivo_relatorio'),
                        aguardando_faturas=(f"{r['aguardando_faturas']:%d/%m/%Y %H:%M}" if r.get('aguardando_faturas') else None),
                        aguardando_nf=(f"{r['aguardando_nf']:%d/%m/%Y %H:%M}" if r.get('aguardando_nf') else None),
                        assunto=assunto_email(r), html=relatorio_html(r), texto=relatorio_texto(r))
                   for r in resultados if r['nota'].get('tipo') != 'erro'],
                  open(arq_emails, 'w'), ensure_ascii=False, indent=1)
    if saida:
        json.dump(resultados, open(saida, 'w'), ensure_ascii=False, indent=1, default=_json_padrao)
```

## auditoria_faturas.py
```python
#!/usr/bin/env python3
"""Auditoria das faturas (boletos) dos pedidos faturados nos últimos N dias (TeamDesk, banco 72265).

Uso: python3 auditoria_faturas.py [--dias 10] [--anterior estado_anterior.json] [--excecoes excecoes.json]
                                   --estado estado.json --html relatorio.html --texto relatorio.txt
Requer teamdesk.py (skill teamdesk-sol-nascente) no mesmo diretório e TEAMDESK_TOKEN no ambiente.
Só lê o TeamDesk. Imprime o assunto do e-mail na última linha (ASSUNTO: ...).
"""
import argparse, html, json, re, sys
from collections import defaultdict
from datetime import date, datetime, timedelta, timezone

import teamdesk as td

TOL_FIN = 1.00          # centavos: OK (regra de 17/12/2026)
FOLGA_DIAS = 3          # ajuste de dia útil nos vencimentos
HORA_FATURAS = 18       # faturas entram até as 18h do próximo dia útil após o faturamento
EMISSOR = {'FIBRA': 'BB - FIBRA', 'MATRIZ': 'BB - MATRIZ', 'FILIAL': 'BB - MATRIZ'}
SEM_PRAZO = ('VISTA', 'PIX', 'EMBARQUE', 'AMOSTRA', 'REPOSI', 'ESTOQUE', 'CART', 'ANTECIP')
BRT = timezone(timedelta(hours=-3))

COLS_P = ['Pedido #', 'Empresa', 'Situação', 'Faturado em', 'Nota Fiscal', 'Faturar por', 'Condições',
          'Pagamento', 'Valor pago', 'Confirmado', 'Total Pedido']
COLS_F = ['Fatura #', 'Pedido', 'Vencimento', 'Valor', 'Emissor', 'Pago em', 'Situação']


def d(s):
    return date.fromisoformat(s[:10]) if s else None


def brl(v):
    return 'R$ ' + f'{v:,.2f}'.replace(',', 'X').replace('.', ',').replace('X', '.')


def dbr(x):
    return x.strftime('%d/%m/%Y') if x else '—'


def nfs(v):
    """Campo Nota Fiscal (numérico); duas notas vêm juntas separadas por 0: 21085021086 = 21085 e 21086."""
    if v in (None, ''):
        return []
    s = str(int(v)) if isinstance(v, (int, float)) else str(v).strip()
    m = re.fullmatch(r'(\d{4,5})0(\d{4,5})', s)
    if m and len(s) > 6:
        return [m[1], m[2]]
    return [s]


def prox_util(x):
    x += timedelta(1)
    while x.weekday() > 4:
        x += timedelta(1)
    return x


def prazos(cond):
    c = (cond or '').upper()
    if not c or any(w in c for w in SEM_PRAZO):
        return None
    n = [int(x) for x in re.findall(r'\d+', c)]
    return sorted(n) or None


def empresa(fp):
    for k in EMISSOR:
        if fp and k in fp.upper():
            return k


def carregar_excecoes(caminho):
    """Lista de exceções (situações que o usuário mandou ignorar: passam a contar como OK).
    Formato: {"excecoes": [{"nf": "7163", "tipo": "", "ref": "", "motivo": "...", "pedido_por": "...", "data": "25/12/2026"}]}
    tipo/ref vazios = a nota inteira; tipo = só aquele problema (ex. "pagto_sem_registro"); ref = só aquela fatura."""
    if not caminho:
        return []
    return [e for e in json.load(open(caminho, encoding='utf-8')).get('excecoes', []) if str(e.get('nf') or '').strip()]


def excecao_de(prob_id, excecoes):
    """Exceção que cobre o problema 'NF|tipo|ref' (NF pode ser '21085/21086'), ou None."""
    nf, tipo, ref = (prob_id.split('|') + ['', ''])[:3]
    for e in excecoes:
        if str(e['nf']).strip() in nf.split('/') and (not e.get('tipo') or e['tipo'] == tipo) \
                and (not e.get('ref') or str(e['ref']) == ref):
            return e


def auditar(dias, agora, excecoes=()):
    hoje = agora.date()
    peds = td.consultar('Pedido', COLS_P, filtro=f'[Faturado em]>=Today()-Days({dias})')
    peds = [p for p in peds if (p.get('Situação') or '') != 'CANCELADO']
    chaves = [p['Pedido #'] for p in peds]
    fats = []
    for i in range(0, len(chaves), 40):
        fats += td.consultar('Fatura', COLS_F, filtro=' or '.join(f'[Pedido]="{k}"' for k in chaves[i:i + 40]))
    fpp = defaultdict(list)
    for f in fats:
        fpp[f['Pedido']].append(f)

    grupos = defaultdict(list)
    for p in peds:
        k = tuple(nfs(p.get('Nota Fiscal')))
        grupos[k if k and k != ('0',) else ('SEM NF', p['Pedido #'])].append(p)

    problemas, info, ignorados, ok = [], [], [], 0
    for chave, ps in grupos.items():
        ids = [p['Pedido #'] for p in ps]
        curtos = ', '.join(i.split('-')[-1] for i in ids)
        cliente = ps[0].get('Empresa') or ''
        tot = round(sum(p.get('Total Pedido') or 0 for p in ps), 2)
        if abs(tot) < 0.005:
            ok += 1                     # amostra, reposição, transferência para estoque
            continue
        nf = '/'.join(chave) if chave[0] != 'SEM NF' else '—'
        fs = [f for i in ids for f in fpp[i]]
        pago = round(sum(p.get('Valor pago') or 0 for p in ps), 2)
        soma = round(sum(f.get('Valor') or 0 for f in fs), 2)
        fe = min(d(p['Faturado em']) for p in ps)
        conds = sorted({(p.get('Condições') or '').strip() for p in ps})
        pagto = {(p.get('Pagamento') or '').upper() for p in ps}
        fp = ps[0].get('Faturar por') or ''
        recibo = any('RECIBO' in c.upper() for c in conds)
        base = dict(nf=nf, pedidos=curtos, cliente=cliente, faturado=dbr(fe), total=tot)
        achados = []

        def add(nivel, tipo, texto, ref=''):
            achados.append(dict(base, nivel=nivel, id=f'{nf if nf != "—" else ids[0]}|{tipo}|{ref}', texto=texto))

        if nf == '—':
            add('⚠️', 'sem_nf', '"Faturado em" preenchido, mas o campo "Nota Fiscal" está vazio.')
        if not fs:
            prazo = datetime.combine(prox_util(fe), datetime.min.time()).replace(hour=HORA_FATURAS, tzinfo=BRT)
            if abs(pago - tot) <= TOL_FIN:
                pass
            elif agora < prazo:
                info.append(dict(base, texto=f'Aguardando faturas (prazo até {prazo:%d/%m %H:%M}).'))
                continue
            elif pagto & {'TOTAL ANTECIPADO', 'CARTAO DE CREDITO'} or any(w in c.upper() for c in conds for w in ('VISTA', 'EMBARQUE', 'PIX')):
                add('⚠️', 'pagto_sem_registro', f'Condição "{" / ".join(conds)}": valor pago registrado {brl(pago)} '
                    f'de {brl(tot)} e nenhuma fatura. Confirmar o pagamento ou lançar o boleto.')
            else:
                add('❌', 'sem_fatura', f'Nenhuma fatura lançada (a receber {brl(tot - pago)}, condição "{" / ".join(conds)}").')
        else:
            if abs(pago + soma - tot) > TOL_FIN:
                add('❌', 'soma', f'Pago antecipado {brl(pago)} + faturas {brl(soma)} = {brl(pago + soma)}, '
                    f'mas o total é {brl(tot)} (diferença {brl(pago + soma - tot)}).')
            if pagto <= {'TOTAL ANTECIPADO', 'CARTAO DE CREDITO'}:
                add('⚠️', 'antecipado_com_fatura', f'Pagamento "{"/".join(sorted(pagto))}", mas há faturas lançadas.')
        nums = [f.get('Fatura #') or '' for f in fs]
        for n in sorted({x for x in nums if nums.count(x) > 1}):
            add('❌', 'parcela_repetida', f'Número de parcela {n} lançado {nums.count(n)} vezes (renumerar).', n)
        emp = empresa(fp)
        for f in fs:
            num, emi, venc = f.get('Fatura #') or '?', f.get('Emissor') or 'vazio', d(f.get('Vencimento'))
            if recibo:
                if emi.upper() != 'RECIBO':
                    add('⚠️', 'emissor', f'Fatura {num}: condição diz RECIBO (sem boleto), mas o emissor é {emi}.', num)
            elif emp and emi != EMISSOR[emp]:
                add('❌', 'emissor', f'Fatura {num}: emissor {emi}; pedido faturado por {fp}, deveria ser {EMISSOR[emp]}.', num)
            if not venc:
                add('❌', 'sem_vencimento', f'Fatura {num} sem vencimento.', num)
            elif venc < fe:
                add('❌', 'vencimento_antes', f'Fatura {num} vence em {dbr(venc)}, antes do faturamento ({dbr(fe)}).', num)
            pre = num.split('-')[0].strip()
            if nf != '—' and pre and pre not in chave:
                add('⚠️', 'numero_fatura', f'Fatura {num} não tem o número da NF {nf}.', num)
        # prazos: vale qualquer uma das condições dos pedidos da nota (folga de 3 dias)
        lista = [p for p in (prazos(c) for c in conds) if p]
        venc_dias = sorted((d(f['Vencimento']) - fe).days for f in fs if f.get('Vencimento'))
        if fs and lista and venc_dias:
            aniger = 'ANIGER' in cliente.upper()   # acordo: OC em 35 dias, fatura em 28

            def bate(pz):
                if len(pz) != len(venc_dias):
                    return False
                return all(abs(a - b) <= FOLGA_DIAS or (aniger and b == 35 and abs(a - 28) <= FOLGA_DIAS)
                           for a, b in zip(venc_dias, pz))
            if not any(bate(pz) for pz in lista):
                if all(len(pz) != len(venc_dias) for pz in lista) and tot < 100:
                    pass        # valor pequeno lançado em parcela única: aceitável
                else:
                    add('⚠️', 'prazo', f'Vencimentos em {"/".join(map(str, venc_dias))} dias, '
                        f'condição "{" / ".join(conds)}".')
        for a in list(achados):
            e = excecao_de(a['id'], excecoes)
            if e:                       # exceção pedida pelo usuário: conta como OK, só listada à parte
                achados.remove(a)
                ignorados.append(dict(a, motivo=e.get('motivo', ''), pedido_por=e.get('pedido_por', ''),
                                      data_excecao=e.get('data', '')))
        if achados:
            problemas += achados
        else:
            ok += 1
    return problemas, info, ignorados, ok, len(grupos)


def comparar(problemas, anterior, hoje, excecoes=()):
    """Marca reincidentes e lista os que sumiram (corrigidos). Problema do estado anterior coberto por
    exceção sai do histórico: não vira "corrigido" nem "já reportado"."""
    ant = {p['id']: p for p in (anterior or {}).get('problemas', []) if not excecao_de(p['id'], excecoes)}
    for p in problemas:
        a = ant.get(p['id'])
        if a:
            p['primeiro_reporte'] = a.get('primeiro_reporte') or a.get('reportado_em')
            p['vezes'] = (a.get('vezes') or 1) + 1
        else:
            p['primeiro_reporte'] = hoje.strftime('%d/%m/%Y')
            p['vezes'] = 1
        p['reportado_em'] = hoje.strftime('%d/%m/%Y')
    atuais = {p['id'] for p in problemas}
    corrigidos = [a for i, a in ant.items() if i not in atuais]
    return corrigidos


def montar(problemas, info, corrigidos, ok, total, dias, hoje, nfs_auditadas, ignorados=()):
    reinc = [p for p in problemas if p['vezes'] > 1]
    novos = [p for p in problemas if p['vezes'] == 1]
    ordem = {'❌': 0, '⚠️': 1}
    chave = lambda p: (ordem.get(p['nivel'], 2), p['nf'])
    reinc.sort(key=chave); novos.sort(key=chave)
    n_nf = len({p['nf'] for p in problemas})
    assunto = (f'AUDITORIA DE FATURAS {hoje:%d/%m/%Y} / ' +
               ('TUDO OK' if not problemas else
                f'{len(problemas)} PENDÊNCIA(S)' + (f' – {len(reinc)} JÁ REPORTADA(S) E NÃO CORRIGIDA(S)' if reinc else '')))
    esc = html.escape
    st = 'border:1px solid #ccc;padding:4px 6px;font-size:13px;vertical-align:top'

    def tabela(lst, rein):
        if not lst:
            return '<p>Nenhuma.</p>'
        cab = ['', 'NF', 'Pedido(s)', 'Cliente', 'Faturado', 'Problema'] + (['Reportado desde'] if rein else [])
        h = '<table style="border-collapse:collapse"><tr>' + ''.join(f'<th style="{st};background:#eee">{c}</th>' for c in cab) + '</tr>'
        for p in lst:
            cel = [p['nivel'], p['nf'], p['pedidos'], p['cliente'][:40], p['faturado'], p['texto']]
            if rein:
                cel.append(f"<b>{p['primeiro_reporte']}</b> ({p['vezes']}º relatório)")
            h += '<tr>' + ''.join(f'<td style="{st}">{c if i == 6 else esc(str(c))}</td>' for i, c in enumerate(cel)) + '</tr>'
        return h + '</table>'

    h = [f'<p>Auditoria das faturas dos pedidos faturados nos últimos {dias} dias '
         f'({dbr(hoje - timedelta(dias))} a {dbr(hoje)}): <b>{total} notas</b>, <b>{ok} corretas</b>, '
         f'<b>{n_nf} com pendência</b>.</p>']
    if reinc:
        h.append(f'<h3 style="color:#b00000">⚠ Já reportado e ainda não corrigido ({len(reinc)})</h3>' + tabela(reinc, True))
    h.append(f'<h3>Pendências novas ({len(novos)})</h3>' + tabela(novos, False))
    if corrigidos:
        h.append('<h3>Corrigido desde o último relatório</h3><ul>' +
                 ''.join(f"<li>NF {esc(c['nf'])} – {esc(c['cliente'][:40])}: {esc(c['texto'])}</li>" for c in corrigidos
                         if c['nf'] in nfs_auditadas) + '</ul>')
    if info:
        h.append('<h3>Aguardando faturas (ainda no prazo)</h3><ul>' +
                 ''.join(f"<li>NF {esc(i['nf'])} – {esc(i['cliente'][:40])} (pedidos {esc(i['pedidos'])}): {esc(i['texto'])}</li>" for i in info) + '</ul>')
    if ignorados:
        vistos = {}
        for g in ignorados:
            vistos.setdefault(g['nf'], g)
        h.append('<h3>Ignorados a pedido (contam como OK)</h3><ul style="color:#666">' +
                 ''.join(f"<li>NF {esc(g['nf'])} – {esc(g['cliente'][:40])}: {esc(g['motivo'] or 'sem motivo informado')} "
                         f"(pedido por {esc(g['pedido_por'] or '?')} em {esc(g['data_excecao'] or '?')})</li>"
                         for g in vistos.values()) + '</ul>')
    h.append('<p style="color:#666;font-size:12px">Regras: pago antecipado + faturas = total do pedido (centavos, até R$ 1,00, são OK); '
             'banco emissor conforme "Faturar por" (FIBRA → BB - FIBRA; Sol Nascente → BB - MATRIZ; condição com RECIBO → RECIBO); '
             'parcelas sem número repetido; vencimentos conforme a condição (folga de 3 dias; Aniger: OC 35 dias, fatura 28). '
             'Faturas entram até as 18h do próximo dia útil após o faturamento. Somente leitura: nada foi alterado no TeamDesk.</p>')
    txt = [assunto, '']
    if reinc:
        txt.append('JÁ REPORTADO E NÃO CORRIGIDO:')
        txt += [f"{p['nivel']} NF {p['nf']} ({p['cliente'][:30]}, pedidos {p['pedidos']}): {p['texto']} – reportado desde {p['primeiro_reporte']}" for p in reinc]
        txt.append('')
    txt.append('PENDÊNCIAS NOVAS:')
    txt += [f"{p['nivel']} NF {p['nf']} ({p['cliente'][:30]}, pedidos {p['pedidos']}): {p['texto']}" for p in novos] or ['Nenhuma.']
    if ignorados:
        txt += ['', 'IGNORADOS A PEDIDO (contam como OK):']
        txt += sorted({f"NF {g['nf']} ({g['cliente'][:30]}): {g['motivo'] or 'sem motivo informado'} – "
                       f"pedido por {g['pedido_por'] or '?'} em {g['data_excecao'] or '?'}" for g in ignorados})
    return assunto, '\n'.join(h), '\n'.join(txt)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--dias', type=int, default=10)
    ap.add_argument('--anterior')
    ap.add_argument('--excecoes')
    ap.add_argument('--estado', required=True)
    ap.add_argument('--html', required=True)
    ap.add_argument('--texto', required=True)
    a = ap.parse_args()
    agora = datetime.now(BRT)
    hoje = agora.date()
    anterior = json.load(open(a.anterior)) if a.anterior else None
    excecoes = carregar_excecoes(a.excecoes)
    problemas, info, ignorados, ok, total = auditar(a.dias, agora, excecoes)
    corrigidos = comparar(problemas, anterior, hoje, excecoes)
    # "corrigido" só para NF ainda dentro da janela (a que saiu da janela não é listada)
    assunto, htm, txt = montar(problemas, info, corrigidos, ok, total, a.dias, hoje, _nfs_janela(a.dias), ignorados)
    json.dump(dict(data=hoje.isoformat(), dias=a.dias, problemas=problemas), open(a.estado, 'w'), ensure_ascii=False, indent=1)
    open(a.html, 'w').write(htm)
    open(a.texto, 'w').write(txt)
    print(txt)
    print('ASSUNTO:', assunto)


_cache_nfs = None


def _nfs_janela(dias):
    """Todas as NFs faturadas na janela (para dizer 'corrigido' só do que ainda está na janela)."""
    global _cache_nfs
    if _cache_nfs is None:
        ps = td.consultar('Pedido', ['Nota Fiscal'], filtro=f'[Faturado em]>=Today()-Days({dias})')
        _cache_nfs = {'/'.join(nfs(p.get('Nota Fiscal'))) for p in ps}
    return _cache_nfs


if __name__ == '__main__':
    main()
```
