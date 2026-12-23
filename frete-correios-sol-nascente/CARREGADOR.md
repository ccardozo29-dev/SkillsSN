---
name: frete-correios-sol-nascente
description: "Use quando o usuário pedir cálculo ou cotação de frete nos Correios (SEDEX ou PAC contrato), por pedido do TeamDesk ou por CEP, formato, quantidade e gramatura: estima o peso do papel mais as caixas (mesmas regras da Braspress), cota cada caixa na API dos Correios com o contrato da Sol Nascente e devolve o valor Correios, o valor ao cliente (+20%) e o prazo."
---

# Frete Correios: Sol Nascente Papéis (carregador)

Esta skill é só um carregador. A versão completa e sempre atualizada fica no GitHub, no repositório público `ccardozo29-dev/SkillsSN` (regra do usuário, 02/12/2026: toda sessão usa a última versão do GitHub). Nunca trabalhe com uma cópia antiga.

## Antes de qualquer passo
1. Traga a última versão do repositório para o workspace:
   ```bash
   if [ -d /home/claude/SkillsSN/.git ]; then git -C /home/claude/SkillsSN pull -q --ff-only; else git clone -q --depth 1 https://github.com/ccardozo29-dev/SkillsSN /home/claude/SkillsSN; fi
   cat /home/claude/SkillsSN/frete-correios-sol-nascente/VERSION
   ```
2. Leia o arquivo `/home/claude/SkillsSN/frete-correios-sol-nascente/SKILL.md` **inteiro** com a ferramenta Read e siga-o como as instruções desta skill. Os scripts `correios.py` e `braspress.py` (este da `frete-braspress-sol-nascente`) são extraídos do repositório, nunca de uma cópia antiga.
3. Se o GitHub não responder (clone ou pull falhou), avise o usuário em uma linha e pergunte se ele quer seguir mesmo assim. Não invente regras de memória.

## Para mudar a skill
Edite `frete-correios-sol-nascente/SKILL.md` no repositório, siga o `CLAUDE.md` do repositório (VERSION, CHANGELOG, commit `<skill>: vX.Y.Z – resumo`) e faça push para `main`. Este carregador na conta do Claude não precisa ser atualizado: a próxima sessão já baixa a versão nova.
