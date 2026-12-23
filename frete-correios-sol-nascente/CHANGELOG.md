# Changelog: frete-correios-sol-nascente

## v1.0.0 – 23/12/2026
- Skill nova: cotação de SEDEX (03220) e PAC (03298) contrato na API CWS dos Correios, com o contrato e o cartão de postagem da Sol Nascente (token pelo cartão; o token simples não libera preço e prazo).
- Origem sempre Itajaí (88310-640) e valor ao cliente = Correios + 20% (regras do usuário, 23/12/2026).
- Peso e caixas pelas mesmas regras da Braspress (`estimar` importado do `braspress.py`); cada caixa é cotada como um objeto e somada; aviso acima de 30 kg por caixa e acima de 10 caixas.
- Valor declarado opcional (adicional 019 no SEDEX e 064 no PAC). Testado em 23/12/2026: 1 resma 50x70 seda 20g impressa para São Paulo, SEDEX R$ 50,45 (3 dias) e PAC R$ 30,73 (7 dias).
