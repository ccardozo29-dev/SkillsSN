# SkillsSN

Skills do Claude da **Sol Nascente Papéis**, versionadas.

| Skill | Versão | Para que serve |
|---|---|---|
| [`teamdesk-sol-nascente`](teamdesk-sol-nascente/SKILL.md) | ver [`VERSION`](teamdesk-sol-nascente/VERSION) | Consultar e alterar o TeamDesk da empresa (banco 72265) pela API REST: pedidos, clientes, produção, estoque, compras e financeiro. |
| [`arte-flexo-sol-nascente`](arte-flexo-sol-nascente/SKILL.md) | ver [`VERSION`](arte-flexo-sol-nascente/VERSION) | Criar, revisar e entregar artes de papel de seda em flexografia: repetição que fecha no cilindro (fechamentos x cores; padrão 330/420 mm), cores Pantone Solid Coated e PDF no padrão da empresa (ficha técnica + folha) que abre no CorelDRAW 2019. |
| [`verificacao-pedidos-sol-nascente`](verificacao-pedidos-sol-nascente/SKILL.md) | ver [`VERSION`](verificacao-pedidos-sol-nascente/VERSION) | Conferir pedidos do TeamDesk em busca de inconsistências. Verificação 1: ordem de compra do cliente (OC) × pedido (prazo × Previsão OC, itens, preços, unidades, CNPJ, endereços, pagamento e frete). Verificação 2: consistência interna. Verificação 3: pedidos de saldo × pedido pai (e avós) × OC original. Rotina de hora em hora com e-mail por pedido novo. |
| [`conferencia-nfe-sol-nascente`](conferencia-nfe-sol-nascente/SKILL.md) | ver [`VERSION`](conferencia-nfe-sol-nascente/VERSION) | Conferir as NF-e emitidas (XML do Campus, via Google Drive) contra o(s) pedido(s) do TeamDesk: cliente, itens, preços, unidades (resma = 400 folhas), frete CIF/FOB, transportadora, peso, IBS/CBS e duplicatas × faturas (com prazo para os boletos serem lançados). Varredura automática de hora em hora, com e-mail por nota. Auditoria das faturas dos pedidos faturados (terças e sextas, últimos 10 dias, destaca o que já foi reportado e não corrigido; situações que a equipe manda ignorar contam como OK). |
| [`frete-braspress-sol-nascente`](frete-braspress-sol-nascente/SKILL.md) | ver [`VERSION`](frete-braspress-sol-nascente/VERSION) | Cotar frete na Braspress pela API (tabela negociada), por pedido do TeamDesk ou avulso: peso do papel + caixas (51 × 41 × 8 cm, 1 a cada 500 folhas 50x70), origem sempre Itajaí (fábrica) e dois valores (Braspress e cliente com +20%). |
| [`frete-correios-sol-nascente`](frete-correios-sol-nascente/SKILL.md) | ver [`VERSION`](frete-correios-sol-nascente/VERSION) | Cotar SEDEX e PAC contrato na API dos Correios (contrato e cartão de postagem da Sol Nascente), por pedido do TeamDesk ou avulso: mesmas regras de peso e caixas da Braspress, cada caixa como um objeto (até 30 kg), origem sempre Itajaí e dois valores (Correios e cliente com +20%), com prazo. |
| [`fatura-braspress-sol-nascente`](fatura-braspress-sol-nascente/SKILL.md) | ver [`VERSION`](fatura-braspress-sol-nascente/VERSION) | Conciliar as faturas da Braspress (e-mail com link protocoloweb, inclusive vindo direto da Braspress para o Saitama) com os pedidos do TeamDesk: baixa o PDF, acha o pedido de cada NF, grava o custo em "R$ Frete Cobrado" (só esse campo, só se vazio) e manda o relatório CONCILIAÇÃO FATURA BRASPRESS. Rotina a cada 2 horas nos dias úteis. |
| [`saitama-sol-nascente`](saitama-sol-nascente/SKILL.md) | ver [`VERSION`](saitama-sol-nascente/VERSION) | SAITAMA, o estagiário virtual no e-mail: lê o marcador "Claude SN" do Gmail e responde, só à equipe (@solnascentepapeis.com / .com.br, mais a exceção arthurnunisc@gmail.com), qualquer pedido de trabalho: artes (Dropbox e tiiny.host), NF-e e DANFE, guia (DAE) de ICMS antecipado do CE pelo SITRAM, pedidos e clientes do TeamDesk, orçamento, frete nos Correios e na Braspress (sempre as duas opções) e rastreamento, estoque, documentos e relatórios. Só leitura nos sistemas. Rodada de hora em hora. |

## Estrutura

```
<skill>/
  SKILL.md      # a skill (fonte única: os scripts ficam embutidos nela)
  VERSION       # versão atual (MAJOR.MINOR.PATCH)
  CHANGELOG.md  # o que mudou em cada versão
```

## Versionamento

- **MAJOR**: muda o padrão de entrega (layout da ficha, nome do arquivo, formato do PDF).
- **MINOR**: regra nova ou função nova no `ficha.py`.
- **PATCH**: correção, ajuste de texto, cor Pantone nova no `PANTONE_LAB`.

Cada versão é um commit em `main` com a mensagem `<skill>: vX.Y.Z – resumo`. Para achar uma versão antiga, procure essa mensagem no histórico (ou crie um *Release* no GitHub a partir do commit, se quiser um ZIP fixo).

## Instalar no Claude

Na conta do Claude fica só o **carregador** de cada skill (`<skill>/CARREGADOR.md`, salvo como o `SKILL.md` da skill na conta). Ao ser usado, ele baixa este repositório e segue o `SKILL.md` completo, então toda sessão usa a última versão publicada aqui, sem reenviar ZIPs. Depois de uma mudança no repositório, basta o push: a conta não precisa ser atualizada (só se o carregador mudar).
