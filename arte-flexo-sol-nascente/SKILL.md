---
name: "arte-flexo-sol-nascente"
description: "Use ao criar, revisar ou entregar artes de papel de seda em flexografia para a Sol Nascente Papéis: repetição que fecha no cilindro (fechamentos x cores; padrão 330/420 mm), cores Pantone Solid Coated e PDF no padrão da empresa (ficha técnica + folha)."
---

# Artes flexo: Sol Nascente Papéis

## Como a gráfica trabalha
- Papel de seda (também kraft e barreira) impresso em flexografia com clichê, cores Pantone chapadas, sem retícula. A bobina tem corte aleatório: o tamanho da folha não define a arte, a estampa precisa ser contínua.
- **Fechamentos (cilindros) disponíveis e quantidade de cores** (regra do usuário, 30/11/2026). Há um limite de cilindros: o fechamento só pode ser um destes, com no máximo estas cores (fechamento em cm; 33 = 330 mm). Vale para **criar e para revisar** artes:

  | Corte individual | | Corte aleatório | |
  |---|---|---|---|
  | Fechamento | Cores até | Fechamento | Cores até |
  | 28 | 2 | 32 | 4 |
  | 30 | 3 | **33** | 3 |
  | 33 | 3 | **42** | 2 |
  | 40 | 1 | 48 | 2 |
  | 50 | 2 | 50,5 | 4 |
  | | | 56 | 4 |
  | | | 60 | 4 |
  | | | 65 | 4 |
  | | | 70 | 4 |

  - **Padrão de criação: 33 e 42.** Atenção às cores: o **42 só serve para até 2 cores**; com 3 cores no corte aleatório o padrão é só o 33 (ex. não dá para criar arte em 42 com 3 cores).
  - Quando for preciso usar **qualquer fechamento diferente de 33 e 42**, avisar com **MUITA ÊNFASE** (destacado, no começo da resposta e na entrega) que a arte está num **CILINDRO FORA DO PADRÃO DE CRIAÇÃO DE ARTES**, e dizer o motivo: atender à quantidade de cores ou deixar o espaçamento mais próximo do padrão enviado pelo cliente.
  - Quanto maior o fechamento, maior o cilindro e **maior o custo**: entre os fechamentos que servem, preferir o menor. O fechamento **28 tem qualidade de impressão um pouco inferior**: avisar quando usar.
  - Combinação fora da tabela (fechamento que não existe ou cores acima do limite) não pode ser impressa: na criação, não usar; na revisão (prova da clicheria ou arte recebida), apontar e sugerir REPROVAR.
  - **"Clichê de X cm" é a LARGURA do clichê, não o fechamento** (regra do usuário, 10/12/2026). Quando o pedido diz "clichê de 60 cm", "clichê de 50", "com clichê de 60cm", isso é a largura do clichê (atravessa a máquina, a dimensão L da arte); o fechamento continua no padrão (330 primeiro, 420 só até 2 cores). O fechamento é uma questão técnica e só muda quando o pedido diz isso **explicitamente** ("fechamento 600", "cilindro de 600 mm", "passo de X", "repetição a cada X"). Nunca tirar um fechamento fora do padrão de "clichê de X cm". Na entrega, escrever "clichê com X cm de largura". Erro que gerou a regra: Juliana Ingles 60x120 v1 (10/12/2026), feita no cilindro 600 por causa de "clichê de 60cm"; corrigida na v2 em 330.
- No corte aleatório, no sentido da máquina, o passo da repetição tem que dividir o fechamento exatamente (330: 330, 165, 110, 82,5, 66, 55...; 420: 420, 210, 140, 105, 84, 70...; 560: 280, 186,7, 140, 112...). Na largura não há amarração.
- **Prioridade: fechamento em 330 mm** (regra do usuário, 18/11/2026), dentro da tabela acima. Comece sempre pelo 330: ajuste o passo ao divisor de 330 mais próximo do pedido, mexendo o mínimo no tamanho ou no espaçamento do motivo. Use o 420 (só até 2 cores) quando fechar em 330 deixaria o padrão visivelmente diferente do que foi pedido e o 420 fica bem mais perto. Como referência, um ajuste de até uns 5% no passo é aceitável no 330. Exemplo: um passo pedido de 140 mm cairia em 165 ou 110 no 330 (cerca de 18% a 21% de diferença), mas fecha exato em 420, então vai para o 420 se a arte tiver até 2 cores. Com 3 ou 4 cores e passo que não fecha em 330, comparar os outros fechamentos permitidos para essa quantidade de cores (ex. 3 cores e passo 140: 560 = 4 x 140 é o menor que fecha exato) e mostrar as opções: o 330 (padrão, com o ajuste que ele exige) e o fora do padrão mais próximo, com o aviso enfático. Sempre que não usar o 330, diga na entrega por que o 330 não serviu (o passo pedido e o passo que ficaria no 330).
- Corte individual (quando o pedido diz "corte individual"): todas as folhas saem exatamente iguais. Não existe repetição nessa arte: a arte é a própria folha, no formato pedido. O fechamento e as cores seguem a tabela do corte individual acima (28, 30, 33, 40 e 50, cada um com seu limite de cores). Na ficha: `sentido=False` (sem "Sentido da repetição"), nenhuma cota de passo ou de repetição e Observações só "CORTE INDIVIDUAL SEM RETICULADO" (`obs=['CORTE INDIVIDUAL SEM RETICULADO']`). A margem de 1 mm vale igual. Supor cilindro num corte individual foi um erro corrigido pelo usuário na Steve Madden 70x30 (17/11/2026).
- O clichê é enrolado no cilindro e na emenda fica um pequeno espaço entre as artes. Isso é normal. Se o fundo for contínuo (grade, listras, chapado), avisar logo no início que a emenda vai aparecer, para a produção e o cliente saberem.
- Módulo de encaixe: quando pedirem, a emenda é "torta", passa só pelo fundo e fica a pelo menos 2,5 mm de qualquer desenho. Entregar só o módulo, para colar lado a lado no Corel (Etapa e repetição com deslocamento igual ao passo).
- Usam CorelDRAW 2019. O Corel 2019 abre o PDF gerado pelo `ficha.py` (testado com o usuário): PDF 1.7, textos em curvas (sem fontes), sem XObject, sem camadas, cores especiais com função tipo 2. PDF cru do reportlab dá "formato de arquivo inválido": nunca entregar PDF sem passar por `gerar()` ou `limpar_pdf()`.
- Não existe como gerar .CDR fora do Corel. Se pedirem CDR, mandar o PDF limpo (ou SVG) e o usuário salva como CDR no Corel.
- SVG também abre no Corel (bom para montagem): `pdf_para_svg()` gera um grupo por cor, com o nome da Pantone; as cores chegam em RGB e o usuário aplica a Pantone em cada grupo.

## Regras de arte
- Só cores especiais com o nome exato da cartela PANTONE Solid Coated ("PANTONE 7426 C"). Preto é preto puro e aparece na ficha como "Pantone PRETO". Nada de CMYK/RGB na arte; retícula vira chapado.
- Traço ou vazado abaixo de 0,15 mm e microtexto abaixo de uns 2 mm de altura são arriscados em papel seda: avisar.
- Conferir sempre: fechamento x cores na tabela de fechamentos (fora de 33 e 42 = aviso enfático de cilindro fora do padrão), passo x cilindro (330 primeiro; se não ficou em 330, a justificativa está na entrega), motivos cortados na borda aparecem pela metade dos dois lados (malha centralizada: corte de cima = corte de baixo, esquerda = direita), nada de desenho cortado na emenda. No corte individual não há passo nem emenda: conferir o formato e a margem.
- Margem de 1 mm na largura (regra do usuário, 17/11/2026). No formato final, dentro do quadro (C x L):
  - a arte fica centralizada no quadro e termina a 1 mm da borda de cima e a 1 mm da borda de baixo. O desenho que passa dessas linhas é cortado reto nelas (corte de verdade na curva: não some nem muda de lugar);
  - nas laterais (esquerda e direita, sentido da máquina) não tem margem: a arte vai até a borda e é cortada nela;
  - o fundo (cor chapada, ou o papel simulado) não tem margem: preenche 100% do quadro, inclusive essa faixa de 1 mm;
  - vale para a página 2, para a arte dentro da ficha e para o módulo do clichê. Os cortes internos da tela (ex.: as folhas 15x15 dentro do 30x30) não ganham margem;
  - referências do usuário, feitas no Corel: Van-Dal 30x70 v1 e Nacho Man 2026 30x30 e 15x15 v1. Nas duas, a tinta vai de 1,00 a L − 1,00 mm, encosta nas laterais, o fundo kraft cobre o quadro todo e o centro da tinta cai no meio da folha;
  - o `gerar()` e o `limpar_pdf()` fazem esse corte sozinhos (`margem=1.0`). O fundo é reconhecido por cobrir o quadro inteiro, então ele tem que ser um retângulo (ou imagem) do tamanho da arte.
- Logomarcas distribuídas (estampa com a logo do cliente repetida), na primeira versão de uma arte e quando o pedido não diz a orientação, tamanho ou espaçamento (regra do usuário, 18/11/2026):
  - **orientação:** a logo inclinada a **40°**, subindo da esquerda para a direita, para a estampa ficar na diagonal. Se o pedido ou o cliente disser a orientação (reta, vertical, outro ângulo), vale o que foi pedido;
  - **tamanho:** a logo com uns **40 mm** na maior dimensão (sem a inclinação);
  - **espaçamento:** uns **35 mm** de borda a borda entre uma logo e a próxima, um pouco menor que os ~40 mm usados até agora;
  - esses valores são o ponto de partida: tamanho e espaçamento podem mudar um pouco para o passo fechar em 330 mm (ver a prioridade do cilindro). Diga na entrega os valores que ficaram (ângulo, tamanho da logo, espaçamento e passo) e cote o tamanho da logo e o espaçamento na ficha;
  - a partir da v2, siga o que o cliente aprovou ou pediu na versão anterior.
- Arte distribuída no corte aleatório: centralizada e simétrica (regra do usuário, 18/11/2026). A estampa preenche a folha inteira, com a malha de motivos/logos centralizada no quadro (C x L):
  - se um motivo é cortado na borda de cima, o corte correspondente aparece na borda de baixo, na mesma medida; o mesmo vale para a esquerda e a direita (começo e fim da folha, sentido da máquina);
  - o centro da malha cai no centro da folha. Não começar a estampa encostada num canto, com motivos inteiros de um lado e cortados só do outro;
  - em cima e embaixo, o corte é na linha da margem de 1 mm (ver "Margem de 1 mm na largura"), então a simetria é contada a partir dessas linhas;
  - isso mostra ao cliente que, no corte aleatório, as logos são cortadas nas bordas. Na entrega, conferir visualmente a simetria (corte de cima = corte de baixo, esquerda = direita);
  - se o pedido definir outra posição para a estampa, vale o pedido.
- **Cor clara sobre fundo escuro: 30% de transparência na arte** (regra do usuário, 03/12/2026). Quando a arte tem fundo chapado (`fundo='PANTONE ...'`) de cor um pouco escura, o fundo interfere nas tintas claras impressas por cima: o branco (e outras cores claras) não fica tão branco, fica puxado para a cor do fundo (ex.: branco sobre azul sai levemente azulado). Para mostrar isso ao cliente:
  - na arte (página 2 e arte dentro da ficha), os elementos claros sobre o fundo levam uns **30% de transparência** (`c.setFillAlpha(0.7)` no reportlab, só nesses elementos, com `saveState`/`restoreState`). A cor continua sendo a mesma tinta (ex.: "BRANCO" nas Cores da ficha); a transparência é só a simulação;
  - através da transparência só pode aparecer o **fundo**: se houver outra cor por baixo (grade, listras), desenhar antes o mesmo caminho na cor do fundo, opaco, e depois a cor clara com transparência por cima (senão a linha de baixo aparece através do branco, o que não acontece na impressão);
  - nas **Observações** da ficha, avisar o cliente, ex.: "BRANCO SOBRE FUNDO AZUL: NA IMPRESSÃO O BRANCO / FICA LEVEMENTE AZULADO (SIMULADO NA ARTE / COM 30% DE TRANSPARÊNCIA)" (linhas curtas, até uns 45 caracteres, para caber no quadro);
  - o `ficha.py` copia a transparência (ExtGState `/ca`) para as duas páginas; conferir na renderização que o claro aparece puxado para o fundo nas duas. Primeiro caso: HiDogz 2026 25x25 e 35x35 v2 (fundo 2728 C, branco e Warm Red C).
- **Branco (ou cor muito clara) sobre fundo branco / papel natural claro: fundo cinza claro de simulação** (regra do usuário, 10/12/2026). Tinta branca sobre papel branco (seda branco, barreira, fundo "Natural do substrato" claro) não aparece na maioria dos monitores. Para mostrar a arte:
  - na arte (página 2 e arte dentro da ficha), desenhar **antes de tudo** um retângulo do quadro inteiro em **cinza claro fraco**, `Color(0.85, 0.85, 0.85)` (RGB, não é tinta e não vira separação), e a tinta branca por cima com a cor real (`'BRANCO'` com `lab_extra={'BRANCO': (100.0, 0.0, 0.0)}`). O retângulo cobre o quadro, então o `gerar()` o trata como fundo (sem margem);
  - na ficha, o **Fundo continua "Natural do substrato"** (o cinza não entra em Cores nem em Fundo) e as **Observações** avisam: "FUNDO CINZA SÓ PARA VISUALIZAR O BRANCO:" / "NÃO É IMPRESSO (PAPEL NATURAL)";
  - não simular o branco escurecendo a tinta (ex. Warm Gray 1 C com tinta de 35%, como vinha nas artes antigas do Corel): o branco fica branco e quem muda é o fundo simulado;
  - vale também para outras cores muito claras sobre papel branco (ex. creme, amarelo bem claro) quando ficarem pouco visíveis na tela; na entrega, dizer numa linha que o cinza é só simulação. Caso: Juliana Ingles 60x120 v3.
- **Uma curva por motivo, nunca a estampa inteira num caminho só** (regra do usuário, 02/12/2026). Cada motivo (cada logo, cada desenho da estampa) é um caminho próprio no PDF (`beginPath` + `drawPath` por motivo), com os seus furos dentro dele (miolo do O, do B, vazados, ornamentos). Nunca juntar todos os motivos num único caminho:
  - o Corel importa um caminho com tudo como uma curva combinada só: as logos vêm grudadas e não dá para mover ou apagar uma delas;
  - para soltar, o usuário teria que usar "Separar curva" (Ctrl+K), que quebra cada letra: os furos viram objetos à parte, preenchidos na mesma cor, e os vazados saem chapados no clichê (mesmo que na tela pareça certo). Foi o que aconteceu na Libano 30x30 v1 (02/12/2026);
  - com uma curva por motivo, no Corel cada logo já vem solta (no máximo "Desagrupar tudo"), com os vazados certos;
  - antes de entregar, `ficha.conferir_curvas('saida.pdf')` (página da arte) tem que mostrar pelo menos um caminho por motivo desenhado e nenhum caminho com motivos demais (`ok=True`).
- **Arte a partir de imagem/padrão enviado: reproduzir os desenhos originais, nunca fazer "releitura" sem avisar** (regra do usuário, 09/12/2026). Quando o pedido traz uma imagem de referência (padrão, estampa, logo, desenho), cada elemento da arte tem que ser **o mesmo desenho da referência**, contornado dela, com a mesma espessura de traço e as mesmas proporções. Não redesenhar "no mesmo estilo", não trocar ícones por versões parecidas (outra xícara, outro hambúrguer) e não padronizar a espessura de linha. Se for impossível reproduzir algum elemento (imagem borrada, pequena demais, cortada), **avisar antes de entregar** qual elemento foi redesenhado e por quê, e deixar isso escrito na entrega. Erro que gerou a regra: Pause 30x30 v2, com os ícones redesenhados e traço de 1,15 mm, mais grosso que o da imagem da cliente, sem aviso.
  - Se a imagem é um padrão que se repete, medir o período (autocorrelação) e usar **um módulo da própria imagem**, na mesma escala relativa entre os elementos; ajustar só a escala geral para o passo fechar no cilindro.
- Como contornar: se o motivo se repete na imagem, alinhar as cópias com precisão subpixel e tirar a média (fica mais nítido); separar as cores por desmistura linear (branco + tintas); contornar com marching squares e ajustar curvas Bézier (Schneider) com detecção de cantos. Conferir o desvio sobrepondo ao original e mostrar uma comparação ampliada.

## Padrão de entrega: PDF de 2 páginas
- Nome: `cliente_LxC_vN.pdf` (minúsculas, sem acento, com `_`). LxC em cm: L = largura (atravessa a máquina), C = comprimento (sentido da repetição). Ex.: `nico_e_pippa_30x70_v1.pdf`.
- Página 2: só a arte, 1:1, no tamanho C x L da folha. Folha curta (ex. 50x35) mostra duas folhas (700 mm) e a ficha ganha a linha de corte vermelha tracejada. Vetorial, só com as cores da arte, **exatamente as mesmas cores da arte da página 1** (mesma Pantone com a mesma definição: Lab e função tipo 2; regra do usuário, 24/11/2026). A arte termina a 1 mm das bordas de cima e de baixo; o fundo vai até a borda (ver Regras de arte).
- Tela com mais de uma folha na largura (ex.: folha 24x24 numa tela de 50x48, que é L 500 x C 480, ou seja, 2 x 2 folhas): marcar também os cortes na largura, com linhas vermelhas tracejadas de ponta a ponta da arte. As pistas ficam centradas e a sobra vira refile igual nas duas bordas: 500 - 2 x 240 = 20, então os cortes ficam em 10, 250 e 490 mm. À direita da arte entram as cotas verticais (36 pt, a 27,89 mm da borda): da borda de cima até o corte do meio (250,00 mm) e a pista de baixo (240,00 mm). No `gerar()`: `cortes=[240]` (comprimento) e `cortes_h=[10, 250, 490]` (largura); as cotas da direita saem sozinhas. Esquecer os cortes na largura foi um erro corrigido pelo usuário na VIDE 24x24 (10/11/2026).
- Página 1: ficha técnica, gerada pelo `ficha.py` abaixo, que reproduz o modelo do Corel com as medidas originais:
  - Largura da página max(800, C+200) mm (700x500 vira 1000) e altura L+300 mm. Bloco de 700 mm centralizado.
  - Cabeçalho 700x70 mm: logomarca oficial da Sol Nascente Papéis SEMPRE no quadrado da esquerda (célula de 130 x 70 mm; regra do usuário, 18/11/2026; vem embutida no `ficha.py` como `LOGO_SN`), "Arte: NOME LxC" (Arial Bold 48 pt), "Data: dd/mm/aaaa" e "Versão: 0N" (Arial 36 pt, à direita).
  - Arte 1:1 com o topo a 150 mm e moldura preta de 0,2 mm. Cotas em azul RGB(51,116,169): comprimento em cima e largura à esquerda (36 pt), o rótulo "Largura", "Sentido da repetição" com a seta, e cotas internas (tamanho do motivo, espaçamento ou passo; 12 a 24 pt).
  - Quadro inferior 700x70 mm: Substrato, Cores (arte) com amostras, Liso, Fundo (chapado) e Observações ("CILINDRO COM FECHAMENTO 330MM" ou "420MM" e "CORTE ALEATÓRIO SEM RETICULADO").
  - Cores especiais com alternativa Lab D50 e função tipo 2, como o Corel exporta; sem sobreimpressão.
  - Textos convertidos em curvas (contornos da Liberation Sans, que tem as mesmas medidas da Arial).

## Conferir o nome da arte antes de criar (OBRIGATÓRIO)
Regra do usuário (26/11/2026). Antes de criar qualquer arte nova (v1), conferir se o nome já existe na base. Sem essa conferência não se monta a arte, não se grava no Dropbox e não se publica. Foi pulada na New Form 30x70 (26/11/2026) e o usuário cobrou.
1. Rodar `conferir_nome.conferir('<Nome da Arte>')` (script abaixo; usa `teamdesk.py` da skill teamdesk-sol-nascente, `dropbox_artes.py` e `publicar_tiiny.py`, com as credenciais do documento do Projeto `claude/credenciais.md` nas variáveis de ambiente). Ele procura o nome, sem acento, maiúsculas, espaços e símbolos (e sem tipo de papel e gramatura nos produtos), em:
   - TeamDesk: `Referência da Arte` dos Pedidos, `Nome` dos Produtos, `Identificação` dos Clichês e `Empresa` dos Clientes;
   - Dropbox: pastas em `/SolNascente/Artes Clientes/`;
   - tiiny.host: links que começam com o nome.
2. Resultado:
   - **LIVRE** (nada igual): seguir com a arte;
   - **JÁ EXISTE** ou **parecido** (igual em Pedidos, Produtos, Clichês, Dropbox ou tiiny, ou um nome contém o outro): **decidir pelo histórico antes de perguntar** (regra do usuário, 10/12/2026; caso ATL 2027):
     - **Arte nova com o ano** (não perguntar): o layout pedido é diferente das artes que já existem, o pedido não fala em reimpressão, e as artes existentes do cliente já viraram pedido e clichê (pedido finalizado ou clichê cadastrado). Não é reimpressão nem vN+1 de nenhuma delas: é arte nova, com o nome do cliente + ano: o **ano corrente**, mesmo em dezembro (regra do usuário, 10/12/2026, caso Juliana Ingles 2026; substitui a antiga regra do "ano seguinte a partir de dezembro"); se esse nome também já existir, o próximo ano livre (ex.: em 10/12/2026, com ATL e ATL 2026 já com clichê → **ATL 2027**). Conferir o nome novo com `conferir_nome.py` (tem que dar LIVRE) e seguir com a v1. Na entrega, dizer numa linha por que virou arte nova e quais artes o cliente já tem;
     - **Mesmo desenho em formato ou clichê novo = arte nova com o ano** (regra do usuário, 10/12/2026; caso Juliana Ingles 2026): pedido para "ajustar essa arte para outro formato" (outra largura de clichê, outra folha) de uma arte que já tem clichê cadastrado é arte nova, porque vai gerar um clichê novo: nome do cliente + ano (ex.: JULIANA INGLES, com clichês 2937 e 3367, pedida em 60x120 com clichê de 60 cm → **JULIANA INGLES 2026** v1, pasta e link novos). Não usar o nome antigo, para não duplicar o nome no cadastro de clichês. O desenho continua o da arte original;
     - **reimpressão**: só quando o pedido diz reimpressão/repetir, ou quando o layout enviado é igual ao de uma arte que já existe: perguntar se é para usar a arte e o clichê que já existem;
     - **nova versão (vN+1)**: só quando a arte existente ainda não virou clichê (em criação ou aprovação) e o pedido é ajuste dela;
     - ficou em dúvida entre esses casos (ex. layout parecido com uma arte existente): aí sim perguntar, mostrando o que achou;
     - erro que gerou a regra: ATL 40x60 (10/12/2026), layout novo de um cliente com ATL (2021) e ATL 2026 já em clichê; o Saitama perguntou se era v2 da ATL 2026, reimpressão ou arte nova, em vez de criar a ATL 2027;
   - cliente encontrado: listar as artes que ele já tem (`artes_do_cliente`) e perguntar se a nova substitui alguma delas.
3. Na entrega, uma linha com o resultado da conferência (ex.: "Nome conferido: livre no TeamDesk, no Dropbox e no tiiny.host; o cliente já tem a arte VALORIE").
4. Correção ou nova versão de uma arte que nós mesmos criamos nesta conversa não precisa de nova conferência. Pedido para "ajustar" uma arte que **não** foi criada nesta conversa (link ou arquivo de uma arte já existente, feita no Corel ou em outra conversa) **precisa** da conferência: foi pulada na Juliana Ingles 60x120 (10/12/2026) e a arte saiu com o nome de uma arte que já tinha clichê.

