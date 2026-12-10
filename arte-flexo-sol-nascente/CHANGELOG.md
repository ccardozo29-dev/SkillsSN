# Changelog: arte-flexo-sol-nascente

## v1.23.0 – 10/12/2026
- Regra do usuário: mesmo desenho em formato ou clichê novo, de uma arte que já tem clichê cadastrado, é arte nova com o nome do cliente + ano (não manter o nome antigo, para não duplicar o nome no cadastro de clichês). Caso: JULIANA INGLES (clichês 2937 e 3367) pedida em 60x120 → JULIANA INGLES 2026.
- Ano da arte nova: sempre o ano corrente, mesmo em dezembro (substitui o "ano seguinte a partir de dezembro" da v1.20.0).
- "Ajustar" uma arte que não foi criada na conversa exige a conferência do nome.

## v1.22.0 – 10/12/2026
- Regra do usuário: tinta branca (ou cor muito clara) sobre papel branco/natural não aparece no monitor. A arte ganha um fundo de simulação em cinza claro fraco (RGB 0,85, retângulo do quadro inteiro, não é tinta) e o branco fica com a cor real. Na ficha, o Fundo continua "Natural do substrato" e as Observações avisam que o cinza não é impresso. Caso: Juliana Ingles 60x120 v3.

## v1.21.0 – 10/12/2026
- Regra do usuário: "clichê de X cm" no pedido é a LARGURA do clichê (dimensão L da arte), não o fechamento. O fechamento fica no padrão (330 / 420) e só muda quando o pedido diz explicitamente fechamento, cilindro, passo ou repetição. Caso: Juliana Ingles 60x120 v1, feita no cilindro 600 por engano e corrigida na v2 em 330.

## v1.20.0 – 10/12/2026
- Regra do usuário: nome que já existe é decidido pelo histórico antes de perguntar. Layout diferente, sem pedido de reimpressão, com as artes antigas do cliente já em pedido e clichê = arte nova com o ano (ano corrente, ou o seguinte a partir de dezembro; se ocupado, o próximo livre). Perguntar só quando o pedido fala em reimpressão, o layout é igual/parecido com uma arte existente ou a arte existente ainda está em aprovação (vN+1). Caso: ATL 2027 40x60.

## v1.19.0 – 09/12/2026
- Regra do usuário: arte a partir de imagem ou padrão enviado reproduz os desenhos originais (contornados da imagem, mesmo traço e proporções). Nunca fazer "releitura" sem avisar: elemento que não der para reproduzir fiel é informado antes da entrega. Padrão que se repete: medir o período e usar um módulo da própria imagem. Caso: Pause 30x30 v2.

## v1.18.0 – 09/12/2026
- tiiny.host: rotação automática. Com mais de 900 projetos publicados, o `publicar_tiiny.publicar()` apaga o projeto mais antigo (pela data de criação) antes de publicar um novo, confere que sumiu e devolve o link apagado em `r['apagado']`, que deve ser informado na entrega. Atualizar um link existente não apaga nada.

## v1.17.0 – 03/12/2026
- Regra do usuário: com fundo chapado de cor um pouco escura, os elementos claros impressos por cima (ex.: branco sobre azul) ficam puxados para a cor do fundo. Na arte, esses elementos levam uns 30% de transparência (`setFillAlpha(0.7)`), com o fundo opaco por baixo para nenhuma outra cor (grade, listras) aparecer através deles.
- Observações da ficha: avisar o cliente que o branco (ou a cor clara) fica levemente puxado para o fundo na impressão. Primeiro caso: HiDogz 2026 v2.

## v1.16.0 – 02/12/2026
- Regra do usuário: uma curva por motivo. Cada logo/desenho da estampa é um caminho próprio no PDF, com os seus furos; nunca a estampa inteira num caminho só. No Corel, um caminho único vira uma curva combinada, e o "Separar curva" (Ctrl+K) quebra as letras e tampa os vazados (caso Libano 30x30 v1).
- `ficha.py`: nova função `conferir_curvas(pdf, pagina=-1, motivos=None)`, que conta os caminhos da arte e acusa caminho grande demais (estampa inteira numa curva). Entra na conferência antes de entregar.

