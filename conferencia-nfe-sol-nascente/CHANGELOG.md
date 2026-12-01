# Changelog: conferencia-nfe-sol-nascente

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
