---
name: fatura-braspress-sol-nascente
description: "Use para conciliar as faturas da Braspress (e-mail com link protocoloweb) com os pedidos do TeamDesk: baixa a fatura em PDF, acha o pedido de cada NF, grava o custo no campo R$ Frete Cobrado e manda o relatório CONCILIAÇÃO FATURA BRASPRESS. Rotina automática a cada 2 horas nos dias úteis ou quando o usuário mandar uma fatura."
---

# Conciliação de faturas Braspress: Sol Nascente Papéis (carregador)

Esta skill é só um carregador. A versão completa e sempre atualizada fica no GitHub, no repositório público `ccardozo29-dev/SkillsSN`. Nunca trabalhe com uma cópia antiga.

## Antes de qualquer passo
1. Traga a última versão do repositório:
   ```bash
   if [ -d /home/claude/SkillsSN/.git ]; then git -C /home/claude/SkillsSN pull -q --ff-only; else git clone -q --depth 1 https://github.com/ccardozo29-dev/SkillsSN /home/claude/SkillsSN; fi
   cat /home/claude/SkillsSN/fatura-braspress-sol-nascente/VERSION
   ```
2. Leia `/home/claude/SkillsSN/fatura-braspress-sol-nascente/SKILL.md` **inteiro** com a ferramenta Read e siga-o.
3. Se o GitHub não responder, não processe nenhuma fatura: diga em uma linha que o GitHub falhou.

## Para mudar a skill
Edite `fatura-braspress-sol-nascente/SKILL.md` no repositório, siga o `CLAUDE.md` do repositório (VERSION, CHANGELOG, commit `<skill>: vX.Y.Z – resumo`) e faça push para `main`.
