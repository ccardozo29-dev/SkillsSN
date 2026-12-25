# Changelog: conferencia-nfe-sol-nascente

## 1.14.0 (25/12/2026)
- Auditoria das faturas: exceções pedidas pela equipe (regra do usuário; caso NF 7162 e 7163, JM Gerenciadora de Hotelaria Guaratuba). A situação ignorada passa a contar como OK: sai das pendências, do "já reportado e não corrigido" e da seção "fora da janela", e aparece só numa linha cinza "Ignorados a pedido", com motivo, quem pediu e data. Lista em `Auditoria faturas - excecoes.json` na pasta `Auditoria-Faturas` do Drive (um arquivo novo com a lista inteira a cada mudança); vale para a nota inteira ou só para um tipo de problema. Novo parâmetro `--excecoes` no `auditoria_faturas.py`.

## 1.13.0 (17/12/2026)
- Nova rotina "Auditoria periódica das faturas" (terças e sextas, 11h): pedidos faturados nos últimos 10 dias, agrupados por NF, com as regras de faturas (soma com tolerância de R$ 1,00, banco emissor e RECIBO, parcela repetida, vencimentos × condição, nota sem fatura depois do prazo). Um relatório por e-mail para claudio@solnascentepapeis.com com cópia para mirian.silva@solnascentepapeis.com. Histórico em `SolNascente/Auditoria-Faturas` no Drive: problema que já saiu num relatório anterior e continua aparecendo vai destacado como "já reportado e não corrigido", com a data do primeiro reporte; o que sumiu aparece como corrigido. Script `auditoria_faturas.py` no fim da skill.

## 1.12.0 (17/12/2026)
- Valores próximos são OK: no financeiro (pago antecipado + faturas × total da nota, fatura × duplicata, total devido × faturas, duplicatas sem fatura × valor pago), diferença de centavos, até R$ 1,00 (`TOL_FIN`), deixa de ser divergência ou atenção e fica só anotada no detalhe (casos reais: NF 7061, R$ 0,10; NF 20983, R$ 0,70).
- RECIBO: quando a "Condições" do pedido diz RECIBO, não se gera boleto bancário e só se aguarda o depósito em conta. A fatura lançada com emissor `RECIBO` passa a ser OK; fatura com outro emissor nesse caso é atenção (casos reais: NF 21041 Haco, NF 20984 Veste).

## 1.11.0 (09/12/2026)
- Inscrição estadual: nota × pedido comparadas só pelos dígitos, sem zeros à esquerda. Diferença apenas de um zero à frente ("0258487500" × "258487500") ou de pontuação ("258.487.500") é ignorada (OK, sem atenção).

## 1.10.0 (09/12/2026)
- Script do servidor `enviar_nfe_gdrive.ps1` guardado na skill (seção "Envio dos XMLs ao Drive"), com o histórico: v2 (robocopy para o G:, Google Drive para computador) e v3 (rclone pela API do Google Drive, sem depender do G: nem de sessão aberta; compara pelo MD5; janela de 30 dias; linha de log por execução; modo -Teste) e o passo a passo de instalação.

## 1.9.0 (09/12/2026)
- Nota pedida em PDF: DANFE gerada do XML do Drive com o `danfe.py` (skill saitama) e a biblioteca `brazilfiscalreport`, que passa a ser instalada por padrão junto com `requests` e `pdfplumber`.

## 1.8.0 (09/12/2026)
- Busca das notas no Drive: além da busca pela árvore inteira (`ancestors`), a rotina lista as pastas de cada empresa e do mês (atual e, até o dia 10, o anterior) por `parentId`, e junta os resultados. Em 09/12/2026 a busca por `ancestors` deixou de mostrar os XMLs novos e 13 notas (Fibra 7115 a 7124, Matriz 21099 a 21101) ficaram dias sem conferência.
- Conferência de lacunas: a numeração de cada empresa é sequencial; número faltando, ou pedido no TeamDesk com nota maior que a última do Drive, é procurado antes de concluir e, se não estiver no Drive, é avisado (falha do script de cópia do servidor).
- Transportadora: pedido de retirada ("O PRÓPRIO") com a nota também dizendo "O PRÓPRIO" deixa de ser atenção (caso real: NF 7122).

## 1.7.1 (09/12/2026)
- Campo "Nota Fiscal" do pedido com mais de uma nota: como o campo é numérico, os números são gravados juntos separados por um 0 ("21085021086" = NF 21085 e 21086, pedido 23410). A conferência lê as notas e aceita qualquer uma delas, sem apontar divergência.

## 1.7.0 (04/12/2026)
- Nomes de produto: OC, pedido e nota usam nomes diferentes, mas parecidos. Nota com nome genérico (sem ano) e pedido com ano ("MAEVE 14X80 CM 20GRM" × "MAEVE 2025 14X80") é OK; se a nota traz o ano, o pedido precisa ter o mesmo ano (divergência). Gramatura só num dos lados é OK; nos dois e diferente é divergência. Formato nos dois e diferente é divergência. O casamento dos itens passa a usar o formato.
- Número de pedido com espaço digitado por engano nas observações ("PEDIDO 23541 23442 23551 2 3491") é lido como 23491 e aparece só como informação (caso real: NF 21088).
- Campos "Nota Fiscal" e "Faturado em" vazios no pedido = ainda não digitados: informação até as 18h do próximo dia útil, relatório com `AGUARDANDO NF` e a nota é reconferida em todo agendamento; depois do prazo vira atenção. Reconferência com o mesmo resultado não manda e-mail nem publica relatório.
- Pedido de saldo (pedido principal reduzido por falta de material; o saldo completa a OC e é entregue depois): explicado na skill e mostrado como informação, com o pedido principal.