## conferir_nome.py
```python
"""Confere se o nome de uma arte nova já existe na Sol Nascente Papéis, ANTES de criar a arte.

Procura no TeamDesk (Referência da Arte dos pedidos, nome dos produtos, identificação dos clichês e
empresa dos clientes), na pasta do Dropbox (/SolNascente/Artes Clientes/<Nome>) e nos links do
tiiny.host. Compara sem acento, sem maiúsculas, sem espaços/símbolos e sem o tipo de papel e a
gramatura dos produtos ("PAPEL SEDA NEW FORM 20G" -> "NEWFORM").

    import conferir_nome as cn          # TEAMDESK_TOKEN (e, se houver, credenciais do Dropbox e TIINY_API_KEY) no ambiente
    r = cn.conferir('New Form')
    print(cn.resumo(r))
"""
import json, os, re, unicodedata
import requests

_PAPEL = r'\b(PAPEL|SEDA|KRAFT|PARDO|BARREIRA|TECH|RECICLADO|TRANSLUCIDO|ESPECIAL|IMPORTADO|BOBINA|BOBINAS|FOLHAS?)\b'
_GRAM = r'\b\d+([.,]\d+)?\s*(G|GR|GRM|GRS|GRAMAS?)\b|\b\d+\s*X\s*\d+\b'


def chave(s, produto=False):
    """Nome normalizado para comparar: sem acento, maiúsculo, só letras e números."""
    s = unicodedata.normalize('NFKD', str(s or '')).encode('ascii', 'ignore').decode().upper()
    if produto:
        s = re.sub(_GRAM, ' ', s)
        s = re.sub(_PAPEL, ' ', s)
    return re.sub(r'[^A-Z0-9]', '', s)


def _compara(nome, valor, produto=False):
    a, b = chave(nome), chave(valor, produto)
    if not a or not b:
        return None
    if a == b:
        return 'igual'
    if len(b) >= 3 and (a in b or b in a):
        return 'parecido'
    return None


def _teamdesk(nome):
    import teamdesk as td
    achados = []
    termos = {w for w in re.findall(r'[A-Za-z0-9]{3,}', unicodedata.normalize('NFKD', nome)
                                    .encode('ascii', 'ignore').decode())} or {nome}
    termo = max(termos, key=len)                    # filtro largo no servidor, comparação fina aqui
    fontes = [('Pedido', ['Pedido #', 'Referência da Arte', 'Empresa', 'Criado em', 'Arte', 'Etapa', 'Situação'],
               'Referência da Arte', False),
              ('Produto', ['Produto #', 'Nome', 'Clichê', 'Ativo'], 'Nome', True),
              ('Clichê', ['Id', 'Identificação', 'Localização', 'Fechamento'], 'Identificação', False),
              ('Cliente', ['Código #', 'Empresa', 'Cidade', 'UF', '# Pedidos'], 'Empresa', False)]
    for tabela, cols, campo, produto in fontes:
        for x in td.consultar(tabela, cols, filtro=f'Contains([{campo}],"{termo}")'):
            t = _compara(nome, x.get(campo), produto)
            if t:
                achados.append(dict(tabela=tabela, tipo=t, valor=x.get(campo), registro=x))
    # artes que os clientes encontrados já têm
    outras, vistos = [], set()
    for emp in {str(a['valor']).replace('"', '') for a in achados if a['tabela'] == 'Cliente'}:
        for p in td.consultar('Pedido', ['Pedido #', 'Referência da Arte', 'Criado em', 'Arte', 'Etapa'],
                              filtro=f'[Empresa]="{emp}"'):
            if p.get('Pedido #') not in vistos:
                vistos.add(p.get('Pedido #')); outras.append(p)
    return achados, outras


def _dropbox(nome):
    if not os.environ.get('DROPBOX_REFRESH_TOKEN'):
        return None
    import dropbox_artes as dbx
    st, d = dbx._rpc('files/list_folder', {'path': dbx.BASE})
    if st != 200:
        return dict(erro=str(d)[:200])
    pastas, cur = [], d
    while True:
        pastas += [e['name'] for e in cur.get('entries', []) if e.get('.tag') == 'folder']
        if not cur.get('has_more'):
            break
        st, cur = dbx._rpc('files/list_folder/continue', {'cursor': cur['cursor']})
    return [dict(pasta=p, tipo=_compara(nome, p)) for p in pastas if _compara(nome, p)]


def _tiiny(nome):
    if not os.environ.get('TIINY_API_KEY'):
        return None
    import publicar_tiiny as tiiny
    a = chave(nome).lower()
    return sorted(d for d in tiiny.situacao()['dominios'] if d and d.startswith(a))


def conferir(nome):
    """Devolve dict(nome, livre, teamdesk, artes_do_cliente, dropbox, tiiny).
    livre=False quando o nome (normalizado) já existe igual em Pedidos, Produtos, Clichês, Dropbox ou tiiny."""
    td, outras = _teamdesk(nome)
    dbx, tny = _dropbox(nome), _tiiny(nome)
    iguais = [a for a in td if a['tipo'] == 'igual' and a['tabela'] != 'Cliente']
    iguais += [p for p in (dbx or []) if isinstance(p, dict) and p.get('tipo') == 'igual']
    iguais += [d for d in (tny or [])]
    return dict(nome=nome, livre=not iguais, iguais=iguais, teamdesk=td, artes_do_cliente=outras,
                dropbox=dbx, tiiny=tny)


def resumo(r):
    L = [f"Nome da arte: {r['nome']} -> {'LIVRE' if r['livre'] else 'JÁ EXISTE'}"]
    for a in r['teamdesk']:
        x = a['registro']
        k = x.get('Pedido #') or x.get('Produto #') or x.get('Id') or x.get('Código #')
        L.append(f"  TeamDesk {a['tabela']} {k}: {a['valor']} ({a['tipo']})")
    for p in r['artes_do_cliente']:
        L.append(f"  Arte do cliente: {p.get('Referência da Arte')} (pedido {p.get('Pedido #')}, "
                 f"{str(p.get('Criado em'))[:10]}, {p.get('Arte')}, {p.get('Etapa')})")
    if r['dropbox'] is None:
        L.append('  Dropbox: não conferido (sem credenciais)')
    else:
        L += [f"  Dropbox: pasta {p['pasta']} ({p['tipo']})" for p in r['dropbox']] or ['  Dropbox: nenhuma pasta com esse nome']
    if r['tiiny'] is None:
        L.append('  tiiny.host: não conferido (sem chave)')
    else:
        L += [f"  tiiny.host: {d}" for d in r['tiiny']] or ['  tiiny.host: nenhum link com esse nome']
    return '\n'.join(L)
```

## Como gerar
0. **Antes de tudo (arte nova):** conferir o nome com `conferir_nome.py` (ver "Conferir o nome da arte antes de criar"). Nome que já existe: parar e perguntar.
1. Montar a arte como PDF de uma página em 1:1 (C x L mm) com cores especiais (reportlab `CMYKColorSep(..., spotName='PANTONE XXXX C')`). Fundo chapado: um retângulo do quadro inteiro. Cada motivo num caminho próprio (`beginPath` + `drawPath` por logo/desenho, com os furos dentro), nunca a estampa inteira num caminho só (ver "Uma curva por motivo"). A estampa pode encostar nas bordas: o `gerar()` corta a arte a 1 mm em cima e embaixo e deixa o fundo inteiro.
2. A logomarca da Sol Nascente já está embutida no `ficha.py` (`LOGO_SN`, vetorial, cores da marca) e o `gerar()` a coloca sozinho no quadrado da esquerda do cabeçalho: não passar `modelo` e não pedir ficha nem logo ao usuário. Toda ficha entregue tem que sair com essa logo. `carregar_modelo('<ficha>.pdf')` só se o usuário pedir para usar a logo de uma ficha específica.
3. Salvar o código abaixo como `ficha.py` (usa `reportlab`, `pikepdf` e a fonte Liberation Sans, que tem as mesmas medidas da Arial) e rodar, por exemplo:
```python
import ficha
ficha.gerar('arte.pdf', ficha.nome_arquivo('Nico e Pippa', '30x70', 2),
            nome='Nico e Pippa', formato='30x70', versao=2,
            substrato='Papel Seda 20grm', cores=['PANTONE 7426 C', 'PANTONE 578 C'],
            cilindro=330,                       # 330 é a prioridade; 420 só até 2 cores; outros = fora do padrão. Logo entra sozinha
            cotas=[dict(p1=(20, 40), p2=(230, 40), off=12, size=18, eixo='h')])  # mm na arte
```
4. Cor Pantone nova: buscar o Lab D50 (Solid Coated) e passar `lab_extra={'PANTONE XXXX C': (L, a, b)}`. Sem isso a separação sai certa, mas a amostra na tela fica preta. Ao abrir o PDF, o Corel troca o Lab pelo da paleta dele: se o usuário devolver um PDF exportado do Corel, copiar o Lab da Separation para o `PANTONE_LAB` (foi assim com a 172 C).
5. Arte ou módulo avulso (sem ficha): `ficha.limpar_pdf('entrada.pdf', 'saida.pdf')` regrava na estrutura que o Corel abre e já corta a margem de 1 mm (`margem=0` para não cortar). SVG por cor: `ficha.pdf_para_svg('saida.pdf', 0, 'saida.svg')`.
6. Antes de entregar: renderizar as duas páginas e conferir medidas, nomes das cores, passo x cilindro e emenda; `pdffonts` deve sair vazio; `ficha.conferir_cores('saida.pdf')` tem que voltar vazio (mesma definição de cada Pantone na ficha e na página 2) e, renderizando as duas páginas, a cor da arte na página 2 tem que ser igual à da arte dentro da ficha (regra do usuário, 24/11/2026: página 2 com cor diferente da página 1 não pode ser entregue); `ficha.conferir_margem('saida.pdf')` tem que dar cima e baixo de 1,00 mm ou mais (`ok=True`); `ficha.conferir_curvas('saida.pdf', motivos=N)` tem que dar `ok=True` (uma curva por motivo; N = quantos motivos aparecem na folha, inteiros ou cortados; os que ficam inteiros fora da folha são removidos pelo `gerar()` e não contam); conferir na página 1 que a logomarca da Sol Nascente aparece no quadrado da esquerda do cabeçalho. Gravar o PDF no Dropbox (ver "Guardar no Dropbox") e entregar o PDF (e o SVG por cor, se for montar no Corel).

## Guardar no Dropbox (toda arte gerada)
Regra do usuário (19/11/2026). Todo PDF de arte gerado (v1, v2, ... e cada correção) vai para o Dropbox logo depois de gerado e conferido, antes de entregar. Não depende de aprovação.
1. Destino: `/SolNascente/Artes Clientes/<Nome da Arte>/<cliente_LxC_vN.pdf>`. A pasta leva só o nome da arte, como o usuário escreve, sem formato nem versão (ex.: `Van-Dal`, `Zini`, `Nacho Man 2026`). Se a pasta já existe (o Dropbox não diferencia maiúsculas), usar a existente; se não existe, criar.
2. Pelo script `dropbox_artes.py` (abaixo), pela API HTTP do Dropbox. O conector do Dropbox no Claude não envia arquivos binários (só texto), então não serve para o PDF; ele serve para listar e conferir pastas.
3. Credenciais: `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET` e `DROPBOX_REFRESH_TOKEN` no documento privado do Projeto `claude/credenciais.md`, carregadas nas variáveis de ambiente. Nunca gravar em arquivo da skill nem do repositório, nem repetir na resposta. App do Dropbox "SolNascente-Claude" (Full Dropbox). Rede: `api.dropboxapi.com` e `content.dropboxapi.com` liberados pelo usuário.
```python
import dropbox_artes as dbx               # credenciais no ambiente
r = dbx.salvar('van_dal_30x70_v2.pdf', 'Van-Dal')
print(r['caminho'], r['pasta_criada'])
```
4. Se já existir um arquivo com o mesmo nome e conteúdo diferente, o script para: perguntar se é para substituir (`sobrescrever=True`) ou subir como nova versão. Arquivo idêntico passa sem erro.
5. Na entrega, dizer numa linha onde o PDF ficou no Dropbox e se a pasta foi criada agora.

## dropbox_artes.py
```python
"""Grava os PDFs das artes da Sol Nascente Papéis no Dropbox, em /SolNascente/Artes Clientes/<Nome da Arte>/.

Pela API HTTP do Dropbox (o conector do Claude não envia arquivos binários). O arquivo vai direto do
disco. Credenciais nas variáveis de ambiente DROPBOX_APP_KEY, DROPBOX_APP_SECRET e DROPBOX_REFRESH_TOKEN
(nunca gravar em arquivo do repositório, que é público).

Uso:
    import dropbox_artes as dbx
    r = dbx.salvar('van_dal_30x70_v2.pdf', 'Van-Dal')
    print(r['caminho'], r['pasta_criada'])
"""
import json, os, re
import requests

BASE = '/SolNascente/Artes Clientes'
API = 'https://api.dropboxapi.com/2'
CONTENT = 'https://content.dropboxapi.com/2'


class ErroDropbox(Exception):
    pass


_cache = {}


def _token():
    if 'token' in _cache:
        return _cache['token']
    try:
        key, secret, refresh = (os.environ[k].strip() for k in
                                ('DROPBOX_APP_KEY', 'DROPBOX_APP_SECRET', 'DROPBOX_REFRESH_TOKEN'))
    except KeyError as e:
        raise ErroDropbox(f'{e.args[0]} não definida: leia as credenciais do documento do Projeto.')
    r = requests.post('https://api.dropboxapi.com/oauth2/token', timeout=60,
                      data={'grant_type': 'refresh_token', 'refresh_token': refresh},
                      auth=(key, secret))
    d = r.json()
    if 'access_token' not in d:
        raise ErroDropbox(f'token: {d}')
    _cache['token'] = d['access_token']
    return _cache['token']


def _hdr(extra=None):
    h = {'Authorization': f'Bearer {_token()}'}
    if 'raiz' not in _cache:                     # conta de equipe: caminhos a partir da raiz da equipe
        r = requests.post(f'{API}/users/get_current_account', headers=h, timeout=60).json()
        _cache['raiz'] = r.get('root_info', {}).get('root_namespace_id')
    if _cache['raiz']:
        h['Dropbox-API-Path-Root'] = json.dumps({'.tag': 'root', 'root': _cache['raiz']})
    h.update(extra or {})
    return h


def _rpc(rota, corpo):
    r = requests.post(f'{API}/{rota}', headers=_hdr({'Content-Type': 'application/json'}),
                      data=json.dumps(corpo), timeout=60)
    try:
        d = r.json()
    except ValueError:
        d = {'erro': r.text[:300]}
    return r.status_code, d


def nome_pasta(nome_arte):
    """Nome da arte como o usuário escreve, sem formato nem versão; tira só o que o Dropbox não aceita."""
    n = re.sub(r'[\\/:*?"<>|]', '', nome_arte).strip().rstrip('.')
    if not n:
        raise ErroDropbox('nome da arte vazio')
    return n


def pasta(nome_arte):
    """Garante a pasta da arte. Devolve (caminho, criada). Usa a pasta existente com o mesmo nome
    (o Dropbox não diferencia maiúsculas)."""
    p = f'{BASE}/{nome_pasta(nome_arte)}'
    st, d = _rpc('files/get_metadata', {'path': p})
    if st == 200:
        if d.get('.tag') != 'folder':
            raise ErroDropbox(f'{p} existe mas não é pasta')
        return d.get('path_display', p), False
    if 'not_found' not in json.dumps(d):
        raise ErroDropbox(f'get_metadata: {d}')
    st, d = _rpc('files/create_folder_v2', {'path': p, 'autorename': False})
    if st != 200:
        raise ErroDropbox(f'create_folder: {d}')
    return d['metadata']['path_display'], True


def salvar(pdf, nome_arte, sobrescrever=False):
    """Grava o PDF em /SolNascente/Artes Clientes/<nome da arte>/<arquivo>. Se já existir um arquivo com o
    mesmo nome, para (ou substitui com sobrescrever=True). Devolve dict(caminho, pasta, pasta_criada, tamanho)."""
    dest, criada = pasta(nome_arte)
    alvo = f'{dest}/{os.path.basename(pdf)}'
    arg = {'path': alvo, 'mode': 'overwrite' if sobrescrever else 'add', 'autorename': False, 'mute': False}
    with open(pdf, 'rb') as fh:
        r = requests.post(f'{CONTENT}/files/upload', timeout=600, data=fh,
                          headers=_hdr({'Content-Type': 'application/octet-stream',
                                        'Dropbox-API-Arg': json.dumps(arg, ensure_ascii=True)}))
    try:
        d = r.json()
    except ValueError:
        raise ErroDropbox(f'upload: HTTP {r.status_code} {r.text[:300]}')
    if r.status_code != 200:
        if 'conflict' in json.dumps(d):
            raise ErroDropbox(f'{alvo} já existe: confirme com o usuário se é para substituir (sobrescrever=True).')
        raise ErroDropbox(f'upload: {d}')
    return dict(caminho=d.get('path_display', alvo), pasta=dest, pasta_criada=criada, tamanho=d.get('size'))
```

## Verificar a prova da clicheria (antes de aprovar o clichê)
Regra do usuário (23/11/2026). A clicheria (Clicheart, Flexoart, CWB Matrizes, Cortsinos) refaz a nossa arte para gravar o clichê e manda uma prova (JPG a 300 dpi, quadro do módulo + quadro de informações). Antes de o usuário aprovar, garantir que as **três artes do pedido** no TeamDesk estão de acordo (regra do usuário, 24/11/2026):
- `Arte Aprovada`: o que o **cliente** aprovou. O cliente não tem o arquivo, então costuma ser uma **captura de tela** da ficha aberta no tiiny.host (PDF do jsPDF com uma imagem só); às vezes é o próprio PDF do padrão.
- `Arte Vetorial`: a arte que **nós** fizemos e mandamos para a clicheria (PDF do padrão ou CDR).
- `Arte Clicheria`: a prova que a **clicheria** fez.
A cadeia é aprovada = vetorial = clicheria: conferir aprovada x vetorial (passo 4) e vetorial x clicheria (passos 2, 3 e 5). Se só uma das duas comparações bater, a sugestão é REPROVAR.

**Referência nova** (regra do usuário, 25/11/2026): os pedidos verificados são artes novas, e o que identifica a arte é o nome no campo `Referência da Arte` do pedido. Esse nome não pode já existir em **Produtos** (no nome do produto, ex. "PAPEL SEDA <ref>", "PAPEL KRAFT <ref>", "PAPEL BARREIRA <ref>") nem em **Clichês** (campo `Identificação`). Conferir com `verificar_prova.referencia_existente(referencia, pedido)` (passo 0).
0. Referência já existe? `r = verificar_prova.referencia_existente(p['Referência da Arte'], pedido)`. Compara os nomes em maiúsculas, sem acento e sem pontuação, tirando do nome do produto o tipo do papel ("PAPEL SEDA", "PAPEL DE SEDA", "PAPEL KRAFT", "PAPEL BARREIRA", "(PP)"...) e a gramatura do fim ("20grm"). Ignora o produto e o clichê do próprio pedido (quando o clichê chega, o pedido ganha produto e clichê com o nome da referência).
   - `r['iguais']` não vazio = a referência já existe: **REPROVAR** e dizer onde (ex. "Clichê 2060 RUBI", "Produto P02461 PAPEL SEDA RUBI"). Pedir para dar outro nome à arte (ex. com o ano ou a coleção) antes de aprovar o clichê, ou, se for a mesma arte, tratar como reimpressão com o clichê que já existe.
   - `r['parecidas']` (um nome contém o outro, ex. "GROWFIT" x "GROWFIT 2026") não muda a sugestão: listar no e-mail em "Confirmar antes de aprovar" para conferir que é mesmo arte nova e que o nome distingue das anteriores.
   - Nenhuma: dizer no relatório "Referência nova: não existe em Produtos nem em Clichês".
1. Baixar com `verificar_prova.baixar(pedido, pasta)` (baixa as três artes; usa `teamdesk.py` da skill teamdesk-sol-nascente; `TEAMDESK_TOKEN` do documento do Projeto). CDR é convertido com o LibreOffice (`soffice`); a arte costuma estar no canto superior esquerdo da página 2: usar `recorte_mm=(0, 0, comprimento, largura)` do formato do item (ex. 30x70 → `(0, 0, 700, 300)`). Arte em tinta branca é pintada de preto para enxergar. **Cor clara** (ex. 7407 C dourado no DULCE RAMONA PALMEIRA, 23548): se a máscara da `nossa_pdf()` sair vazia (`tinta_nossa_mm2` = 0), renderizar a página 2 do PDF original com `pdftoppm -gray` a 4 px/mm e usar limiar 215.
2. `quadro(prova, fechamento_mm)` acha o módulo na prova (passar o fechamento do pedido, 330 ou 420: sem ele a função pode pegar uma linha da repetição de imagem, como no 23549, que deu 453 mm; conferir que `alt_mm` bate com o fechamento); `info()` recorta o quadro de informações: **ler** cores, tamanho da embalagem, área impressa, modo de impressão, pistas x imagens. O fechamento se confere pelo **tamanho da embalagem** (ex. `300 x 330 mm`, `300 x 420 mm`), não pelo campo cilindro/fechamento (regra do usuário, 25/11/2026).
3. `mascara_prova()` + `nossa_pdf()` + `comparar()` (`periodo=True` no corte aleatório: a prova é um módulo que se repete; `periodo=False` no corte individual). Olhar a sobreposição (`recortes()` para ampliar): cinza = igual, vermelho = só na nossa, azul = só na prova. Franjas de 1 px são normais (JPG). As legendas e cotas da prova podem aparecer em azul.
3b. **Repetições iguais entre si** (regra do usuário, 24/11/2026): toda repetição de um elemento tem que ser idêntica às outras, na cor e no desenho. Rodar `repeticoes(prova, q, n_cores, saida)` e **olhar** a imagem `saida` (padrão | repetição, piores primeiro). Qualquer elemento que destoa dos iguais a ele é falha da clicheria, mesmo que pequeno: ex. no RUBI 2026 (23311) uma faceta do diamante saiu em dourado (133 C) em vez de vermelho (Warm Red C) numa coluna, o que vai para os dois clichês (dourado com faceta a mais, vermelho com faceta a menos). A comparação com a nossa arte (passo 3) não pega isso, porque a cor some na máscara e a diferença é pequena perto da arte toda. `suspeitos` não vazio = olhar; confirmado = REPROVAR. Ampliar também à mão alguns elementos de cada cor (`lado_a_lado`) comparando com a nossa arte. Em prova grande e cheia de elementos pequenos a função demora (~4 min no 500x420). Tinta branca (simulada em cinza claro): `limiar=20`. A função só compara repetições na mesma orientação; no corte individual com o logo repetido girado (ex. 23337, dois logos a 180°), girar um sobre o outro, alinhar e comparar à mão (nenhuma mancha só num dos dois).
4. Arte aprovada x nossa arte: `aprovada(d['aprovada'], pasta_separada)` (devolve `tipo` 'captura' ou 'pdf' e a imagem da ficha).
   - **Ler a ficha** da imagem: título, data, **versão** (tem que ser a mesma do arquivo da `Arte Vetorial`, ex. `_v1`), medidas (largura x comprimento), substrato e cores marcadas. Versão, medida ou cor diferente = o cliente aprovou outra arte: REPROVAR e avisar.
   - Captura: `quadro_aprovada(imagem, comprimento, largura)` acha o quadro da arte (pela proporção; ex. 30x70 → 700, 300) e `mascara_aprovada()` + `comparar_aprovada(mascara, nossa, saida)` comparam com a máscara da `nossa_pdf()` (mesmo recorte do passo 3). Na sobreposição, cinza = igual, vermelho = só na nossa, azul = só na aprovada. As **cotas e anotações da ficha** (medidas, passo, retângulos de cota) aparecem em azul: ignorar. A captura tem só ~2 px/mm: conferir elementos, posição, quantidade de repetições e cor, não traço fino. `nossa_coberta` perto de 1 e `faltando_na_nossa` só com cotas = confere.
   - PDF do padrão: se o `md5` for igual ao da `Arte Vetorial`, é o mesmo arquivo; se não, `nossa_pdf(a['pdf'])` + `comparar_aprovada()` contra a nossa.
   - Se o quadro não for achado (captura cortada, zoom diferente), comparar olhando `lado_a_lado([imagem_aprovada, sobreposicao_ou_pagina_da_nossa])`.
   - Sem `Arte Aprovada` no pedido: dizer no relatório que não deu para conferir a aprovação do cliente.
