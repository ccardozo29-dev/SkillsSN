---
name: verificacao-pedidos-sol-nascente
description: Use para conferir pedidos do TeamDesk da Sol Nascente Papéis em busca de inconsistências. Verificação 1 (OC) compara a ordem de compra anexada com o pedido (prazo × Previsão OC, itens, preços, unidades, CNPJ, endereços, pagamento, frete); Verificação 2 confere a consistência interna do pedido; Verificação 3 confere pedidos de saldo contra o pedido pai (e avós) e a OC original. Rotina de hora em hora com e-mail por pedido novo. A conferência de arte fica na skill arte-flexo-sol-nascente.
---

# Verificação de pedidos: Sol Nascente Papéis

Confere pedidos do TeamDesk (banco 72265) e aponta inconsistências antes que virem problema na produção, no faturamento ou na entrega. **Só lê**: nunca altera o pedido. Se o usuário pedir correção, use a skill `teamdesk-sol-nascente` (prévia e confirmação).

Fora do escopo: arte, clichê e arquivos gráficos. Isso continua na skill `arte-flexo-sol-nascente`.

Verificações disponíveis:

| Nº | Nome | O que compara |
|---|---|---|
| 1 | OC | Ordem de compra do cliente (campo `Anexar OC`) × pedido |
| 2 | Consistência | Campos do próprio pedido entre si e com o cadastro do cliente (vale com ou sem OC) |
| 3 | Saldo | Pedido de saldo (`Saldo` = Sim) × pedido pai (e avós) × OC original: quantidades, unidades e preços |

Quando o usuário pedir "verificar o pedido X" sem dizer qual verificação, rode todas as disponíveis. A verificação 3 vale só para pedido de saldo (ou com `Pedido Pai` preenchido).

## Preparação

1. **Acesso ao TeamDesk:** esta skill usa o `teamdesk.py` da skill `teamdesk-sol-nascente` (mesmas credenciais e regras). Salve o bloco `teamdesk.py` daquela skill no diretório de trabalho. `TEAMDESK_TOKEN` fica no documento privado do Projeto `claude/credenciais.md`. Nunca grave o token em arquivo nem o repita na resposta.
2. Salve o bloco `verifica_pedido.py` (no fim desta skill) no mesmo diretório.
3. Dependências: `pip install requests pdfplumber --break-system-packages`. Para OC escaneada também é preciso `pdftoppm` (poppler-utils).

## Verificação 1: OC

### Coleta
```python
import verifica_pedido as vp
d = vp.coletar('23538')        # número curto (fim da chave) ou chave completa 'I202611-23538'
print(vp.resumo(d))            # pedido, itens, cliente e texto da OC, prontos para comparar
```
`coletar` localiza o pedido, lê **todas** as colunas do Pedido, dos Itens e do Cliente (inclusive lookups e fórmulas), baixa o anexo `Anexar OC` para `./oc_<pedido>/` e extrai o texto. Quando a OC é escaneada (pouco texto), as páginas viram PNG em `d['oc']['imagens']`: leia as imagens com a ferramenta Read e transcreva os dados antes de comparar.

- Pedido sem OC anexada: informe "OC não anexada" e encerre a verificação 1. É uma pendência a relatar, não um erro.
- Mais de um pedido com o mesmo número curto: pergunte qual, mostrando as chaves completas.
- Anexo que não é PDF nem imagem (planilha, e-mail): abra com a ferramenta adequada (skill `xlsx` etc.) e siga.

### O que conferir

Leia a OC inteira antes de comparar. Para cada ponto, use um destes resultados:
- ✅ **OK**: confere.
- ⚠️ **Atenção**: provavelmente certo, mas exige olhar humano (conversão de unidade, arredondamento, descrição ambígua, campo do pedido vazio).
- ❌ **Divergente**: não confere.
- ➖ **Não consta na OC**: a OC não informa. Não é erro do pedido.
- ℹ️ **Informação**: não é erro, mas o comercial precisa saber (ex.: prazo do sistema depois da data da OC).

1. **Identificação**
   - CNPJ do cliente na OC × `CNPJ / CPF` do Cliente do pedido. Compare só os dígitos. A OC costuma ter dois CNPJs (comprador e fornecedor): use o do comprador. Filial diferente (mesma raiz de 8 dígitos, final diferente) é ❌, porque muda o faturamento.
   - Fornecedor da OC × `Empresa` do pedido (Sol Nascente ou Fibra). OC emitida para a outra empresa é ❌.
   - Número da OC: se o pedido tiver um campo com o número da OC do cliente, compare. Senão, só informe o número no cabeçalho.
2. **Prazo:** data de entrega da OC × `Previsão OC`.
   - O prazo que o cliente pede na OC é lançado pelo comercial no campo **`Previsão OC`**. É esse campo que se confere.
   - Datas iguais: ✅. Diferentes: ❌, mostrando as duas datas e a diferença em dias. `Previsão OC` vazia com prazo na OC: ❌.
   - OC sem data de entrega e `Previsão OC` preenchida: ⚠️ (confirmar de onde veio a data).
   - OC com prazo em dias ("30 dias"): calcule a partir da data de emissão da OC e marque ⚠️ informando o cálculo.
   - Datas diferentes por item: compare cada uma. `Previsão OC` deve ser a mais cedo.
   - **`Previsão` (produção) e `Prazo Cliente` (entrega) são calculados pelo sistema**, com o prazo de produção da empresa: não são erro de digitação e não se marcam como divergência. A empresa tenta atender a data da OC quando é viável; senão, a meta é cumprir a `Previsão` e o `Prazo Cliente`. Quando o `Prazo Cliente` cair depois da data da OC, informe como ℹ️ ("pelo prazo do sistema, entrega X dias depois do pedido na OC"), para o comercial avaliar se negocia com o cliente ou antecipa.
