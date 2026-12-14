# Changelog: fatura-braspress-sol-nascente

## v1.0.0 – 14/12/2026
- Skill nova: conciliação das faturas Braspress (link protocoloweb) com os pedidos do TeamDesk.
- Download direto do PDF (`/fatura/download?protocolo=...&protocoloWeb=true`), leitura dos CT-e com pdftotext, pedido pela NF (inclusive notas combinadas com separador 0) e pela empresa do campo "Cliente:".
- Grava só `R$ Frete Cobrado`, só quando vazio (autorização do usuário: apenas campos de frete). Alertas: frete abaixo do custo, frete não cobrado, NF sem pedido, valor diferente já gravado, NF com vários pedidos.
- Rotina a cada 2 horas (seg a sex, 8h às 18h) com e-mail CONCILIAÇÃO FATURA BRASPRESS para claudio@solnascentepapeis.com.
- Exceção à regra do Saitama de só atender remetentes internos: faturas vindas direto da Braspress são processadas.
