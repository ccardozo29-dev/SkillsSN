---
name: teamdesk-sol-nascente
description: "Use para consultar ou alterar o TeamDesk da Sol Nascente Papéis (banco 72265): pedidos, clientes, itens, OPs, clichês, faturas, estoque, compras e demais tabelas, pela API REST."
---

# TeamDesk: Sol Nascente Papéis (carregador)

Esta skill é só um carregador. A versão completa e sempre atualizada fica no GitHub, no repositório público `ccardozo29-dev/SkillsSN` (regra do usuário, 02/12/2026: toda sessão usa a última versão do GitHub). Nunca trabalhe com uma cópia antiga.

## Antes de qualquer passo
1. Traga a última versão do repositório para o workspace:
   ```bash
   if [ -d /home/claude/SkillsSN/.git ]; then git -C /home/claude/SkillsSN pull -q --ff-only; else git clone -q --depth 1 https://github.com/ccardozo29-dev/SkillsSN /home/claude/SkillsSN; fi
   cat /home/claude/SkillsSN/teamdesk-sol-nascente/VERSION
   ```
2. Leia o arquivo `/home/claude/SkillsSN/teamdesk-sol-nascente/SKILL.md` **inteiro** com a ferramenta Read (é grande: leia em partes, com offset e limit, até o fim) e siga-o como as instruções desta skill. Os scripts embutidos nele (`ficha.py`, `teamdesk.py` etc.) são extraídos desse arquivo, nunca de uma cópia antiga.
3. Se o GitHub não responder (clone ou pull falhou), avise o usuário em uma linha e pergunte se ele quer seguir mesmo assim. Não invente regras de memória.

## Para mudar a skill
Edite `teamdesk-sol-nascente/SKILL.md` no repositório, siga o `CLAUDE.md` do repositório (VERSION, CHANGELOG, commit `<skill>: vX.Y.Z – resumo`) e faça push para `main`. Este carregador na conta do Claude não precisa ser atualizado: a próxima sessão já baixa a versão nova.