5. Conferir e relatar, item por item:
   - referência da arte nova: não existe em Produtos nem em Clichês (passo 0); parecidas vão em "Confirmar antes de aprovar";
   - arte aprovada pelo cliente = nossa arte (passo 4): mesma versão, elementos, posição, medidas e cores;
   - fechamento x cores na tabela de fechamentos (regra do usuário, 30/11/2026): o fechamento (tamanho da embalagem) e a quantidade de cores da prova têm que estar na tabela do tipo de corte; fora da tabela = REPROVAR; fechamento diferente de 33 e 42 = avisar com ênfase que é cilindro fora do padrão;
   - tamanho do módulo = largura x fechamento do pedido (no corte aleatório, um fechamento da tabela, normalmente 330 ou 420; folha inteira no corte individual). O fechamento é conferido **sempre pelo "Tamanho da embalagem"** do quadro de informações (`nnn x 330 mm`, `nnn x 420 mm` etc.), que tem que bater com o fechamento do pedido e com o quadro medido por `quadro()`;
   - cor(es) e quantidade = as da ficha e as do item no TeamDesk (avisar divergência no cadastro, ex. item "PRETO" e arte Pantone 476 C);
   - todas as repetições de cada elemento iguais entre si, na cor e no desenho (passo 3b): nenhuma faceta, letra ou detalhe com cor trocada, faltando ou a mais;
   - todos os elementos presentes, sem sobrar nada (`faltando_na_prova` / `sobrando_na_prova` vazios), mesma posição, sem espelhamento (`orientacao` sem `_espelho`);
   - mesmo peso de traço e mesma fonte: `tinta_prova_mm2` perto de `tinta_nossa_mm2` (diferença acima de uns 15% = olhar de perto; no 23337 a prova tinha ~58% da tinta: textos refeitos com outra fonte → não aprovar);
   - margem de 1 mm na largura (área impressa = largura − 2 mm quando a arte vai até a borda);
   - emenda: no corte aleatório, nenhum elemento faltando ou cortado na emenda **da repetição** (onde o cilindro dá a volta, a cada 330/420 mm). **A linha preta do quadro NÃO é o corte do clichê** (regra do usuário, 30/11/2026): é só a marca do passo. A clicheria corta o clichê seguindo o contorno dos elementos, mantendo-os inteiros, então é normal um elemento passar da linha de cima do quadro (aparece na "repetição de imagem") e não aparecer de novo no fim do módulo. O que vale é a faixa da emenda como vai imprimir (repetição de imagem + começo do módulo): ela tem que ser igual à nossa arte, com todos os elementos inteiros. Rodar `emenda(prova, q, nossa, r['orientacao'])`: compara essa faixa com o mesmo trecho da nossa arte; `faltando` não vazio = elemento faltando ou cortado na emenda: olhar `destaque_emenda()` e, confirmado, REPROVAR. Em prova de 2 cores com uma cor clara a máscara pode falhar (`iou` baixo, como no 23522): conferir olhando a faixa da emenda na prova. Corte nas **bordas da largura do papel** (laterais do quadro) não é problema: a largura é fixa e a arte pode ser cortada ali, até logomarca (regra do usuário, 30/11/2026). Erro de 30/11/2026 que a regra corrige: a v1.13 tratava a linha do quadro como corte e deu falso REPROVAR no 23548 e 23549 e falso alerta no 23522.
   - campos do quadro de informações: modo de impressão **Externa** (papel; "Interna" costuma ser espelhado: confirmar). **Ignorar** (não citar no relatório nem no e-mail; regra do usuário, 25/11/2026): código do cliente "XXX", substrato "PIG BRANCO" (ou "xxx") e o campo cilindro/fechamento (ex. "300mm / 288mm", "420 / 411 mm"), que vem padrão da Clicheart; o fechamento vale pelo tamanho da embalagem;
   - traços e textos muito finos (abaixo de ~0,15 mm) e afinamento ou engrossamento feito pela clicheria.
6. Resultado: sugestão **APROVAR** ou **REPROVAR** (regra do usuário, 24/11/2026). APROVAR quando a arte aprovada pelo cliente, a nossa arte e a prova conferem entre si; o que só precisa ser confirmado com a clicheria ou o comercial vai na explicação, em "Confirmar antes de aprovar". REPROVAR quando a prova diverge (elemento faltando ou sobrando, uma repetição diferente das outras (ex. parte de um elemento com a cor trocada), fonte ou peso de traço diferente, tamanho ou cor errados, espelhada) ou quando a nossa arte não é a que o cliente aprovou (outra versão, elemento, medida ou cor), ou quando a referência já existe em Produtos ou Clichês (passo 0), e dizer o que corrigir (com a clicheria ou na nossa arte). Quando houver divergência, gerar **imagem com a diferença circulada** para anexar ao e-mail (regra do usuário, 30/11/2026): `destaque_emenda(prova, q, e, saida, titulo)` para elemento faltando ou cortado na emenda (painéis: faixa da emenda na prova e a mesma faixa sobre a nossa arte); `destaque(sobreposicao, saida, titulo, recorte, cor)` para elemento faltando (vermelho) ou sobrando (azul); `lado_a_lado()` para os demais casos (ex. repetição diferente das outras, aprovada x nossa). Olhar a imagem antes de mandar: o círculo tem que estar na diferença. Não alterar nada no TeamDesk sem pedido do usuário (o campo "Clichê aprovado" às vezes já vem marcado: avisar se a sugestão for REPROVAR).
   Formato de cada pedido no relatório (e no e-mail da rotina):
   ```
   Pedido: I202611-23506
   Arte: MADRE REINA 2026
   Sugestão: APROVAR
   <explicação: arte aprovada x nossa arte, nossa arte x prova, divergências, o que confirmar ou pedir à clicheria>
   ```
7. Registrar cada verificação no documento do Projeto `claude/verificacoes-clicheria.md` (pedido, revisão do anexo `Arte Clicheria`, data, resultado, resumo). Uma nova revisão da prova (o número entre os `;` do anexo muda) precisa de nova verificação.

### Rotina agendada (seg a sex, 8h às 18h, de hora em hora)
Procurar pedidos com `[Situação]="NORMAL" and [Etapa]="Aguardando Clichê" and not IsNull([Arte Aprovada]) and not IsNull([Arte Clicheria])` cuja combinação pedido + revisão da `Arte Clicheria` não esteja em `claude/verificacoes-clicheria.md`. Verificar cada um (roteiro acima, começando pelo passo 0: referência já existe em Produtos ou Clichês), mandar **um e-mail por pedido** pelo Gmail (conector Gmail, `send_message`, enviado da conta ccardozo29@gmail.com) para claudio@solnascentepapeis.com.br, sempre com cópia (cc) para nelly.medeiros@solnascentepapeis.com (regra do usuário, 24/11/2026), com assunto `Arte: <Referência da Arte> Sugestão: APROVAR` (ou REPROVAR) e corpo no formato acima, em texto simples. Na sugestão REPROVAR, anexar as imagens com as diferenças circuladas (PNG, campo `attachments` do `send_message` com referência de arquivo `sha256:<hash>:<caminho>`, nome `<Pedido #>_<o que mostra>.png`; regra do usuário, 30/11/2026); APROVAR vai sem anexo. Só depois registrar no documento. A notificação no celular traz uma linha por pedido. Sem pedido novo: terminar sem e-mail nem notificação.

Para usar os scripts numa sessão nova, extrair os blocos de código das skills (fonte: repositório público `github.com/ccardozo29-dev/SkillsSN`):
```python
import re
def extrair(skill_md, titulo, destino):
    s = open(skill_md, encoding='utf-8').read()
    i = s.index('## ' + titulo); bloco = re.search(r'```python\n(.*?)```', s[i:], re.S).group(1)
    open(destino, 'w', encoding='utf-8').write(bloco)
extrair('SkillsSN/teamdesk-sol-nascente/SKILL.md', 'teamdesk.py', 'teamdesk.py')
extrair('SkillsSN/arte-flexo-sol-nascente/SKILL.md', 'verificar_prova.py', 'verificar_prova.py')
extrair('SkillsSN/arte-flexo-sol-nascente/SKILL.md', 'conferir_nome.py', 'conferir_nome.py')
```

