# Changelog: frete-braspress-sol-nascente

## v1.3.0 – 09/12/2026
- Correção: `cotar_pedido` usa o **Total Itens** como valor da mercadoria (o Total Pedido já inclui o R$ Frete orçado e inflava o seguro/ad valorem).
- Nova seção "Comparar com o frete orçado": campo `R$ Frete`, tabela orçado × Braspress × meta (+20%), consulta dos últimos pedidos Braspress.

## v1.2.2 – 09/12/2026
- O login de API é da Fibra (CNPJ 03.989.879/0001-34); a Sol Nascente não tem acesso via API, mas as duas compartilham a mesma tabela de fretes. Pedidos de ambas são cotados com esse login, e o aviso "faturado pela Fibra" (que estava invertido) saiu.

## v1.2.1 – 07/12/2026
- Correção: o firewall da Braspress devolvia 403 para o User-Agent padrão do Python (`python-requests`); o script agora manda `User-Agent: SolNascente-Cotacao/1.0`. Primeira cotação real feita com sucesso (usuário de API `..._PRD`).
- Mensagens de erro 401/403 corrigidas (o 403 era confundido com bloqueio por senha errada).

## v1.2.0 – 07/12/2026
- Papel impresso pesa +1 g/m² (seda 20 g impressa → 21 g). Nos pedidos do TeamDesk, item com "Cores" preenchido (e diferente de "SEM IMPRESSÃO") conta como impresso; na cotação avulsa, `impresso=True`.
- Cotação avulsa sem valor da mercadoria: estimar pelo preço de itens parecidos no TeamDesk e avisar.

## v1.1.0 – 07/12/2026
- Origem sempre Itajaí (CEP 88310-640, onde fica a fábrica), qualquer que seja o "Faturar por". Novo Hamburgo é só unidade comercial: deixou de ser origem automática dos pedidos da Filial NH e só é usado se o usuário pedir (`cep_origem=bp.CEP_NH`).
- Mensagem clara quando falta o CNPJ remetente (`BRASPRESS_CNPJ`).

## v1.0.0 – 07/12/2026
Primeira versão:
- Cotação na API REST oficial da Braspress (`/v1/cotacao/calcular/json`, HTTP Basic) com o script `braspress.py`, por pedido do TeamDesk (`cotar_pedido`) ou avulsa (`estimar` + `cotar`).
- Sempre dois valores: frete Braspress e valor ao cliente com +20% (impostos da NF e risco do CIF).
- Peso estimado = papel (folhas × área × gramatura; RESMA = 400, MIL = 1000) + caixas de 51 × 41 × 8 cm, 1 caixa a cada 500 folhas 50x70 (folhas menores pela área equivalente). Peso da caixa vazia estimado em 0,35 kg (a confirmar).
- Origem pelo "Faturar por": Itajaí 88310-640 (Matriz e Fibra) ou Novo Hamburgo 93510-205 (Filial NH).
- Tratamento de erros 401 (usuário de API recusado) e 403 (bloqueio por excesso de tentativas), sem repetir a chamada.
- Estimativa de peso testada com pedidos reais do TeamDesk; chamada à API testada só com resposta simulada (o login informado foi recusado pela Braspress com 401).
