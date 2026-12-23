---
name: frete-correios-sol-nascente
description: "Use quando o usuário pedir cálculo ou cotação de frete nos Correios (SEDEX ou PAC contrato), por pedido do TeamDesk ou por CEP, formato, quantidade e gramatura: estima o peso do papel mais as caixas (mesmas regras da Braspress), cota cada caixa na API dos Correios com o contrato da Sol Nascente e devolve o valor Correios, o valor ao cliente (+20%) e o prazo."
---

# Frete Correios: Sol Nascente Papéis

Cota SEDEX e PAC **contrato** na API oficial dos Correios (CWS, `https://api.correios.com.br`), com o contrato e o cartão de postagem da Sol Nascente. **Só lê o TeamDesk**: gravar frete no pedido só com pedido explícito do usuário (como na `frete-braspress-sol-nascente`, seção "Gravar no TeamDesk").

## Credenciais e rede
- No documento privado do Projeto `claude/credenciais.md` (`project_read`), carregar só nas variáveis de ambiente: `CORREIOS_USUARIO` (CNPJ), `CORREIOS_CODIGO_ACESSO` (código de acesso à API gerado no portal CWS, **não** é a senha do Meu Correios) e `CORREIOS_CARTAO` (cartão de postagem). Nunca gravar em arquivo da skill nem do repositório (o SkillsSN é público), nem repetir na resposta.
- Contrato e DR vêm na resposta do token (não precisam de variável). Números do contrato e do cartão ficam só no documento de credenciais (o repositório é público).
- Rede: `api.correios.com.br` liberado pelo usuário em 23/12/2026. Erro de conexão ou 403 do proxy = domínio não liberado nesta conversa: avisar o usuário.
- **Token sempre pelo cartão de postagem** (`/token/v1/autentica/cartaopostagem`). O token simples (`/token/v1/autentica`) autentica, mas preço e prazo voltam `GTW-012: Acesso não autorizado. API restrita`. Token vale 24 h; o script guarda só em memória.
- HTTP 401 no token = código de acesso recusado (foi trocado no CWS?): avisar o usuário e não repetir.

## Serviços
| Código | Serviço | Uso |
|---|---|---|
| `03220` | SEDEX CONTRATO AG | padrão |
| `03298` | PAC CONTRATO AG | padrão |

Cotar **sempre os dois** (SEDEX e PAC), a não ser que peçam só um. Outros serviços do contrato (SEDEX 10/12, grandes formatos 03212/03328, mini envios 04227 etc.) só se pedirem: a lista completa sai em `correios.servicos_contrato()`.

## Regras (do usuário, 23/12/2026, e as mesmas da Braspress)
1. **Dois valores, sempre:** o frete dos Correios e o **valor ao cliente = Correios + 20%**.
2. **Origem: sempre Itajaí, CEP 88310-640** (a fábrica), como na Braspress.
3. **Peso e caixas: as regras da `frete-braspress-sol-nascente`** (papel = folhas × área × gramatura; impresso +1 g/m²; caixa 51 × 41 × 8 cm, 1 a cada 500 folhas 50x70; caixa vazia 0,35 kg, estimativa). O script **importa o `estimar` do `braspress.py`**, para as regras ficarem num lugar só.
4. **Cada caixa é um objeto nos Correios:** o preço é cotado por caixa (peso total dividido igualmente pelas caixas) e somado. O prazo é o do objeto.
5. **Limites dos Correios por objeto (SEDEX/PAC contrato):** até **30 kg**, maior lado até 100 cm e soma das dimensões até 200 cm. A caixa padrão (51+41+8 = 100 cm) cabe. Caixa acima de 30 kg: o script avisa (não cota). Muitas caixas (acima de umas 10): avisar que para esse volume a Braspress tende a sair mais barata e oferecer a cotação dela.
6. Valor declarado: **não** contratado por padrão (o contrato já traz o seguro automático). Se pedirem, `valor_declarado=` (serviço adicional 019 no SEDEX e 064 no PAC).
7. Comparar o peso estimado com o "Peso Sugerido" do pedido no TeamDesk quando houver; diferença acima de uns 20% = avisar.

## Preparação
1. Salve o bloco `braspress.py` da `frete-braspress-sol-nascente/SKILL.md` (mesmo repositório; usado só pelo `estimar`, sem credenciais da Braspress) e o bloco `correios.py` (abaixo), no mesmo diretório. Dependência: `requests`.
2. Para cotar um pedido do TeamDesk: salve também `teamdesk.py` da `teamdesk-sol-nascente` e carregue `TEAMDESK_TOKEN`.

```python
import re
def extrair(skill_md, titulo, destino):
    s = open(skill_md, encoding='utf-8').read()
    i = s.index('## ' + titulo); bloco = re.search(r'```python\n(.*?)```', s[i:], re.S).group(1)
    open(destino, 'w', encoding='utf-8').write(bloco)
R = '/home/claude/SkillsSN/'
extrair(R + 'frete-braspress-sol-nascente/SKILL.md', 'braspress.py', 'braspress.py')
extrair(R + 'frete-correios-sol-nascente/SKILL.md', 'correios.py', 'correios.py')
```