3. **Itens:** case cada item da OC com um item do pedido.
   - Os nomes **não** precisam bater: o sistema do cliente usa a descrição dele e o nosso usa a nossa. Case pelo conteúdo: tipo de produto (papel de seda, etc.), formato/medidas, gramatura, cores, referência da arte e código do cliente, se houver. Não aponte diferença só de nome. Se não for possível casar com segurança, marque ⚠️ e diga por quê.
   - **Arredondamento de quantidade (regra da empresa):** em **milheiro (MIL) e resma** o pedido só tem múltiplos de **0,5**; em **KG**, só números **inteiros**. A quantidade da OC é arredondada **para cima** até o próximo múltiplo: 0,2 ou 0,3 MIL → 0,5 MIL; 2,7 MIL → 3 MIL; 5,1 MIL → 5,5 MIL; 12,3 KG → 13 KG. Converta primeiro para a unidade do pedido (ex.: 200 unidades = 0,2 MIL) e depois arredonde. Pedido igual à quantidade arredondada: ✅, com a conta na tabela completa (ex.: "OC 0,2 MI → 0,5 MIL pela regra de múltiplos de 0,5"). Não é divergência nem atenção.
   - **Quantidade:** igual na mesma unidade, ou igual à quantidade da OC arredondada pela regra acima: ✅. Pedido diferente da quantidade arredondada (ex.: OC 2,7 MIL e pedido 3,5 MIL, ou OC 2,7 MIL e pedido 2,5 MIL): ❌, mostrando a quantidade esperada. Em unidades diferentes (milheiro × unidade, caixa × folha, kg × folha), converta só quando a relação for evidente (1 milheiro = 1.000 unidades) e marque ⚠️ mostrando a conta. Sem relação evidente: ❌.
   - **Unidade de medida:** unidade da OC × `Unid` do item. Sinônimos (UN/UND/PC/PÇ; MIL/MILH/MILHEIRO; FL/FOLHA) contam como iguais.
   - **`U.M.` não entra na conferência:** é a unidade padrão do cadastro do produto e pode mudar quando o item entra num pedido. A unidade que vale é a do campo `Unid`. `U.M.` diferente de `Unid` não é divergência nem atenção; não mencione.
   - **Preço unitário:** compare na mesma unidade. Diferença de até R$ 0,01 por unidade (arredondamento) é ✅.
     - **Reajuste (regra da empresa):** a empresa aplica reajustes de preço já informados aos clientes, mas eles não atualizam o sistema e continuam mandando a OC com o preço antigo, aceitando o ajuste. Por isso o pedido **acima** da OC em **até 10%** é ✅ ("reajuste de +X% sobre a OC"), com a conta na tabela completa e numa linha "Informações". Não entra nas Observações.
     - Pedido acima da OC em **mais de 10%**: ❌, com os dois valores, o percentual e a diferença total no item (diferença × quantidade do pedido).
     - Pedido **abaixo** da OC (reajuste é sempre para cima): ❌, com os dois valores e a diferença total no item.
     - Percentual = (preço do pedido ÷ preço da OC − 1) × 100, com uma casa decimal.
   - **Total:** some os itens da OC e compare com `Total Pedido`. Explique a diferença (frete, IPI, desconto) quando a OC deixar claro. Diferença causada só pelo arredondamento de quantidade e/ou por reajuste de até 10% nos preços: ℹ️, mostrando o total da OC recalculado (quantidades arredondadas × preços do pedido) e quanto vem de cada um.
   - Item da OC que não está no pedido, ou item do pedido que não está na OC: ❌.
4. **Endereços**, quando a OC trouxer endereço de entrega ou de cobrança: compare com o endereço do Cliente e com qualquer endereço de entrega do pedido. Compare CEP pelos dígitos. Logradouro, número e cidade devem bater, aceitando abreviações (R./Rua, Av./Avenida) e acentos. Entrega em endereço diferente do cadastro sem esse endereço registrado no pedido: ❌ (o caminhão vai para o lugar errado).
5. **Condição de pagamento:** OC × `Condições` (prazos) e `Pagamento` (FATURADO, ANTECIPADO, CARTÃO) do pedido. Compare pelo conteúdo: mesmos prazos em dias (28/35/42 DDL = 28/35/42 dias), mesma forma (boleto, depósito, antecipado). Diferença de prazo ou de forma: ❌.
6. **Frete:** CIF ou FOB na OC × campo de frete do pedido. CIF = frete por conta do fornecedor (nós); FOB = por conta do cliente. Se a OC indicar transportadora, compare também. OC sem a informação: ➖.