## verificar_prova.py
```python
"""Verificação da prova da clicheria e da arte aprovada pelo cliente contra a nossa arte vetorial (Sol Nascente Papéis).

Ferramentas para o roteiro "Verificar prova da clicheria" da skill. Gera medidas e imagens; a decisão
(aprovar ou não) é de quem verifica, olhando as imagens.

    import verificar_prova as vp
    d = vp.baixar('I202611-23496', 'pedido_23496')        # dados do pedido + anexos (usa teamdesk.py)
    ref = vp.referencia_existente(d['pedido']['Referência da Arte'], 'I202611-23496')  # já existe em Produtos/Clichês?
    nossa = vp.nossa_pdf(d['vetorial'])                    # PDF da ficha (pág. 2) ou CDR convertido
    q = vp.quadro(d['clicheria'], 330)                     # quadro do módulo na prova (px) e tamanho em mm (fechamento do pedido)
    vp.info(d['clicheria'], q, 'pedido_23496/info')        # recortes do quadro de informações para ler
    prova = vp.mascara_prova(d['clicheria'], q)            # tinta da prova, 4 px/mm
    r = vp.comparar(prova, nossa, 'pedido_23496/sobreposicao.png')
    rr = vp.repeticoes(d['clicheria'], q, 2, 'pedido_23496/repeticoes.png')  # repetições iguais entre si? (n.º de cores)
    e = vp.emenda(d['clicheria'], q, nossa, r['orientacao'])  # faixa da emenda x nossa arte (faltando = cortado/faltando)
    vp.destaque_emenda(d['clicheria'], q, e, 'pedido_23496/emenda.png', 'Pedido ... · REPROVAR')  # imagem p/ e-mail (se não fecha)
    a = vp.aprovada(d['aprovada'], 'pedido_23496/aprovada')  # o que o cliente aprovou (captura ou PDF)
    qa = vp.quadro_aprovada(a['imagem'], 700, 300)         # quadro da arte na captura (comprimento x largura)
    ra = vp.comparar_aprovada(vp.mascara_aprovada(a['imagem'], qa, 700, 300), nossa, 'pedido_23496/aprov_x_nossa.png')
"""
import glob, os, re, subprocess
import numpy as np
from PIL import Image
from scipy import ndimage

Image.MAX_IMAGE_PIXELS = None
R = 4                      # resolução de trabalho: 4 px/mm


# ---------------------------------------------------------------- pedido e anexos
def baixar(pedido, pasta):
    """Lê o pedido no TeamDesk e baixa Arte Vetorial, Arte Clicheria e Arte Aprovada para `pasta`."""
    import teamdesk as td
    os.makedirs(pasta, exist_ok=True)
    cols = ['Pedido #', 'Empresa', 'Referência da Arte', 'Arte', 'Fechamento', 'Cores', 'Corte', 'Largura',
            'Clicheria', 'Clichê aprovado', 'Clichê recebido', 'Notas Clicheria', 'Observações', 'Etapa',
            'Previsão', 'Arte Vetorial', 'Arte Clicheria', 'Arte Aprovada']
    p = td.registro('Pedido', pedido, cols)
    itens = td.consultar('Item', ['Id', 'Produto', 'Formato', 'Substrato', 'Cores', 'Qtd', 'Unid', 'Clichê a utilizar'],
                         filtro=f'[Pedido]="{pedido}"')
    out = dict(pedido=p, itens=itens)
    for col, chave in (('Arte Vetorial', 'vetorial'), ('Arte Clicheria', 'clicheria'), ('Arte Aprovada', 'aprovada')):
        v = p.get(col)
        if v:
            nome = v.split(';')[0]
            out[chave] = td.anexo('Pedido', col, pedido, os.path.join(pasta, f'{chave}_{nome}'))
            out[chave + '_rev'] = v.split(';')[1] if v.count(';') >= 1 else '1'
    return out


def _norm_ref(s, produto=False):
    """Nome em maiúsculas, sem acento e sem pontuação. produto=True tira o tipo do papel do começo
    ('PAPEL DE SEDA', 'PAPEL SEDA', 'PAPEL KRAFT', 'PAPEL BARREIRA', 'PAPEL', '(PP)') e a gramatura do fim."""
    import unicodedata
    s = unicodedata.normalize('NFKD', str(s or '')).encode('ascii', 'ignore').decode().upper()
    s = re.sub(r'[^A-Z0-9]+', ' ', s).strip()
    if produto:
        s = re.sub(r'^(PP )?(PAPEL )?(DE )?(SEDA|KRAFT|BARREIRA|MANTEIGA|ANTIGORDURA|SULFITE|IMPORTADO)?\s*', '', s)
        s = re.sub(r'(\s+\d+\s*G(R|RM|RS)?M?)+$', '', s).strip()
    return s


def referencia_existente(referencia, pedido=None):
    """Arte nova: a `Referência da Arte` não pode já existir como produto ('PAPEL SEDA <ref>',
    'PAPEL KRAFT <ref>' etc.) nem como clichê (`Identificação`). Devolve dict com
    `iguais` (mesmo nome depois de tirar o tipo do papel e a gramatura: referência repetida) e
    `parecidas` (um nome contém o outro, palavra inteira, ex. 'GROWFIT' x 'GROWFIT 2026': conferir).
    Os do próprio `pedido` são ignorados: o produto dos itens (`Produto`), o clichê desse produto
    (`Produto.Clichê`) e o `Clichê a utilizar` dos itens (quando o clichê chega, o pedido ganha produto
    e clichê com o mesmo nome da referência)."""
    import teamdesk as td
    ref = _norm_ref(referencia)
    proprios_prod, proprios_cli = set(), set()
    if pedido:
        for it in td.consultar('Item', ['Produto', 'Clichê a utilizar'], filtro=f'[Pedido]="{pedido}"'):
            proprios_prod.add(str(it.get('Produto') or '')); proprios_cli.add(str(it.get('Clichê a utilizar') or ''))
    out = dict(referencia=referencia, normalizada=ref, iguais=[], parecidas=[])
    if not ref:
        return out
    produtos = td.consultar('Produto', ['Produto #', 'Nome', 'Clichê'])
    proprios_cli |= {str(x.get('Clichê')) for x in produtos if str(x.get('Produto #')) in proprios_prod and x.get('Clichê')}
    pal = r'(^| )%s( |$)'
    fontes = [('Produto', 'Produto #', 'Nome', proprios_prod, True, produtos),
              ('Clichê', 'Id', 'Identificação', proprios_cli, False, None)]
    for tabela, chave, campo, proprios, produto, linhas in fontes:
        for x in (linhas if linhas is not None else td.consultar(tabela, [chave, campo])):
            if str(x.get(chave)) in proprios:
                continue
            n = _norm_ref(x.get(campo), produto)
            if not n:
                continue
            item = (tabela, x.get(chave), x.get(campo))
            if n == ref:
                out['iguais'].append(item)
            elif re.search(pal % re.escape(ref), n) or re.search(pal % re.escape(n), ref):
                if len(n) >= 3:
                    out['parecidas'].append(item)
    return out


# ---------------------------------------------------------------- nossa arte
def _cdr_para_pdf(cdr):
    pasta = os.path.dirname(os.path.abspath(cdr))
    tmp = os.path.join(pasta, 'vet.cdr')
    if os.path.abspath(cdr) != tmp:
        subprocess.run(['cp', cdr, tmp], check=True)
    subprocess.run(['soffice', '--headless', '--convert-to', 'pdf', '--outdir', pasta, tmp],
                   check=True, capture_output=True, timeout=300)
    return os.path.join(pasta, 'vet.pdf')


def _limpar(pdf_in, pdf_out, recolorir_branco=True):
    """Tira retângulos do tamanho da página (fundo) e pinta de preto o que é branco (tinta branca)."""
    import pikepdf
    pdf = pikepdf.open(pdf_in)
    K = 25.4 / 72
    for pg in pdf.pages:
        mb = [float(v) for v in pg.MediaBox]
        pw, ph = (mb[2] - mb[0]) * K, (mb[3] - mb[1]) * K
        out, cur, pts = [], [], []
        for x in pikepdf.parse_content_stream(pg):
            if isinstance(x, pikepdf.ContentStreamInlineImage):
                out.append(x); continue
            op = str(x.operator)
            if recolorir_branco and op in ('rg', 'g', 'k') and \
                    [round(float(v), 3) for v in x.operands] in ([1, 1, 1], [1], [0, 0, 0, 0]):
                x = pikepdf.ContentStreamInstruction([0, 0, 0], pikepdf.Operator('rg'))
            if op in ('m', 'l', 'c', 'v', 'y', 'h', 're'):
                o = [float(v) for v in x.operands]
                cur.append(x)
                pts += [(o[0], o[1]), (o[0] + o[2], o[1] + o[3])] if op == 're' else list(zip(o[0::2], o[1::2]))
                continue
            if op in ('W', 'W*'):
                cur.append(x); continue
            if op in ('f', 'F', 'f*', 'S', 's', 'B', 'B*', 'b', 'b*', 'n'):
                xs = [p[0] for p in pts] or [0]; ys = [p[1] for p in pts] or [0]
                w, h = (max(xs) - min(xs)) * K, (max(ys) - min(ys)) * K
                if op != 'n' and w > pw * 0.97 and h > ph * 0.97:
                    cur, pts = [], []; continue
                out += cur + [x]; cur, pts = [], []; continue
            out.append(x)
        pg.Contents = pdf.make_stream(pikepdf.unparse_content_stream(out))
    pdf.save(pdf_out)
    return pdf_out


def nossa_pdf(arquivo, pagina=2, recorte_mm=None, branco=None):
    """Máscara (bool, 4 px/mm) da tinta da nossa arte. arquivo: PDF do padrão Sol Nascente (pág. 2 = arte) ou CDR.
    recorte_mm=(x, y, w, h) recorta a área da arte na página (CDR convertido costuma ter a arte no canto
    superior esquerdo de uma página maior). branco=True: arte em tinta branca (pinta de preto para enxergar);
    None = automático (detecta página toda branca)."""
    pdf = _cdr_para_pdf(arquivo) if arquivo.lower().endswith('.cdr') else arquivo
    pasta = os.path.dirname(os.path.abspath(pdf))
    limpo = _limpar(pdf, os.path.join(pasta, 'nossa_limpa.pdf'), recolorir_branco=True if branco is None else branco)
    base = os.path.join(pasta, 'nossa_r4')
    subprocess.run(['pdftoppm', '-r', str(R * 25.4), '-f', str(pagina), '-l', str(pagina), '-gray', '-png',
                    limpo, base], check=True)
    img = sorted(glob.glob(base + '*.png'))[-1]
    a = np.array(Image.open(img).convert('L'))
    m = a < 128
    if recorte_mm:
        x, y, w, h = (int(round(v * R)) for v in recorte_mm)
        m = m[y:y + h, x:x + w]
    return m


# ---------------------------------------------------------------- prova da clicheria
def quadro(prova, fechamento_mm=None):
    """Localiza o quadro do módulo (linha escura grossa) na prova JPG a 300 dpi. Devolve dict com o
    recorte interno em px e o tamanho em mm (largura horizontal x altura vertical da imagem).
    fechamento_mm (ex. 330, 420): prefere o quadro com essa altura (sem ele, o maior; no 23549 o maior pegou
    uma linha da repetição de imagem e deu 453 mm)."""
    g = np.array(Image.open(prova).convert('L')).astype(int)
    dark = g < 80
    H, W = dark.shape
    px = 300 / 25.4
    linhas = np.where(dark.sum(1) > W * 0.35)[0]

    def grupos(v):
        gs, ini = [], v[0]
        for a, b in zip(v[:-1], v[1:]):
            if b - a > 3:
                gs.append((ini, a)); ini = b
        gs.append((ini, v[-1]))
        return gs
    gl = grupos(linhas)
    # pares de linhas horizontais: o módulo é o maior intervalo entre duas linhas fortes
    pares = [(gl[i], gl[j]) for i in range(len(gl)) for j in range(i + 1, len(gl))]
    melhor = None
    for (a, b) in pares:
        y0, y1 = a[1] + 1, b[0] - 1
        if y1 - y0 < 50 * px:
            continue
        faixa = dark[y0:y1]
        colunas = np.where(faixa.sum(0) > (y1 - y0) * 0.9)[0]
        if len(colunas) < 2:
            continue
        gc = grupos(colunas)
        if len(gc) < 2:
            continue
        x0, x1 = gc[0][1] + 1, gc[1][0] - 1          # as duas primeiras linhas verticais que cruzam a faixa
        area = (x1 - x0) * (y1 - y0)
        if fechamento_mm:
            area = -abs((y1 - y0) / px - fechamento_mm)       # o mais perto do fechamento ganha
        if melhor is None or area > melhor[0]:
            melhor = (area, x0, x1, y0, y1)
    _, x0, x1, y0, y1 = melhor
    x0, x1, y0, y1 = int(x0), int(x1), int(y0), int(y1)
    return dict(x0=x0, x1=x1, y0=y0, y1=y1, larg_mm=round((x1 - x0) / px, 2), alt_mm=round((y1 - y0) / px, 2))


def info(prova, q, prefixo):
    """Recorta o quadro de informações da Clicheart (fora do módulo) e salva girado em 3 partes para ler:
    cores, tamanho, área impressa, modo de impressão, substrato, cilindro/fechamento, pistas x imagens."""
    im = Image.open(prova)
    W, H = im.size
    if W - q['x1'] > 200:                      # quadro de informações à direita do módulo
        c = im.crop((q['x1'] + 20, 0, W, H))
    else:                                       # acima do módulo
        c = im.crop((0, 0, W, max(q['y0'] - 20, 1)))
    g = np.array(c.convert('L'))
    ys = np.where((g < 200).sum(1) > 30)[0]
    if len(ys):
        c = c.crop((0, max(ys[0] - 10, 0), c.width, min(ys[-1] + 10, c.height)))
    if c.height > c.width:
        c = c.rotate(90, expand=True)
    w, h = c.size
    arqs = []
    for i in range(3):
        f = f'{prefixo}_{i}.png'
        c.crop((i * w // 3, 0, (i + 1) * w // 3, h)).save(f); arqs.append(f)
    return arqs


def mascara_prova(prova, q, tinta='auto'):
    """Tinta da prova dentro do quadro, reamostrada para 4 px/mm (largura x altura da imagem).
    Exclui cotas azuis e legendas vermelhas vivas. tinta: 'escura' (preto e cores escuras),
    'cinza' (tinta branca simulada em cinza claro) ou 'auto'."""
    a = np.array(Image.open(prova).convert('RGB').crop((q['x0'], q['y0'], q['x1'], q['y1']))).astype(int)
    r, g, b = a[..., 0], a[..., 1], a[..., 2]
    lum = a.mean(-1)
    azul = b > r + 15
    vermelho_vivo = ((r - g) > 75) & ((r - b) > 75)        # legendas vermelhas (cor viva e bordas suavizadas)
    fundo = np.median(lum)
    neutro = (abs(r - g) < 20) & (abs(r - b) < 20)
    if tinta == 'auto':
        escuros = (lum < fundo - 60) & ~azul & ~vermelho_vivo
        tinta = 'escura' if escuros.mean() > 0.002 else 'cinza'
    if tinta == 'escura':
        m = (lum < fundo - 45) & ~azul & ~vermelho_vivo
    else:
        m = (lum < fundo - 12) & (lum > 120) & neutro & ~azul
    m[:6] = m[-6:] = 0; m[:, :6] = m[:, -6:] = 0
    lab, n = ndimage.label(m)
    if n:
        sz = ndimage.sum(m, lab, range(1, n + 1)); m = np.isin(lab, np.where(sz > 25)[0] + 1)
    px = 300 / 25.4
    ys, xs = np.where(m)
    ext = None if not len(xs) else (xs.min() / px, (xs.max() + 1) / px, ys.min() / px, (ys.max() + 1) / px)
    W, H = int(round(q['larg_mm'] * R)), int(round(q['alt_mm'] * R))
    M = np.array(Image.fromarray((m * 255).astype(np.uint8)).resize((W, H), Image.BILINEAR)) > 100
    return dict(mascara=M, extensao_mm=ext, tinta=tinta,
                area_mm2=float(m.sum() / px ** 2))


# ---------------------------------------------------------------- comparação
def comparar(prova, nossa, saida, periodo=True):
    """Procura a melhor orientação (giro 0/90/180/270 e espelho) e posição da prova sobre a nossa arte.
    periodo=True: a prova é um módulo que se repete no comprimento da nossa arte (corte aleatório).
    Salva a sobreposição (cinza = igual, vermelho = só na nossa, azul = só na prova) e devolve as métricas,
    incluindo elementos da nossa arte sem par na prova e vice-versa."""
    M0 = prova['mascara']
    O = nossa
    Hn, Ln = O.shape
    cands = []
    for k in range(4):
        for esp in (False, True):
            M = np.rot90(M0, k)
            if esp:
                M = np.fliplr(M)
            cands.append((f'giro{90 * k}' + ('_espelho' if esp else ''), M))
    best = None
    for nome, M in cands:
        h, w = M.shape
        if abs(h - Hn) > 12 * R:                 # a largura (altura da nossa máscara) tem que bater
            continue
        T = np.tile(M, (1, Ln // w + 3)) if periodo else np.pad(M, ((0, 0), (0, max(Ln - w, 0) + w)))
        hh = min(h, Hn)
        for dy in range(-10, 11, 2):
            Oh = np.roll(O[:hh], dy, 0)
            passos = range(0, w, 4) if periodo else range(0, max(Ln - w, 0) + 1, 4)
            for ph in passos:
                S = T[:hh, ph:ph + Ln] if periodo else T[:hh, :Ln]
                if not periodo:
                    S = np.roll(S, ph, 1)
                i = (S & Oh).sum(); u = (S | Oh).sum()
                if u and (best is None or i / u > best[0]):
                    best = (i / u, nome, ph, dy, S.copy(), Oh.copy())
    iou, nome, ph, dy, S, Oh = best
    rgb = np.full(Oh.shape + (3,), 255, np.uint8)
    rgb[Oh & S] = (60, 60, 60); rgb[Oh & ~S] = (220, 30, 30); rgb[~Oh & S] = (30, 90, 220)
    Image.fromarray(rgb).save(saida)

    def sem_par(A, B):
        lab, n = ndimage.label(ndimage.binary_dilation(A, iterations=2))
        out = []
        for k in range(1, n + 1):
            c = (lab == k) & A
            if c.sum() > 60 and (c & ndimage.binary_dilation(B, iterations=3)).sum() / c.sum() < 0.5:
                yy, xx = np.where(c); out.append((round(xx.mean() / R), round(yy.mean() / R), int(c.sum())))
        return out
    return dict(iou=round(float(iou), 3), orientacao=nome, fase_mm=ph / R, dy_mm=dy / R,
                so_nossa=round(float((Oh & ~S).sum() / max(Oh.sum(), 1)), 3),
                so_prova=round(float((~Oh & S).sum() / max(S.sum(), 1)), 3),
                tinta_nossa_mm2=float(Oh.sum() / R ** 2), tinta_prova_mm2=float(S.sum() / R ** 2),
                faltando_na_prova=sem_par(Oh, S), sobrando_na_prova=sem_par(S, Oh))


def recortes(imagem, saida_prefixo, n=4):
    """Divide uma imagem larga (ex. a sobreposição) em n partes ampliadas para olhar de perto."""
    im = Image.open(imagem); w, h = im.size
    arqs = []
    for i in range(n):
        f = f'{saida_prefixo}_{i}.png'
        im.crop((i * w // n, 0, (i + 1) * w // n, h)).save(f); arqs.append(f)
    return arqs


# ---------------------------------------------------------------- arte aprovada pelo cliente
def aprovada(arquivo, pasta):
    """Prepara a `Arte Aprovada` (o que o cliente aprovou) para conferir. Pode ser:
    - captura de tela (PDF do jsPDF com uma imagem só, ou PNG/JPG) da ficha aberta no tiiny.host → tipo 'captura';
    - o próprio PDF do padrão Sol Nascente (2 páginas, vetorial) → tipo 'pdf'.
    Devolve dict(tipo, imagem, md5[, pdf]) com a imagem da ficha (página 1) para ler título, versão, data,
    medidas, substrato e cores marcadas. Usar uma pasta só para ela (separada da nossa arte)."""
    import hashlib
    os.makedirs(pasta, exist_ok=True)
    md5 = hashlib.md5(open(arquivo, 'rb').read()).hexdigest()
    if not arquivo.lower().endswith('.pdf'):
        return dict(tipo='captura', imagem=arquivo, md5=md5)
    lista = subprocess.run(['pdfimages', '-list', arquivo], capture_output=True, text=True).stdout.splitlines()[2:]
    paginas = int(re.search(r'Pages:\s+(\d+)', subprocess.run(['pdfinfo', arquivo], capture_output=True,
                                                               text=True).stdout).group(1))
    base = os.path.join(pasta, 'aprovada')
    if paginas == 1 and len(lista) == 1:                      # captura de tela salva em PDF
        subprocess.run(['pdfimages', '-png', arquivo, base], check=True)
        return dict(tipo='captura', imagem=sorted(glob.glob(base + '-*.png'))[0], md5=md5)
    pdf = base + '.pdf'                                       # PDF do padrão: cópia na própria pasta, para o
    subprocess.run(['cp', arquivo, pdf], check=True)          # nossa_pdf() não misturar com a nossa arte
    subprocess.run(['pdftoppm', '-r', '40', '-f', '1', '-l', '1', '-png', pdf, base], check=True)
    return dict(tipo='pdf', imagem=sorted(glob.glob(base + '*.png'))[-1], pdf=pdf, md5=md5)


def quadro_aprovada(imagem, comprimento, largura, tol=0.04):
    """Acha na captura o quadro da arte (retângulo com a proporção comprimento x largura em mm, ex. 700 x 300)
    e devolve dict(x0, x1, y0, y1, px_mm). O cabeçalho e a tabela de baixo da ficha têm a mesma largura,
    mas não a proporção, por isso não são confundidos."""
    c = np.array(Image.open(imagem).convert('RGB')).astype(int)
    d = (c.mean(-1) < 200) & ~(c[..., 2] > c[..., 0] + 25)     # linhas escuras, sem as cotas azuis
    H, W = d.shape

    def grupos(v):
        if not len(v):
            return []
        gs, ini = [], v[0]
        for p, q in zip(v[:-1], v[1:]):
            if q - p > 3:
                gs.append((ini, p)); ini = q
        gs.append((ini, v[-1]))
        return gs
    hl = grupos(np.where(d.sum(1) > W * 0.25)[0])
    alvo = comprimento / largura
    melhor = None
    for i in range(len(hl)):
        for j in range(i + 1, len(hl)):
            y0, y1 = hl[i][1] + 1, hl[j][0] - 1
            if y1 - y0 < 40:
                continue
            col = grupos(np.where(d[y0:y1].sum(0) > (y1 - y0) * 0.9)[0])
            for k in range(len(col)):                     # pares de linhas verticais (a barra de rolagem também aparece)
                for m in range(k + 1, len(col)):
                    x0, x1 = col[k][1] + 1, col[m][0] - 1
                    r = (x1 - x0) / (y1 - y0)
                    if abs(r / alvo - 1) < tol and (melhor is None or (x1 - x0) > melhor[1] - melhor[0]):
                        melhor = (int(x0), int(x1), int(y0), int(y1))
    if melhor is None:
        raise ValueError('quadro da arte não encontrado na captura: conferir só olhando a imagem')
    x0, x1, y0, y1 = melhor
    return dict(x0=x0, x1=x1, y0=y0, y1=y1, px_mm=round((x1 - x0) / comprimento, 3))


def mascara_aprovada(imagem, q, comprimento, largura, limiar=25):
    """Tinta da captura dentro do quadro, em 4 px/mm (largura x comprimento, como `nossa_pdf`).
    Tira as cotas azuis e compara cada pixel com o fundo (mediana), que pode ser papel colorido."""
    a = np.array(Image.open(imagem).convert('RGB').crop((q['x0'] + 2, q['y0'] + 2, q['x1'] - 2, q['y1'] - 2)))
    a = a.astype(int)
    r, g, b = a[..., 0], a[..., 1], a[..., 2]
    fundo = np.median(a.reshape(-1, 3), 0)
    dist = np.abs(a - fundo).sum(-1)
    azul = (b > r + 25) & (b > g + 5)
    m = (dist > limiar) & ~azul
    W, H = int(round(comprimento * R)), int(round(largura * R))
    return np.array(Image.fromarray((m * 255).astype(np.uint8)).resize((W, H), Image.BILINEAR)) > 60


def comparar_aprovada(aprov, nossa, saida, folga_mm=1.0):
    """Compara a tinta da captura aprovada com a nossa arte (mesma orientação, só um pequeno ajuste de posição).
    A captura tem pouca resolução (~2 px/mm): olhar elementos, posição e cor, não traço fino.
    Salva a sobreposição (cinza = igual, vermelho = só na nossa, azul = só na aprovada) e devolve as métricas."""
    h = min(aprov.shape[0], nossa.shape[0]); w = min(aprov.shape[1], nossa.shape[1])
    A0, O = aprov[:h, :w], nossa[:h, :w]
    it = max(int(folga_mm * R), 1)
    best = None
    for dy in range(-8, 9, 2):
        for dx in range(-8, 9, 2):
            A = np.roll(np.roll(A0, dy, 0), dx, 1)
            Ad, Od = ndimage.binary_dilation(A, iterations=it), ndimage.binary_dilation(O, iterations=it)
            cob_n = (O & Ad).sum() / max(O.sum(), 1)
            cob_a = (A & Od).sum() / max(A.sum(), 1)
            if best is None or cob_n + cob_a > best[0] + best[1]:
                best = (cob_n, cob_a, A, dx, dy)
    cob_n, cob_a, A, dx, dy = best
    rgb = np.full(O.shape + (3,), 255, np.uint8)
    Ad, Od = ndimage.binary_dilation(A, iterations=it), ndimage.binary_dilation(O, iterations=it)
    rgb[O | A] = (60, 60, 60); rgb[O & ~Ad] = (220, 30, 30); rgb[A & ~Od] = (30, 90, 220)
    Image.fromarray(rgb).save(saida)

    def sem_par(X, Y):
        lab, n = ndimage.label(ndimage.binary_dilation(X, iterations=3))
        out = []
        for k in range(1, n + 1):
            c = (lab == k) & X
            if c.sum() > 80 and (c & ndimage.binary_dilation(Y, iterations=it + 3)).sum() / c.sum() < 0.5:
                yy, xx = np.where(c); out.append((round(xx.mean() / R), round(yy.mean() / R), int(c.sum())))
        return out
    return dict(nossa_coberta=round(float(cob_n), 3), aprovada_coberta=round(float(cob_a), 3),
                desloc_mm=(dx / R, dy / R), faltando_na_nossa=sem_par(A, O), sobrando_na_nossa=sem_par(O, A))


def lado_a_lado(imagens, saida, largura_px=1600):
    """Empilha imagens (ex. aprovada, nossa, prova) na mesma largura, para olhar e anexar quando houver divergência."""
    ims = []
    for f in imagens:
        im = Image.open(f).convert('RGB') if isinstance(f, str) else \
            Image.fromarray(np.where(f, 0, 255).astype(np.uint8)).convert('RGB')
        ims.append(im.resize((largura_px, max(1, round(im.height * largura_px / im.width)))))
    out = Image.new('RGB', (largura_px, sum(i.height for i in ims) + 20 * (len(ims) - 1)), 'white')
    y = 0
    for im in ims:
        out.paste(im, (0, y)); y += im.height + 20
    out.save(saida)
    return saida



# ---------------------------------------------------------------- emenda e imagens das diferenças (para o e-mail)
def _fonte(tam, negrito=False):
    from PIL import ImageFont
    for f in (f'/usr/share/fonts/truetype/dejavu/DejaVuSans{"-Bold" if negrito else ""}.ttf',
              f'/Library/Fonts/Arial{" Bold" if negrito else ""}.ttf', f'C:/Windows/Fonts/arial{"bd" if negrito else ""}.ttf'):
        if os.path.exists(f):
            return ImageFont.truetype(f, tam)
    return ImageFont.load_default()


def _caixas(m, area_min, folga, juntar=0):
    """Retângulos (x0, y0, x1, y1) em volta das manchas de `m` com pelo menos `area_min` px; juntar = distância
    em px para unir caixas vizinhas num círculo só."""
    lab, _ = ndimage.label(ndimage.binary_dilation(m, iterations=6))
    cx = [[s[1].start - folga, s[0].start - folga, s[1].stop + folga, s[0].stop + folga]
          for s in ndimage.find_objects(lab) if s is not None and m[s].sum() >= area_min]
    mudou = True
    while mudou and juntar:
        mudou = False
        for i in range(len(cx)):
            for j in range(i + 1, len(cx)):
                a, b = cx[i], cx[j]
                if a[0] - juntar < b[2] and b[0] - juntar < a[2] and a[1] - juntar < b[3] and b[1] - juntar < a[3]:
                    cx[i] = [min(a[0], b[0]), min(a[1], b[1]), max(a[2], b[2]), max(a[3], b[3])]; del cx[j]; mudou = True
                    break
            if mudou:
                break
    return [tuple(c) for c in cx]


def _circular(img, caixas, largura=8):
    from PIL import ImageDraw
    d = ImageDraw.Draw(img)
    for c in caixas:
        d.ellipse(c, outline=(230, 0, 0), width=largura)


def _painel(img, titulo, sub, largura):
    from PIL import ImageDraw
    img = img.resize((largura, max(1, round(img.height * largura / img.width))), Image.LANCZOS)
    out = Image.new('RGB', (largura, img.height + 78), 'white')
    d = ImageDraw.Draw(out)
    d.text((0, 4), titulo, fill=(20, 20, 20), font=_fonte(28, True))
    d.text((0, 42), sub, fill=(70, 70, 70), font=_fonte(21))
    out.paste(img, (0, 78))
    return out


def _montar(paineis, titulo, saida, largura=1500):
    from PIL import ImageDraw
    ps = [_painel(*p, largura) for p in paineis]
    out = Image.new('RGB', (largura + 80, 100 + sum(p.height + 30 for p in ps)), 'white')
    ImageDraw.Draw(out).text((40, 24), titulo, fill=(0, 0, 0), font=_fonte(40, True))
    y = 100
    for p in ps:
        out.paste(p, (40, y)); y += p.height + 30
    out.save(saida, optimize=True)
    return saida


def _orientar(M, orientacao, inversa=False):
    k = int(orientacao.split('_')[0].replace('giro', '')) // 90
    esp = orientacao.endswith('_espelho')
    if not inversa:
        M = np.rot90(M, k)
        return np.fliplr(M) if esp else M
    if esp:
        M = np.fliplr(M)
    return np.rot90(M, -k)


def emenda(prova, q, nossa, orientacao, faixa_mm=40, tinta='auto', min_mm2=4):
    """Corte aleatório: confere a emenda da repetição. A linha do quadro NÃO é o corte do clichê (regra do usuário,
    30/11/2026): é só a marca do passo. A clicheria corta o clichê seguindo o contorno dos elementos, então um
    elemento pode passar da linha de cima do quadro (aparece na "repetição de imagem") e não aparecer no fim do
    módulo: isso é certo. O que conta é a faixa da emenda como vai imprimir: pega na prova a faixa de `faixa_mm`
    acima e abaixo da linha de início do quadro (repetição de imagem + começo do módulo), procura o mesmo trecho
    na nossa arte e compara. `faltando` = parte da nossa arte que não está na faixa (elemento faltando ou cortado
    na emenda); `sobrando` = parte só na prova. nossa: máscara da `nossa_pdf()`; orientacao: a de `comparar()`.
    Devolve dict(fecha, iou, faltando, sobrando, pos_mm, sobreposicao (RGB, orientação da prova), y0_px)."""
    px = 300 / 25.4
    f = int(faixa_mm * px)
    if q['y0'] - f < 0:
        return dict(fecha=None, faltando=[], sobrando=[],
                    obs='a prova não mostra a repetição acima do quadro: conferir a emenda olhando')
    qq = dict(q, y0=q['y0'] - f, y1=q['y0'] + f, alt_mm=2 * faixa_mm)
    S0 = _orientar(mascara_prova(prova, qq, tinta)['mascara'], orientacao)
    O = nossa
    h, w = S0.shape
    hh = min(h, O.shape[0])
    S = S0[:hh]
    best = None
    for dy in range(-8, 9, 2):
        Oh = np.roll(O[:hh], dy, 0)
        for x in range(0, O.shape[1] - w + 1, 2):
            o = Oh[:, x:x + w]
            i = (S & o)[8:-8, 8:-8].sum(); u = (S | o)[8:-8, 8:-8].sum()
            if u and (best is None or i / u > best[0]):
                best = (i / u, x, dy)
    iou, x, dy = best
    o = np.roll(O[:hh], dy, 0)[:, x:x + w]
    borda = np.zeros_like(o); borda[8:-8, 8:-8] = 1
    so_n = ndimage.binary_opening(o & ~S & borda, iterations=2)
    so_p = ndimage.binary_opening(S & ~o & borda, iterations=2)
    rgb = np.full(o.shape + (3,), 255, np.uint8)
    rgb[o & S] = (60, 60, 60); rgb[o & ~S] = (220, 30, 30); rgb[~o & S] = (30, 90, 220)
    rgb = _orientar(rgb, orientacao, inversa=True).copy()
    so_n = _orientar(so_n, orientacao, inversa=True); so_p = _orientar(so_p, orientacao, inversa=True)
    def manchas(m):
        return [dict(caixa=c, area_mm2=round(float(m[max(c[1], 0):c[3], max(c[0], 0):c[2]].sum() / R ** 2), 1),
                     x_mm=round((c[0] + c[2]) / 2 / R, 1), y_mm=round((c[1] + c[3]) / 2 / R - faixa_mm, 1))
                for c in _caixas(m, min_mm2 * R * R, 3 * R, juntar=4 * R)]
    falt, sobr = manchas(so_n), manchas(so_p)
    return dict(fecha=not falt and not sobr, iou=round(float(iou), 3), faltando=falt, sobrando=sobr,
                pos_mm=x / R, sobreposicao=rgb, faixa_mm=faixa_mm)


def destaque(sobreposicao, saida, titulo, recorte=None, cor='vermelho', margem_mm=35):
    """Imagem para o e-mail: recorte da sobreposição (de `comparar`) ampliado 3x, com as manchas sólidas
    (vermelho = só na nossa, azul = só na prova; franjas de 1 px do JPG são ignoradas) circuladas.
    recorte=(x0, y0, x1, y1) em px da sobreposição; None = em volta da maior mancha. Devolve o caminho ou None."""
    S = Image.open(sobreposicao).convert('RGB')
    s = np.array(S).astype(int)
    m = (s[..., 0] > 200) & (s[..., 1] < 80) & (s[..., 2] < 80) if cor == 'vermelho' else \
        (s[..., 2] > 180) & (s[..., 0] < 80)
    m = ndimage.binary_opening(m, iterations=3)
    if recorte is None:
        lab, n = ndimage.label(ndimage.binary_dilation(m, iterations=4))
        if not n:
            return None
        k = int(np.argmax(ndimage.sum(m, lab, range(1, n + 1)))) + 1
        yy, xx = np.where(lab == k); mg = int(margem_mm * R)
        recorte = (max(xx.min() - mg, 0), max(yy.min() - mg, 0), min(xx.max() + mg, S.width), min(yy.max() + mg, S.height))
    C = S.crop(recorte); mc = m[recorte[1]:recorte[3], recorte[0]:recorte[2]]
    C = C.resize((C.width * 3, C.height * 3), Image.NEAREST)
    _circular(C, [tuple(v * 3 for v in c) for c in _caixas(mc, 150, 10)], 6)
    leg = 'só na nossa arte (falta no clichê)' if cor == 'vermelho' else 'só na prova (sobra no clichê)'
    return _montar([(C, 'Prova x nossa arte (cinza = igual, vermelho = só na nossa, azul = só na prova)',
                     'circulado: ' + leg)], titulo, saida)


def destaque_emenda(prova, q, e, saida, titulo, explicacao='a parte circulada falta na prova (ou sobra)'):
    """Imagem para o e-mail quando `emenda()` acha diferença: 1) a faixa da emenda na prova (repetição de imagem +
    começo do módulo, linha azul = linha do quadro, que NÃO é o corte do clichê) e 2) a mesma faixa sobre a nossa
    arte, com as manchas circuladas. Devolve o caminho ou None."""
    from PIL import ImageDraw
    if e.get('fecha') is not False:
        return None
    px = 300 / 25.4; f = int(e['faixa_mm'] * px)
    A = Image.open(prova).convert('RGB').crop((q['x0'], q['y0'] - f, q['x1'], q['y0'] + f))
    B = Image.fromarray(e['sobreposicao'])
    A = A.resize(B.size, Image.LANCZOS)
    esc = 3
    A = A.resize((A.width * esc, A.height * esc)); B = B.resize((B.width * esc, B.height * esc), Image.NEAREST)
    cx = [tuple(v * esc for v in m['caixa']) for m in e['faltando'] + e['sobrando']]
    for im in (A, B):
        _circular(im, cx)
        d = ImageDraw.Draw(im); y = im.height // 2
        for xx in range(0, im.width, 40):
            d.line((xx, y, xx + 20, y), fill=(0, 120, 255), width=4)
    _montar([(A, '1. Prova: faixa da emenda (repetição de imagem + começo do módulo)',
              'linha azul = linha do quadro (marca do passo, não é o corte do clichê)'),
             (B, '2. Mesma faixa x nossa arte (cinza = igual, vermelho = só na nossa, azul = só na prova)',
              explicacao)], titulo, saida)
    return saida


# ---------------------------------------------------------------- elementos repetidos iguais entre si
def _cores_tinta(a, n_cores, fundo, limiar=45):
    """Classifica cada pixel em 0 (fundo) ou 1..n_cores (k-means simples nas cores da tinta)."""
    lum = a.mean(-1)
    tinta = (lum < fundo - limiar) & ~(a[..., 2] > a[..., 0] + 15)  # sem cotas azuis
    cls = np.zeros(lum.shape, np.uint8)
    if not tinta.any():
        return cls, []
    X = a[tinta].astype(float)
    c = X[np.linspace(0, len(X) - 1, n_cores).astype(int)]
    for k in range(n_cores):                                       # sementes afastadas entre si
        if k:
            d = np.min([((X - cc) ** 2).sum(1) for cc in c[:k]], 0); c[k] = X[d.argmax()]
    for _ in range(15):
        rot = np.argmin([((X - cc) ** 2).sum(1) for cc in c], 0)
        c = np.array([X[rot == k].mean(0) if (rot == k).any() else c[k] for k in range(n_cores)])
    cls[tinta] = rot + 1
    return cls, [tuple(int(v) for v in cc) for cc in c]


def repeticoes(prova, q, n_cores, saida, janela_mm=8, min_px=40, limiar=45):
    """Confere se os elementos que se repetem na prova são iguais entre si (cor e desenho).
    Ex.: no RUBI 2026 (23311) uma faceta do diamante saiu em dourado em vez de vermelho numa coluna só.
    Para cada cor, pega cada mancha dessa cor como âncora, recorta uma janela em volta (janela_mm),
    agrupa as janelas parecidas, faz o "padrão" pixel a pixel (cor mais comum) e mede quanto cada
    repetição foge dele. Devolve a lista ordenada (pior primeiro) e salva `saida` com os recortes
    das piores (padrão | repetição) para OLHAR. `suspeitos`: repetições que fogem do padrão bem mais
    que as outras (>= 50 px e >= 4x o percentil 90). `troca[i][j]` = pixels da cor i na repetição onde
    o padrão tem a cor j (0 = fundo; cores na ordem de `cores`). Elemento com cor ou desenho diferente
    dos outros iguais a ele = falha: REPROVAR."""
    px = 300 / 25.4
    a = np.array(Image.open(prova).convert('RGB').crop((q['x0'], q['y0'], q['x1'], q['y1']))).astype(int)
    fundo = np.median(a.mean(-1))
    cls, cores = _cores_tinta(a, n_cores, fundo, limiar)
    m = int(janela_mm * px / 2)
    res = []
    tinta = cls > 0
    # âncoras: manchas de tinta (qualquer cor) unidas com folga de ~0,5 mm, para o elemento inteiro
    # (ex. diamante com as facetas) ser uma âncora só, independente da cor de cada parte
    lab, k = ndimage.label(ndimage.binary_closing(tinta, iterations=int(0.5 * px)) | tinta)
    for cor in (0,):
        if not k:
            continue
        tam = ndimage.sum(tinta, lab, range(1, k + 1))
        with np.errstate(invalid='ignore'):
            cms = ndimage.center_of_mass(tinta, lab, range(1, k + 1))
        jan = []
        for t, (cy, cx) in zip(tam, cms):
            if t < min_px:
                continue
            cy, cx = int(cy), int(cx)
            if t < min_px or cy < m + 4 or cx < m + 4 or cy + m + 4 > cls.shape[0] or cx + m + 4 > cls.shape[1]:
                continue
            jan.append((cx, cy, int(t)))
        # grupos pela forma: janela (tinta sim/não) parecida com a do primeiro do grupo (IoU > 0,8, ±3 px)
        def alinhar(cx, cy, ref):
            best = None
            for dy in range(-3, 4):
                for dx in range(-3, 4):
                    w = cls[cy + dy - m:cy + dy + m, cx + dx - m:cx + dx + m]
                    t = w > 0; r = ref > 0
                    s = (t & r).sum() / max((t | r).sum(), 1)
                    if best is None or s > best[0]:
                        best = (s, w, cx + dx, cy + dy)
            return best
        grupos = []
        tams = []
        for cx, cy, t in jan:
            for g, tg in zip(grupos, tams):
                if not (0.75 < t / tg < 1.33):                    # tamanho muito diferente: outro elemento
                    continue
                s, w, x, y = alinhar(cx, cy, g[0][0])
                if s > 0.8:
                    g.append((w, x, y)); break
            else:
                grupos.append([(cls[cy - m:cy + m, cx - m:cx + m], cx, cy)]); tams.append(t)
        for g in grupos:
            if len(g) < 4:
                continue
            A = np.stack([w for w, _, _ in g])
            padrao = np.argmax([(A == v).sum(0) for v in range(n_cores + 1)], 0)
            for (w, cx, cy) in g:
                dif = ndimage.binary_opening(w != padrao)          # tira franjas de 1 px do JPG
                troca = [[int(((w == i) & (padrao == j)).sum()) for j in range(n_cores + 1)] for i in range(n_cores + 1)]
                res.append(dict(x_mm=round(cx / px, 1), y_mm=round(cy / px, 1), grupo=len(g),
                                dif_px=int(dif.sum()), troca=troca, _w=w, _p=padrao))
    if not res:
        return dict(cores=cores, suspeitos=[], elementos=[])
    p90 = float(np.percentile([r['dif_px'] for r in res], 90))
    for r in res:
        r['suspeito'] = r['dif_px'] >= max(50, 4 * p90)
    res.sort(key=lambda r: -r['dif_px'])
    paleta = np.array([(255, 255, 255)] + [c for c in cores], np.uint8)
    piores = res[:6]
    tiles = []
    for r in piores:
        t = np.concatenate([paleta[r['_p']], np.full((r['_p'].shape[0], 6, 3), 128, np.uint8), paleta[r['_w']]], 1)
        tiles.append(Image.fromarray(t).resize((t.shape[1] * 3, t.shape[0] * 3), Image.NEAREST))
    out = Image.new('RGB', (max(t.width for t in tiles), sum(t.height + 10 for t in tiles)), 'white')
    y = 0
    for t in tiles:
        out.paste(t, (0, y)); y += t.height + 10
    out.save(saida)
    for r in res:
        r.pop('_w'); r.pop('_p')
    return dict(cores=cores, p90_px=p90, suspeitos=[r for r in res if r['suspeito']], elementos=res)
```

