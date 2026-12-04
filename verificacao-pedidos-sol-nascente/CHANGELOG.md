# Changelog: verificacao-pedidos-sol-nascente

## v1.5.0 – 04/12/2026
- Verificação 3 (pedido de saldo): quando o pedido tem `Saldo` = Sim (ou `Pedido Pai`), sobe pela cadeia de pais até o pedido original (saldo do saldo incluído) e junta todos os saldos do original. Confere cadeia (Saldo sem Pedido Pai é ❌), cliente/CNPJ iguais aos do pai, unidade e preço de cada item iguais aos do pai (ou do ancestral que tenha o item) e iguais em toda a família, e `Previsão OC` igual à do pai (⚠️ se diferente).
- Verificação 1 dos saldos com a soma da família (original + saldos, sem cancelados) contra a OC: faltar ou sobrar quantidade é ❌. Saldo sem OC própria usa a OC do pai.
- `verifica_pedido.py`: novas funções `familia`, `consolidado`, `verifica_saldo` e `tabela_familia`; `coletar` monta `d['familia']` e `resumo` mostra a tabela da família.

## v1.4.0 – 03/12/2026
- Reajuste de preço: o pedido pode ficar acima da OC em até 10% (reajuste informado ao cliente, que manda a OC com o preço antigo): ✅ com o percentual informado, fora das Observações. Mais de 10% acima, ou qualquer valor abaixo da OC: ❌. Diferença de total explicada só por arredondamento de quantidade e/ou reajuste de até 10%: ℹ️.

## v1.3.0 – 03/12/2026
- Regra de quantidade: milheiro e resma só em múltiplos de 0,5; KG só inteiro. Na verificação 1, a quantidade da OC é arredondada para cima (0,2/0,3 MIL → 0,5; 2,7 MIL → 3; 5,1 MIL → 5,5) antes de comparar: pedido igual ao arredondado é ✅, e a diferença de total causada só pelo arredondamento é ℹ️. Na verificação 2, item fora da regra é ❌.

## v1.2.1 – 02/12/2026
- Unidade do item: conferir só o campo `Unid`. `U.M.` é a unidade padrão do produto e pode mudar no pedido; diferença entre `U.M.` e `Unid` não é apontada.

## v1.2.0 – 02/12/2026
- Verificação 2 (consistência interna) para todo pedido, com ou sem OC: `vp.consistencia(d)`.
- Rotina automática de hora em hora: pedidos novos desde 02/12/2026, controle por relatório em `SolNascente/Pedidos-Conferencias` no Drive, reconferência quando a OC é anexada depois.
- E-mail por pedido para claudio@solnascentepapeis.com.br: `PEDIDO <nº> / CONSISTENCIA OK` ou `PEDIDO <nº> / OBSERVAR INCONSISTENCIAS`.
- `vp.pedidos_desde(ano, mes, dia)`; pedido interno ou AMOSTRA aceita preço zero.

## v1.1.0 – 02/12/2026
- Prazo: a data de entrega da OC é conferida contra `Previsão OC` (campo onde o comercial lança o prazo pedido pelo cliente), e não mais contra `Prazo Cliente`.
- `Previsão` (produção) e `Prazo Cliente` (entrega) são calculados pelo sistema: não são divergência; quando o `Prazo Cliente` cai depois da data da OC, sai como informação (ℹ️) para o comercial avaliar.
- Condição de pagamento conferida contra `Condições` (prazos) e `Pagamento` (forma).

## v1.0.0 – 25/11/2026
Primeira versão:
- Verificação 1 (OC): compara a ordem de compra anexada no campo `Anexar OC` com o pedido: CNPJ do cliente e empresa fornecedora, prazo (× `Prazo Cliente`), itens (casamento por conteúdo, quantidade, unidade de medida, preço unitário e total), endereços, condição de pagamento e frete CIF/FOB.
- Script `verifica_pedido.py` (somente leitura): localiza o pedido pelo número curto, lê todas as colunas de Pedido, Itens e Cliente, baixa a OC e extrai o texto (ou gera imagens das páginas quando a OC é escaneada).
- Resposta padronizada: veredito, tabela de conferência, tabela de itens e lista do que corrigir.
