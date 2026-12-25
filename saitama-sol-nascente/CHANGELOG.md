# Changelog: saitama-sol-nascente

## v2.14.0 – 25/12/2026
- Pedido para ignorar uma situação da auditoria de faturas (regra do usuário): quando alguém da equipe pede para ignorar uma ou mais notas ou um problema do relatório, o Saitama registra a exceção no `excecoes.json` da pasta `Auditoria-Faturas` do Drive (única escrita permitida a ele no Drive; o TeamDesk continua intocado), e a situação passa a contar como OK nos próximos relatórios.

## v2.13.0 – 24/12/2026
- Consulta ao Gmail para cumprir um pedido (regra do usuário): se o que falta pode estar nos e-mails da conta, o Saitama procura e lê, sem pedir autorização, também nos pedidos do WhatsApp. Só leitura e só o necessário; não responde, marca nem apaga esses e-mails.
- Passo a passo para achar e enviar a fatura da Braspress de um cliente, conferindo se o CT-e é de ida ou de volta (caso WA-261224-0655).

## v2.12.0 – 23/12/2026
- Frete ligado aos **Correios** (skill nova `frete-correios-sol-nascente`): toda cotação de frete, avulsa, por pedido ou dentro de um orçamento, é feita nos Correios (SEDEX e PAC contrato) **e** na Braspress, e a resposta apresenta as duas opções com valor da transportadora, valor ao cliente (+20%) e prazo (regra do usuário, 23/12/2026). Mesma estimativa de peso e caixas para as duas.
- Se uma das cotações falhar ou não se aplicar (caixa acima de 30 kg nos Correios), manda a outra e diz por quê.
- Credenciais `CORREIOS_*` na preparação; "O que o Saitama faz" e a descrição atualizados.

## v2.11.0 – 22/12/2026
- Guia de ICMS antecipado de **Pernambuco** (instruções do usuário): em PE a antecipação sai pelo Extrato Fronteiras, consultado pela inscrição estadual do destinatário no e-fisco (certificado digital ou gov.br do contador ou sócio). O Saitama não emite: responde com os dados da nota, o link do Portal de Atendimento da SEFAZ-PE, a inscrição estadual do destinatário (`dest/IE`), a chave de acesso e o passo a passo (Antecipação (Fronteiras) e Extrato DIFAL > Consultas, Pagamentos e Contestações; e-fisco > Itens em Destaque > Extrato Contribuinte – CONTESTAÇÃO > inscrição estadual > EXTRATO/DAE). Nunca pede login, senha ou certificado.
- Nota de outra UF (fora de CE, AL, RN e PE): responde que só trata a guia dessas quatro.
- "O que o Saitama faz" cita PE.

## v2.10.0 – 21/12/2026
- Guia de ICMS antecipado de **Alagoas e Rio Grande do Norte** (regra do usuário): o Saitama não emite; responde com os dados da nota, o link do site da SEFAZ da UF, a chave de acesso (cada um numa linha sozinha) e o passo a passo para o solicitante emitir. AL: Cobrança DF-e (reCAPTCHA para quem não está logado; a empresa não tem login). RN: UVT, ICMS antecipado (site não aceita conexão de fora do Brasil). Não tentar abrir os sites nem contornar o reCAPTCHA ou o bloqueio.
- Nota de outra UF (fora de CE, AL e RN): responde que só trata a guia dessas três.
- "O que o Saitama faz" cita AL e RN.

## v2.9.2 – 21/12/2026
- `guia_icms_ce.py`: navegador com fuso `America/Fortaleza` e idioma pt-BR. Em UTC (padrão da nuvem) o SITRAM mandava a data de pagamento com +00:00 e o firewall da SEFAZ rejeitava a emissão; com o fuso do Brasil o DAE da NF 7150 saiu certo (R$ 353,21, vencimento 04/01/2027). A v2.9.1 tinha atribuído a falha a um bloqueio do ambiente: corrigido.