Nomes de colunas: os mencionados acima são os conhecidos. Para os demais (frete, endereço de entrega, nº da OC), procure no `resumo` a coluna equivalente. Se o pedido não tiver campo para algo que a OC informa, diga isso em vez de marcar divergência.

### Resposta ao usuário
Linguagem simples, sem JSON:

1. Cabeçalho: pedido (chave completa), cliente, nº e data da OC.
2. **Veredito** em uma linha: "Sem divergências", "N pontos de atenção" ou "N divergências".
3. Tabela: Verificação | OC | Pedido | Resultado (identificação, prazo, total, endereços, pagamento, frete).
4. Tabela de itens: Item OC | Item pedido | Qtd/Unid OC × pedido | Preço OC × pedido | Resultado.
5. Lista curta do que corrigir ou confirmar com o cliente, começando pelos ❌.

Não corrija nada sozinho. Ofereça a correção pelo `teamdesk-sol-nascente`, quando couber.

## Verificação 2: Consistência interna

```python
for st, item, valor, ref, det in vp.consistencia(d):   # d = vp.coletar(...)
    ...
```
`consistencia` confere, para todo pedido (com ou sem OC): CNPJ do pedido × cadastro do cliente (outro estabelecimento é ❌), IE, "Faturar por" preenchido, itens com quantidade e preço (pedido interno ou AMOSTRA aceita preço zero), quantidade × preço = subtotal, soma dos itens = Total Itens, Total Pedido = itens + frete cobrado + taxas, quantidade em múltiplo de 0,5 para MIL/RESMA e inteira para KG (fora da regra é ❌), tipo de frete CIF/FOB preenchido, transportadora, frete a cobrar com valor, FOB com cobrança de frete, forma e condição de pagamento, antecipado sem valor pago (ℹ️), OC anexada sem `Previsão OC` (❌) e OC não anexada (ℹ️). Status: OK / ATENÇÃO / ERRO / INFO.

## Verificação 3: Pedido de saldo

**Como nasce um saldo:** quando falta material para entregar tudo o que a OC pede, o comercial **reduz o pedido principal** (menos quantidade ou menos itens) e cria um **pedido de saldo** com o restante: campo `Saldo` = Sim e `Pedido Pai` = chave do pedido de onde ele saiu. O principal é entregue primeiro e o saldo depois, para completar a OC. Um saldo pode gerar outro saldo (saldo do saldo), então a cadeia pode ter vários níveis: `saldo → pai → avô → ... → pedido original`.

```python
d = vp.coletar('23551')                  # já monta d['familia'] quando o pedido é saldo
for st, item, valor, ref, det in vp.verifica_saldo(d):
    ...
print(vp.tabela_familia(d))              # itens somados do original + todos os saldos, por pedido
```
`coletar` sobe pelo `Pedido Pai` até o pedido original (`d['familia']['cadeia']`) e junta todos os saldos do original, inclusive irmãos e saldos de saldo (`d['familia']['membros']`; CANCELADOS ficam fora da soma). Se o saldo não tiver OC própria, usa a OC do pai mais próximo que tiver (`d['oc']['origem']`).

O que conferir:
1. **Cadeia:** `Saldo` = Sim sem `Pedido Pai` é ❌ (não dá para saber de onde saiu). `Pedido Pai` que não existe ou ciclo na cadeia: ❌. `Pedido Pai` preenchido com `Saldo` desmarcado: ⚠️. Mostre a cadeia completa no relatório (ℹ️).
2. **Mesmo cliente e CNPJ** do pai e dos avós: diferente é ❌.
3. **Unidade e preço iguais aos do pai:** cada item do saldo se compara com o mesmo item (produto + formato) no pai ou, se o pai não o tiver mais, no ancestral mais próximo que tenha. Unidade diferente: ❌. Preço diferente (mais de R$ 0,01): ❌, com a diferença e o percentual. Item que saiu inteiro do pai (só existe no saldo): ℹ️, e a quantidade e o preço dele se conferem pela OC. O mesmo item com unidades ou preços diferentes em qualquer pedido da família: ❌.
4. **Família × OC (verificação 1 consolidada):** com a OC (do saldo ou do pai), compare **a soma da família** (`tabela_familia`: original + todos os saldos) com a OC, item a item, com as mesmas regras da verificação 1 (casamento pelo conteúdo, arredondamento para múltiplos de 0,5 MIL/resma e KG inteiro, reajuste de até 10%, unidade). A soma deve fechar com a OC: faltar quantidade é ❌ ("faltam X para completar a OC"); sobrar é ❌ ("saldo entrega X a mais do que a OC"). O preço de cada item do saldo também se compara com o da OC (mesmas regras de reajuste). O total da OC se compara com a soma dos `Total Itens` da família, não com o total só do saldo.
5. **Prazo:** `Previsão OC` do saldo diferente da do pai: ⚠️ (o prazo da OC é o mesmo; confirmar se foi renegociado). A verificação 1 do prazo continua contra a data da OC.
6. No relatório e no e-mail, o título traz "saldo de <pai> (original <raiz>)" e a tabela da família entra na conferência completa.

## Rotina automática (tarefa agendada de hora em hora)

Confere cada pedido novo uma vez e manda um e-mail por pedido. **Só lê o TeamDesk.**