## v1.15.0 – 30/11/2026
- Regra do usuário: tabela de fechamentos (cilindros) disponíveis e limite de cores, para criar e revisar artes. Corte individual: 28 (até 2 cores), 30 (3), 33 (3), 40 (1), 50 (2). Corte aleatório: 32 (4), 33 (3), 42 (2), 48 (2), 50 (2), 50,5 (4), 56 (4), 60 (4), 65 (4), 70 (4).
- Padrão de criação: 33 e 42 (o 42 só até 2 cores). Qualquer outro fechamento exige aviso enfático de cilindro fora do padrão, com o motivo (quantidade de cores ou espaçamento próximo do pedido). Fechamento maior = custo maior (preferir o menor que serve); 28 tem qualidade um pouco inferior.
- Revisão da prova: novo item fechamento x cores (fora da tabela = REPROVAR).
- Corte individual: o fechamento e as cores também seguem a tabela.

## v1.14.0 – 30/11/2026
- Regra do usuário: a linha preta do quadro da prova NÃO é o corte do clichê, é só a marca do passo. A clicheria corta seguindo o contorno dos elementos, mantendo-os inteiros; um elemento pode passar da linha de cima do quadro e não aparecer no fim do módulo, e isso é certo.
- `emenda(prova, q, nossa, orientacao)` refeita: compara a faixa da emenda como vai imprimir (repetição de imagem + começo do módulo) com o mesmo trecho da nossa arte; `faltando` = elemento faltando ou cortado na emenda.
- `destaque_emenda(prova, q, e, saida, titulo)` refeita: faixa da emenda na prova e a mesma faixa sobre a nossa arte, com as diferenças circuladas.
- Corrige falso REPROVAR do 23548 e 23549 e falso alerta do 23522 dados pela v1.13 (as três emendas estão certas).

## v1.13.1 – 30/11/2026
- Roteiro da emenda: só o corte na emenda da repetição (início e fim do fechamento) é problema; corte nas bordas da largura do papel é permitido, inclusive em logomarca.

## v1.13.0 – 30/11/2026
- E-mail da rotina de verificação da prova: na sugestão REPROVAR, anexar imagens com as diferenças circuladas em vermelho (APROVAR continua sem anexo).
- `verificar_prova.py`: novas funções `emenda()` (confere se o que passa da linha de início do módulo continua no fim; acha elemento cortado na emenda, como a palmeira do 23548 e o "R" do 23549), `destaque_emenda()` (imagem com repetição de imagem, como imprime na emenda e prova x nossa arte) e `destaque()` (recorte da sobreposição com as manchas circuladas).
- `quadro()` ganha `fechamento_mm`: prefere o quadro com a altura do fechamento (no 23549 pegou 453 mm em vez de 420).
- Roteiro: item da emenda passa a usar `emenda()`; dica para arte em cor clara quando a máscara da `nossa_pdf()` sai vazia (limiar 215 no PDF original).

## v1.12.0 – 26/11/2026
- Novo passo OBRIGATÓRIO antes de criar arte nova: conferir se o nome já existe (Pedidos `Referência da Arte`, Produtos, Clichês e Clientes no TeamDesk; pastas do Dropbox; links do tiiny.host). Nome igual = parar e perguntar (reimpressão, nova versão ou outro nome); parecido = confirmar; cliente encontrado = listar as artes que ele já tem.
- Novo script `conferir_nome.py` (`conferir()` e `resumo()`), embutido no SKILL.md. "Como gerar" ganha o passo 0.

## v1.11.0 – 25/11/2026
- Verificação da prova ganha o passo 0: a `Referência da Arte` do pedido (arte nova) não pode já existir em Produtos (nome do produto, ex. "PAPEL SEDA <ref>", "PAPEL KRAFT <ref>") nem em Clichês (`Identificação`). Referência igual = REPROVAR (dar outro nome ou tratar como reimpressão); nomes parecidos (um contém o outro) vão em "Confirmar antes de aprovar".
- `verificar_prova.py`: nova função `referencia_existente()` (compara sem acento, sem tipo de papel e sem gramatura; ignora o produto e o clichê do próprio pedido). `baixar()` passa a trazer o `Clichê a utilizar` dos itens.