## Publicar no tiiny.host (só depois da aprovação)
Regra do usuário (19/11/2026). O usuário avalia a arte e só publica quando disser para publicar ("pode publicar", "aprovado, publica"). Nunca publicar sem essa ordem, nem a primeira versão.
1. Publicar pela **API v3 com o script `publicar_tiiny.py`** (abaixo), que manda o PDF direto do disco para o tiiny.host. Não usar o `publish_site` do conector Tiiny Host para PDF: ele exige o arquivo inteiro em base64 dentro da chamada, o que não cabe para arquivos reais. O conector serve para `list_sites` e `delete_site`.
2. **Chave de API:** fica no documento privado do Projeto "Artes SN" `claude/credenciais.md` (ler com `project_read`) e entra no script pela variável de ambiente `TIINY_API_KEY`. Nunca gravar a chave em arquivo da skill nem do repositório (o SkillsSN é público), nem repetir a chave na resposta. Se o documento não existir, pedir a chave ao usuário.
3. Rede: os hosts `api.tiiny.host` e `ext.tiiny.host` foram liberados pelo usuário (19/11/2026). Se der erro 403 no CONNECT, avisar que a liberação não está valendo nesta conversa.
4. Salvar o script como `publicar_tiiny.py` e rodar com o PDF aprovado (o `cliente_LxC_vN.pdf` inteiro, ficha + arte):
```python
import publicar_tiiny as tiiny        # TIINY_API_KEY no ambiente
r = tiiny.publicar('nome_da_arte_50x70_v1.pdf', 'Nome da Arte', '50x70', 1)
print(r['link'], r['download_desativado'])     # https://nomedaarte50x70v1.tiiny.site True
```
   - Nome do link: título completo da arte + formato + versão, minúsculas, sem espaços, acentos ou símbolos (`nome_link()`; ex.: "Nome da Arte" 50x70 v1 → `nomedaarte50x70v1`), sempre em `.tiiny.site`.
   - **Downloads desativados** pela configuração `disableExportPdf: true` (a mesma do botão "Disable PDF Downloads"); o script confere depois e devolve `download_desativado`.
   - Antes de enviar, o script confere o limite de projetos do plano (999 em 19/11/2026) e o tamanho máximo do arquivo (10 MB).
   - **Rotação automática (regra do usuário, 09/12/2026):** quando a conta tiver **mais de 900 projetos publicados**, o script **apaga o projeto mais antigo** (pela data de criação) **antes** de publicar o novo, sem pedir confirmação. Só apaga um por publicação, e só quando for projeto novo (atualizar um link existente não apaga nada). Nunca apaga o próprio link que está sendo publicado. O link apagado volta em `r['apagado']` e **deve ser informado na entrega** (ex.: "Para abrir espaço, apaguei o link mais antigo: gnomo70x30v1.tiiny.site, de 18/05/2026"). Se a exclusão falhar, o script para sem publicar: avisar o usuário. Fora dessa regra, não apagar projetos sem pedido explícito.
   - Se o nome já existe, o script para. Perguntar se é para atualizar aquele projeto (`atualizar=True`, troca o arquivo e mantém o link) ou publicar com outra versão.
5. Devolver ao usuário o link **sempre dentro de um bloco de código** (três crases, só o link, sem mais nada dentro), para aparecer com o botão de copiar e ele repassar ao vendedor com um toque (regra do usuário, 24/11/2026). Ex.:
   ```text
   https://nomedaarte50x70v1.tiiny.site
   ```
   Fora do bloco, uma linha dizendo se os downloads ficaram desativados.

## publicar_tiiny.py
```python
"""Publica no tiiny.host o PDF aprovado de uma arte da Sol Nascente Papéis, pela API v3.

O arquivo vai direto do disco para a API (sem base64 na conversa). Chave de API: variável de
ambiente TIINY_API_KEY (nunca gravar a chave em arquivo do repositório, que é público).

Uso:
    import publicar_tiiny as tiiny
    r = tiiny.publicar('nome_da_arte_50x70_v1.pdf', 'Nome da Arte', '50x70', 1)
    print(r['link'])          # https://nomedaarte50x70v1.tiiny.site
"""
import json, os, re, unicodedata
import requests

API = 'https://api.tiiny.host/v3/external/pub'
SUFIXO = '.tiiny.site'
UA = {'user-agent': 'n8n'}        # a API recusa o user-agent padrão em algumas rotas
LIMITE_ROTACAO = 900              # mais de 900 projetos: apaga o mais antigo antes de publicar um novo (09/12/2026)


class ErroTiiny(Exception):
    pass


def _chave():
    k = os.environ.get('TIINY_API_KEY', '').strip()
    if not k:
        raise ErroTiiny('TIINY_API_KEY não definida: peça a chave de API do tiiny.host ao usuário.')
    return k


def _hdr():
    return {'X-Api-Key': _chave(), **UA}


def nome_link(nome, formato, versao):
    """Título + formato + versão, minúsculas, sem espaços nem símbolos: 'Nome da Arte', '50x70', 1 -> nomedaarte50x70v1."""
    s = unicodedata.normalize('NFKD', nome).encode('ascii', 'ignore').decode().lower()
    return re.sub(r'[^a-z0-9]', '', s) + re.sub(r'[^a-z0-9]', '', formato.lower()) + f'v{int(versao)}'


def perfil():
    r = requests.post(f'{API}/profile', headers=_hdr(), timeout=60)
    d = r.json()
    if not d.get('success'):
        raise ErroTiiny(f'perfil: {d}')
    return d['profile']


def situacao():
    """Quantos projetos a conta tem, o limite do plano, os subdomínios existentes e os links (com 'created')."""
    p = perfil()
    links = p.get('links', [])
    return dict(projetos=len(links), limite=p.get('maxLinks'), max_mb=(p.get('maxFileSize') or 0) / 1000,
                dominios={l.get('subdomain') for l in links}, links=links)


def mais_antigo(exceto=None):
    """Link mais antigo da conta pela data de criação (ignora `exceto`). Devolve dict(dominio, criado) ou None."""
    links = [l for l in situacao()['links'] if l.get('subdomain') and l.get('created') and l['subdomain'] != exceto]
    if not links:
        return None
    l = min(links, key=lambda x: x['created'])
    return dict(dominio=l['subdomain'], criado=l['created'][:10])


def apagar_mais_antigo(exceto=None):
    """Rotação (regra do usuário, 09/12/2026): com mais de LIMITE_ROTACAO projetos, apaga o mais antigo antes
    de publicar um novo. Confere que sumiu; se não, levanta erro e nada é publicado."""
    alvo = mais_antigo(exceto)
    if not alvo:
        raise ErroTiiny('rotação: não achei projeto antigo para apagar')
    resp = apagar(alvo['dominio'])
    if alvo['dominio'] in situacao()['dominios']:
        raise ErroTiiny(f"rotação: não consegui apagar {alvo['dominio']} ({resp}); nada foi publicado")
    return alvo


def site(dominio):
    r = requests.get(f'{API}/get-site', headers=_hdr(), params={'domain': dominio}, timeout=60)
    d = r.json()
    return d.get('link') if 'link' in d else None


def publicar(pdf, nome, formato, versao, desativar_download=True, atualizar=False):
    """Cria o projeto <nome_link>.tiiny.site com o PDF. Se o nome já existe, só substitui com atualizar=True.
    Devolve dict(link, dominio, download_desativado, resposta)."""
    sub = nome_link(nome, formato, versao)
    dominio = sub + SUFIXO
    st = situacao()
    existe = dominio in st['dominios']
    if existe and not atualizar:
        raise ErroTiiny(f'{dominio} já existe: confirme com o usuário se é para atualizar (atualizar=True).')
    apagado = None
    if not existe and st['projetos'] > LIMITE_ROTACAO:
        apagado = apagar_mais_antigo(exceto=dominio)
        st = situacao()
    if not existe and st['limite'] and st['projetos'] >= st['limite']:
        raise ErroTiiny(f"limite de projetos atingido ({st['projetos']}/{st['limite']}): avise o usuário.")
    mb = os.path.getsize(pdf) / 1e6
    if st['max_mb'] and mb > st['max_mb']:
        raise ErroTiiny(f"PDF com {mb:.1f} MB passa do limite do plano ({st['max_mb']:.0f} MB).")
    dados = {'domain': dominio, 'domainSuffix': SUFIXO,
             'siteSettings': json.dumps({'passwordProtected': False, 'password': '',
                                         'disableExportPdf': bool(desativar_download)})}
    if existe:
        atual = requests.get(f'{API}/get-site', headers=_hdr(), params={'domain': dominio}, timeout=60).json()
        dados['isUpdate'] = 'true'
        rem = [json.dumps({'id': f['id'], 'size': f['size']}) for f in atual.get('files', [])]
        if rem:
            dados['filesToRemove'] = rem
    with open(pdf, 'rb') as fh:
        r = requests.post(f'{API}/upload', headers=_hdr(), data=dados,
                          files={'filesToAdd': (os.path.basename(pdf), fh, 'application/pdf')}, timeout=300)
    try:
        resp = r.json()
    except ValueError:
        raise ErroTiiny(f'upload: HTTP {r.status_code} {r.text[:300]}')
    if r.status_code >= 400 or resp.get('success') is False:
        raise ErroTiiny(f'upload: HTTP {r.status_code} {resp}')
    info = site(dominio) or {}
    return dict(link=f'https://{dominio}', dominio=dominio, apagado=apagado,
                download_desativado=info.get('disableExportPdf'), resposta=resp)


def apagar(dominio):
    """Só com pedido explícito do usuário, ou pela rotação automática de publicar() (mais de 900 projetos)."""
    r = requests.post(f'{API}/delete', headers=_hdr(), json={'link': dominio}, timeout=60)
    return r.json()
```

