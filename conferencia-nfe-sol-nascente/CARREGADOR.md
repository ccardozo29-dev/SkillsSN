---
name: conferencia-nfe-sol-nascente
description: "Use para conferir as NF-e emitidas pela Sol Nascente Papéis e pela Fibra Papéis contra o pedido do TeamDesk (cliente, itens, preços, frete CIF/FOB, transportadora, peso, IBS/CBS, duplicatas × faturas/boletos), seja na varredura automática do Google Drive (de hora em hora, com e-mail por nota) ou quando o usuário enviar um XML de nota."
---

# Conferência de NF-e: Sol Nascente Papéis (carregador)

Esta skill é só um carregador. A versão completa e sempre atualizada fica no GitHub, no repositório público `ccardozo29-dev/SkillsSN` (regra do usuário, 02/12/2026: toda sessão usa a última versão do GitHub). Nunca trabalhe com uma cópia antiga.

## Antes de qualquer passo
1. Traga a última versão do repositório para o workspace:
   ```bash
   if [ -d /home/claude/SkillsSN/.git ]; then git -C /home/claude/SkillsSN pull -q --ff-only; else git clone -q --depth 1 https://github.com/ccardozo29-dev/SkillsSN /home/claude/SkillsSN; fi
   cat /home/claude/SkillsSN/conferencia-nfe-sol-nascente/VERSION
   ```
2. Leia o arquivo `/home/claude/SkillsSN/conferencia-nfe-sol-nascente/SKILL.md` **inteiro** com a ferramenta Read (é grande: leia em partes, com offset e limit, até o fim) e siga-o como as instruções desta skill. Os scripts embutidos nele (`conferir_nfe.py`, `teamdesk.py` etc.) são extraídos desse arquivo, nunca de uma cópia antiga.
3. Se o GitHub não responder (clone ou pull falhou), avise o usuário em uma linha e pergunte se ele quer seguir mesmo assim. Não invente regras de memória.

## Para mudar a skill
Edite `conferencia-nfe-sol-nascente/SKILL.md` no repositório, siga o `CLAUDE.md` do repositório (VERSION, CHANGELOG, commit `<skill>: vX.Y.Z – resumo`) e faça push para `main`. Este carregador na conta do Claude não precisa ser atualizado: a próxima sessão já baixa a versão nova.