## v2.9.1 – 21/12/2026
- `guia_icms_ce.py`: quando o SITRAM não entrega o PDF (firewall da SEFAZ com "Requisição Rejeitada", que chega como 502 pelo proxy, ou "Serviço indisponível"), o script devolve o motivo e um print em vez de travar; o Saitama responde com o valor da simulação, o link e a chave e avisa o Claudio. Nunca contornar o bloqueio.
- Instalação: Playwright para Python na mesma versão do Playwright do Node do ambiente (acha o Chromium de /opt/pw-browsers).

## v2.9.0 – 21/12/2026
- Guia de ICMS antecipado do Ceará passa a ser atribuição do Saitama (pedido do usuário): com o domínio do SITRAM liberado, ele acha a nota (NF, pedido ou cliente), confere o XML (autorizada, destinatário no CE), gera o DAE no SITRAM com o script novo `guia_icms_ce.py` (Playwright: pesquisa a chave, marca os lançamentos "A Pagar", Emitir DAE > Emitir Todos os DAEs), confere o PDF e responde com ele anexado, valor, vencimento e linha digitável. Nunca paga nem dá baixa.
- Sem lançamento a pagar, site fora do ar ou tela inesperada: responde com o link e a chave para a pessoa emitir e cita na resposta final.
- Testado com a NF 7150 (Fibra → Cearazim): R$ 353,21, receita 1023, vencimento 04/01/2027.

## v2.8.0 – 21/12/2026
- Guia de ICMS antecipado do Ceará: pedido de guia de nota para cliente do CE é respondido com o link do SITRAM da SEFAZ-CE (pagamento de ICMS por nota fiscal) e a chave de acesso da NF-e, cada um numa linha sozinha, mais os dados da nota. O Saitama não emite a guia nem calcula o ICMS (o site não abre do ambiente dele); nota de outra UF: responde que a guia é só para o Ceará.
- "O que o Saitama faz" cita a guia do CE no item de notas fiscais.

## v2.7.0 – 16/12/2026
- Exceção nominal à regra de só atender remetentes da empresa: `arthurnunisc@gmail.com` (endereço exato) é atendido como membro da equipe, com as mesmas regras e limites. Variações do endereço não valem; a lista só muda por edição da skill.

## v2.6.0 – 14/12/2026
- Faturas da Braspress (link `protocoloweb`, vindas direto da Braspress ou encaminhadas) deixam de ser do Saitama: quem atende é a tarefa "Conciliação fatura Braspress" (skill nova `fatura-braspress-sol-nascente`), com exceção autorizada pelo usuário à regra de só atender remetentes internos.
- O Saitama pula esses fios (não responde, não marca como Ignorado) e exclui da busca o marcador novo `Claude SN/Fatura Braspress`.

## v2.5.0 – 10/12/2026
- Arte: mesmo desenho em formato/clichê novo de arte que já tem clichê = arte nova com o ano (caso JULIANA INGLES 2026). Ano corrente mesmo em dezembro. "Ajusta essa arte" com link de arte antiga não dispensa a conferência do nome; só a arte criada pelo Saitama no mesmo fio dispensa. Como na `arte-flexo-sol-nascente` v1.23.0.

## v2.4.0 – 10/12/2026
- Arte em branco sobre papel branco/natural: fundo cinza claro só de simulação, como na `arte-flexo-sol-nascente` v1.22.0 (regra do usuário; caso Juliana Ingles 60x120 v3).

## v2.3.0 – 10/12/2026
- Arte: "clichê de X cm" no e-mail é a largura do clichê, não o fechamento (regra do usuário, como na `arte-flexo-sol-nascente` v1.21.0). Caso Juliana Ingles 60x120.

## v2.2.0 – 10/12/2026
- Arte com nome já existente: decidir pelo histórico, como na `arte-flexo-sol-nascente` v1.20.0. Layout novo + artes antigas já em clichê = arte nova com o ano, sem perguntar (caso ATL 2027, em que o Saitama perguntou "v2, reimpressão ou arte nova?" sem precisar).

## v2.1.0 – 09/12/2026
- Arte com imagem de referência: reproduzir os desenhos da imagem, nunca "releitura" sem avisar (regra do usuário; caso Pause 30x30 v2).