1. **Pedidos candidatos:** `vp.pedidos_desde(<hoje − 3 dias>)`, nunca antes de **02/12/2026** (os anteriores já foram conferidos à mão). Ignore os criados há menos de 30 minutos (o comercial ainda pode estar preenchendo; eles entram na hora seguinte).
2. **Já conferidos:** `search_files` com `parentId = '1ig-XDTClrko1eDxa4-FnPqg4AIc6nGSc' and modifiedTime > '<hoje − 7 dias>T00:00:00Z'` (pasta `Meu Drive/SolNascente/Pedidos-Conferencias`), seguindo o `nextPageToken`. Cada relatório tem o título `PED <chave> - <OK|INCONSISTENCIA> - <COM OC|SEM OC>.md`.
   - Pedido sem relatório: conferir.
   - Pedido com relatório `SEM OC` que agora tem OC anexada: conferir de novo (só a verificação 1 é nova, mas mande o relatório completo).
   - Os demais: pular.
3. **Conferir** cada pedido: `d = vp.coletar(<nº>)`, Verificação 2 (`vp.consistencia(d)`) e, se houver OC, a Verificação 1 lendo a OC inteira (texto ou imagens) com as regras acima. **Pedido de saldo** (`Saldo` = Sim ou `Pedido Pai` preenchido): rode também a Verificação 3 (`vp.verifica_saldo(d)`) e faça a verificação 1 com a soma da família (`vp.tabela_familia(d)`) contra a OC, usando a OC do pai quando o saldo não tiver a própria (o relatório conta como `COM OC`).
4. **Veredito:** qualquer ❌ ou ⚠️ (de qualquer verificação) = `OBSERVAR INCONSISTENCIAS`; só ✅, ➖ e ℹ️ = `CONSISTENCIA OK`.
5. **E-mail, um por pedido:** `send_message` (Gmail) para `claudio@solnascentepapeis.com.br`.
   - Assunto: `PEDIDO <nº curto> / CONSISTENCIA OK` ou `PEDIDO <nº curto> / OBSERVAR INCONSISTENCIAS` (nº curto = fim da chave, ex. `23573`; escrever exatamente assim, sem acento).
   - `htmlBody` enxuto: título com pedido, cliente, total e "com OC nº X" ou "sem OC"; linha de resultado; tabela **Observações** (só ❌ e ⚠️, com o que está na OC, o que está no pedido e o que fazer); depois a tabela completa das verificações 1 e 2 (`<table border="1" cellpadding="4" cellspacing="0">`, sem CSS pesado). ℹ️ (ex.: prazo do sistema depois da data da OC) entra na tabela completa e numa linha "Informações". `body` = mesma coisa em texto simples.
6. **Relatório no Drive**, só depois do e-mail enviado: `create_file` em `1ig-XDTClrko1eDxa4-FnPqg4AIc6nGSc`, título `PED <chave> - <OK|INCONSISTENCIA> - <COM OC|SEM OC>.md`, `contentMimeType: text/markdown`, `disableConversionToGoogleType: true`, conteúdo = o relatório em markdown. Se o e-mail falhar, não publique (o pedido volta na próxima hora).
7. **Resposta final:** uma linha por pedido conferido (✅/❌, pedido, cliente, problema em poucas palavras). Nenhum pedido novo: "Nenhum pedido novo." e encerre.

Falha de acesso (TeamDesk, Drive, Gmail, GitHub): não publique relatório dos pedidos afetados e diga o que falhou.

