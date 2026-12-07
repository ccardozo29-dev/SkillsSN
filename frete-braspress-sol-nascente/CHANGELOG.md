# Changelog: frete-braspress-sol-nascente

## v1.0.0 – 07/12/2026
Primeira versão:
- Cotação na API REST oficial da Braspress (`/v1/cotacao/calcular/json`, HTTP Basic) com o script `braspress.py`, por pedido do TeamDesk (`cotar_pedido`) ou avulsa (`estimar` + `cotar`).
- Sempre dois valores: frete Braspress e valor ao cliente com +20% (impostos da NF e risco do CIF).
- Peso estimado = papel (folhas × área × gramatura; RESMA = 400, MIL = 1000) + caixas de 51 × 41 × 8 cm, 1 caixa a cada 500 folhas 50x70 (folhas menores pela área equivalente). Peso da caixa vazia estimado em 0,35 kg (a confirmar).
- Origem pelo "Faturar por": Itajaí 88310-640 (Matriz e Fibra) ou Novo Hamburgo 93510-205 (Filial NH).
- Tratamento de erros 401 (usuário de API recusado) e 403 (bloqueio por excesso de tentativas), sem repetir a chamada.
- Estimativa de peso testada com pedidos reais do TeamDesk; chamada à API testada só com resposta simulada (o login informado foi recusado pela Braspress com 401).