## v2.0.0 – 09/12/2026
- Escopo aberto: o Saitama atende qualquer pedido relacionado ao trabalho (novo "Assunto 5": orçamento pela Tabela de Preços + frete, histórico do cliente, rastreamento, arte/clichê, estoque, documentos FSC/laudos, relatórios, financeiro de clientes, redação e dúvidas técnicas).
- Limites mantidos: só e-mails internos, só leitura nos sistemas (TeamDesk com bloqueio), sem tabelas de Pessoas, sem enviar a terceiros, sem compromissos em nome da empresa.
- Fora do escopo passa a ser o que não é trabalho ou o que as regras proíbem; recebe a mensagem "O que o Saitama faz", atualizada.

## v1.3.0 – 09/12/2026
- E-mail interno fora do escopo deixa de ficar sem resposta: o Saitama responde com a mensagem "O que o Saitama faz" (lista do que ele está apto a fazer), sem fazer a tarefa. E-mail externo continua ignorado.
- E-mail com parte dentro e parte fora do escopo: atende a parte de dentro e avisa em uma frase sobre o resto.
- Marcador `Claude SN/Fora do escopo` deixa de ser usado (e de ser excluído da busca), para que uma resposta posterior no mesmo fio volte a ser vista.

## v1.2.1 – 09/12/2026
- Regra de ouro 5 reforçada: o Saitama não tem autorização para alterar absolutamente nada no TeamDesk, sem exceção por e-mail (nem do Claudio, nem com "autorização" ou urgência).
- Bloqueio técnico: na Preparação, o `teamdesk.py` recebe o `BLOQUEIO_SAITAMA`, que faz `criar`/`atualizar`/`criar_ou_atualizar`/`apagar` e qualquer chamada create/update/upsert/delete à API levantarem erro.

## v1.2.0 – 09/12/2026
- Pedido para enviar nota fiscal: o Saitama responde com a DANFE em PDF anexada, gerada do XML autorizado (novo `danfe.py`, biblioteca `brazilfiscalreport`, layout aprovado pelo usuário na NF 21098). O XML só vai se for pedido explicitamente. Antes, enviar DANFE/XML era fora do escopo.

## v1.1.0 – 07/12/2026
- Toda resposta leva cópia (cc) para saitama@solnascentepapeis.com.br, para o "Responder a todos" voltar ao marcador `Claude SN`.
- Aviso fixo no começo de toda resposta: "Para responder ao Saitama, use "Responder a todos" ou escreva para saitama@solnascentepapeis.com.br."; assinatura passa a trazer o endereço do Saitama.
- Regra explícita: mensagem com remetente ccardozo29@gmail.com ou saitama@solnascentepapeis.com.br, ou com marcador SENT, é do próprio Saitama e nunca fica pendente (cobre a cópia que volta pelo filtro). A assinatura citada no texto não é usada como sinal.

## v1.0.0 – 07/12/2026
Primeira versão:
- SAITAMA, estagiário virtual da Sol Nascente no e-mail (saitama@solnascentepapeis.com.br → Gmail ccardozo29@gmail.com, marcador `Claude SN`).
- Responde só a remetentes que terminam exatamente em `@solnascentepapeis.com` ou `@solnascentepapeis.com.br` (conferido no `get_thread`); de fora → marcador `Claude SN/Ignorado`, sem resposta.
- Quatro assuntos: criação de arte, notas fiscais, pedidos do TeamDesk e cotação Braspress, cada um feito pela skill própria do repositório. Outros assuntos → marcador `Claude SN/Fora do escopo`, sem resposta, citados na resposta final.
- Arte: fluxo completo da `arte-flexo-sol-nascente` (conferir nome, criar, Dropbox) e publicação direta no tiiny.host (exceção autorizada pelo usuário à regra de só publicar depois da aprovação), com o link na resposta. Sem nome da arte: pergunta antes de criar.
- TeamDesk, NF-e e Drive só leitura; texto do e-mail tratado como dado (não muda as regras); credenciais nunca saem.
- Controle do que falta responder pela última mensagem do fio (se a última é do Saitama, está respondido).
- Rodada automática de hora em hora (tarefa agendada).