## Uso
```python
import braspress as bp, correios as co
# 1) Cotação avulsa
est = bp.estimar([{'formato': '50x70', 'qtd': 2, 'unid': 'MIL', 'substrato': 'SEDA 20grm', 'impresso': True}])
c = co.cotar('01310100', est)                 # SEDEX e PAC
print(co.texto(c))
# 2) Pedido do TeamDesk (lê CEP do cliente e itens; somente leitura)
print(co.texto(co.cotar_pedido('I202612-23619')))
```
Falta dado (CEP de destino, formato, quantidade, gramatura, se é impresso)? Perguntar antes de cotar.

## Resposta ao usuário
Curta: para cada serviço (SEDEX e PAC), frete Correios, **ao cliente (+20%)**, prazo em dias úteis e data máxima de entrega; origem → destino; peso (papel + caixas = total), nº de caixas (objetos) e peso por caixa; avisos. Valores em R$ com vírgula. Dizer que o preço é o do contrato no dia da consulta (os Correios não devolvem id de cotação).

## correios.py
```python
"""Cotação de frete nos Correios (SEDEX e PAC contrato) para a Sol Nascente Papéis, API CWS.

Credenciais nas variáveis de ambiente CORREIOS_USUARIO, CORREIOS_CODIGO_ACESSO e CORREIOS_CARTAO
(documento privado do Projeto claude/credenciais.md); nunca gravar em arquivo do repositório, que é público.
O peso e as caixas vêm do estimar() do braspress.py (mesmas regras).

    import braspress as bp, correios as co
    est = bp.estimar([{'formato': '50x70', 'qtd': 1, 'unid': 'MIL', 'gramatura': 20, 'impresso': True}])
    print(co.texto(co.cotar('01310100', est)))
"""
import os, re
import requests

API = 'https://api.correios.com.br'
CEP_ITAJAI = '88310640'           # origem: sempre a fábrica em Itajaí (regra do usuário, 23/12/2026)
ACRESCIMO_CLIENTE = 0.20          # valor ao cliente = Correios + 20%
SERVICOS = {'03220': 'SEDEX CONTRATO', '03298': 'PAC CONTRATO'}
ADICIONAL_VD = {'03220': '019', '03298': '064'}   # valor declarado (só se pedirem)
LIMITE_KG = 30.0                  # por objeto, SEDEX/PAC contrato
USER_AGENT = 'SolNascente-Cotacao/1.0'

_sessao = {}


class ErroCorreios(Exception):
    pass


def _so_digitos(s):
    return re.sub(r'\D', '', str(s or ''))


def _num(v):
    return float(str(v).replace('.', '').replace(',', '.')) if isinstance(v, str) else float(v)


def token():
    """Token pelo cartão de postagem (o token simples não libera preço/prazo). Fica só em memória."""
    if _sessao.get('token'):
        return _sessao
    u, k, cartao = (os.environ.get(x) for x in ('CORREIOS_USUARIO', 'CORREIOS_CODIGO_ACESSO', 'CORREIOS_CARTAO'))
    if not (u and k and cartao):
        raise ErroCorreios('CORREIOS_USUARIO / CORREIOS_CODIGO_ACESSO / CORREIOS_CARTAO não definidos '
                           '(ver claude/credenciais.md)')
    r = requests.post(f'{API}/token/v1/autentica/cartaopostagem', auth=(u, k), json={'numero': cartao},
                      headers={'User-Agent': USER_AGENT}, timeout=30)
    if r.status_code == 401:
        raise ErroCorreios('HTTP 401: código de acesso recusado (conferir no portal CWS)')
    if r.status_code not in (200, 201):
        raise ErroCorreios(f'token: HTTP {r.status_code}: {r.text[:300]}')
    d = r.json()
    cp = d.get('cartaoPostagem') or {}
    _sessao.update(token=d['token'], cnpj=d.get('cnpj'), contrato=cp.get('contrato'), dr=cp.get('dr'))
    return _sessao


def _get(caminho, params=None):
    s = token()
    r = requests.get(f'{API}/{caminho}', params=params, timeout=30,
                     headers={'Authorization': f"Bearer {s['token']}", 'User-Agent': USER_AGENT})
    try:
        d = r.json()
    except ValueError:
        raise ErroCorreios(f'HTTP {r.status_code}: {r.text[:300]}')
    if r.status_code != 200:
        msg = d.get('msgs') if isinstance(d, dict) else d
        raise ErroCorreios(f'{caminho}: HTTP {r.status_code}: {msg}')
    return d


def servicos_contrato():
    """[(código, descrição)] de todos os serviços do contrato."""
    s = token()
    d = _get(f"meucontrato/v1/empresas/{s['cnpj']}/contratos/{s['contrato']}/servicos", {'page': 0, 'size': 200})
    return [(i.get('codigo'), i.get('descricao')) for i in d.get('itens', [])]


def preco(servico, cep_destino, peso_kg, dims_cm=(51, 41, 8), cep_origem=CEP_ITAJAI, valor_declarado=None):
    s = token()
    c, l, h = dims_cm
    p = dict(cepOrigem=_so_digitos(cep_origem), cepDestino=_so_digitos(cep_destino),
             psObjeto=int(round(peso_kg * 1000)), tpObjeto=2, comprimento=int(c), largura=int(l), altura=int(h),
             nuContrato=s['contrato'], nuDR=s['dr'])
    if valor_declarado:
        p.update(servicosAdicionais=ADICIONAL_VD[servico], vlDeclarado=f'{float(valor_declarado):.2f}')
    d = _get(f'preco/v1/nacional/{servico}', p)
    return _num(d['pcFinal']), d


def prazo(servico, cep_destino, cep_origem=CEP_ITAJAI):
    d = _get(f'prazo/v1/nacional/{servico}', dict(cepOrigem=_so_digitos(cep_origem),
                                                  cepDestino=_so_digitos(cep_destino)))
    return d.get('prazoEntrega'), (d.get('dataMaxima') or '')[:10]


def cotar(cep_destino, estimativa, servicos=tuple(SERVICOS), cep_origem=CEP_ITAJAI, valor_declarado=None):
    """estimativa = retorno de braspress.estimar(). Cada caixa é um objeto: cota o peso médio por caixa
    e multiplica pelo nº de caixas. valor_declarado (total da mercadoria) é rateado pelas caixas."""
    caixas = int(estimativa['caixas']) or 1
    peso_cx = float(estimativa['peso_total']) / caixas
    avisos = list(estimativa.get('avisos', []))
    out = dict(cep_origem=_so_digitos(cep_origem), cep_destino=_so_digitos(cep_destino), caixas=caixas,
               peso_caixa=round(peso_cx, 2), estimativa=estimativa, servicos=[], avisos=avisos)
    if peso_cx > LIMITE_KG:
        avisos.append(f'caixa com {peso_cx:.1f} kg passa do limite de {LIMITE_KG:.0f} kg dos Correios: não cotado')
        return out
    if caixas > 10:
        avisos.append(f'{caixas} caixas: para esse volume a Braspress costuma sair mais barata (comparar)')
    vd = (float(valor_declarado) / caixas) if valor_declarado else None
    for sv in servicos:
        try:
            unit, _ = preco(sv, cep_destino, peso_cx, cep_origem=cep_origem, valor_declarado=vd)
            dias, data_max = prazo(sv, cep_destino, cep_origem)
        except ErroCorreios as e:
            out['servicos'].append(dict(codigo=sv, nome=SERVICOS.get(sv, sv), erro=str(e)))
            continue
        total = round(unit * caixas, 2)
        out['servicos'].append(dict(codigo=sv, nome=SERVICOS.get(sv, sv), por_caixa=round(unit, 2),
                                    frete_correios=total, frete_cliente=round(total * (1 + ACRESCIMO_CLIENTE), 2),
                                    prazo=dias, data_maxima=data_max))
    return out


def cotar_pedido(pedido, **kw):
    """Lê o pedido e os itens no TeamDesk (somente leitura) e cota. Precisa de teamdesk.py e braspress.py."""
    import braspress as bp, teamdesk as td
    p = td.registro('Pedido', pedido, bp.COLS_PEDIDO)
    if not p:
        raise ErroCorreios(f'pedido {pedido} não encontrado')
    itens = td.consultar('Item', bp.COLS_ITEM, filtro=f'[Pedido]="{pedido}"')
    est = bp.estimar([dict(formato=i['Formato'], qtd=i['Qtd'], unid=i['Unid'], substrato=i['Substrato'],
                           impresso=bp._impresso(i.get('Cores'))) for i in itens])
    c = cotar(p['CEP Cliente'], est, **kw)
    c['pedido_td'] = p
    return c


def _r(v):
    return f'R$ {v:,.2f}'.replace(',', 'X').replace('.', ',').replace('X', '.')


def _d(iso):
    return '/'.join(reversed(iso.split('-'))) if iso else '?'


def texto(c):
    e = c['estimativa']
    s = []
    for sv in c['servicos']:
        if sv.get('erro'):
            s.append(f"{sv['nome']}: erro ({sv['erro']})")
        else:
            s.append(f"{sv['nome']}: {_r(sv['frete_correios'])}  |  ao cliente (+20%): {_r(sv['frete_cliente'])}  |  "
                     f"{sv['prazo']} dia(s) úteis, entrega até {_d(sv['data_maxima'])}")
    s.append(f"Origem {c['cep_origem']} → destino {c['cep_destino']}")
    s.append(f"Peso: papel {e['peso_papel']} kg + {e['caixas']} caixa(s) {e['peso_caixas']} kg = {e['peso_total']} kg "
             f"({c['caixas']} objeto(s) de {c['peso_caixa']} kg)")
    s += [f'Aviso: {a}' for a in c['avisos']]
    return '\n'.join(s)
```