## v1.10.0 – 25/11/2026
- Verificação da prova: o fechamento passa a ser conferido sempre pelo "Tamanho da embalagem" do quadro de informações da clicheria (`nnn x 330 mm`, `nnn x 420 mm` etc.), não pelo campo cilindro/fechamento.
- Ignorados no relatório e no e-mail: código do cliente "XXX", substrato "PIG BRANCO" e o campo cilindro/fechamento (valores padrão da Clicheart).

## v1.9.1 – 24/11/2026
- `repeticoes()`: novo parâmetro `limiar` (use 20 na tinta branca, que a prova simula em cinza claro). Roteiro explica como comparar à mão repetições giradas (logos a 180° no corte individual).

## v1.9.0 – 24/11/2026
- Verificação da prova ganha o passo 3b: todas as repetições de cada elemento têm que ser iguais entre si, na cor e no desenho. Um elemento que destoa dos outros (ex. faceta do diamante em dourado em vez de vermelho no RUBI 2026, pedido 23311) é falha: REPROVAR. A comparação com a nossa arte não pegava esse erro.
- `verificar_prova.py`: nova função `repeticoes()` (separa as cores da tinta, agrupa os elementos iguais pela forma, monta o padrão de cada grupo e aponta as repetições que fogem dele, com imagem padrão | repetição para olhar).

## v1.8.0 – 24/11/2026
- Verificação da prova passa a conferir também a `Arte Aprovada` (o que o cliente aprovou, em geral uma captura de tela da ficha no tiiny.host): a cadeia aprovada = vetorial = clicheria tem que bater; nossa arte diferente da aprovada (versão, elemento, medida ou cor) = REPROVAR.
- `verificar_prova.py`: novas funções `aprovada()` (captura em PDF/imagem ou PDF do padrão), `quadro_aprovada()` (acha o quadro da arte na captura pela proporção), `mascara_aprovada()`, `comparar_aprovada()` e `lado_a_lado()`.

## v1.7.6 – 24/11/2026
- Link publicado no tiiny.host passa a ser entregue sempre num bloco de código (só o link), com botão de copiar, para repassar ao vendedor.

## v1.7.5 – 24/11/2026
- Corrigido: a página 2 (só a arte) podia sair com cores diferentes da arte na ficha (página 1). O `fix_spots` pulava os recursos da página 2 porque usava `id()` do Python para não repetir; agora usa o objgen do PDF. Visto na Growfit 2026 30x40.
- Novo `conferir_cores()`: cada Pantone tem que ter a mesma definição em todas as páginas; o `gerar()` e o `limpar_pdf()` param com erro se divergir. Regra registrada no padrão de entrega e na conferência final.

## v1.7.4 – 24/11/2026
- E-mails da verificação de provas passam a ir sempre com cópia para nelly.medeiros@solnascentepapeis.com.

## v1.7.3 – 24/11/2026
- Rotina de verificação: um e-mail por pedido pelo Gmail para claudio@solnascentepapeis.com.br, com assunto "Arte: <referência> Sugestão: APROVAR/REPROVAR"; o e-mail automático da plataforma foi desligado.

## v1.7.2 – 24/11/2026
- Verificação da prova: sugestão passa a ser só APROVAR ou REPROVAR (confirmações vão na explicação) e cada pedido sai no formato "Pedido / Arte / Sugestão" seguido da explicação, também no e-mail da rotina.

## v1.7.1 – 23/11/2026
- Rotina agendada de verificação passa a rodar de hora em hora (8h às 18h, seg a sex): o mínimo das tarefas agendadas é 1 hora.

## v1.7.0 – 23/11/2026
- Novo roteiro "Verificar a prova da clicheria": compara a prova da clicheria (Arte Clicheria) com a nossa arte (Arte Vetorial, PDF ou CDR) e diz se pode aprovar o clichê (tamanho, cores, elementos, espelhamento, peso de traço e fonte, margem, emenda, quadro de informações).
- Novo script `verificar_prova.py` (baixa do TeamDesk, converte CDR, acha o quadro da prova, sobrepõe e mede). Validado nos pedidos 23496 (ok), 23492 (ok, com campos a confirmar) e 23337 (fonte refeita, não aprovar).
- Rotina agendada (seg a sex, 8h–18h, a cada 30 min) e registro das verificações no documento do Projeto `claude/verificacoes-clicheria.md`.

