---
name: frete-braspress-sol-nascente
description: Use quando o usuário pedir cálculo ou cotação de frete na Braspress (por pedido do TeamDesk ou por CEP, formato, quantidade e gramatura): estima o peso do papel mais as caixas, cota na API da Braspress com a tabela negociada e devolve o valor Braspress e o valor ao cliente (+20%).
---

# Frete Braspress: Sol Nascente Papéis

Cota frete na Braspress pela API REST oficial (`POST https://api.braspress.com/v1/cotacao/calcular/json`, HTTP Basic), com a tabela negociada da Sol Nascente. Documentação: https://api.braspress.com/home. **Só lê o TeamDesk**: gravar o frete no pedido só com pedido explícito do usuário (ver "Gravar no TeamDesk").

## Credenciais e rede
- `BRASPRESS_USUARIO` e `BRASPRESS_SENHA` no documento privado do Projeto `claude/credenciais.md` (`project_read`), carregados nas variáveis de ambiente. Nunca gravar em arquivo da skill nem do repositório (o SkillsSN é público), nem repetir na resposta.
- CNPJ remetente: `BRASPRESS_CNPJ` (se faltar, usa o usuário quando ele for um CNPJ). Precisa estar cadastrado na Braspress.
- **O acesso à API é da Fibra** (CNPJ 03.989.879/0001-34). A Sol Nascente não tem acesso via API na Braspress, mas as duas empresas compartilham a mesma tabela de fretes (informado pelo usuário em 09/12/2026). Por isso todo pedido, seja Sol Nascente ou Fibra, é cotado com o login da Fibra e o valor vale para os dois, sem aviso.
- Rede: `api.braspress.com` (e `hml-api.braspress.com`, homologação) precisam estar liberados no Claude. Erro de conexão ou 403 do proxy = domínio não liberado nesta conversa: avisar o usuário.
- Usuário de API: `03989879000134_PRD` (o login do portal, só o CNPJ, é recusado com 401). Os usuários de API são fornecidos pela filial de atendimento Braspress.
- **HTTP 401 "Authentication failed"** = usuário/senha de API recusados: avisar o usuário e não repetir.
- **HTTP 403 em página HTML do nginx** = o firewall da Braspress barrou a requisição pelo User-Agent (o padrão `python-requests` é bloqueado). O script manda `User-Agent: SolNascente-Cotacao/1.0`; com `curl` também passa. Não é problema de senha.

## Regras (do usuário, 07/12/2026)
1. **Dois valores, sempre:** o frete devolvido pela Braspress e o **valor ao cliente = Braspress + 20%** (cobre impostos da nota fiscal e os riscos do frete CIF). Mostrar os dois.
2. **Peso = papel + embalagem.** Papel: folhas × área da folha (m²) × gramatura (g/m²) ÷ 1000. Conversões: 1 RESMA = 400 folhas, 1 MIL = 1000 folhas; unidade KG = o próprio peso. Gramatura vem do substrato ("SEDA 20grm" → 20). **Papel impresso pesa +1 g/m²** (regra do usuário, 07/12/2026: seda 20 g com impressão → calcular com 21 g); sem impressão, a gramatura do substrato. No pedido do TeamDesk, o item é impresso quando o campo "Cores" está preenchido e não diz "SEM IMPRESSÃO".
3. **Caixas:** caixa de papelão **51 × 41 × 8 cm**; **1 caixa a cada 500 folhas** de 50x70 (a resma é dobrada uma vez). Folhas menores contam pela área equivalente de 50x70 (ex.: 1000 folhas 30x70 = 600 equivalentes = 2 caixas). Folha maior que 50x70: conta 500 folhas por caixa e avisa para confirmar. Volumes = nº de caixas; a cubagem vai com as medidas da caixa.
4. **Peso da caixa vazia: 0,35 kg por caixa (estimativa, ainda não confirmada pelo usuário).** Quando o usuário informar o peso real, trocar `CAIXA_PESO_KG` e subir a versão.
5. **Origem: sempre Itajaí, CEP 88310-640** (a fábrica fica em Itajaí), qualquer que seja o "Faturar por" (Matriz, Filial NH ou Fibra). Novo Hamburgo é só unidade comercial: **nunca cotar a partir de NH**, a não ser que o usuário peça explicitamente (aí usar `cep_origem=bp.CEP_NH`, 93510-205). Pedidos da Sol Nascente e da Fibra são cotados com o mesmo login (o da Fibra), porque a tabela de fretes é a mesma.
6. **Tipo de frete:** CIF → `tipoFrete=1`; FOB → `2` (FOB exige o destinatário cadastrado na Braspress). Modal rodoviário (`R`) por padrão; aéreo (`A`) só se pedirem.
7. Destinatário: CNPJ/CPF do cliente. Sem ele, cota com o CNPJ remetente e a Braspress calcula pelo CEP de destino (avisar).
8. A cotação vale até 23h59m59s do dia em que foi feita: dizer isso junto com o id da cotação.
9. Comparar o peso estimado com o "Peso Sugerido" do pedido no TeamDesk quando houver; diferença grande (acima de uns 20%) = avisar.