## ficha.py
```python
"""Gerador de PDF no padrão Sol Nascente Papéis.

Página 1: ficha técnica (cabeçalho com logo, arte em escala 1:1 com cotas em mm,
'Largura', 'Sentido da repetição' e quadro Substrato / Cores / Fundo / Observações).
Página 2: a arte inteira, 1:1, só com as cores da arte, a 1 mm das bordas de cima e de baixo
(o fundo vai até a borda).

Medidas do modelo tiradas das fichas originais (CorelDRAW 2019).
Coordenadas internas em mm, origem no canto superior esquerdo.

Saída no formato que o CorelDRAW 2019 abre (testado): PDF 1.7, textos em curvas
(sem fontes), sem XObject, sem camadas, sem /Trans, cores especiais Separation com
alternativa Lab D50 e função tipo 2. PDF direto do reportlab dá "formato de arquivo
inválido" no Corel 2019: sempre passar por gerar() ou limpar_pdf().
"""
import datetime, math, os, re, unicodedata
from decimal import Decimal
import pikepdf
from reportlab.pdfgen import canvas
from reportlab.pdfgen.canvas import FILL_EVEN_ODD, FILL_NON_ZERO
from reportlab.lib.units import mm
from reportlab.lib.colors import CMYKColorSep, Color
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont


FONT_DIR = '/usr/share/fonts/truetype/liberation'
pdfmetrics.registerFont(TTFont('Arial', os.path.join(FONT_DIR, 'LiberationSans-Regular.ttf')))
pdfmetrics.registerFont(TTFont('Arial-Bold', os.path.join(FONT_DIR, 'LiberationSans-Bold.ttf')))

from fontTools.ttLib import TTFont as _FTFont
from fontTools.pens.basePen import BasePen as _BasePen

TEXTO_EM_CURVAS = True     # o Corel importa sem depender de fonte
_FT = {'Arial': _FTFont(os.path.join(FONT_DIR, 'LiberationSans-Regular.ttf')),
       'Arial-Bold': _FTFont(os.path.join(FONT_DIR, 'LiberationSans-Bold.ttf'))}


class _PenRL(_BasePen):
    def __init__(self, gs, path, esc, ox):
        super().__init__(gs); self.p, self.e, self.ox = path, esc, ox
    def _t(self, q): return (self.ox + q[0] * self.e, q[1] * self.e)
    def _moveTo(self, q): self.p.moveTo(*self._t(q))
    def _lineTo(self, q): self.p.lineTo(*self._t(q))
    def _curveToOne(self, a, b, c): self.p.curveTo(*self._t(a), *self._t(b), *self._t(c))
    def _closePath(self): self.p.close()
    def _endPath(self): self.p.close()


AZUL = Color(0.2, 0.4549, 0.6627)          # cotas e rótulos
PRETO = Color(0, 0, 0)
VERMELHO = Color(1, 0, 0)                  # linha de corte
MARGEM_LARGURA = 1.0                       # mm sem tinta da arte em cima e embaixo do quadro (o fundo vai até a borda)

# Lab (D50) das cores Pantone Solid Coated usadas pela Sol Nascente (do Corel)
PANTONE_LAB = {
    'PANTONE 133 C': (38.824, 3.0, 41.0), 'PANTONE 172 C': (57.255, 60.0, 68.0),
    'PANTONE 1797 C': (45.49, 61.0, 41.0),
    'PANTONE 293 C': (32.549, 19.0, -68.0), 'PANTONE 302 C': (27.843, -10.0, -28.0),
    'PANTONE 330 C': (30.98, -25.0, -4.0), 'PANTONE 501 C': (75.294, 21.0, 5.0),
    'PANTONE 506 C': (30.98, 38.0, 8.0), 'PANTONE 578 C': (81.176, -14.0, 25.0),
    'PANTONE 7407 C': (69.02, 8.0, 50.0), 'PANTONE 7426 C': (39.608, 58.0, 17.0),
    'PANTONE 7477 C': (34.118, -14.0, -13.0), 'PANTONE 7524 C': (47.843, 29.0, 24.0),
    'PANTONE Hexachrome Orange C': (65.49, 42.0, 72.0),
}

SUBSTRATOS_A = ['Papel Seda 20grm', 'Papel Seda 30grm', 'Papel Seda 40grm', 'Papel Seda 50grm',
                'Papel Kraft Pardo 30grm', 'Papel Kraft Pardo 80grm']
SUBSTRATOS_B = ['Papel Seda Reciclado 20 ~ 26grm', 'Papel Barreira Tech 33grm', 'Papel Seda Translúcido 17grm']


# ---------------------------------------------------------------- modelo (logo + seta)
def _mul(a, b):
    a0, b0, c0, d0, e0, f0 = a
    a1, b1, c1, d1, e1, f1 = b
    return (a0 * a1 + b0 * c1, a0 * b1 + b0 * d1, c0 * a1 + d0 * c1, c0 * b1 + d0 * d1,
            e0 * a1 + f0 * c1 + e1, e0 * b1 + f0 * d1 + f1)


def carregar_modelo(pdf_ficha):
    """Extrai o logo e a seta do 'Sentido da repetição' de QUALQUER ficha Sol Nascente
    (página 1 do PDF exportado do Corel). Devolve {'logo': [...], 'seta': {...}}."""
    K = 25.4 / 72
    pdf = pikepdf.open(pdf_ficha)
    page = pdf.pages[0]
    H = float(page.MediaBox[3])
    csmap = {}
    for k, v in page.Resources.get('/ColorSpace', {}).items():
        if isinstance(v, pikepdf.Array) and str(v[0]) == '/Separation':
            csmap[str(k)] = ('spot', str(v[1])[1:])
        else:
            csmap[str(k)] = ('rgb', None)
    gs = dict(ctm=(1, 0, 0, 1, 0, 0), cs=None, col=None)
    stack, cur, sub, paths = [], [], [], []
    for operands, op in pikepdf.parse_content_stream(page):
        op = str(op)
        o = list(operands)
        if op == 'q': stack.append(dict(gs))
        elif op == 'Q': gs = stack.pop()
        elif op == 'cm': gs['ctm'] = _mul(tuple(float(x) for x in o), gs['ctm'])
        elif op == 'cs': gs['cs'] = csmap.get(str(o[0]), ('rgb', None))
        elif op == 'scn': gs['col'] = tuple(float(x) for x in o if not isinstance(x, pikepdf.Name))
        elif op == 'rg': gs['cs'], gs['col'] = ('rgb', None), tuple(float(x) for x in o)
        elif op == 'g': gs['cs'], gs['col'] = ('rgb', None), (float(o[0]),) * 3
        elif op in ('m', 'l', 'c', 're', 'h'):
            def P(i):
                a, b, c, d, e, f = gs['ctm']
                x, y = float(o[i]), float(o[i + 1])
                return [(a * x + c * y + e) * K, (H - (b * x + d * y + f)) * K]
            if op == 'm':
                if sub: cur.append(sub)
                sub = [['M', P(0)]]
            elif op == 'l': sub.append(['L', P(0)])
            elif op == 'c': sub.append(['C', P(0), P(2), P(4)])
            elif op == 'h': sub.append(['Z'])
            else:
                x, y, w, h = (float(t) for t in o)
                a, b, c, d, e, f = gs['ctm']
                pts = [((a * px + c * py + e) * K, (H - (b * px + d * py + f)) * K)
                       for px, py in ((x, y), (x + w, y), (x + w, y + h), (x, y + h))]
                sub = [['M', list(pts[0])], ['L', list(pts[1])], ['L', list(pts[2])], ['L', list(pts[3])], ['Z']]
        elif op in ('f', 'F', 'f*', 'S', 's', 'B', 'B*', 'b', 'b*', 'n'):
            if sub: cur.append(sub)
            if op != 'n' and cur:
                pts = [p for s_ in cur for seg in s_ for p in seg[1:]]
                xs = [p[0] for p in pts]; ys = [p[1] for p in pts]
                paths.append(dict(op=op, cs=gs['cs'], col=gs['col'], subs=cur,
                                  bbox=(min(xs), min(ys), max(xs), max(ys))))
            cur, sub = [], []
    boxes = [p for p in paths if p['op'] in ('s', 'S', 'b', 'b*', 'B')
             and abs(p['bbox'][2] - p['bbox'][0] - 700) < 1 and abs(p['bbox'][3] - p['bbox'][1] - 70) < 1]
    if not boxes:
        raise ValueError('cabeçalho 700x70 mm não encontrado: use a página 1 de uma ficha Sol Nascente')
    hb = min(boxes, key=lambda p: p['bbox'][1])
    BL, HT = hb['bbox'][0], hb['bbox'][1]

    def rel(subs, ox, oy):
        return [[[seg[0]] + [[q[0] - ox, q[1] - oy] for q in seg[1:]] for seg in s_] for s_ in subs]

    logo, seta = [], None
    for p in paths:
        x0, y0, x1, y1 = p['bbox']
        if p['op'] in ('f', 'f*') and x0 >= BL - 0.5 and x1 <= BL + 130 and y0 >= HT and y1 <= HT + 70:
            kind, name = p['cs'] or ('rgb', None)
            logo.append(dict(rule='evenodd' if p['op'] == 'f*' else 'nonzero',
                             color=dict(kind=kind, name=name, value=list(p['col'] or (0, 0, 0))),
                             subs=rel(p['subs'], BL, HT)))
        azul = p['col'] and len(p['col']) == 3 and abs(p['col'][0] - 0.2) < 0.02 and abs(p['col'][2] - 0.6627) < 0.02
        if p['op'] in ('f', 'f*') and azul and 40 < x1 - x0 < 55 and 6 < y1 - y0 < 11 and y0 > HT + 70:
            seta = dict(rule='evenodd' if p['op'] == 'f*' else 'nonzero', subs=rel(p['subs'], x0, y0))
    if len(logo) < 3 or seta is None:
        raise ValueError('logo/seta não encontrados na ficha de referência')
    return dict(logo=logo, seta=seta)


# ---------------------------------------------------------------- logo padrão da Sol Nascente Papéis
# Logomarca oficial (enviada pelo usuário em 18/11/2026), vetorizada e já posicionada na célula de
# 130 x 70 mm do cabeçalho (mm, origem no canto superior esquerdo da célula). Cores RGB da marca:
# laranja #F67D01, azul #1C4F7D, verde-petróleo #2B5762, preto (PAPÉIS). Vai em TODA ficha.
LOGO_SN = [["#F67D01","M18.9 23.57C19.69 23.95 22.7 28.28 23.45 29.29C23.88 29.86 24.73 30.64 24.83 31.32C24.63 31.44 24.37 31.67 24.12 31.64C23.78 31.59 22.48 30.09 22.16 29.77C21.2 28.85 20.29 27.88 19.35 26.94C19.1 26.69 18.43 26.21 18.39 25.84C18.31 25.17 18.62 24.14 18.9 23.57ZM23.4 24.14C24.07 25.18 24.47 26.48 24.95 27.62C25.4 28.68 26.02 29.73 26.29 30.84C25.3 31.43 25.11 30.4 24.67 29.65C24.27 28.97 22.57 26.41 22.5 25.84C22.44 25.3 23.01 24.34 23.4 24.14ZM27.81 30.93C27.67 30.92 27.32 31 27.22 30.84C27.01 30.53 25.87 26.72 25.91 26.43C25.97 25.98 26.54 25.34 26.86 25.06C27.21 25.68 27.95 29.92 27.92 30.72C27.88 31.42 27.93 30.28 27.81 30.93ZM14.82 25.3C15.77 25.73 16.61 26.56 17.44 27.2C18.52 28.04 19.58 28.88 20.66 29.71C21.55 30.4 22.79 31.11 23.41 32.04C23.25 32.22 22.97 32.58 22.69 32.57C22.22 32.54 20.57 31.35 20.06 31.05C18.79 30.32 17.53 29.55 16.25 28.81C15.88 28.6 15.13 28.35 14.9 27.98C14.63 27.55 14.71 25.77 14.82 25.3ZM29.12 31.23C28.99 31.21 28.71 31.27 28.63 31.08C28.51 30.81 28.37 27.14 28.46 26.91C28.6 26.55 29.27 26.12 29.6 26.1C29.64 27.33 29.48 30.09 29.12 31.23ZM29.96 31.66C29.87 31.52 29.78 31.66 29.74 31.44C29.67 31.06 30.29 28.19 30.5 27.86C30.76 27.48 31.05 27.5 31.39 27.49C31.31 28.3 30.48 31.15 29.96 31.66ZM111.84 31.56C111.15 30.98 109.81 29.16 109.41 28.34C109.73 28.19 112.37 28.05 112.51 28.34C112.62 28.59 112.18 31.14 112.02 31.44C111.87 31.72 112.07 31.28 111.84 31.56ZM30.67 32.01C30.67 31.21 30.49 32.6 30.59 31.8C30.63 31.42 31.6 29.36 31.86 29.11C32.18 28.82 32.54 28.81 32.9 28.82C32.64 29.65 31.38 31.54 30.67 32.01ZM11.6 29.08C13.09 29.34 14.58 30.2 16.01 30.74C17.3 31.22 18.56 31.79 19.83 32.33C20.52 32.62 21.26 32.83 21.91 33.23C21.84 33.48 21.61 34.12 21.26 34.2C20.81 34.3 18.73 33.58 18.16 33.43C16.68 33.04 15.18 32.7 13.71 32.27C13.28 32.15 12.47 32.12 12.14 31.8C11.83 31.49 11.6 29.52 11.6 29.08ZM22.86 36.68C23.27 34.54 27.32 32.14 29.12 34.06C29.32 34.28 28.66 35 28.53 35.17C27.19 36.98 27.86 36.78 25.43 36.77C24.58 36.77 23.68 36.83 22.86 36.68ZM9.93 33.9C11.97 33.87 14.42 34.44 16.49 34.7C17.79 34.86 19.34 34.87 20.54 35.31C20.51 35.53 20.15 36.63 19.95 36.73C19.58 36.92 18.37 36.79 17.92 36.79C16.21 36.78 14.5 36.78 12.79 36.78C12.3 36.78 10.92 36.93 10.53 36.71C10.2 36.53 9.92 34.28 9.93 33.9Z"],["#1C4F7D","M51.61 40.5C51.62 39.48 51.89 38.42 52.04 37.4C52.31 35.65 52.63 33.91 52.88 32.15C52.99 31.38 53.25 28.77 53.56 28.22C53.61 28.13 55.49 28.19 55.73 28.22C55.82 29.27 55.52 30.49 55.32 31.56C55.02 33.22 54.77 34.9 54.49 36.56C54.33 37.52 54.16 39.73 53.8 40.5C53.75 40.61 51.87 40.53 51.61 40.5ZM29.79 40.5C29.9 40.26 30.7 38.88 30.91 38.82C31.61 38.59 35.46 38.81 36.51 38.79C37.14 38.78 38.46 38.98 38.94 38.47C39.5 37.87 38.68 37.32 38.18 37.13C36.73 36.56 34.62 36.11 34.92 34.06C35.27 31.73 37.87 31.64 39.73 31.61C40.51 31.6 41.42 31.51 42.11 31.8C42.1 32.07 41.99 33.25 41.76 33.4C41.42 33.6 39.85 33.4 39.37 33.4C38.89 33.4 37.47 33.32 37.39 34.06C37.34 34.63 38.25 34.91 38.66 35.04C39.75 35.41 41.39 35.85 41.68 37.16C41.79 37.63 41.73 38.13 41.6 38.59C40.94 40.88 37.88 40.58 36.04 40.59C34.88 40.6 33.73 40.63 32.58 40.63C31.67 40.63 30.65 40.73 29.79 40.5ZM46.88 40.63C44.05 40.88 42.25 39.66 42.4 36.68C42.55 33.81 44.2 31.86 47.12 31.64C53.21 31.17 52.14 40.15 46.88 40.63ZM61.42 40.51C61.34 39.44 61.78 38.24 61.97 37.16C62.12 36.27 62.52 34.81 61.9 34.01C61.59 33.61 59.36 33.16 59.13 33.58C58.9 34 58.92 34.67 58.84 35.13C58.7 35.91 58.15 40.14 57.88 40.5C57.79 40.63 55.86 40.53 55.61 40.5C55.49 39.24 56 37.71 56.21 36.45C56.35 35.6 56.67 32.61 56.97 32.04C57.1 31.78 59.83 31.73 60.23 31.73C61.52 31.73 63.31 31.65 64.17 32.82C65.2 34.25 64.37 36.98 64.12 38.59C64.05 39.01 63.96 40.2 63.74 40.5C63.64 40.63 61.69 40.54 61.42 40.51ZM71.14 35.37C71.91 32.74 68.23 33.52 66.79 33.46C66.76 33.2 66.76 32.06 67.03 31.85C67.44 31.54 70.81 31.74 71.44 31.89C71.9 32 72.37 32.16 72.75 32.47C74.26 33.7 73.47 35.92 73.19 37.52C73.12 37.92 72.92 39.82 72.71 40.02C72.39 40.33 71.51 40.39 71.08 40.47C69.62 40.72 66.71 41 65.66 39.66C64.22 37.81 65.71 35.56 67.74 35.19C68.43 35.06 69.19 34.98 69.89 35.11C70.32 35.19 70.72 35.37 71.14 35.37ZM73.94 40.48C73.92 40.05 73.93 39.18 74.28 38.83C74.67 38.43 78.36 39.4 78.94 38.35C79.35 37.61 78.22 37.22 77.74 37.04C76.26 36.5 74.48 36.1 74.83 34.06C75.2 31.8 78 31.71 79.78 31.71C80.48 31.71 81.28 31.65 81.9 31.92C81.87 32.37 81.87 33.08 81.57 33.47C81.52 33.53 79.47 33.45 79.18 33.45C78.66 33.45 77.43 33.36 77.29 34.06C77.19 34.6 77.84 34.87 78.23 35.02C79.25 35.41 80.64 35.66 81.25 36.68C81.96 37.87 81.31 39.47 80.14 40.08C78.66 40.85 75.55 40.78 73.94 40.48ZM90.15 31.83C90.2 32.27 90.23 33.03 89.91 33.44C89.78 33.61 88.71 33.53 88.48 33.52C87.52 33.48 86.38 33.42 85.66 34.18C84.81 35.08 84.4 37.18 85.13 38.23C85.42 38.65 85.99 38.77 86.45 38.82C87.43 38.93 88.43 38.68 89.38 38.83C89.43 39.05 89.36 40.28 89.2 40.41C88.68 40.82 85.38 40.6 84.67 40.4C84.19 40.26 83.73 40.04 83.36 39.71C81.49 38.09 82.57 33.85 84.43 32.57C85.96 31.52 88.4 31.49 90.15 31.83ZM97.3 40.53C96.89 40.73 95.65 40.57 95.16 40.58C93.82 40.6 92.17 40.71 91.16 39.66C89.56 38 90.45 34.7 91.82 33.17C92.38 32.54 93.16 32.12 93.96 31.9C97.59 30.89 99.92 32.91 98.32 36.56C98.17 36.89 97.36 36.74 97.06 36.74C96.17 36.75 93.46 36.58 92.77 36.78C92.57 36.84 92.6 37.25 92.61 37.4C92.78 39.95 96.87 38.31 97.54 38.83C97.83 39.06 97.66 40.37 97.3 40.53ZM104.94 40.5C104.85 39.39 105.3 38.14 105.5 37.04C105.83 35.22 106.05 33.55 103.74 33.46C103.43 33.45 102.93 33.39 102.66 33.57C102.57 33.63 102.37 35.15 102.34 35.37C102.12 36.64 101.94 37.92 101.7 39.19C101.67 39.37 101.56 40.41 101.44 40.5C101.16 40.69 99.51 40.55 99.14 40.5C99.17 38.63 99.72 36.3 100.05 34.42C100.17 33.75 100.19 32.47 100.5 31.92C100.6 31.74 102.18 31.72 102.43 31.72C104.01 31.69 106.76 31.34 107.72 32.99C108.64 34.58 107.92 37.01 107.65 38.71C107.61 38.96 107.44 40.42 107.29 40.5C106.9 40.71 105.41 40.55 104.94 40.5ZM114.23 31.83C114.24 32.21 114.28 33.11 113.99 33.43C113.73 33.72 112.14 33.25 111.92 33.58C111.63 34.02 111.07 38.19 111.37 38.5C111.77 38.9 112.64 38.72 113.15 38.75C113.18 39.03 113.14 40.31 112.88 40.5C112.14 41.02 110.03 40.19 109.46 39.49C108.41 38.19 109.22 35.25 109.48 33.7C109.57 33.19 109.56 32.17 109.94 31.8C110.14 31.6 113.77 31.75 114.23 31.83ZM121.89 38.95C121.86 39.31 121.87 40.17 121.62 40.45C121.38 40.7 120.51 40.59 120.19 40.59C118.88 40.62 117.35 40.74 116.13 40.18C113.29 38.88 114.62 34.29 116.49 32.69C117.82 31.55 121.62 31.06 122.6 32.87C123.2 34 122.9 35.42 122.48 36.56C122.36 36.9 121.43 36.74 121.14 36.75C120.55 36.75 117.06 36.62 116.85 36.88C116.71 37.05 116.76 37.44 116.79 37.64C117 38.94 118.59 38.87 119.59 38.87C120.35 38.87 121.2 38.75 121.89 38.95ZM46.92 38.83C49.2 38.31 50.09 32.73 46.64 33.52C44.27 34.06 43.59 39.59 46.92 38.83ZM93.01 35.31C93.51 35.42 94.04 35.39 94.56 35.39C95.14 35.39 95.77 35.46 96.35 35.38C96.87 35.31 96.45 34.07 96.19 33.82C95.09 32.79 93.11 34.01 93.01 35.31ZM117.18 35.25C117.64 35.39 118.13 35.38 118.64 35.38C118.97 35.38 120.47 35.49 120.66 35.33C121.1 34.96 120.51 33.78 120.07 33.58C118.81 33.02 117.51 34.08 117.18 35.25ZM70.12 38.95C70.28 38.91 70.54 38.86 70.63 38.71C70.85 38.33 71.08 37.18 70.84 36.8C70.67 36.52 68.91 36.57 68.58 36.65C67.66 36.88 67.05 37.95 67.86 38.71C68.37 39.18 69.51 39.08 70.12 38.95Z"],["#2B5762","M7.57 40.5C7.74 40.11 8.59 38.69 8.98 38.52C9.42 38.33 12.78 38.48 13.51 38.48C16.81 38.48 20.1 38.48 23.4 38.48C24.89 38.48 26.46 38.62 27.93 38.49C28.43 38.44 29.63 36.46 29.96 35.99C31.17 34.22 32.42 32.46 33.69 30.72C34.16 30.09 34.74 28.91 35.32 28.44C36.05 27.87 38.41 28.17 39.37 28.17C42.15 28.17 44.94 28.19 47.72 28.19C48.89 28.19 50.72 27.96 51.77 28.29C51.75 28.59 51.6 30.03 51.41 30.2C51.12 30.45 47.83 30.3 47.24 30.3C44.46 30.3 41.68 30.28 38.9 30.28C37.98 30.28 36 30.09 35.2 30.29C34.62 30.44 33.44 32.43 33.06 32.99C31.95 34.65 30.7 36.22 29.6 37.89C29.14 38.59 28.37 40.03 27.69 40.47C27.27 40.74 23.23 40.6 22.45 40.6C19.31 40.61 16.17 40.56 13.03 40.58C11.26 40.6 9.3 40.83 7.57 40.5ZM57.25 30.2C57.25 29.69 57.28 28.66 57.61 28.23C57.67 28.16 59.95 28.18 60.23 28.18C62.97 28.18 65.72 28.18 68.46 28.18C78.43 28.18 88.4 28.18 98.37 28.17C100.52 28.17 102.66 28.14 104.81 28.15C105.56 28.16 106.47 28.03 107.19 28.21C107.44 28.27 108.46 29.84 108.62 30.13C108.43 30.21 108.62 30.24 108.51 30.26C107.47 30.46 105.36 30.28 104.21 30.28C100.88 30.28 97.54 30.28 94.2 30.28C85.9 30.28 77.59 30.27 69.29 30.27C66.55 30.27 63.81 30.27 61.07 30.27C59.84 30.27 58.44 30.43 57.25 30.2Z"],["#000000","M116.49 42.01C116.64 41.63 116.83 41.45 117.26 41.45C117.05 41.8 116.89 41.9 116.49 42.01ZM106.48 45.79C106.44 45.69 106.34 45.77 106.34 45.62C106.34 45.23 106.99 42.4 107.19 42.29C108.06 41.85 110.11 42.71 108.92 43.95C108.5 44.39 107.16 44.23 107.02 44.43C106.71 44.9 106.96 45.47 106.48 45.79ZM111.6 45.79C111.3 45.55 111.25 44.93 111.13 44.87C110.89 44.77 110.54 44.83 110.29 44.83C108.52 44.84 109.58 45.62 108.51 45.74C108.59 45.34 110.14 42.7 110.46 42.4C110.58 42.3 110.74 42.28 110.89 42.28C111.12 42.28 111.73 45.14 111.73 45.62C111.73 45.74 111.64 45.72 111.6 45.79ZM112.32 45.79C112.22 45.62 112.16 45.92 112.13 45.62C112.11 45.39 112.72 42.56 112.83 42.4C112.88 42.32 112.94 42.28 113.03 42.27C113.76 42.14 115.05 42.24 115 43.24C114.98 43.5 114.88 43.78 114.68 43.95C114.12 44.47 113.37 44.1 112.8 44.43C112.74 44.47 112.53 45.48 112.32 45.79ZM114.88 45.74C114.91 45.29 115.36 42.5 115.66 42.3C115.83 42.19 116.29 42.27 116.49 42.27C116.72 42.28 117.24 42.2 117.44 42.32C118.05 42.67 117 42.12 117.5 42.52C116.2 42.76 115.84 42.07 115.69 43.72C116.15 43.83 116.74 43.77 117.16 43.95C116.84 44.17 117.32 44 117.09 44.12C116.07 44.63 115.45 43.22 115.37 45.38C115.81 45.46 116.41 45.34 116.85 45.49C116.89 45.51 116.86 45.6 116.9 45.62C116.37 45.95 115.51 45.85 114.88 45.74ZM118.64 44.78C118.88 44.94 118.91 45.21 119.16 45.38C119.58 45.69 120.64 45.44 120.57 44.79C120.48 43.88 118.7 44.29 118.87 43.12C119.04 41.99 120.95 41.87 121.15 43.12C121.1 43.12 121.07 43.19 121.02 43.2C120.8 43.23 120.6 42.66 120.31 42.59C119.78 42.46 119.04 42.85 119.34 43.48C119.54 43.88 121.84 44.12 120.76 45.38C120.09 46.18 117.98 45.83 118.64 44.78ZM117.46 45.74C117.44 45.39 117.89 42.62 118.07 42.4C118.4 42 117.91 42.61 118.28 42.31C118.38 42.52 118.4 42.31 118.4 42.52C118.4 42.95 117.9 45.43 117.7 45.74C117.62 45.87 117.53 45.71 117.46 45.74ZM107.19 43.95C109.05 44.17 109.47 42.64 107.91 42.6C107.06 42.58 107.16 43.31 107.19 43.95ZM112.92 43.84C113.19 43.96 112.85 43.94 113.03 43.98C113.61 44.13 114.85 43.86 114.55 43C114.4 42.58 113.43 42.39 113.15 42.73C112.98 42.94 112.96 43.58 112.92 43.84ZM111.06 44.43C111.05 44.26 110.88 42.88 110.77 42.83C110.73 42.81 110.67 42.85 110.65 42.81C110.26 43.3 109.92 43.85 109.74 44.43C110.18 44.5 110.61 44.5 111.06 44.43Z"]]

SETA_PADRAO = dict(rule='nonzero', subs=[[['M', [0, 3]], ['L', [40, 3]], ['L', [40, 0]], ['L', [48, 4]],
                                         ['L', [40, 8]], ['L', [40, 5]], ['L', [0, 5]], ['Z']]])


def modelo_padrao():
    """Logo da Sol Nascente (LOGO_SN) + seta do 'Sentido da repetição', no formato de carregar_modelo()."""
    logo = []
    for cor, d in LOGO_SN:
        subs, sub = [], []
        for cmd, nums in re.findall(r'([MCZ])([^MCZ]*)', d):
            v = [float(x) for x in nums.split()]
            if cmd == 'M':
                sub = [['M', v[:2]]]
            elif cmd == 'C':
                sub.append(['C', v[0:2], v[2:4], v[4:6]])
            else:
                sub.append(['Z']); subs.append(sub); sub = []
        rgb = [int(cor[i:i + 2], 16) / 255 for i in (1, 3, 5)]
        logo.append(dict(rule='evenodd', color=dict(kind='rgb', name=None, value=rgb), subs=subs))
    return dict(logo=logo, seta=SETA_PADRAO)


# ---------------------------------------------------------------- utilidades
def lab_to_srgb(L, a, b):
    """Lab D50 -> sRGB (para a amostra/pré-visualização)."""
    fy = (L + 16) / 116; fx = fy + a / 500; fz = fy - b / 200
    def finv(t): return t ** 3 if t ** 3 > 0.008856 else (t - 16 / 116) / 7.787
    X, Y, Z = 0.9642 * finv(fx), 1.0 * finv(fy), 0.8249 * finv(fz)
    # Bradford D50 -> D65
    X, Y, Z = (0.9555766 * X - 0.0230393 * Y + 0.0631636 * Z,
               -0.0282895 * X + 1.0099416 * Y + 0.0210077 * Z,
               0.0122982 * X - 0.0204830 * Y + 1.3299098 * Z)
    r = 3.2404542 * X - 1.5371385 * Y - 0.4985314 * Z
    g = -0.9692660 * X + 1.8760108 * Y + 0.0415560 * Z
    bb = 0.0556434 * X - 0.2040259 * Y + 1.0572252 * Z
    def gam(c):
        c = max(0.0, min(1.0, c))
        return 12.92 * c if c <= 0.0031308 else 1.055 * c ** (1 / 2.4) - 0.055
    return gam(r), gam(g), gam(bb)


SPOT_CMYK = {}


def spot(name, lab=None):
    """Cor especial com nome exato (o Lab entra depois, no pós-processamento)."""
    lab = lab or PANTONE_LAB.get(name)
    if lab is None and name not in SPOT_CMYK:
        print(f'AVISO: sem Lab para {name}: a cor sai certa na separação, mas a amostra na tela fica preta. '
              f'Passe lab_extra={{"{name}": (L, a, b)}} (Lab D50 da Pantone Solid Coated).')
    if lab:
        r, g, b = lab_to_srgb(*lab)
        k = 1 - max(r, g, b)
        c, m, y = ((1 - r - k) / (1 - k), (1 - g - k) / (1 - k), (1 - b - k) / (1 - k)) if k < 1 else (0, 0, 0)
    else:
        c, m, y, k = 0, 0, 0, 1
    SPOT_CMYK[name] = (c, m, y, k)
    return CMYKColorSep(c, m, y, k, spotName=name, density=1)


def slug(s):
    s = unicodedata.normalize('NFKD', s).encode('ascii', 'ignore').decode()
    return re.sub(r'[^a-z0-9]+', '_', s.lower()).strip('_')


def nome_arquivo(nome, formato, versao):
    return f"{slug(nome)}_{formato.lower()}_v{int(versao)}.pdf"


def nome_link(nome, formato, versao):
    """Subdomínio do tiiny.host: título + formato + versão, minúsculas, sem espaços nem símbolos.
    Ex.: nome_link('Nico e Pippa', '50x70', 1) -> 'nicoepippa50x70v1'."""
    return re.sub(r'[^a-z0-9]', '', slug(nome)) + formato.lower().replace(' ', '') + f'v{int(versao)}'


def fmt_mm(v):
    return f"{v:.2f}".replace('.', ',') + ' mm'


# ---------------------------------------------------------------- desenho
class Pagina:
    def __init__(self, c, H):
        self.c, self.H = c, H

    def X(self, x): return x * mm
    def Y(self, y): return (self.H - y) * mm

    def rect(self, x, y, w, h, lw=0.2, stroke=PRETO, fill=None):
        c = self.c
        c.saveState()
        c.setLineWidth(lw * mm); c.setStrokeColor(stroke)
        if fill is not None: c.setFillColor(fill)
        c.rect(self.X(x), self.Y(y + h), w * mm, h * mm, stroke=1, fill=1 if fill is not None else 0)
        c.restoreState()

    def line(self, x0, y0, x1, y1, lw=0.076, color=AZUL, dash=None):
        c = self.c
        c.saveState(); c.setLineWidth(lw * mm); c.setStrokeColor(color)
        if dash: c.setDash([d * mm for d in dash])
        c.line(self.X(x0), self.Y(y0), self.X(x1), self.Y(y1))
        c.restoreState()

    def poly(self, pts, color=AZUL):
        c = self.c
        p = c.beginPath(); p.moveTo(self.X(pts[0][0]), self.Y(pts[0][1]))
        for x, y in pts[1:]: p.lineTo(self.X(x), self.Y(y))
        p.close()
        c.saveState(); c.setFillColor(color); c.drawPath(p, stroke=0, fill=1, fillMode=FILL_EVEN_ODD); c.restoreState()

    def text(self, s, x, y, size, font='Arial', color=PRETO, align='left', angle=0):
        c = self.c
        c.saveState(); c.setFillColor(color)
        c.translate(self.X(x), self.Y(y)); c.rotate(angle)
        w = pdfmetrics.stringWidth(s, font, size)
        x0 = 0 if align == 'left' else (-w if align == 'right' else -w / 2)
        if not TEXTO_EM_CURVAS:
            c.setFont(font, size); c.drawString(x0, 0, s)
        else:
            ft = _FT[font]; cmap = ft.getBestCmap(); gs = ft.getGlyphSet()
            esc = size / ft['head'].unitsPerEm
            p = c.beginPath(); ox = x0
            for ch in s:
                g = cmap.get(ord(ch), '.notdef')
                gs[g].draw(_PenRL(gs, p, esc, ox))
                ox += ft['hmtx'][g][0] * esc
            c.drawPath(p, stroke=0, fill=1, fillMode=FILL_NON_ZERO)
        c.restoreState()

    def width(self, s, size, font='Arial'):
        return pdfmetrics.stringWidth(s, font, size) / mm

    def vector(self, obj, ox, oy, color):
        c = self.c
        p = c.beginPath()
        for sub in obj['subs']:
            for seg in sub:
                t = seg[0]
                pts = [(self.X(ox + q[0]), self.Y(oy + q[1])) for q in seg[1:]]
                if t == 'M': p.moveTo(*pts[0])
                elif t == 'L': p.lineTo(*pts[0])
                elif t == 'C': p.curveTo(*pts[0], *pts[1], *pts[2])
                elif t == 'Z': p.close()
        c.saveState(); c.setFillColor(color)
        c.drawPath(p, stroke=0, fill=1, fillMode=FILL_EVEN_ODD if obj.get('rule') == 'evenodd' else FILL_NON_ZERO)
        c.restoreState()

    # cota no estilo Corel da Sol Nascente
    def cota(self, p1, p2, off, size=36, texto=None, gap=3.5, eixo=None):
        """off > 0: cota acima (horizontal) / à esquerda (vertical) / à esquerda do sentido p1->p2.
        eixo='h' ou 'v': cota alinhada ao eixo (mede só a distância em x ou em y)."""
        if eixo == 'h':
            yl = (min(p1[1], p2[1]) - off) if off >= 0 else (max(p1[1], p2[1]) - off)
            q1, q2 = (min(p1, p2, key=lambda p: p[0]), max(p1, p2, key=lambda p: p[0]))
            a1, a2 = (q1[0], yl), (q2[0], yl)
            s = -1 if off >= 0 else 1
            for (px, py) in (q1, q2):
                self.line(px, py + 2.5 * s, px, yl + 2.5 * s)
            L = a2[0] - a1[0]
        elif eixo == 'v':
            xl = (min(p1[0], p2[0]) - off) if off >= 0 else (max(p1[0], p2[0]) - off)
            q1, q2 = (max(p1, p2, key=lambda p: p[1]), min(p1, p2, key=lambda p: p[1]))   # de baixo p/ cima
            a1, a2 = (xl, q1[1]), (xl, q2[1])
            s = -1 if off >= 0 else 1
            for (px, py) in (q1, q2):
                self.line(px + 2.5 * s, py, xl + 2.5 * s, py)
            L = a1[1] - a2[1]
        else:
            x1, y1 = p1; x2, y2 = p2
            L = math.hypot(x2 - x1, y2 - y1)
            ux, uy = (x2 - x1) / L, (y2 - y1) / L
            nx, ny = uy, -ux
            s = 1 if off >= 0 else -1
            a1 = (x1 + nx * off, y1 + ny * off); a2 = (x2 + nx * off, y2 + ny * off)
            for (px, py) in (p1, p2):
                self.line(px + nx * 2.5 * s, py + ny * 2.5 * s, px + nx * (off + 2.5 * s), py + ny * (off + 2.5 * s))
        ux, uy = (a2[0] - a1[0]) / L, (a2[1] - a1[1]) / L
        nx, ny = uy, -ux
        texto = texto or fmt_mm(L)
        tw = self.width(texto, size)
        mx, my = (a1[0] + a2[0]) / 2, (a1[1] + a2[1]) / 2
        acima = False
        half = tw / 2 + gap
        if not L > 2 * half + 8:
            # cota curta: texto entre as setas, sem riscar o texto (diminui a letra até 16 pt se precisar)
            while size > 16 and tw + 2 * (3.73 + 1.0) > L:
                size -= 1; tw = self.width(texto, size)
            half = tw / 2 + 1.0
            if tw + 2 * (3.73 + 1.0) > L:
                acima = True              # não cabe nem assim: texto acima da linha
        if acima:
            self.line(a1[0], a1[1], a2[0], a2[1])
        else:
            self.line(a1[0], a1[1], mx - ux * half, my - uy * half)
            self.line(mx + ux * half, my + uy * half, a2[0], a2[1])
        cap = 0.716 * size * 25.4 / 72
        for (ax, ay), d in ((a1, 1), (a2, -1)):
            bx, by = ax + ux * 3.73 * d, ay + uy * 3.73 * d
            self.poly([(ax, ay), (bx + nx * 1.0, by + ny * 1.0), (bx - nx * 1.0, by - ny * 1.0)])
        ang = math.degrees(math.atan2(-uy, ux))       # ângulo no PDF (y para cima)
        if ang <= -90: ang += 180
        elif ang > 90: ang -= 180
        th = math.radians(ang)
        dx, dy = math.sin(th) * cap / 2, math.cos(th) * cap / 2
        if acima:                          # sobe o texto meia altura + 1,5 mm (lado de cima da leitura)
            dx -= math.sin(th) * (cap + 1.5); dy -= math.cos(th) * (cap + 1.5)
        self.text(texto, mx + dx, my + dy, size, color=AZUL, align='center', angle=ang)


# ---------------------------------------------------------------- ficha
def layout(art_w, art_h):
    W = max(800, art_w + 200)
    if art_w >= 700 and art_h >= 500:
        W = art_w + 300
    H = art_h + 300
    return W, H


def gerar(arte_pdf, saida, nome, formato, versao, data=None, substrato='Papel Seda 20grm',
          cores=(), fundo='Natural do substrato', cilindro=330, obs=None, cotas=(), cortes=(),
          cab_topo=40.0, tab_margem=20.0, arte_pagina=0, lab_extra=None, modelo=None, sentido=True,
          cortes_h=(), cotas_dir=None, margem=MARGEM_LARGURA):
    """arte_pdf: PDF de uma página com a arte em 1:1 (vira a página 2).
    cores: até 4 nomes ('PANTONE 1797 C' ou 'PRETO'); fundo: 'Natural do substrato' ou 'PANTONE ...'.
    cotas: dicts {p1:(x,y), p2:(x,y), off:mm, size:pt, eixo:'h'|'v'|None, texto:opcional},
    em mm relativos ao canto superior esquerdo da arte.
    cortes: posições x (mm, na arte) das linhas de corte quando a arte mostra mais de uma folha.
    cortes_h: posições y (mm, na arte) dos cortes na largura quando a tela tem mais de uma folha na largura
    (pistas centradas, refile igual nas duas bordas; ex.: 24x24 em tela 50x48 -> [10, 250, 490]).
    cotas_dir: pares (y1, y2) das cotas verticais à direita da arte. Padrão: da borda de cima até o corte
    do meio e daí até o último corte (ex.: [(0, 250), (250, 490)]), como na ficha corrigida pelo usuário.
    sentido=False: arte de corte individual (sem repetição) -> não desenha 'Sentido da repetição'.
    margem: mm livres de tinta da arte nas bordas de cima e de baixo (padrão 1 mm, regra da Sol Nascente).
    A arte é cortada nessas linhas e nas bordas laterais; o fundo (retângulo do quadro inteiro) não."""
    if modelo is None:
        modelo = modelo_padrao()          # logomarca oficial da Sol Nascente, sempre
    lab_extra = lab_extra or {}
    data = data or datetime.date.today().strftime('%d/%m/%Y')
    if obs is None:
        obs = [f'CILINDRO COM FECHAMENTO {int(cilindro)}MM', 'CORTE ALEATÓRIO SEM RETICULADO']
    src = pikepdf.open(arte_pdf)
    sp = src.pages[arte_pagina]
    info_margem = _aplicar_margem(src, sp, margem) if margem else None
    mb = [float(v) for v in sp.MediaBox]
    art_w, art_h = (mb[2] - mb[0]) * 25.4 / 72, (mb[3] - mb[1]) * 25.4 / 72
    art_w, art_h = round(art_w, 2), round(art_h, 2)
    W, H = layout(art_w, art_h)
    BL, HT = (W - 700) / 2, cab_topo
    AL, AT = (W - art_w) / 2, 150.0
    AR, AB = AL + art_w, AT + art_h
    TT = H - tab_margem - 70

    tmp = saida + '.tmp.pdf'
    c = canvas.Canvas(tmp, pagesize=(W * mm, H * mm), initialFontName='Arial', initialFontSize=12)
    c.setTitle(f"Arte: {nome.upper()} {formato}"); c.setAuthor('Sol Nascente Papéis')
    pg = Pagina(c, H)

    # -- cabeçalho
    pg.rect(BL, HT, 700, 70); pg.rect(BL, HT, 130, 70)
    for obj in modelo['logo']:
        col = obj['color']
        color = spot(col['name']) if col['kind'] == 'spot' else Color(*col['value'][:3])
        pg.vector(obj, BL, HT, color)
    titulo = f"Arte: {nome.upper()} {formato}"
    tsz = 48
    while pg.width(titulo, tsz, 'Arial-Bold') > 420 and tsz > 24:
        tsz -= 1
    pg.text(titulo, BL + 368.25, HT + 40.13, tsz, font='Arial-Bold', align='center')
    xr = BL + 597.48 + pg.width('Data: 00/00/0000', 36)
    pg.text(f"Data: {data}", xr, HT + 17.19, 36, align='right')
    pg.text(f"Versão: {int(versao):02d}", xr, HT + 32.59, 36, align='right')

    # -- moldura da arte (a arte entra por baixo, depois)
    pg.rect(AL, AT, art_w, art_h)

    # -- cotas gerais
    pg.cota((AL, AT), (AR, AT), 11.90, 36)                       # comprimento (em cima)
    pg.cota((AL, AB), (AL, AT), 20.37, 36)                       # largura (à esquerda)
    gap = 25.6 if AL < 200 else 42.0
    xl = max(10.0, AL - 20.37 - gap - pg.width('Largura', 36))
    pg.text('Largura', xl, (AT + AB) / 2 + 0.11, 36, color=AZUL)

    # -- linhas de corte entre folhas (quando a arte mostra mais de uma folha)
    if cortes:
        for xc in cortes:
            pg.line(AL + xc, AT, AL + xc, AB, lw=2.822, color=VERMELHO, dash=(5.64, 14.11))
        xs = [0.0] + list(cortes) + [art_w]
        for a, b in zip(xs[:-1], xs[1:]):
            pg.cota((AL + a, AB), (AL + b, AB), -23.68, 36)
        sx, sb = max(10.0, AL - 125.26), AB + 39.2
    else:
        sx, sb = BL + 1.74, AB + 28.0
    if sentido:
        pg.text('Sentido da repetição', sx, sb, 36, color=AZUL)
        pg.vector(modelo['seta'], sx + 121.37, sb - 7.74, AZUL)

    # -- cortes na largura (tela com mais de uma folha na largura) + cotas à direita da arte
    if cortes_h:
        ys = sorted(cortes_h)
        for yc in ys:
            pg.line(AL, AT + yc, AR, AT + yc, lw=2.822, color=VERMELHO, dash=(5.64, 14.11))
        if cotas_dir is None:
            pos = [0.0] + [y for y in ys if y > 20.0]          # o refile de cima não ganha cota própria
            if pos[-1] < art_h - 20.0:
                pos.append(art_h)
            cotas_dir = list(zip(pos[:-1], pos[1:]))
    for a, b in (cotas_dir or ()):
        pg.cota((AR, AT + a), (AR, AT + b), -27.89, 36, eixo='v')

    # -- cotas internas
    for d in cotas:
        p1 = (AL + d['p1'][0], AT + d['p1'][1]); p2 = (AL + d['p2'][0], AT + d['p2'][1])
        pg.cota(p1, p2, d.get('off', 10), d.get('size', 18), d.get('texto'), eixo=d.get('eixo'))

    # -- quadro inferior
    pg.rect(BL, TT, 700, 70); pg.rect(BL, TT, 200, 70); pg.rect(BL + 200, TT, 200, 70)
    pg.text('Substrato:', BL + 2.11, TT + 7.53, 12)
    pg.text('Cores (arte):', BL + 202.11, TT + 7.53, 12)
    pg.text('Fundo (chapado):', BL + 202.11, TT + 47.53, 12)
    pg.text('Observações:', BL + 402.21, TT + 7.53, 12, font='Arial-Bold')

    def item(x, base, label, fill=None):
        pg.rect(x - 7.68, base - 4.62, 5.82, 5.56, fill=fill)
        pg.text(label, x, base, 12)

    for i, s in enumerate(SUBSTRATOS_A):
        item(BL + 17.99, TT + 17.02 + 9 * i, s, PRETO if s == substrato else None)
    for i, s in enumerate(SUBSTRATOS_B):
        item(BL + 117.99, TT + (17.02, 26.02, 34.59)[i], s, PRETO if s == substrato else None)

    slots = [(BL + 217.99, TT + 17.02), (BL + 217.99, TT + 26.02), (BL + 217.99, TT + 35.02), (BL + 317.99, TT + 17.02)]
    cores = list(cores)
    for i, (x, b) in enumerate(slots):
        if i < len(cores):
            nm = cores[i]
            if nm.upper() in ('PRETO', 'PANTONE PRETO'):
                item(x, b, 'Pantone PRETO', PRETO)
            else:
                label = 'Pantone ' + nm.replace('PANTONE ', '')
                item(x, b, label, spot(nm, lab_extra.get(nm)))
        else:
            item(x, b, 'Pantone XXX')
    item(BL + 317.99, TT + 26.02, 'Liso (sem impressão)', PRETO if not cores else None)
    if fundo == 'Natural do substrato':
        item(BL + 217.99, TT + 57.02, 'Natural do substrato', PRETO)
        item(BL + 217.99, TT + 66.02, 'Pantone XXX')
    else:
        item(BL + 217.99, TT + 57.02, 'Natural do substrato')
        item(BL + 217.99, TT + 66.02, 'Pantone ' + fundo.replace('PANTONE ', ''), spot(fundo, lab_extra.get(fundo)))
    for i, s in enumerate(obs):
        pg.text(s, BL + 402.21, TT + 18.81 + 6.30 * i, 16, font='Arial-Bold')
    c.showPage(); c.save()

    # -- montagem final num PDF limpo (estrutura simples, como o Corel exporta)
    rl = pikepdf.open(tmp)
    out = pikepdf.new()
    ficha_pg = rl.pages[0]
    # página 1: arte (por baixo) + ficha
    res1 = pikepdf.Dictionary()
    arte_ops = _copiar_conteudo(src, sp, out, 'A', res1)
    ficha_ops = _copiar_conteudo(rl, ficha_pg, out, 'F', res1)
    x0, ybase = AL * 72 / 25.4 - mb[0], (H - AB) * 72 / 25.4 - mb[1]
    c1 = (f"q 1 0 0 1 {x0:.4f} {ybase:.4f} cm\n".encode() + arte_ops + b"\nQ\n" + ficha_ops)
    _nova_pagina(out, W * 72 / 25.4, H * 72 / 25.4, c1, res1)
    # página 2: só a arte
    res2 = pikepdf.Dictionary()
    arte2 = _copiar_conteudo(src, sp, out, 'A', res2)
    c2 = f"q 1 0 0 1 {-mb[0]:.4f} {-mb[1]:.4f} cm\n".encode() + arte2 + b"\nQ\n"
    _nova_pagina(out, art_w * 72 / 25.4, art_h * 72 / 25.4, c2, res2)
    fix_spots(out, lab_extra)
    out.docinfo['/Title'] = f"Arte: {nome.upper()} {formato}"
    out.docinfo['/Author'] = 'Sol Nascente Papéis'
    out.save(saida, min_version='1.7', compress_streams=True,
             stream_decode_level=pikepdf.StreamDecodeLevel.generalized,
             object_stream_mode=pikepdf.ObjectStreamMode.disable)
    rl.close()
    os.remove(tmp)
    return dict(W=W, H=H, art=(art_w, art_h), saida=saida, margem=info_margem)


def limpar_pdf(entrada, saida, lab_extra=None, titulo=None, margem=MARGEM_LARGURA):
    """Regrava um PDF (ex.: arte ou módulo gerado no reportlab) na estrutura que o
    CorelDRAW 2019 abre: PDF 1.7, sem XObject/camadas/transições, só Flate,
    cores especiais com função tipo 2. margem: corta a arte a 1 mm das bordas de cima e de baixo
    (o fundo não); margem=0 para regravar sem cortar."""
    src = pikepdf.open(entrada)
    out = pikepdf.new()
    for page in src.pages:
        mb = [float(v) for v in page.MediaBox]
        res = pikepdf.Dictionary()
        if margem:
            _aplicar_margem(src, page, margem)
        ops = _copiar_conteudo(src, page, out, 'A', res)
        c = f"q 1 0 0 1 {-mb[0]:.4f} {-mb[1]:.4f} cm\n".encode() + ops + b"\nQ\n"
        _nova_pagina(out, mb[2] - mb[0], mb[3] - mb[1], c, res)
    fix_spots(out, lab_extra)
    if titulo:
        out.docinfo['/Title'] = titulo
    out.save(saida, min_version='1.7', compress_streams=True,
             stream_decode_level=pikepdf.StreamDecodeLevel.generalized,
             object_stream_mode=pikepdf.ObjectStreamMode.disable)
    return saida


_DEVICE = {'/DeviceGray', '/DeviceRGB', '/DeviceCMYK', '/Pattern'}


def _copiar_conteudo(src_pdf, page, out, prefixo, res_dst):
    """Copia o conteúdo de uma página para `out`: renomeia os recursos (prefixo),
    troca as marcações de camada (BDC /OC) por BMC e não leva XObjects de camada."""
    page = pikepdf.Page(page) if not isinstance(page, pikepdf.Page) else page
    res = page.Resources
    nomes = {}
    sigla = {'/ColorSpace': 'CS', '/ExtGState': 'GS', '/Font': 'F', '/XObject': 'X', '/Pattern': 'P', '/Shading': 'SH'}
    for cat in ('/ColorSpace', '/ExtGState', '/Font', '/XObject', '/Pattern', '/Shading'):
        d = res.get(cat)
        if d is None or len(d) == 0:
            continue
        if cat not in res_dst:
            res_dst[cat] = pikepdf.Dictionary()
        for k, v in d.items():
            i = len(res_dst[cat]) + 1
            nk = f'/{prefixo}{sigla[cat]}{i}'
            while nk in res_dst[cat]:
                i += 1; nk = f'/{prefixo}{sigla[cat]}{i}'
            obj = v if v.is_indirect else src_pdf.make_indirect(v)
            res_dst[cat][nk] = out.copy_foreign(obj)
            nomes[(cat, str(k))] = nk
    novo = []
    for ins in pikepdf.parse_content_stream(page):
        if isinstance(ins, pikepdf.ContentStreamInlineImage):
            novo.append(ins); continue
        ops, op = list(ins.operands), str(ins.operator)

        def ren(i, cat):
            n = str(ops[i])
            if (cat, n) in nomes:
                ops[i] = pikepdf.Name(nomes[(cat, n)])
        if op in ('cs', 'CS') and str(ops[0]) not in _DEVICE:
            ren(0, '/ColorSpace')
        elif op in ('scn', 'SCN') and ops and isinstance(ops[-1], pikepdf.Name):
            ren(len(ops) - 1, '/Pattern')
        elif op == 'gs':
            ren(0, '/ExtGState')
        elif op == 'Do':
            ren(0, '/XObject')
        elif op == 'Tf':
            ren(0, '/Font')
        elif op == 'sh':
            ren(0, '/Shading')
        elif op == 'BDC':
            op, ops = 'BMC', ops[:1]
        elif op == 'DP':
            op, ops = 'MP', ops[:1]
        novo.append(pikepdf.ContentStreamInstruction(ops, pikepdf.Operator(op)))
    # tira blocos de texto vazios (o reportlab sempre abre um BT/Tf/ET sem texto) e fontes sem uso
    final, bloco = [], None
    for ins in novo:
        op = None if isinstance(ins, pikepdf.ContentStreamInlineImage) else str(ins.operator)
        if op == 'BT':
            bloco = [ins]; continue
        if bloco is not None:
            bloco.append(ins)
            if op == 'ET':
                if any(not isinstance(b, pikepdf.ContentStreamInlineImage) and str(b.operator) in ('Tj', 'TJ', "'", '"')
                       for b in bloco):
                    final.extend(bloco)
                bloco = None
            continue
        final.append(ins)
    usadas = {str(ins.operands[0]) for ins in final
              if not isinstance(ins, pikepdf.ContentStreamInlineImage) and str(ins.operator) == 'Tf'}
    if '/Font' in res_dst:
        for (cat, _), nk in nomes.items():
            if cat == '/Font' and nk not in usadas and nk in res_dst['/Font']:
                del res_dst['/Font'][nk]
        if len(res_dst['/Font']) == 0:
            del res_dst['/Font']
    return pikepdf.unparse_content_stream(final)


def _nova_pagina(out, w_pt, h_pt, conteudo, recursos):
    box = [0, 0, round(w_pt, 4), round(h_pt, 4)]
    pg = pikepdf.Dictionary(Type=pikepdf.Name.Page, MediaBox=box, CropBox=box, TrimBox=box,
                            Resources=recursos, Contents=out.make_stream(conteudo))
    out.pages.append(pikepdf.Page(pg))


def _ps_eval(code, x=1.0):
    """Avalia uma função PostScript calculadora simples (dup/exch/mul/add/sub/pop/números)."""
    st = [x]
    for tok in re.findall(r'[-+]?\d*\.?\d+|[a-z]+', code.decode('latin1') if isinstance(code, bytes) else code):
        if tok == 'dup': st.append(st[-1])
        elif tok == 'exch': st[-1], st[-2] = st[-2], st[-1]
        elif tok == 'pop': st.pop()
        elif tok == 'mul': b = st.pop(); st[-1] *= b
        elif tok == 'add': b = st.pop(); st[-1] += b
        elif tok == 'sub': b = st.pop(); st[-1] -= b
        else: st.append(float(tok))
    return st


def fix_spots(pdf, lab_extra=None):
    """Deixa todas as cores especiais como o Corel exporta: Separation com função tipo 2
    (alternativa Lab D50 quando o Lab é conhecido; senão CMYK)."""
    lab_extra = lab_extra or {}
    seen = set()          # objgen dos dicionários indiretos já tratados (id() do Python é reutilizado
                          # entre objetos temporários do pikepdf e pulava a página 2: cores diferentes)

    def visit(res, prof=0):
        if res is None or prof > 8: return
        if res.is_indirect:
            if res.objgen in seen: return
            seen.add(res.objgen)
        cs = res.get('/ColorSpace')
        if cs is not None:
            for k in list(cs.keys()):
                v = cs[k]
                if isinstance(v, pikepdf.Array) and str(v[0]) == '/Separation':
                    nm = str(v[1])[1:]
                    lab = lab_extra.get(nm) or PANTONE_LAB.get(nm)
                    if lab is not None:
                        fn = pikepdf.Dictionary(FunctionType=2, Domain=[0, 1], C0=[100.0, 0.0, 0.0],
                                                C1=[float(x) for x in lab], N=1)
                        alt = pikepdf.Array([pikepdf.Name.Lab, pikepdf.Dictionary(
                            WhitePoint=[0.9637, 1.0, 0.8241], Range=[-128, 127, -128, 127])])
                    else:   # sem Lab conhecido: alternativa CMYK, ainda com função tipo 2
                        cmyk = SPOT_CMYK.get(nm)
                        if cmyk is None and str(v[2]) == '/DeviceCMYK':
                            f = v[3]
                            try:
                                if int(f.get('/FunctionType')) == 2:
                                    cmyk = tuple(float(x) for x in f.C1)
                                elif int(f.get('/FunctionType')) == 4:
                                    cmyk = tuple(_ps_eval(f.read_bytes())[-4:])
                            except Exception:
                                cmyk = None
                        cmyk = cmyk or (0, 0, 0, 1)
                        fn = pikepdf.Dictionary(FunctionType=2, Domain=[0, 1], C0=[0.0, 0.0, 0.0, 0.0],
                                                C1=[float(x) for x in cmyk], N=1)
                        alt = pikepdf.Name.DeviceCMYK
                    cs[k] = pikepdf.Array([pikepdf.Name.Separation, pikepdf.Name('/' + nm), alt, fn])
        xo = res.get('/XObject')
        if xo is not None:
            for k, v in xo.items():
                visit(v.get('/Resources'), prof + 1)

    for p in pdf.pages:
        visit(p.Resources)
    erros = conferir_cores(pdf)
    if erros:
        raise ValueError('cores especiais diferentes entre as páginas: ' + '; '.join(erros))


def conferir_cores(pdf):
    """Cada cor especial tem que ter a MESMA definição (alternativa e função) em todas as páginas e em todos
    os recursos: a arte da página 2 tem que sair com as mesmas cores da arte dentro da ficha (página 1).
    Aceita um pikepdf.Pdf ou o caminho do PDF. Devolve a lista de divergências (vazia = ok)."""
    if isinstance(pdf, str):
        pdf = pikepdf.open(pdf)
    defs, erros = {}, []

    def assinatura(v):
        alt, fn = v[2], v[3]
        if not (isinstance(fn, pikepdf.Dictionary) and int(fn.get('/FunctionType', 0)) == 2):
            return None
        a = 'Lab' if isinstance(alt, pikepdf.Array) and str(alt[0]) == '/Lab' else str(alt)
        return (a, tuple(round(float(x), 3) for x in fn.C1))

    def visit(res, onde, prof=0):
        if res is None or prof > 8: return
        for k, v in (res.get('/ColorSpace') or {}).items():
            if isinstance(v, pikepdf.Array) and str(v[0]) == '/Separation':
                nm, sg = str(v[1])[1:], assinatura(v)
                if sg is None:
                    erros.append(f'{nm} sem função tipo 2 ({onde})')
                elif defs.setdefault(nm, (sg, onde))[0] != sg:
                    erros.append(f'{nm}: {defs[nm][1]} {defs[nm][0]} x {onde} {sg}')
        for k, v in (res.get('/XObject') or {}).items():
            visit(v.get('/Resources'), onde, prof + 1)

    for i, p in enumerate(pdf.pages):
        visit(p.Resources, f'página {i + 1}')
    return erros


# ---------------------------------------------------------------- margem da arte (1 mm em cima e embaixo)
# Regra do usuário (17/11/2026): no quadro (C x L), a arte fica a 1 mm das bordas de cima e de baixo. O desenho
# que passa da linha é cortado nela (corte de verdade nas curvas, como nos arquivos do Corel). Nas laterais não
# tem margem: a arte vai até a borda. O fundo não é cortado e preenche 100% do quadro.
# Fundo = caminho preenchido com um subcaminho que cobre o quadro inteiro (ex.: retângulo do tamanho da arte).

class _Degenerado(Exception):
    pass


def _bz_pt(s, t):
    u = 1.0 - t
    a, b, c, d = u * u * u, 3 * u * u * t, 3 * u * t * t, t * t * t
    return (a * s[0][0] + b * s[1][0] + c * s[2][0] + d * s[3][0], a * s[0][1] + b * s[1][1] + c * s[2][1] + d * s[3][1])


def _bz_trecho(s, t0, t1):
    """pedaço [t0, t1] da cúbica s (de Casteljau)"""
    def div(s, t):
        (x0, y0), (x1, y1), (x2, y2), (x3, y3) = s
        a = (x0 + (x1 - x0) * t, y0 + (y1 - y0) * t); b = (x1 + (x2 - x1) * t, y1 + (y2 - y1) * t)
        c = (x2 + (x3 - x2) * t, y2 + (y3 - y2) * t); d = (a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t)
        e = (b[0] + (c[0] - b[0]) * t, b[1] + (c[1] - b[1]) * t); f = (d[0] + (e[0] - d[0]) * t, d[1] + (e[1] - d[1]) * t)
        return ((x0, y0), a, d, f), (f, e, c, (x3, y3))
    if t0 > 0.0:
        s = div(s, t0)[1]; t1 = (t1 - t0) / (1.0 - t0)
    return div(s, t1)[0] if t1 < 1.0 else s


def _reta(p, q):
    return (p, (p[0] + (q[0] - p[0]) / 3, p[1] + (q[1] - p[1]) / 3), (p[0] + 2 * (q[0] - p[0]) / 3, p[1] + 2 * (q[1] - p[1]) / 3), q)


def _cruza(c, v, eps=1e-9):
    """t em (0, 1) onde a cúbica (valores de controle c) troca de lado do valor v; encostar não conta.
    Ponta ou ponto crítico em cima da linha -> _Degenerado (aí a linha é deslocada um nada e tenta de novo)."""
    if min(c) > v + eps or max(c) < v - eps:
        return []
    if abs(c[0] - v) < eps or abs(c[3] - v) < eps:
        raise _Degenerado('ponta na linha')
    a, b, k, d = -c[0] + 3 * c[1] - 3 * c[2] + c[3], 3 * c[0] - 6 * c[1] + 3 * c[2], 3 * (c[1] - c[0]), c[0] - v

    def f(t):
        return ((a * t + b) * t + k) * t + d
    ts = [0.0, 1.0]
    if abs(a) > 1e-14:
        disc = 4 * b * b - 12 * a * k
        if disc > 0:
            ts += [t for t in ((-2 * b - math.sqrt(disc)) / (6 * a), (-2 * b + math.sqrt(disc)) / (6 * a)) if 0.0 < t < 1.0]
    elif abs(b) > 1e-14 and 0.0 < -k / (2 * b) < 1.0:
        ts.append(-k / (2 * b))
    ts.sort()
    out = []
    for t0, t1 in zip(ts[:-1], ts[1:]):
        f0, f1 = f(t0), f(t1)
        if t1 < 1.0 and abs(f1) < eps:
            raise _Degenerado('tangente na linha')
        if f0 * f1 < 0:
            for _ in range(60):
                tm = (t0 + t1) / 2; fm = f(tm)
                if f0 * fm <= 0: t1 = tm
                else: t0, f0 = tm, fm
            out.append((t0 + t1) / 2)
    return out


def _faixa_sub(sub, ax, lo, hi):
    """Parte do subcaminho fechado `sub` (lista de cúbicas) com lo < coordenada[ax] < hi, em subcaminhos
    fechados com a MESMA orientação (o resultado vale para preenchimento par-ímpar e não-zero)."""
    cr = []                                        # (segmento, t, linha, ponto)
    for i, s in enumerate(sub):
        for li, v in ((0, lo), (1, hi)):
            for t in _cruza([p[ax] for p in s], v):
                p = list(_bz_pt(s, t)); p[ax] = v
                cr.append((i, t, li, tuple(p)))
    if not cr:                                     # inteiro dentro ou inteiro fora
        p = max((_bz_pt(s, 0.5) for s in sub), key=lambda p: min(abs(p[ax] - lo), abs(p[ax] - hi)))
        return [sub] if lo < p[ax] < hi else []
    cr.sort(key=lambda c: (c[0], c[1]))
    n = len(cr)
    kept = {}                                      # trechos da curva dentro da faixa: início -> (fim, cúbicas)
    for j in range(n):
        (i0, t0), (i1, t1) = cr[j][:2], cr[(j + 1) % n][:2]
        if j + 1 < n and i1 == i0:
            if t1 - t0 < 1e-12:
                raise _Degenerado('cruzamentos coincidentes')
            segs = [_bz_trecho(sub[i0], t0, t1)]
        else:
            segs, i = [_bz_trecho(sub[i0], t0, 1.0)], (i0 + 1) % len(sub)
            while i != i1:
                segs.append(sub[i]); i = (i + 1) % len(sub)
            segs.append(_bz_trecho(sub[i1], 0.0, t1))
        if lo < _bz_pt(segs[len(segs) // 2], 0.5)[ax] < hi:
            kept[j] = ((j + 1) % n, segs)
    par = {}                                       # pedaços da linha dentro do desenho (par-ímpar ao longo da linha)
    for li in (0, 1):
        nos = sorted((j for j in range(n) if cr[j][2] == li), key=lambda j: cr[j][3][1 - ax])
        if len(nos) % 2:
            raise _Degenerado('cruzamentos ímpares')
        for a, b in zip(nos[0::2], nos[1::2]):
            par[a], par[b] = b, a
    out, usados = [], set()
    for ini in kept:
        laco, no = [], ini
        while ini not in usados or no != ini:
            if no not in kept or no in usados:
                raise _Degenerado('laço quebrado')
            usados.add(no)
            fim, segs = kept[no]
            laco += segs + [_reta(cr[fim][3], cr[par[fim]][3])]
            no = par[fim]
        if laco:
            out.append(laco)
    return out


def _recorta(subs, rect):
    """Corte exato de um preenchimento (subcaminhos de cúbicas, coordenadas da página) no retângulo (x0, y0, x1, y1)."""
    erro = None
    for j in (0.0, 1.3e-6, -1.7e-6, 2.9e-6, -3.1e-6):
        try:
            res = []
            for sub in subs:
                for s in _faixa_sub(sub, 1, rect[1] + j, rect[3] - j):
                    res += _faixa_sub(s, 0, rect[0] - j, rect[2] + j)
            return res
        except _Degenerado as e:
            erro = e
    raise erro


def _inv(m):
    a, b, c, d, e, f = m
    det = a * d - b * c
    return (d / det, -b / det, -c / det, a / det, (c * f - d * e) / det, (b * e - a * f) / det)


def _num(v, casas=4):
    s = f'{v:.{casas}f}'.rstrip('0').rstrip('.')
    return Decimal(s if s not in ('-0', '') else '0')


def _caixa(subs):
    pts = [p for s in subs for g in s for p in g]
    return (min(p[0] for p in pts), min(p[1] for p in pts), max(p[0] for p in pts), max(p[1] for p in pts)) if pts else None


def _eh_fundo(subs, mb, tol=0.5):
    return any(b[0] <= mb[0] + tol and b[1] <= mb[1] + tol and b[2] >= mb[2] - tol and b[3] >= mb[3] - tol
               for b in (_caixa([s]) for s in subs) if b)


_PINTA = ('f', 'F', 'f*', 'S', 's', 'B', 'B*', 'b', 'b*', 'n')


def _caminhos(page):
    """Percorre o conteúdo. Gera ('ins', instrução, estado) para o que não é caminho e
    ('path', instruções, operador, subcaminhos em coordenadas da página, estado, é_clip) para cada caminho.
    estado: ctm, lw e clip (caixa do recorte em vigor, coordenadas da página)."""
    gs = dict(ctm=(1, 0, 0, 1, 0, 0), lw=1.0, clip=None)
    pilha, pend, subs, sub, cur, ini, clip = [], [], [], [], None, None, False

    def P(x, y):
        a, b, c, d, e, f = gs['ctm']
        return (a * x + c * y + e, b * x + d * y + f)
    for ins in pikepdf.parse_content_stream(page):
        if isinstance(ins, pikepdf.ContentStreamInlineImage):
            yield ('ins', ins, dict(gs)); continue
        o, op = [float(v) if isinstance(v, (int, float, Decimal)) else v for v in ins.operands], str(ins.operator)
        if op not in ('m', 'l', 'c', 'v', 'y', 're', 'h', 'W', 'W*') + _PINTA:
            if op == 'q': pilha.append(dict(gs))
            elif op == 'Q': gs = pilha.pop() if pilha else gs
            elif op == 'cm': gs['ctm'] = _mul(tuple(float(x) for x in o), gs['ctm'])
            elif op == 'w': gs['lw'] = float(o[0])
            yield ('ins', ins, dict(gs)); continue
        pend.append(ins)
        if op == 'm':
            if sub: subs.append(sub)
            sub, cur = [], P(o[0], o[1]); ini = cur
        elif op == 'l':
            p = P(o[0], o[1]); sub.append(_reta(cur, p)); cur = p
        elif op in ('c', 'v', 'y'):
            q = [P(o[i], o[i + 1]) for i in range(0, len(o), 2)]
            g = (cur, *q) if op == 'c' else ((cur, cur, *q) if op == 'v' else (cur, q[0], q[1], q[1]))
            sub.append(g); cur = g[3]
        elif op == 're':
            if sub: subs.append(sub)
            x, y, w, h = o
            q = [P(x, y), P(x + w, y), P(x + w, y + h), P(x, y + h)]
            subs.append([_reta(q[i], q[(i + 1) % 4]) for i in range(4)]); sub, cur, ini = [], q[0], q[0]
        elif op == 'h':
            if sub and cur != ini: sub.append(_reta(cur, ini))
            if sub: subs.append(sub)
            sub, cur = [], ini
        elif op in ('W', 'W*'):
            clip = True
        else:                                      # pintura: fecha e entrega o caminho
            if sub:
                if cur != ini: sub.append(_reta(cur, ini))
                subs.append(sub)
            yield ('path', pend, op, subs, dict(gs), clip)
            if clip and subs:
                b, c0 = _caixa(subs), gs['clip']
                gs['clip'] = b if c0 is None else (max(b[0], c0[0]), max(b[1], c0[1]), min(b[2], c0[2]), min(b[3], c0[3]))
            pend, subs, sub, cur, ini, clip = [], [], [], None, None, False


def _aplicar_margem(pdf, page, margem=1.0):
    """Corta a arte da página nas linhas a `margem` mm das bordas de cima e de baixo (e nas laterais), com corte
    de verdade nas curvas; o fundo fica inteiro. Troca o conteúdo da página e devolve a contagem."""
    mb = [float(v) for v in page.MediaBox]
    m = margem * 72 / 25.4
    R = (mb[0], mb[1] + m, mb[2], mb[3] - m)       # área da arte (pontos, y para cima)
    tol = 1e-3
    st = dict(cortados=0, removidos=0, recorte_pdf=0, fundo=0)
    Ins, Op = pikepdf.ContentStreamInstruction, pikepdf.Operator
    xobj = page.Resources.get('/XObject', {})
    novo = []

    def recorte_pdf(instrs, ctm):                  # traço, imagem ou caminho que não deu para cortar
        st['recorte_pdf'] += 1
        return ([Ins([], Op('q')), Ins([_num(v, 8) for v in _inv(ctm)], Op('cm')),
                 Ins([_num(v) for v in (R[0], R[1], R[2] - R[0], R[3] - R[1])], Op('re')), Ins([], Op('W')),
                 Ins([], Op('n')), Ins([_num(v, 8) for v in ctm], Op('cm'))] + list(instrs) + [Ins([], Op('Q'))])

    for item in _caminhos(page):
        if item[0] == 'ins':
            ins, g = item[1], item[2]
            op = None if isinstance(ins, pikepdf.ContentStreamInlineImage) else str(ins.operator)
            if op in (None, 'Do', 'sh'):           # imagem (do quadro inteiro = fundo), formulário ou sombreado
                img = op is None or (op == 'Do' and str(xobj.get(str(ins.operands[0]), {}).get('/Subtype')) == '/Image')
                a, b, c, d, e, f = g['ctm']
                bb = _caixa([[((e, f), (a + e, b + f), (c + e, d + f), (a + c + e, b + d + f))]])
                if img and _eh_fundo([[(bb[:2], bb[2:], bb[2:], bb[2:])]], mb):
                    st['fundo'] += 1; novo.append(ins)
                elif img and bb[1] >= R[1] - tol and bb[3] <= R[3] + tol:
                    novo.append(ins)
                else:
                    novo += recorte_pdf([ins], g['ctm'])
            else:
                novo.append(ins)
            continue
        _, instrs, op, subs, g, eh_clip = item
        bb = _caixa(subs)
        if op == 'n' or eh_clip or bb is None:
            novo += instrs; continue
        traco = op in ('S', 's', 'B', 'B*', 'b', 'b*')
        if traco:
            e = g['lw'] * math.sqrt(abs(g['ctm'][0] * g['ctm'][3] - g['ctm'][1] * g['ctm'][2])) + tol
            bb = (bb[0] - e, bb[1] - e, bb[2] + e, bb[3] + e)
        elif _eh_fundo(subs, mb):
            st['fundo'] += 1; novo += instrs; continue
        if bb[0] >= R[0] - tol and bb[1] >= R[1] - tol and bb[2] <= R[2] + tol and bb[3] <= R[3] + tol:
            novo += instrs; continue               # já está dentro
        if bb[2] <= R[0] + tol or bb[0] >= R[2] - tol or bb[3] <= R[1] + tol or bb[1] >= R[3] - tol:
            st['removidos'] += 1; continue         # inteiro na margem ou fora da folha
        try:
            if traco:
                raise _Degenerado('traço')
            res = _recorta(subs, R)
        except _Degenerado:
            novo += recorte_pdf(instrs, g['ctm']); continue
        if not res:
            st['removidos'] += 1; continue
        st['cortados'] += 1
        iv = _inv(g['ctm'])

        def U(p):
            return (iv[0] * p[0] + iv[2] * p[1] + iv[4], iv[1] * p[0] + iv[3] * p[1] + iv[5])
        for s in res:
            novo.append(Ins([_num(v) for v in U(s[0][0])], Op('m')))
            for q in s:
                p0, p1, p2, p3 = (U(v) for v in q)
                if max(abs(p1[k] - (2 * p0[k] + p3[k]) / 3) + abs(p2[k] - (p0[k] + 2 * p3[k]) / 3) for k in (0, 1)) < 1e-6:
                    novo.append(Ins([_num(v) for v in p3], Op('l')))
                else:
                    novo.append(Ins([_num(v) for v in p1 + p2 + p3], Op('c')))
            novo.append(Ins([], Op('h')))
        novo.append(Ins([], Op(op)))
    page.Contents = pdf.make_stream(pikepdf.unparse_content_stream(novo))
    return st


def conferir_curvas(pdf_path, pagina=-1, motivos=None, max_area=None):
    """Confere se a estampa da página (padrão: a última, a arte) tem uma curva por motivo, como o Corel precisa.
    Conta os caminhos pintados (sem o fundo) e, em cada um, os subcaminhos e a área ocupada.
    motivos: quantos motivos (logos/desenhos) foram desenhados; o número de caminhos tem que ser >= motivos.
    max_area: maior caixa aceitável de um caminho em mm² (padrão: 1/4 da página); um caminho maior que isso
    quase sempre é a estampa inteira numa curva só. Devolve dict(caminhos, maior_mm2, subcaminhos_max, ok)."""
    pdf = pikepdf.open(pdf_path)
    page = pdf.pages[pagina]
    mb = [float(v) for v in page.MediaBox]
    K = 25.4 / 72
    area_pg = (mb[2] - mb[0]) * (mb[3] - mb[1]) * K * K
    max_area = max_area or area_pg / 4
    n, maior, subs_max = 0, 0.0, 0
    for item in _caminhos(page):
        if item[0] != 'path' or item[2] == 'n' or item[5] or not item[3] or _eh_fundo(item[3], mb):
            continue
        b = _caixa(item[3])
        n += 1
        maior = max(maior, (b[2] - b[0]) * (b[3] - b[1]) * K * K)
        subs_max = max(subs_max, len(item[3]))
    ok = maior <= max_area and (motivos is None or n >= motivos)
    return dict(caminhos=n, maior_mm2=round(maior, 1), subcaminhos_max=subs_max, ok=ok)


def conferir_margem(pdf_path, pagina=-1, margem=MARGEM_LARGURA):
    """Distância (mm) da tinta da arte (sem o fundo) até as bordas do quadro numa página do PDF
    (padrão: a última, que é a arte). Devolve dict(cima, baixo, esquerda, direita, ok)."""
    pdf = pikepdf.open(pdf_path)
    page = pdf.pages[pagina]
    mb = [float(v) for v in page.MediaBox]
    lo, hi = [math.inf, math.inf], [-math.inf, -math.inf]
    for item in _caminhos(page):
        if item[0] != 'path' or item[2] == 'n' or item[5] or not item[3] or _eh_fundo(item[3], mb):
            continue
        g = item[4]
        traco = item[2] in ('S', 's', 'B', 'B*', 'b', 'b*')
        e = g['lw'] * math.sqrt(abs(g['ctm'][0] * g['ctm'][3] - g['ctm'][1] * g['ctm'][2])) / 2 if traco else 0.0
        c = g['clip'] or (-math.inf, -math.inf, math.inf, math.inf)
        for s in item[3]:
            for q in s:
                for i in range(33):
                    p = _bz_pt(q, i / 32)
                    for k in (0, 1):
                        lo[k] = min(lo[k], max(p[k] - e, c[k])); hi[k] = max(hi[k], min(p[k] + e, c[k + 2]))
    K = 25.4 / 72
    r = dict(cima=round((mb[3] - hi[1]) * K, 3) + 0.0, baixo=round((lo[1] - mb[1]) * K, 3) + 0.0,
             esquerda=round((lo[0] - mb[0]) * K, 3) + 0.0, direita=round((mb[2] - hi[0]) * K, 3) + 0.0)
    r['ok'] = r['cima'] >= margem - 0.05 and r['baixo'] >= margem - 0.05     # o Corel desloca a página uns 0,03 mm
    return r


# ---------------------------------------------------------------- PDF -> SVG (para o Corel)
def pdf_para_svg(pdf_path, pagina, svg_path):
    """Converte uma página do PDF gerado (só caminhos) em SVG em mm, com um grupo por cor.
    Grupos de cores especiais recebem o nome da Pantone (ex.: PANTONE_330_C)."""
    K = 25.4 / 72
    pdf = pikepdf.open(pdf_path)
    page = pdf.pages[pagina]
    mbx = [float(v) for v in page.MediaBox]
    Wm, Hm = (mbx[2] - mbx[0]) * K, (mbx[3] - mbx[1]) * K
    cs_def = {}
    for k, v in page.Resources.get('/ColorSpace', {}).items():
        if isinstance(v, pikepdf.Array) and str(v[0]) == '/Separation':
            nm = str(v[1])[1:]
            lab = None
            if isinstance(v[2], pikepdf.Array) and str(v[2][0]) == '/Lab':
                lab = [float(x) for x in v[3].C1]
            cs_def[str(k)] = ('spot', nm, lab)
        else:
            cs_def[str(k)] = ('rgb', None, None)

    def hexrgb(r, g, b):
        return '#%02X%02X%02X' % tuple(int(round(max(0, min(1, t)) * 255)) for t in (r, g, b))

    def cor(kind, val):
        if kind[0] == 'spot':
            nm, lab = kind[1], kind[2]
            t = val[0] if val else 1.0
            r, g, b = lab_to_srgb(*lab) if lab else (0, 0, 0)
            r, g, b = (1 - t + t * r, 1 - t + t * g, 1 - t + t * b)
            return hexrgb(r, g, b), nm.replace(' ', '_')
        if kind[0] == 'gray':
            return hexrgb(val[0], val[0], val[0]), 'FICHA'
        return hexrgb(*val[:3]), 'FICHA'

    gs = dict(ctm=(1, 0, 0, 1, 0, 0), fk=('gray',), fv=(0,), sk=('gray',), sv=(0,), lw=1.0, dash=None, clip=None)
    stack, d, grupos, ordem, clips = [], [], {}, [], []

    def P(x, y):
        a, b, c, dd, e, f = gs['ctm']
        X, Y = a * x + c * y + e, b * x + dd * y + f
        return ((X - mbx[0]) * K, Hm - (Y - mbx[1]) * K)

    def F(*ps):
        return ' '.join(f"{p[0]:.3f} {p[1]:.3f}" for p in ps)

    def emit(svg, grupo):
        if grupo not in grupos:
            grupos[grupo] = []; ordem.append(grupo)
        grupos[grupo].append(svg)

    pend_clip, cur, ini = None, (0.0, 0.0), (0.0, 0.0)
    for ins in pikepdf.parse_content_stream(page):
        if isinstance(ins, pikepdf.ContentStreamInlineImage):
            continue
        o, op = list(ins.operands), str(ins.operator)
        if op == 'q': stack.append(dict(gs))
        elif op == 'Q': gs = stack.pop()
        elif op == 'cm': gs['ctm'] = _mul(tuple(float(x) for x in o), gs['ctm'])
        elif op == 'w': gs['lw'] = float(o[0])
        elif op == 'd': gs['dash'] = [float(x) for x in o[0]] or None
        elif op == 'cs': gs['fk'] = cs_def.get(str(o[0]), ('rgb', None, None))
        elif op == 'CS': gs['sk'] = cs_def.get(str(o[0]), ('rgb', None, None))
        elif op in ('scn', 'sc'): gs['fv'] = tuple(float(x) for x in o if not isinstance(x, pikepdf.Name))
        elif op in ('SCN', 'SC'): gs['sv'] = tuple(float(x) for x in o if not isinstance(x, pikepdf.Name))
        elif op == 'rg': gs['fk'], gs['fv'] = ('rgb', None, None), tuple(float(x) for x in o)
        elif op == 'RG': gs['sk'], gs['sv'] = ('rgb', None, None), tuple(float(x) for x in o)
        elif op == 'g': gs['fk'], gs['fv'] = ('gray',), (float(o[0]),)
        elif op == 'G': gs['sk'], gs['sv'] = ('gray',), (float(o[0]),)
        elif op in ('m', 'l'):
            cur = P(float(o[0]), float(o[1]))
            if op == 'm': ini = cur
            d.append(('M ' if op == 'm' else 'L ') + F(cur))
        elif op == 'c':
            p1, p2, cur = (P(float(o[i]), float(o[i + 1])) for i in (0, 2, 4))
            d.append('C ' + F(p1, p2, cur))
        elif op == 'v':
            p2, p3 = (P(float(o[i]), float(o[i + 1])) for i in (0, 2))
            d.append('C ' + F(cur, p2, p3)); cur = p3
        elif op == 'y':
            p1, p3 = (P(float(o[i]), float(o[i + 1])) for i in (0, 2))
            d.append('C ' + F(p1, p3, p3)); cur = p3
        elif op == 'h':
            d.append('Z'); cur = ini
        elif op == 're':
            x, y, w, h = (float(t) for t in o)
            ini = cur = P(x, y)
            d.append('M ' + F(cur) + ' L ' + F(P(x + w, y)) + ' L ' + F(P(x + w, y + h)) + ' L ' + F(P(x, y + h)) + ' Z')
        elif op in ('W', 'W*'):
            pend_clip = ('evenodd' if op == 'W*' else 'nonzero')
        elif op in ('f', 'F', 'f*', 'S', 's', 'B', 'B*', 'b', 'b*', 'n'):
            path = ' '.join(d)
            if pend_clip and path:
                cid = f'c{len(clips) + 1}'
                clips.append(f'<clipPath id="{cid}" clipPathUnits="userSpaceOnUse"><path clip-rule="{pend_clip}" d="{path}"/></clipPath>')
                gs['clip'] = cid
                pend_clip = None
            if op != 'n' and path:
                a, b, c, dd, e, f = gs['ctm']
                esc = math.sqrt(abs(a * dd - b * c)) * K
                fill = op in ('f', 'F', 'f*', 'B', 'B*', 'b', 'b*')
                stroke = op in ('S', 's', 'B', 'B*', 'b', 'b*')
                if op in ('s', 'b', 'b*'): path += ' Z'
                attrs = []
                grupo = None
                if fill:
                    hx, grupo = cor(gs['fk'], gs['fv'])
                    attrs.append(f'fill="{hx}" fill-rule="{"evenodd" if op in ("f*", "B*", "b*") else "nonzero"}"')
                else:
                    attrs.append('fill="none"')
                if stroke:
                    hx, g2 = cor(gs['sk'], gs['sv'])
                    grupo = grupo or g2
                    attrs.append(f'stroke="{hx}" stroke-width="{gs["lw"] * esc:.3f}"')
                    if gs['dash']:
                        attrs.append('stroke-dasharray="' + ' '.join(f'{x * esc:.3f}' for x in gs['dash']) + '"')
                if gs['clip']:
                    attrs.append(f'clip-path="url(#{gs["clip"]})"')
                emit(f'<path {" ".join(attrs)} d="{path}"/>', grupo)
            d = []
    out = ['<?xml version="1.0" encoding="UTF-8"?>',
           f'<svg xmlns="http://www.w3.org/2000/svg" version="1.1" width="{Wm:.3f}mm" height="{Hm:.3f}mm" viewBox="0 0 {Wm:.3f} {Hm:.3f}">']
    if clips:
        out.append('<defs>' + ''.join(clips) + '</defs>')
    for g in ordem:
        out.append(f'<g id="{g}">'); out.extend(grupos[g]); out.append('</g>')
    out.append('</svg>')
    open(svg_path, 'w', encoding='utf-8').write('\n'.join(out) + '\n')
    return svg_path
```