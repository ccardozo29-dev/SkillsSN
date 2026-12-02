---
name: arte-flexo-sol-nascente
description: "Use ao criar, revisar ou entregar artes de papel de seda em flexografia para a Sol Nascente Papéis: repetição que fecha no cilindro (fechamentos x cores; padrão 330/420 mm), cores Pantone Solid Coated e PDF no padrão da empresa (ficha técnica + folha)."
---

# Artes flexo: Sol Nascente Papéis (carregador)

Esta skill é só um carregador. A versão completa e sempre atualizada fica no GitHub, no repositório público `ccardozo29-dev/SkillsSN` (regra do usuário, 02/12/2026: toda sessão usa a última versão do GitHub). Nunca trabalhe com uma cópia antiga.

## Antes de qualquer passo
1. Traga a última versão do repositório para o workspace:
   ```bash
   if [ -d /home/claude/SkillsSN/.git ]; then git -C /home/claude/SkillsSN pull -q --ff-only; else git clone -q --depth 1 https://github.com/ccardozo29-dev/SkillsSN /home/claude/SkillsSN; fi
   cat /home/claude/SkillsSN/arte-flexo-sol-nascente/VERSION
   ```
2. Leia o arquivo `/home/claude/SkillsSN/arte-flexo-sol-nascente/SKILL.md` **inteiro** com a ferramenta Read (é grande: leia em partes, com offset e limit, até o fim) e siga-o como as instruções desta skill. Os scripts embutidos nele (`ficha.py`, `teamdesk.py` etc.) são extraídos desse arquivo, nunca de uma cópia antiga.
3. Se o GitHub não responder (clone ou pull falhou), avise o usuário em uma linha e pergunte se ele quer seguir mesmo assim. Não invente regras de memória.

## Para mudar a skill
Edite `arte-flexo-sol-nascente/SKILL.md` no repositório, siga o `CLAUDE.md` do repositório (VERSION, CHANGELOG, commit `<skill>: vX.Y.Z – resumo`) e faça push para `main`. Este carregador na conta do Claude não precisa ser atualizado: a próxima sessão já baixa a versão nova.