## Preparação
1. Salve o bloco `braspress.py` (abaixo) no diretório de trabalho. Dependência: `requests`.
2. Para cotar um pedido do TeamDesk: salve também `teamdesk.py` da skill `teamdesk-sol-nascente` (mesmo repositório, `teamdesk-sol-nascente/SKILL.md`) e carregue `TEAMDESK_TOKEN` de `claude/credenciais.md`.

## Uso
```python
import braspress as bp
# 1) Pedido do TeamDesk (lê CNPJ, CEP do cliente, Total Itens, Tipo de Frete, Faturar por e os itens)
c = bp.cotar_pedido('I202612-23619')
print(bp.texto(c))

# 2) Cotação avulsa (sem pedido)
est = bp.estimar([{'formato': '50x70', 'qtd': 2, 'unid': 'MIL', 'substrato': 'SEDA 20grm', 'impresso': True}])
c = bp.cotar('01413000', 1500.00, est, cnpj_destinatario='27646332000102', cep_origem=bp.CEP_ITAJAI)
print(bp.texto(c))
```
Na cotação avulsa, passe `impresso=True` no item quando houver impressão (a função soma 1 g). Falta dado (CEP de destino, formato, quantidade, gramatura, se é impresso)? Perguntar antes de cotar. Sem valor da mercadoria, estimar pelo preço de itens parecidos no TeamDesk (mesmo formato, substrato e unidade) e dizer que o valor foi estimado.

## Comparar com o frete orçado
Quando pedirem para comparar a cotação com o frete do pedido: o orçado é o campo `R$ Frete` do pedido (o `Total Pedido` = `Total Itens` + `R$ Frete`). Mostrar numa tabela por pedido: orçado, Braspress, meta (+20%) e a diferença do orçado sobre o custo Braspress em %. Para achar os últimos pedidos Braspress: `td.consultar('Pedido', [...], filtro='[Transportadora]="BRASPRESS" and [Situação]<>"CANCELADO"', ordem=['Criado em//DESC'], limite=3)` (`ordem` é **lista**). Primeira análise (09/12/2026, 6 pedidos): orçado R$ 685, custo R$ 666, meta cerca de R$ 800; os orçamentos eram fixos (R$ 93 a R$ 135) e não acompanhavam o peso.

## Resposta ao usuário
Curta, em linguagem simples: frete Braspress, **frete ao cliente (+20%)**, prazo em dias, id e validade da cotação, origem → destino, peso (papel + caixas = total) e volumes, e os avisos. Valores em R$ com vírgula.

## Gravar no TeamDesk (só com pedido explícito)
Campos do pedido: `R$ Frete` (custo Braspress), `R$ Frete Cobrado` (valor ao cliente) e `Cotação Frete` (texto, ex. "Braspress 123456 – 07/12/2026 – 4 dias"). Usar `td.atualizar('Pedido', [...])` da skill `teamdesk-sol-nascente`: prévia primeiro, `confirmar=True` só depois do ok do usuário.