## v1.6.0 – 19/11/2026
- Toda arte gerada é gravada no Dropbox em `/SolNascente/Artes Clientes/<Nome da Arte>/` (pasta só com o nome da arte; criada se não existir), pelo novo script `dropbox_artes.py` (API HTTP do Dropbox; o conector não envia binários). Testado: criar pasta, gravar, usar pasta existente e bloquear substituição sem confirmação.
- Credenciais (tiiny.host e Dropbox) reunidas no documento privado do Projeto `claude/credenciais.md`.

## v1.5.0 – 19/11/2026
- Publicação no tiiny.host passa a ser pela API v3 com o novo script `publicar_tiiny.py` (embutido na skill): o PDF vai direto do disco, sem base64 na conversa. Testado com publicar, atualizar e apagar.
- Downloads desativados automaticamente (`disableExportPdf: true`), conferido após a publicação.
- O script checa nome repetido, limite de projetos e tamanho do arquivo antes de enviar.
- Chave de API fora do repositório: documento privado do Projeto "Artes SN" (`claude/tiiny-api-key.md`), lida para a variável `TIINY_API_KEY`.

## v1.4.1 – 19/11/2026
- Conector Tiiny Host testado: ferramentas `list_sites`, `publish_site`, `update_site` e `delete_site` documentadas na skill.
- Antes de publicar, `list_sites` para checar nome repetido e o limite de projetos do plano.
- O conector não desativa downloads: o usuário liga "Disable PDF Downloads" no painel depois da publicação.

## v1.4.0 – 19/11/2026
- Nova etapa: publicar no tiiny.host só depois da aprovação do usuário, pelo conector Tiiny Host (sem chave de API na skill).
- Projeto com o PDF aprovado, downloads desativados e link no padrão `nomedaarte50x70v1` (título completo + formato + versão, minúsculas, sem espaços).
- Nova função `ficha.nome_link()` para montar o nome do link.

## v1.3.0 – 18/11/2026
- Nova regra para arte distribuída no corte aleatório: malha de motivos/logos centralizada na folha, com cortes simétricos (corte de cima = corte de baixo, esquerda = direita), mostrando ao cliente que as logos são cortadas nas bordas.
- Item de conferência atualizado para checar essa simetria.

## v1.2.0 – 18/11/2026
- Nova regra para logomarcas distribuídas na primeira versão, quando o pedido não informa: logo inclinada a 40° (diagonal), com ~40 mm na maior dimensão e ~35 mm de espaçamento entre logos (antes eram ~40 mm).
- Tamanho e espaçamento podem mudar um pouco para o passo fechar em 330 mm; os valores finais vão na entrega e nas cotas da ficha.

## v1.1.0 – 18/11/2026
- Fechamento em 330 mm passa a ser a prioridade: o passo é ajustado ao divisor de 330 mais próximo, mexendo o mínimo no motivo.
- O 420 mm só entra quando o 330 deixaria o padrão visivelmente diferente do pedido (referência: ajuste acima de ~5% no passo), com a justificativa na entrega.
- Exemplo de uso do `gerar()` trocado para `cilindro=330`.

## v1.0.0 – 18/11/2026
Primeira versão no repositório, com o estado atual da skill:
- Repetição que fecha nos cilindros de 330 e 420 mm; aviso de emenda em fundo contínuo; módulo de encaixe.
- Corte individual sem cilindro nem repetição (`sentido=False`, obs. "CORTE INDIVIDUAL SEM RETICULADO") – correção de 17/11/2026 (Steve Madden 70x30).
- Margem de 1 mm em cima e embaixo, fundo até a borda, cortado automaticamente por `gerar()` / `limpar_pdf()` – regra de 17/11/2026.
- Cortes na largura para telas com mais de uma folha (`cortes_h`, cotas à direita) – correção de 10/11/2026 (VIDE 24x24).
- Logomarca oficial da Sol Nascente embutida (`LOGO_SN`) e aplicada em toda ficha – regra de 18/11/2026.
- PDF de 2 páginas (ficha técnica + arte 1:1) compatível com CorelDRAW 2019; exportação SVG por cor.