## 1.6.1 (03/12/2026)
- Transportadora: "BATISTENSE" é o nome fantasia da SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA. Pedido com BATISTENSE e nota com Souza & Clemes (ou o contrário) conferem como a mesma transportadora; "CIF NH" também aceita BATISTENSE na nota.

## 1.6.0 (03/12/2026)
- Fibra (Simples Nacional) fica no Simples para o IBS/CBS (pagos no DAS, sem regime regular). As notas da Fibra deixam de ser conferidas pelas alíquotas do regime normal (0,1% / 0,9%) e passam a ser conferidas pelo grupo do Simples da NT 2026.005 (gTribSN, alíquota efetiva): grupo do regime normal é informação até 13/12/2026, atenção de 14/12/2026 a 28/02/2027 e divergência a partir de 01/03/2027 (obrigação do Simples na NF-e). Com o grupo do Simples: contas por item, cAtivSN e totais. Chave `SIMPLES_REGIME_REGULAR` no script, caso a Fibra opte pelo regime regular no futuro.
- Testada com as NF 7103 (Fibra) e 21083 (matriz) e com variações da 7103 em 15/12/2026, 02/03/2027 e com o grupo gTribSN.

## 1.5.0 (02/12/2026)
- Nota com vários pedidos nas observações ("PEDIDO 23535 23558 23499"): todos são buscados e a nota é conferida contra a soma deles (itens, totais, frete, peso e faturas); situação e nº da NF conferidos em cada pedido. Assunto do e-mail traz todos: `NF: 21072 / PEDIDOS: 23535, 23558, 23499 / ...`.
- Transportadora: "CIF NH" = SOUZA & CLEMES TRANSPORTE DE CARGAS LTDA (tabela de apelidos). "Coleta por: O PRÓPRIO" junto com uma transportadora não é mais lido como retirada pelo cliente; outra transportadora em "Coleta por" aparece como redespacho (informação).
- Faturas: entram no TeamDesk no fim do dia da emissão (~18h) ou no próximo dia útil. Até as 18h do próximo dia útil, nota sem fatura é "aguardando faturas" (informação, sem divergência); o relatório leva `AGUARDANDO FATURAS` no nome e a rotina reconfere a nota depois do prazo.
- Unidades: RES = RESMA; 1 RESMA = 400 unidades (folhas) e 1 MILHEIRO = 1000. Nota e pedido em unidades diferentes são convertidos antes de comparar quantidade e preço.
- Duas notas do mesmo lote com o mesmo pedido: divergência "possível nota em duplicidade" (caso real: NF 21080 e 21081, pedido 23554).
- Rotina: se a busca do Drive vier vazia em horário de faturamento, repetir uma vez antes de concluir que não há nota nova (o Drive demora a indexar XMLs recém-copiados).
- Validada com as NF 7102 e 21069 a 21082 (02/12/2026).

## 1.4.0 (01/12/2026)
- Conferência do IBS/CBS (reforma tributária) nas notas emitidas a partir de 2026: grupo presente em cada item e nos totais, CST × cClassTrib, alíquotas do ano (2026: CBS 0,9%, IBS estadual 0,1%, municipal 0%), contas base × alíquota, soma dos itens × totais e base de cálculo com o frete cobrado na nota (base sem o frete é atenção).

## 1.3.0 (01/12/2026)
- Banco emissor dos boletos pela regra da empresa: "Faturar por" FIBRA → BB - FIBRA; SOL NASCENTE (matriz ou filial) → BB - MATRIZ. Emissor diferente passa de atenção para divergência, e a conferência aparece também quando está certa.

## 1.2.0 (01/12/2026)
- Assunto do e-mail passa a trazer o pedido: `NF: <nº> / PEDIDO: <nº> / VERIFICAÇÃO OK` ou `... / CHECAR OBSERVAÇÕES`.

## 1.1.1 (01/12/2026)
- HTML do e-mail mais enxuto (tabela simples com borda), cerca de 4 KB por nota.

## 1.1.0 (01/12/2026)
- Frete CIF/FOB e transportadora conferidos sempre (usa o padrão do cliente quando o pedido está vazio); troca de CIF/FOB ou de transportadora é divergência; frete cobrado em pedido FOB é atenção; retirada pelo cliente aceita nota sem transportadora.
- E-mail por nota para claudio@solnascentepapeis.com.br, assunto "NF: <nº> / VERIFICAÇÃO OK" ou "NF: <nº> / CHECAR OBSERVAÇÕES" (opção `--emails` gera assunto, HTML e texto).
- O relatório no Drive só é publicado depois do envio do e-mail (falha no e-mail = nota volta na próxima hora).

## 1.0.0 (01/12/2026)
- Primeira versão: conferência da NF-e (XML do Campus) × pedido, itens e faturas do TeamDesk.
- Varredura do Google Drive (`SolNascente/NFe`), relatório por nota em `NFe/Conferencias` como controle.
- Validada com as notas 7095 a 7101 da Fibra (01/12/2026): achou forma de pagamento "vale combustível" (7096), IE incompleta no cadastro (7097) e boletos emitidos pelo BB – Matriz num pedido da Fibra (7098).