## braspress.py
```python
"""Cotação de frete na Braspress para a Sol Nascente Papéis (API REST oficial, tabela negociada).

Credenciais nas variáveis de ambiente BRASPRESS_USUARIO e BRASPRESS_SENHA (documento privado do
Projeto claude/credenciais.md); nunca gravar em arquivo do repositório, que é público.
Opcional: BRASPRESS_CNPJ (CNPJ remetente; padrão = BRASPRESS_USUARIO se for um CNPJ).

    import braspress as bp
    est = bp.estimar([{'formato': '30X70', 'qtd': 1, 'unid': 'MIL', 'gramatura': 20}])
    c = bp.cotar('01413000', 553.60, est, cnpj_destinatario='27646332000102')
    bp.cotar_pedido('I202612-23619')      # lê pedido e itens no TeamDesk (precisa de teamdesk.py)
    print(bp.texto(c))
"""
import base64, math, os, re
import requests

URL = 'https://api.braspress.com/v1/cotacao/calcular/json'
URL_HML = 'https://hml-api.braspress.com/v1/cotacao/calcular/json'
# O firewall da Braspress devolve 403 (nginx) para o User-Agent padrão "python-requests": sempre mandar este.
USER_AGENT = 'SolNascente-Cotacao/1.0'

# Origem: sempre a fábrica em Itajaí (regra do usuário, 07/12/2026), qualquer que seja o "Faturar por".
# Novo Hamburgo é só unidade comercial: usar CEP_NH apenas se o usuário pedir explicitamente.
CEP_ITAJAI = '88310640'
CEP_NH = '93510205'

ACRESCIMO_CLIENTE = 0.20          # valor ao cliente = Braspress + 20% (impostos da NF e risco do CIF)

# Embalagem (regra do usuário, 07/12/2026): caixa de papelão 51 x 41 x 8 cm; 1 caixa a cada 500 folhas
# 50x70 (a resma é dobrada 1 vez). Folhas menores contam pela área equivalente de 50x70.
CAIXA_M = (0.51, 0.41, 0.08)      # comprimento, largura, altura (m)
CAIXA_PESO_KG = 0.35              # PESO DA CAIXA VAZIA: estimativa, confirmar com o usuário
FOLHAS_POR_CAIXA = 500
AREA_REF_M2 = 0.50 * 0.70         # folha de referência da caixa

FOLHAS_POR_UNID = {'UN': 1, 'UNIDADE': 1, 'UND': 1, 'RESMA': 400, 'RES': 400, 'MIL': 1000, 'MILHEIRO': 1000}


class ErroBraspress(Exception):
    pass


def _num(v):
    if v is None or v == '':
        return None
    if isinstance(v, (int, float)):
        return float(v)
    s = str(v).strip().replace(' ', '')
    if ',' in s:
        s = s.replace('.', '').replace(',', '.')
    return float(s)


def formato_m(formato):
    """'30X70', '30 x 70 cm', '50x70' -> (0.30, 0.70) em metros (medidas em cm)."""
    n = re.findall(r'\d+(?:[.,]\d+)?', str(formato or ''))
    if len(n) < 2:
        raise ValueError(f'formato sem duas medidas: {formato!r}')
    a, b = (_num(x) / 100 for x in n[:2])
    return a, b


def gramatura(substrato):
    """'SEDA 20grm' / 'BARREIRA 33grm' / '20 g' -> 20.0"""
    m = re.search(r'(\d+(?:[.,]\d+)?)\s*(?:grm|gr|g/m|g)\b', str(substrato or ''), re.I)
    return _num(m.group(1)) if m else None


def estimar(itens, caixa_peso=CAIXA_PESO_KG):
    """itens: dicts com formato, qtd, unid, gramatura (ou substrato) e impresso (True soma 1 g/m²).
    Unid KG: o peso é a própria qtd.
    Devolve peso do papel, nº de caixas, peso das caixas, peso total, volumes, cubagem e avisos."""
    peso_papel = folhas_eq = 0.0
    avisos, linhas = [], []
    for it in itens:
        unid = str(it.get('unid') or 'UN').upper().strip()
        qtd = _num(it.get('qtd')) or 0
        g = _num(it.get('gramatura')) or gramatura(it.get('substrato'))
        if g and it.get('impresso'):
            g += IMPRESSAO_G
        a, b = formato_m(it.get('formato'))
        area = a * b
        if unid == 'KG':
            kg = qtd
            folhas = kg * 1000 / (area * g) if g else None
        else:
            if unid not in FOLHAS_POR_UNID:
                avisos.append(f'unidade {unid} não prevista ({it.get("formato")}): contei como folhas')
            folhas = qtd * FOLHAS_POR_UNID.get(unid, 1)
            if not g:
                raise ValueError(f'sem gramatura no item {it}')
            kg = folhas * area * g / 1000
        if area > AREA_REF_M2 * 1.05:
            avisos.append(f'folha {it.get("formato")} maior que 50x70: confirmar caixa (contei 500 folhas/caixa)')
        eq = (folhas or 0) * min(area / AREA_REF_M2, 1)
        folhas_eq += eq
        peso_papel += kg
        linhas.append(dict(formato=it.get('formato'), qtd=qtd, unid=unid, gramatura=g,
                           folhas=round(folhas) if folhas else None, kg=round(kg, 2)))
    caixas = max(1, math.ceil(round(folhas_eq, 6) / FOLHAS_POR_CAIXA)) if itens else 0
    peso_caixas = caixas * caixa_peso
    c, l, h = CAIXA_M
    return dict(itens=linhas, peso_papel=round(peso_papel, 2), caixas=caixas, peso_caixas=round(peso_caixas, 2),
                peso_total=round(peso_papel + peso_caixas, 2), volumes=caixas,
                cubagem=[dict(comprimento=c, largura=l, altura=h, volumes=caixas)], avisos=avisos)


def _so_digitos(s):
    return re.sub(r'\D', '', str(s or ''))


def cotar(cep_destino, valor_mercadoria, estimativa, cnpj_destinatario=None, cep_origem=CEP_ITAJAI,
          tipo_frete=1, modal='R', cnpj_remetente=None, homologacao=False, timeout=30):
    """Cota na Braspress. estimativa = retorno de estimar() (ou dict com peso_total, volumes, cubagem).
    tipo_frete: 1 CIF, 2 FOB, 3 consignado. modal: 'R' rodoviário, 'A' aéreo.
    Sem cnpj_destinatario, usa o do remetente (a Braspress cota pelo CEP de destino; não vale para FOB)."""
    usuario, senha = os.environ.get('BRASPRESS_USUARIO'), os.environ.get('BRASPRESS_SENHA')
    if not usuario or not senha:
        raise ErroBraspress('BRASPRESS_USUARIO / BRASPRESS_SENHA não definidos (ver claude/credenciais.md)')
    remetente = _so_digitos(cnpj_remetente or os.environ.get('BRASPRESS_CNPJ') or usuario)
    if not remetente:
        raise ErroBraspress('CNPJ remetente não definido (BRASPRESS_CNPJ em claude/credenciais.md)')
    destinatario = _so_digitos(cnpj_destinatario) or remetente
    corpo = dict(cnpjRemetente=int(remetente), cnpjDestinatario=int(destinatario), modal=modal,
                 tipoFrete=str(tipo_frete), cepOrigem=int(_so_digitos(cep_origem)),
                 cepDestino=int(_so_digitos(cep_destino)), vlrMercadoria=round(float(valor_mercadoria), 2),
                 peso=round(float(estimativa['peso_total']), 2), volumes=int(estimativa['volumes']),
                 cubagem=estimativa['cubagem'])
    tok = base64.b64encode(f'{usuario}:{senha}'.encode()).decode()
    r = requests.post(URL_HML if homologacao else URL, json=corpo, timeout=timeout,
                      headers={'Authorization': f'Basic {tok}', 'Content-Type': 'application/json',
                               'User-Agent': USER_AGENT})
    try:
        d = r.json()
    except ValueError:
        if r.status_code == 403:
            raise ErroBraspress('HTTP 403 (nginx): o firewall da Braspress barrou a requisição. Conferir se o '
                                'User-Agent está sendo enviado (python-requests é bloqueado); não é a senha.')
        raise ErroBraspress(f'HTTP {r.status_code}: {r.text[:300]}')
    if r.status_code != 200 or 'totalFrete' not in d:
        msg = d.get('message') or d
        if d.get('errorList'):
            msg = f"{msg}: {d['errorList']}"
        if r.status_code == 401:
            msg = f'{msg} (usuário/senha da API recusados: pedir à filial Braspress o usuário de API de produção)'
        raise ErroBraspress(f'HTTP {r.status_code}: {msg}')
    frete = float(d['totalFrete'])
    return dict(id=d.get('id'), prazo=d.get('prazo'), frete_braspress=round(frete, 2),
                frete_cliente=round(frete * (1 + ACRESCIMO_CLIENTE), 2), pedido=corpo,
                estimativa=estimativa, destinatario_proprio=destinatario == remetente)


COLS_PEDIDO = ['Pedido #', 'Empresa', 'CNPJ', 'CEP Cliente', 'Cidade Cliente', 'UF Cliente', 'Total Pedido', 'Total Itens',
               'Tipo de Frete', 'Faturar por', 'Transportadora', 'Peso Sugerido', 'R$ Frete', 'R$ Frete Cobrado']
COLS_ITEM = ['Nome', 'Formato', 'Qtd', 'Unid', 'Substrato', 'Cores', 'Peso sugerido']
IMPRESSAO_G = 1                   # papel impresso: +1 g/m² sobre a gramatura do substrato (20 g -> 21 g)


def _impresso(cores):
    c = str(cores or '').strip().upper()
    return bool(c) and 'SEM IMPRESS' not in c


def cotar_pedido(pedido, modal='R', cep_origem=CEP_ITAJAI, **kw):
    """Lê o pedido e os itens no TeamDesk (somente leitura) e cota. Precisa de teamdesk.py e TEAMDESK_TOKEN.
    Origem sempre Itajaí; outra origem (ex. CEP_NH) só se o usuário pedir."""
    import teamdesk as td
    p = td.registro('Pedido', pedido, COLS_PEDIDO)
    if not p:
        raise ErroBraspress(f'pedido {pedido} não encontrado')
    itens = td.consultar('Item', COLS_ITEM, filtro=f'[Pedido]="{pedido}"')
    est = estimar([dict(formato=i['Formato'], qtd=i['Qtd'], unid=i['Unid'], substrato=i['Substrato'],
                        impresso=_impresso(i.get('Cores'))) for i in itens])
    tipo = 2 if (p.get('Tipo de Frete') or '').upper() == 'FOB' else 1
    # Valor da mercadoria = Total Itens (o Total Pedido já soma o R$ Frete orçado)
    valor = p.get('Total Itens') or p.get('Total Pedido') or 0
    c = cotar(p['CEP Cliente'], valor, est, cnpj_destinatario=p.get('CNPJ'),
              cep_origem=cep_origem, tipo_frete=tipo, modal=modal, **kw)
    c['pedido_td'] = p
    return c


def _r(v):
    return f'R$ {v:,.2f}'.replace(',', 'X').replace('.', ',').replace('X', '.')


def texto(c):
    """Resumo para o usuário."""
    e, q = c['estimativa'], c['pedido']
    s = [f"Frete Braspress: {_r(c['frete_braspress'])}  |  ao cliente (+20%): {_r(c['frete_cliente'])}",
         f"Prazo: {c['prazo']} dia(s)  |  cotação {c['id']} (válida até 23h59 de hoje)",
         f"Origem {q['cepOrigem']:08d} → destino {q['cepDestino']:08d}  |  mercadoria {_r(q['vlrMercadoria'])}",
         f"Peso: papel {e['peso_papel']} kg + {e['caixas']} caixa(s) {e['peso_caixas']} kg = {e['peso_total']} kg"]
    s += [f'Aviso: {a}' for a in e['avisos']]
    if c.get('destinatario_proprio'):
        s.append('Aviso: sem CNPJ do destinatário, cotado pelo CEP de destino')
    return '\n'.join(s)
```
