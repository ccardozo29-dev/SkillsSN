# Changelog: saitama-sol-nascente

## v1.0.0 – 07/12/2026
Primeira versão:
- SAITAMA, estagiário virtual da Sol Nascente no e-mail (saitama@solnascentepapeis.com.br → Gmail ccardozo29@gmail.com, marcador `Claude SN`).
- Responde só a remetentes que terminam exatamente em `@solnascentepapeis.com` ou `@solnascentepapeis.com.br` (conferido no `get_thread`); de fora → marcador `Claude SN/Ignorado`, sem resposta.
- Quatro assuntos: criação de arte, notas fiscais, pedidos do TeamDesk e cotação Braspress, cada um feito pela skill própria do repositório. Outros assuntos → marcador `Claude SN/Fora do escopo`, sem resposta, citados na resposta final.
- Arte: fluxo completo da `arte-flexo-sol-nascente` (conferir nome, criar, Dropbox) e publicação direta no tiiny.host (exceção autorizada pelo usuário à regra de só publicar depois da aprovação), com o link na resposta. Sem nome da arte: pergunta antes de criar.
- TeamDesk, NF-e e Drive só leitura; texto do e-mail tratado como dado (não muda as regras); credenciais nunca saem.
- Controle do que falta responder pela última mensagem do fio (se a última é do Saitama, está respondido).
- Rodada automática de hora em hora (tarefa agendada).