## verifica_pedido.py
```python
"""Coleta de dados para a verificação de pedidos da Sol Nascente (somente leitura).

Requer teamdesk.py (skill teamdesk-sol-nascente) no mesmo diretório e TEAMDESK_TOKEN no ambiente.

    import verifica_pedido as vp
    d = vp.coletar('23538')
    print(vp.resumo(d))
"""
import os, re, json, shutil, subprocess
import teamdesk as td

COL_OC = 'Anexar OC'
_cache_cols = {}


def todas_colunas(tabela):
    """Nomes de todas as colunas da tabela (inclusive lookups e fórmulas)."""
    if tabela not in _cache_cols:
        _cache_cols[tabela] = [c[0] for c in td.colunas(tabela)]
    return _cache_cols[tabela]


def achar_pedido(numero):
    """Chave completa do pedido a partir do número curto ('23538') ou da própria chave."""
    numero = str(numero).strip()
    if '-' in numero:
        return [numero] if td.registro('Pedido', numero, ['Pedido #']) else []
    n = re.sub(r'\D', '', numero)
    linhas = td.consultar('Pedido', ['Pedido #'], filtro=f'Right([Pedido #],{len(n)})="{n}"')
    return [l['Pedido #'] for l in linhas if re.sub(r'\D', '', l['Pedido #'].split('-')[-1]) == n]


def _ler(tabela, filtro=None, chave=None):
    cols = todas_colunas(tabela)
    if chave is not None:
        return td.registro(tabela, chave, cols)
    return td.consultar(tabela, cols, filtro=filtro)


def _cliente(pedido):
    """Registro do cliente do pedido: tenta a referência 'Cliente' como chave e, se falhar, pelo nome."""
    ref = pedido.get('Cliente')
    if ref in (None, ''):
        return None
    try:
        r = _ler('Cliente', chave=ref)
        if r:
            return r
    except td.ErroTeamDesk:
        pass
    nome = str(ref).replace('"', '""')
    r = _ler('Cliente', filtro=f'[Empresa]="{nome}"')
    return r[0] if len(r) == 1 else None


def _texto_pdf(caminho):
    try:
        import pdfplumber
        with pdfplumber.open(caminho) as pdf:
            return '\n\n'.join(f'--- página {i+1} ---\n' + (p.extract_text() or '')
                               for i, p in enumerate(pdf.pages))
    except Exception as e:
        return f'[erro ao extrair texto: {e}]'


def _imagens_pdf(caminho, pasta):
    if not shutil.which('pdftoppm'):
        return []
    base = os.path.join(pasta, 'oc_pagina')
    subprocess.run(['pdftoppm', '-r', '150', '-png', caminho, base], check=False)
    return sorted(os.path.join(pasta, f) for f in os.listdir(pasta) if f.startswith('oc_pagina'))


def baixar_oc(chave, valor, pasta):
    """Baixa o anexo da OC e extrai o texto; páginas viram PNG quando o PDF não tem texto."""
    if not valor:
        return None
    nome = str(valor).split(';')[0] or 'oc'
    nome = re.sub(r'[^\w.\- ]', '_', nome)
    os.makedirs(pasta, exist_ok=True)
    caminho = td.anexo('Pedido', COL_OC, chave, os.path.join(pasta, nome))
    ext = os.path.splitext(nome)[1].lower()
    oc = dict(arquivo=caminho, texto='', imagens=[])
    if ext == '.pdf':
        oc['texto'] = _texto_pdf(caminho)
        if len(re.sub(r'\s|--- página \d+ ---', '', oc['texto'])) < 200:
            oc['imagens'] = _imagens_pdf(caminho, pasta)
    elif ext in ('.png', '.jpg', '.jpeg', '.gif', '.bmp', '.tif', '.tiff', '.webp'):
        oc['imagens'] = [caminho]
    else:
        oc['texto'] = f'[anexo {ext}: abrir com a ferramenta adequada]'
    return oc


def coletar(numero, pasta=None):
    """Pedido, itens, cliente e OC de um pedido. Erro se não achar ou se houver mais de um."""
    chaves = achar_pedido(numero)
    if not chaves:
        raise td.ErroTeamDesk(f'pedido {numero} não encontrado')
    if len(chaves) > 1:
        raise td.ErroTeamDesk(f'mais de um pedido para {numero}: {chaves}')
    chave = chaves[0]
    pedido = _ler('Pedido', chave=chave)
    itens = _ler('Item', filtro='[Pedido]="%s"' % chave.replace('"', '""'))
    cliente = _cliente(pedido)
    pasta = pasta or f'oc_{chave}'
    oc = baixar_oc(chave, pedido.get(COL_OC), pasta)
    d = dict(chave=chave, pedido=pedido, itens=itens, cliente=cliente, oc=oc, familia=None)
    if pedido.get('Saldo') or pedido.get('Pedido Pai'):
        d['familia'] = familia(chave)
        if not oc:   # saldo sem OC própria: usa a OC do pai mais próximo que tiver
            for f in d['familia']['cadeia'][1:]:
                if f['pedido'].get(COL_OC):
                    d['oc'] = baixar_oc(f['chave'], f['pedido'][COL_OC], pasta)
                    if d['oc']:
                        d['oc']['origem'] = f['chave']
                    break
    return d


# ---------------------------------------------------------------- pedidos de saldo
COLS_FAM = ['Pedido #', 'Pedido Pai', 'Saldo', 'Situação', 'Cliente', 'CNPJ', COL_OC, 'Previsão OC',
            'Total Itens', 'Total Pedido', 'Criado em']
COLS_ITEM_FAM = ['Pedido', 'Produto', 'Nome', 'Formato', 'Substrato', 'Cores', 'Qtd', 'Unid', 'Valor', 'Sub Total']


def _membro(chave):
    p = td.registro('Pedido', chave, COLS_FAM)
    if not p:
        return None
    its = td.consultar('Item', COLS_ITEM_FAM, filtro='[Pedido]="%s"' % chave.replace('"', '""'))
    return dict(chave=chave, pedido=p, itens=its)


def familia(chave, max_niveis=15):
    """Pedido de saldo: sobe pelo 'Pedido Pai' até o pedido original (saldo do saldo incluído) e
    junta todos os saldos do original. Devolve dict(cadeia=[atual, pai, avô, ..., original],
    membros=[original + todos os saldos, em ordem de criação], erros=[texto])."""
    cadeia, erros, vistos = [], [], set()
    atual = chave
    while atual and len(cadeia) < max_niveis:
        if atual in vistos:
            erros.append(f'ciclo no Pedido Pai em {atual}')
            break
        vistos.add(atual)
        m = _membro(atual)
        if not m:
            erros.append(f'Pedido Pai {atual} não encontrado')
            break
        cadeia.append(m)
        atual = m['pedido'].get('Pedido Pai')
    raiz = cadeia[-1]['chave'] if cadeia else chave
    membros, fila, vistos = {}, [raiz], set()
    for m in cadeia:
        membros[m['chave']] = m
    while fila:                                   # descendentes do original (irmãos e saldos de saldo)
        k = fila.pop(0)
        if k in vistos:
            continue
        vistos.add(k)
        if k not in membros:
            m = _membro(k)
            if m:
                membros[k] = m
        filhos = td.consultar('Pedido', ['Pedido #'], filtro='[Pedido Pai]="%s"' % k.replace('"', '""'))
        fila += [f['Pedido #'] for f in filhos]
    ordem = sorted(membros.values(), key=lambda m: str(m['pedido'].get('Criado em') or ''))
    return dict(cadeia=cadeia, membros=ordem, raiz=raiz, erros=erros)


def _chave_item(it):
    return (str(it.get('Produto') or it.get('Nome') or '').strip().upper(),
            re.sub(r'\s', '', str(it.get('Formato') or '')).upper())


def consolidado(fam):
    """Itens somados da família (original + saldos, sem os CANCELADOS):
    {(produto, formato): dict(nome, unid={...}, valor={...}, qtd_total, por_pedido={chave: qtd})}."""
    out = {}
    for m in fam['membros']:
        if m['pedido'].get('Situação') == 'CANCELADO':
            continue
        for it in m['itens']:
            c = out.setdefault(_chave_item(it), dict(nome=f"{it.get('Nome') or it.get('Produto')} {it.get('Formato') or ''}".strip(),
                                                    unid=set(), valor=set(), qtd_total=0.0, por_pedido={}))
            q = _n(it.get('Qtd')) or 0
            c['unid'].add(str(it.get('Unid') or '').upper())
            c['valor'].add(round(_n(it.get('Valor')) or 0, 4))
            c['qtd_total'] += q
            c['por_pedido'][m['chave']] = c['por_pedido'].get(m['chave'], 0) + q
    return out


def verifica_saldo(d):
    """Verificação 3: pedido de saldo × pedido pai (e avós) × família inteira.
    Mesmo formato de consistencia(): [(status, item, pedido, referência, detalhe)]."""
    p, fam = d['pedido'], d.get('familia')
    out = []
    add = lambda st, item, val='', ref='', det='': out.append((st, item, str(val or ''), str(ref or ''), det))
    if not p.get('Saldo') and not p.get('Pedido Pai'):
        return out
    if p.get('Saldo') and not p.get('Pedido Pai'):
        add('ERRO', 'Pedido Pai', 'vazio', 'Saldo = Sim', 'Saldo sem o pedido pai: não dá para conferir o restante da OC.')
        return out
    if p.get('Pedido Pai') and not p.get('Saldo'):
        add('ATENÇÃO', 'Saldo', 'não marcado', f"Pedido Pai {p.get('Pedido Pai')}", 'Tem pedido pai mas Saldo não está marcado.')
    for e in fam['erros']:
        add('ERRO', 'Cadeia de saldos', e)
    cadeia = fam['cadeia']
    add('INFO', 'Cadeia', ' → '.join(m['chave'] for m in cadeia), f"original {fam['raiz']}",
        f"{len(cadeia) - 1} nível(is) acima; família com {len(fam['membros'])} pedido(s): "
        + ', '.join(f"{m['chave']}{' (CANCELADO)' if m['pedido'].get('Situação') == 'CANCELADO' else ''}" for m in fam['membros']))
    # cliente, CNPJ e prazo da OC iguais aos do pai
    for m in cadeia[1:]:
        pp = m['pedido']
        if str(pp.get('Cliente')) != str(p.get('Cliente')):
            add('ERRO', f"Cliente × {m['chave']}", p.get('Cliente'), pp.get('Cliente'), 'Saldo com cliente diferente do pai.')
        elif _dig(pp.get('CNPJ')) and _dig(p.get('CNPJ')) and _dig(pp.get('CNPJ')) != _dig(p.get('CNPJ')):
            add('ERRO', f"CNPJ × {m['chave']}", p.get('CNPJ'), pp.get('CNPJ'), 'Saldo com CNPJ diferente do pai.')
    pai = cadeia[1]['pedido'] if len(cadeia) > 1 else {}
    if pai and str(pai.get('Previsão OC') or '')[:10] != str(p.get('Previsão OC') or '')[:10]:
        add('ATENÇÃO', 'Previsão OC × pai', str(p.get('Previsão OC') or 'vazia')[:10], str(pai.get('Previsão OC') or 'vazia')[:10],
            'O prazo da OC é o mesmo da OC original; confirmar se a data foi renegociada.')
    # item a item: unidade e preço iguais aos do pai (ou do ancestral mais próximo que tenha o item)
    for it in d['itens']:
        k, nome = _chave_item(it), f"{it.get('Nome') or it.get('Produto')} {it.get('Formato') or ''}".strip()
        ref = next(((m['chave'], x) for m in cadeia[1:] for x in m['itens'] if _chave_item(x) == k), None)
        if not ref:
            add('INFO', f'{nome}: no pai', 'só no saldo', '', 'Item saiu inteiro do pai; quantidade e preço se conferem pela OC.')
            continue
        kp, x = ref
        u, up = str(it.get('Unid') or '').upper(), str(x.get('Unid') or '').upper()
        v, vp_ = _n(it.get('Valor')) or 0, _n(x.get('Valor')) or 0
        add('OK' if u == up else 'ERRO', f'{nome}: unidade × {kp}', u or 'vazia', up or 'vazia')
        add('OK' if abs(v - vp_) <= 0.01 else 'ERRO', f'{nome}: preço × {kp}', f'{v:.2f}', f'{vp_:.2f}',
            '' if abs(v - vp_) <= 0.01 else f'Diferença {v - vp_:+.2f} por {u or "unid"} ({(v / vp_ - 1) * 100:+.1f}%).' if vp_ else '')
    # unidade e preço iguais em toda a família
    for k, c in consolidado(fam).items():
        if len(c['unid']) > 1:
            add('ERRO', f"{c['nome']}: unidade na família", '/'.join(sorted(c['unid'])), '', 'Mesmo item com unidades diferentes entre pai e saldos.')
        if len(c['valor']) > 1:
            add('ERRO', f"{c['nome']}: preço na família", ' / '.join(f'{x:.2f}' for x in sorted(c['valor'])), '',
                'Mesmo item com preços diferentes entre pai e saldos.')
    return out


def tabela_familia(d):
    """Texto com a soma dos itens da família, para comparar com a OC original (verificação 1)."""
    fam = d.get('familia')
    if not fam:
        return ''
    ks = [m['chave'] for m in fam['membros'] if m['pedido'].get('Situação') != 'CANCELADO']
    linhas = ['Item | Unid | Preço | ' + ' | '.join(ks) + ' | TOTAL FAMÍLIA']
    for c in consolidado(fam).values():
        linhas.append(f"{c['nome']} | {'/'.join(sorted(c['unid']))} | {'/'.join(f'{x:.2f}' for x in sorted(c['valor']))} | "
                      + ' | '.join(f"{c['por_pedido'].get(k, 0):g}" for k in ks) + f" | {c['qtd_total']:g}")
    return '\n'.join(linhas)


def _limpo(reg):
    """Tira colunas vazias e de sistema para o resumo ficar legível."""
    fora = ('@row.id', 'Modificado', 'Criado por', 'Modificado por', 'Modified', 'Created By', 'Last Modified By')
    return {k: v for k, v in (reg or {}).items() if v not in (None, '', [], False) and not k.startswith(fora)}


def resumo(d):
    """Texto com tudo o que a comparação precisa."""
    partes = [f"PEDIDO {d['chave']}", json.dumps(_limpo(d['pedido']), ensure_ascii=False, indent=1),
              f"ITENS ({len(d['itens'])})"]
    partes += [json.dumps(_limpo(i), ensure_ascii=False, indent=1) for i in d['itens']]
    partes += ['CLIENTE', json.dumps(_limpo(d['cliente']), ensure_ascii=False, indent=1) if d['cliente']
               else '(cliente não localizado: conferir manualmente)']
    if d.get('familia'):
        partes += ['FAMÍLIA DE SALDO (soma para comparar com a OC original)', tabela_familia(d)]
    oc = d['oc']
    if not oc:
        partes.append('OC: não anexada')
    else:
        partes.append(f"OC: {oc['arquivo']}" + (f" (anexada no pai {oc['origem']})" if oc.get('origem') else ''))
        if oc['imagens']:
            partes.append('Imagens para leitura visual: ' + ', '.join(oc['imagens']))
        partes.append(oc['texto'])
    return '\n\n'.join(partes)


# ---------------------------------------------------------------- rotina automática
def pedidos_desde(ano, mes, dia):
    """Pedidos criados a partir da data (mais antigos primeiro): [{Pedido #, Empresa, Criado em, tem_oc}]."""
    r = td.consultar('Pedido', ['Pedido #', 'Empresa', 'Criado em', COL_OC, 'Situação'],
                     filtro=f'ToDate([Criado em])>=Date({ano},{mes},{dia})', ordem=['Criado em//ASC'])
    return [dict(chave=x['Pedido #'], empresa=x['Empresa'], criado=x['Criado em'], situacao=x['Situação'],
                 tem_oc=bool(x.get(COL_OC))) for x in r]


def _n(v):
    try:
        return float(v)
    except (TypeError, ValueError):
        return None


def _dig(v):
    return re.sub(r'\D', '', str(v or ''))


def consistencia(d):
    """Verificação 2: consistência interna do pedido (vale com ou sem OC).
    Devolve [(status, item, pedido, referência, detalhe)], status em OK / ATENÇÃO / ERRO / INFO."""
    p, itens, cli = d['pedido'], d['itens'], d['cliente'] or {}
    out = []
    add = lambda st, item, val='', ref='', det='': out.append((st, item, str(val or ''), str(ref or ''), det))

    amostra = 'AMOSTRA' in str(p.get('OC') or '').upper() or any(
        x in str(p.get('Empresa') or '').upper() for x in ('SOL NASCENTE PAPEIS', 'FIBRA PAPEIS'))
    if amostra:
        add('INFO', 'Pedido interno / amostra', p.get('OC') or p.get('Empresa'), '', 'Preço zero aceito.')
    if p.get('Situação') != 'NORMAL':
        add('INFO', 'Situação', p.get('Situação'), '', 'Pedido não está NORMAL.')
    # cliente
    cnpj_p, cnpj_c = _dig(p.get('CNPJ') or p.get('CNPJ Padrão')), _dig(cli.get('CNPJ / CPF'))
    if not cnpj_p:
        add('ERRO', 'CNPJ do pedido', 'vazio', cnpj_c)
    elif cnpj_c and cnpj_p != cnpj_c:
        add('ERRO', 'CNPJ pedido × cadastro', cnpj_p, cnpj_c,
            'Mesma raiz, outro estabelecimento.' if cnpj_p[:8] == cnpj_c[:8] else 'CNPJ diferente do cadastro do cliente.')
    else:
        add('OK', 'CNPJ', cnpj_p, cnpj_c)
    ie_p, ie_c = _dig(p.get('I.E.') or p.get('IE Padrão')), _dig(cli.get('I.E.'))
    if ie_p and ie_c and ie_p.lstrip('0') != ie_c.lstrip('0'):
        add('ATENÇÃO', 'IE pedido × cadastro', p.get('I.E.'), cli.get('I.E.'))
    if not (p.get('Faturar por') or p.get('Faturar por padrão')):
        add('ERRO', 'Faturar por', 'vazio', '', 'Não dá para saber qual empresa emite a nota.')
    else:
        add('OK', 'Faturar por', p.get('Faturar por') or p.get('Faturar por padrão'))
    # itens e totais
    if not itens:
        add('ERRO', 'Itens', 'nenhum item no pedido')
    soma = 0.0
    for it in itens:
        q, v, s = _n(it.get('Qtd')), _n(it.get('Valor')), _n(it.get('Sub Total'))
        nome = f"{it.get('Nome') or it.get('Produto')} {it.get('Formato') or ''}".strip()
        if not q or (not v and not amostra):
            add('ERRO', f'{nome}: qtd/preço', f'{q} × {v}', '', 'Item sem quantidade ou sem preço.')
        elif s is not None and abs(round(q * v, 2) - s) > 0.02:
            add('ERRO', f'{nome}: qtd × preço', f'{q:g} × {v:.2f} = {q * v:.2f}', f'subtotal {s:.2f}')
        un = str(it.get('Unid') or '').upper()
        if q and un in ('MIL', 'MILH', 'MILHEIRO', 'RESMA', 'RES', 'RS') and abs(q * 2 - round(q * 2)) > 1e-6:
            add('ERRO', f'{nome}: quantidade', f'{q:g} {un}', 'múltiplo de 0,5', 'Milheiro e resma só em múltiplos de 0,5.')
        elif q and un in ('KG', 'QUILO', 'KILO') and abs(q - round(q)) > 1e-6:
            add('ERRO', f'{nome}: quantidade', f'{q:g} {un}', 'inteiro', 'KG só em números inteiros.')
        if not it.get('Unid'):
            add('ATENÇÃO', f'{nome}: unidade', 'vazia')
        soma += s or 0
    ti, tp = _n(p.get('Total Itens')), _n(p.get('Total Pedido'))
    frete, taxas = _n(p.get('R$ Frete')) or 0, _n(p.get('Taxas extras')) or 0
    cobra = (p.get('Cobrar Frete') or '').upper().startswith('S')
    if ti is not None and abs(ti - soma) > 0.02:
        add('ERRO', 'Total dos itens', f'{soma:.2f}', f'Total Itens {ti:.2f}')
    if tp is not None and ti is not None:
        esperado = round(ti + (frete if cobra else 0) + taxas, 2)
        add('OK' if abs(esperado - tp) <= 0.02 else 'ATENÇÃO', 'Total do pedido', f'{tp:.2f}',
            f'itens {ti:.2f} + frete {frete if cobra else 0:.2f} + taxas {taxas:.2f} = {esperado:.2f}')
    # frete
    tf = (p.get('Tipo de Frete') or '').upper()
    if tf not in ('CIF', 'FOB'):
        add('ERRO', 'Tipo de frete', p.get('Tipo de Frete') or 'vazio')
    if not p.get('Transportadora') and not p.get('Coleta por'):
        add('ATENÇÃO', 'Transportadora', 'vazia')
    if cobra and not frete:
        add('ERRO', 'Frete', 'Cobrar frete SIM', 'R$ Frete vazio', 'Frete a cobrar sem valor.')
    if tf == 'FOB' and cobra:
        add('ATENÇÃO', 'Frete', 'FOB', 'Cobrar frete SIM', 'Em FOB o frete é do cliente.')
    # pagamento
    pag = (p.get('Pagamento') or '').upper()
    if not pag:
        add('ERRO', 'Pagamento', 'vazio')
    if not p.get('Condições'):
        add('ATENÇÃO', 'Condições', 'vazio', '', 'Sem prazo de pagamento.')
    if 'ANTECIPADO' in pag and not _n(p.get('Valor pago')):
        add('INFO', 'Pagamento antecipado', 'aguardando', '', 'Valor pago ainda não lançado.')
    # OC
    if not d['oc']:
        add('INFO', 'OC', 'não anexada', '', 'Pedido sem OC: conferida só a consistência interna.')
    elif d['oc'].get('origem'):
        add('INFO', 'OC', f"do pai {d['oc']['origem']}", '', 'Saldo sem OC própria: usada a OC do pedido pai.')
    if d['oc'] and not p.get('Previsão OC'):
        add('ERRO', 'Previsão OC', 'vazia', '', 'OC anexada sem o prazo dela lançado em Previsão OC.')
    return out
```
