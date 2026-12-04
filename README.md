# NOS Dourados

A agenda e as notícias das organizações e movimentos de Dourados/MS, o mapa dos seus lugares e os editais para cultura, esporte e lazer, em um só lugar. NOS = Núcleo de Organização Social (nome provisório).

O site tem cinco páginas, cada uma um arquivo HTML e uma aba da barra:

- **Início** (`index.html`): o bom-dia (ou boa-tarde, boa-noite) sob o céu desta hora, a próxima atividade pousada na faixa, pronta para mandar no WhatsApp, e uma porta para cada página.
- **Agenda** (`agenda.html`): as atividades das organizações, em lista de dias ou no mês. Até 26/10/2026 era o `index.html`; até 27/10/2026 se chamava Calendário e ficava em `calendario.html`, endereço que agora leva para a agenda, em `/agenda` (assim os links já compartilhados continuam funcionando).
- **Notícias** (`noticias.html`): o que as organizações estão vivendo (conquistas, perdas, alertas e informes; dos órgãos públicos, só o que é vital), escolhido pela equipe nos posts delas, com o link de cada post.
- **Editais** (`editais.html`): editais, prêmios e chamadas com dinheiro para cultura, esporte e lazer, do prazo mais curto ao mais longo, com o essencial de cada um (o prazo, o valor, quem pode) e os links oficiais, prontos para mandar no WhatsApp. Tem aba própria desde 22/11/2026, no lugar do Comércio (de 18 a 22/11 ficou dentro da aba Notícias).
- **Mapa** (`mapa.html`): o mapa da cidade com os lugares da cultura e dos movimentos, por camadas que se acendem e apagam (capoeira, batalhas de rima, feiras, espaços culturais, sindicatos, universidades e poder público), cada lugar com seus horários, contatos, o caminho até lá e a mensagem pronta para o WhatsApp. A camada da capoeira é o Mapa da Capoeira do COMAFRO Dourados.

No celular, a barra no pé da tela leva de uma página à outra; no computador, os links ficam no alto, sobre o céu. A marca NOS leva ao Início. São links comuns, então funcionam em qualquer hospedagem estática.

O Comércio (`comercio.html`, os negócios que se cadastraram pelo formulário da rede) saiu do site em 22/11/2026: a página e as respostas do formulário (`data/comercio.csv`) não estão mais na pasta, só no histórico do git. Quem abrir um link antigo do Comércio cai na página de erro do GitHub.

O visual é o "Céu · Terra": no alto, o céu de Dourados desta hora (amanhecer, dia, entardecer ou noite), em faixas de cor; uma faixa tecida faz o horizonte; embaixo, a terra (barro claro de dia, terra roxa à noite). O site tem tema claro e escuro: segue o do celular e tem um botão para trocar. A faixa é arte provisória, feita só da técnica do trançado: a definitiva vai ser criada, assinada e paga a artistas da Reserva Indígena de Dourados (veja `design/faixa-pesquisa.html`).

Cada atividade mostra quem organiza, onde e quando, e de onde veio a informação; a próxima tem o horário circulado à mão. Para cada atividade o site gera:

- **Mensagem de WhatsApp** pronta para colar (com negrito, emojis e só os campos preenchidos);
- **Panfleto em PNG** (1080 × 1350 px) em três estilos (Folha do dia, Agenda do mês e Cartaz), com o céu da hora da atividade. Atividade cancelada vira um aviso de cancelamento.

E cada pessoa pode **salvar na própria agenda** (o círculo de agenda em cada cartão, ou "Salvar na minha agenda" no painel): o Google Agenda já preenchido no Android e no computador, a tela de "adicionar ao Calendário" no iPhone, o Outlook ou um arquivo .ics. **"Salvar tudo na agenda"** assina a agenda inteira (o arquivo `agenda.ics`, publicado junto com o site): ela aparece como "NOS Dourados" na agenda da pessoa e se atualiza sozinha, sem repetir atividades. No iPhone e no Mac é um toque; no Google Agenda só dá pelo computador (regra do Google), então no Android o site manda o link para o WhatsApp da própria pessoa abrir no computador.

Sem build, sem dependências para instalar: HTML, CSS e JavaScript puro. Nasceu de uma cópia do [Calendário de Luta](https://github.com/luizcarlos1405/calendario).

## O que entra na agenda e nas notícias

O foco do NOS são os movimentos sociais e a luta popular de Dourados (decisão de 02/12/2026):

- **A agenda é só de Dourados.** Entra só o que acontece no município de Dourados. Uma atividade em outra cidade fica de fora, mesmo quando é de uma organização de Dourados (uma caravana, um congresso, uma turnê); uma atividade online de uma organização de Dourados entra.
- **Dos órgãos públicos, só o vital.** Da Prefeitura (com as suas secretarias, fundações e coordenadorias), da Câmara, dos governos do estado e federal, dos conselhos municipais (como o COMAFRO e o CMDCA) e das universidades públicas e dos seus setores (UFGD, UEMS, DAC, NEAB, HU-UFGD), a agenda e as notícias só levam:
  - um alerta que protege a vida ou a saúde da população (uma epidemia, como a de chikungunya em 2026);
  - um prazo de que depende um direito básico de quem mais precisa (a convocação do Minha Casa, Minha Vida);
  - um espaço aberto de participação popular na política pública: audiência pública, conferência, o lançamento de uma política que os movimentos disputam (o MS sem Racismo).

  O resto não ganha linha, nem oculta: festas, festivais, cerimônias, homenagens e sessões solenes, esporte e lazer, campanhas de saúde e mutirões de rotina, calendários de matrícula e de vestibular, bolsas e notícias institucionais. Os editais vão para a página Editais. O que um movimento diz ou faz diante de um órgão público é do movimento e entra (o Quintal de Palmares no lançamento do MS sem Racismo, o SIMTED na negociação com a SEMED).

## Editando a agenda

A agenda fica na pasta `data/agenda/` (`AGENDA_DIR`, no arquivo `js/config.js`), **um arquivo por mês**: o `2026-11.csv` tem as atividades que começam em novembro de 2026, pela coluna `Dia`. Assim o site baixa só os meses que mostra, e não a agenda inteira a cada visita.

- **Atividade nova:** vai no arquivo do mês do seu `Dia` (o primeiro dia). Uma atividade de vários dias fica no mês em que começa, mesmo que termine no outro. Se o mês ainda não tem arquivo, crie-o com a primeira linha (os nomes das colunas) copiada de outro mês: todos os arquivos têm as mesmas colunas, na mesma ordem.
- **Mudou de data para outro mês:** a linha muda de arquivo.
- **Ainda sem data:** fica em `sem-data.csv`, oculta (`Visível` desmarcado), até ganhar a data e ir para o mês dela.
- **`index.json`:** a lista dos meses que o site lê, refeita sozinha a cada commit (veja "A agenda assinada", abaixo). Não edite à mão.
- **Linha no arquivo errado:** o commit é recusado e diz para onde ela vai. `node tools/month-files.mjs --fix` muda as linhas de arquivo sozinho, do jeito que estão escritas; `node tools/month-files.mjs --check` só confere (os dois valem para a agenda e para as notícias).

Os arquivos seguem o formato brasileiro: colunas separadas por ponto e vírgula (`;`), datas no formato dia/mês/ano e acentos em UTF-8. Eles abrem direto no Excel, no LibreOffice e no Google Planilhas.

| coluna | obrigatória | exemplo |
|---|---|---|
| `Título` | sim | 6ª Assembleia Geral Extraordinária |
| `Dia` | sim | `09/10/2026` ou `2026-10-09` (primeiro dia; sempre com o ano) |
| `Dia final` | não | último dia de atividades de vários dias (encontros, inscrições): `11/10/2026` (sem o ano, vale o ano do `Dia`) |
| `Horário` | não | `9h`, `9h30`, `09:30` ou uma célula de hora da planilha (`14:00:00`) |
| `Término` | não | `12h` → aparece como "9h às 12h" (sem `Horário`, como "até 12h") |
| `Tipo` | não | Assembleia, Ato, Plenária, Reunião, Formação, Oficina, Feira, Festa, Cultura, Esporte, Audiência pública, Campanha, Prazo, Eleição, Caminhada… (texto livre) |
| `Organização` | não | quem organiza; mais de uma separadas por vírgula, a principal primeiro: `DCE UFGD, ADUF Dourados` |
| `Setor` | não | o setor de quem organiza (veja abaixo); a coluna também pode se chamar `Categoria` |
| `Local` | não | Praça Antônio João; `Online` para atividades virtuais |
| `Cidade` | não | vazia = Dourados, e fica vazia: a agenda só tem o que acontece em Dourados (veja "O que entra na agenda e nas notícias") |
| `Descrição` | não | uma ou duas frases simples: o que é e quem pode participar |
| `Contato` | não | Ana – (67) 90000-0000. Celulares viram link de WhatsApp no site |
| `Link` | não | inscrição, formulário, vaquinha, transmissão |
| `Fonte` | não | link do post de onde veio a informação (Instagram, site…) |
| `Visível` | não | caixa de seleção: desmarcada = rascunho, não aparece no site |
| `Cancelado` | não | caixa de seleção: marcada = aparece como cancelada |
| `Motivo Cancelamento` | não | Chuva, Remarcado, ou uma frase curta |
| `Notas internas` | não | anotações da equipe; o site ignora esta coluna |

**Setores.** O filtro do site usa a coluna `Setor`. Os setores sugeridos têm cor fixa: `Partidos`, `Academia e Movimento Estudantil`, `Rural, indígena, luta pela terra`, `Sindicatos`, `Terceiro Setor`, `Órgãos do Estado`, `Movimentos Sociais`, `Feiras` e `Outros` (os mesmos nove grupos do levantamento das organizações; `Feiras` desde 18/11/2026). Uma feira vai em `Feiras` quando quem a organiza é uma feira ou estaria em `Outros` (um espaço cultural, um ateliê, uma loja colaborativa); a de um grupo com setor próprio fica no setor dele (a Feira Afro Zumbi Vive, do Quintal de Palmares, em `Movimentos Sociais`; a da UEMS em `Academia e Movimento Estudantil`). O prazo de inscrição de uma feira vai no setor da feira. Maiúsculas, acentos e pontuação não contam. Dá para usar outro nome: ele pega emprestada a cor de um setor sugerido que não está na agenda.

**Organizações.** O filtro "Organização" lista todos os nomes da coluna `Organização`, agrupados pelo setor. Escreva sempre do mesmo jeito (`SINTEF`, não às vezes `Sintef`) para não aparecerem duas vezes. Use a coluna para quem organiza (movimentos, sindicatos, coletivos); parceiros institucionais (universidade, órgãos públicos) cabem melhor na `Descrição`. Para quem não conhece as siglas, o site mostra o nome por extenso das organizações listadas em `ORG_NAMES` (`js/config.js`): acrescente as novas lá, com o nome que a própria organização usa.

**Atividades de vários dias.** Preencha `Dia` e `Dia final`. A atividade aparece na folha do primeiro dia com "até sáb, 24/10" e, enquanto estiver em andamento, continua na folha de hoje. No mês ela vira uma barra.

**Coluna `Visível`:** serve para guardar atividades ainda incompletas (rascunhos, ou anunciadas sem data) sem mostrá-las no site. No Google Planilhas, selecione a coluna e use **Inserir → Caixa de seleção**. Atenção: ao inserir, todas as caixas começam desmarcadas, então marque as atividades que já devem aparecer. Célula vazia ou planilha sem essa coluna = atividade visível.

**Colunas `Cancelado` e `Motivo Cancelamento`:** marque `Cancelado` quando uma atividade não for mais acontecer. Ela continua no site com o carimbo "Cancelada" e o motivo, e deixa de ser a "próxima". A mensagem de WhatsApp e o panfleto viram um aviso de cancelamento, para avisar os grupos que já tinham sido convidados.

**Notas internas.** O site ignora a coluna, mas os arquivos são publicados junto com o site e qualquer pessoa consegue lê-los: não escreva nada que não possa ser público.

Ao salvar no Excel, use **"CSV UTF-8 (delimitado por vírgulas)"** ou **"CSV (separado por vírgulas)"**: o site entende os dois, com `;` ou `,` como separador, e não importa se os cabeçalhos estão com ou sem acento, em maiúsculas ou minúsculas.

Linhas visíveis sem título ou com data inválida (ou sem o ano) não entram no commit: ele é recusado e diz qual linha, de qual arquivo, corrigir. Se mesmo assim uma chegar ao site, ela é ignorada e aparece num aviso no topo da página, com o arquivo e o número da linha ("2026-11.csv, linha 5").

### De onde vieram as atividades

As linhas atuais (até 05/11/2026 num arquivo só, o `data/agenda.csv`) foram montadas a partir de um levantamento dos perfis públicos de Instagram das organizações (15/10/2026, mantido fora deste repositório), com foco em Dourados; cada linha guarda o link do post de origem na coluna `Fonte`. Algumas linhas estão ocultas (`Visível` desmarcado): atividades ainda sem data certa ou com algo a confirmar. A coluna `Notas internas` diz o que ainda precisa ser confirmado em cada linha. Em 02/12/2026 saíram da agenda as atividades de outras cidades e as dos órgãos públicos que não eram vitais, visíveis e ocultas (48 linhas), e das notícias as 15 dos órgãos públicos que não eram vitais: estão no histórico do git.

## Editando as notícias

As notícias ficam em `data/noticias/` (`NEWS_DIR`), do mesmo jeito que a agenda: **um arquivo por mês**, pela coluna `Data` (o `2026-10.csv` tem as notícias de outubro de 2026), rascunhos sem data no `sem-data.csv`, e o `index.json` refeito sozinho a cada commit. O commit confere se cada notícia está no mês da sua `Data`, como faz com a agenda, e `node tools/month-files.mjs --fix` muda as linhas de arquivo.

| coluna | obrigatória | o que é |
|---|---|---|
| `Título` | sim | a manchete, escrita pela equipe: quem e o quê, em palavras simples |
| `Data` | sim | o dia do fato (ou do post, quando o fato não tem dia): `28/10/2026` |
| `Tipo` | não | `Conquista`, `Perda`, `Alerta` ou `Informe` (os filtros da página; outro tipo também aparece) |
| `Organização` | não | quem viveu a notícia; mais de uma separadas por vírgula, a principal primeiro |
| `Setor` | não | o grupo da organização, os mesmos da agenda (a cor do ponto) |
| `Resumo` | não | uma ou duas frases: o cartão, o começo da notícia aberta e a mensagem do WhatsApp |
| `Texto` | não | a notícia, em parágrafos separados por uma linha em branco; o que é denúncia ou opinião vai atribuído ("segundo o SIMTED…") |
| `Fonte` | não | o link do post de onde veio |
| `Atividade` | não | o código de uma atividade da agenda ligada à notícia (o fim do link dela, `ev-2026-11-07-…`): aparece como "Na agenda" |
| `Destaque` | não | marcada, a notícia abre a página, maior, e aparece na porta do Início. Sem nenhuma marcada, a mais nova faz esse papel: desde 23/11/2026 não marcamos nenhuma, e a notícia de cima muda a cada rodada |
| `Visível` | não | desmarcada = rascunho, não aparece |
| `Notas internas` | não | anotações da equipe (de qual relatório veio, o que falta confirmar); o arquivo é público |

Toda notícia vem de um post da organização (ou de um órgão público, só quando é vital: veja "O que entra na agenda e nas notícias"), com o link junto; nada suposto nem inventado. As primeiras 15 vieram dos relatórios do levantamento, com as citações conferidas.

## Editando os editais

A página Editais lê `data/editais.csv` (`CALLS_CSV_URL`, no `js/config.js`): um arquivo só, uma linha por edital, porque eles são poucos. A página separa cada edital pelas datas: **Inscrições abertas** (do prazo mais curto ao mais longo), **Abrem em breve**, **Fecharam há pouco** (por 30 dias depois do prazo, `CALLS_CLOSED_DAYS`; depois o edital sai da página sozinho, e a linha fica no arquivo) e **Em preparação** (anunciado, ainda sem data). Entram editais de cultura e de esporte e lazer, de Dourados, de Mato Grosso do Sul e nacionais.

| coluna | obrigatória | o que é |
|---|---|---|
| `Título` | sim | o nome em palavras simples, escrito pela equipe ("Prêmio para Pontos e Pontões de Cultura de Dourados") |
| `Nome oficial` | não | o nome e o número do edital ("Chamamento Público nº 005/2026"), no edital aberto |
| `Programa` | não | de onde vem o dinheiro ("Política Nacional Aldir Blanc"), no cartão |
| `Organização` | não | quem faz, curto ("SEMC", "Funarte") |
| `Órgão` | não | de quem é, ou o que é ("Prefeitura de Dourados", "Ministério da Cultura", "Ponto de Cultura") |
| `Setor` | não | o grupo, quando o NOS acompanha a organização: o ponto colorido, como na agenda. Vazio, o cartão mostra o desenho de um prédio público |
| `Área` | não | `Cultura` ou `Esporte e lazer` (os filtros da página; outra área também aparece) |
| `Esfera` | não | vazia ou `Dourados`, `MS`, `Nacional`, ou a região de um patrocinador escrita por extenso (`Paraná e MS`, a da Itaipu): o que não é Dourados vira etiqueta, como está escrito |
| `Inscrições de` | não | o primeiro dia de inscrição (dd/mm/aaaa); enquanto não chega, o edital fica em "Abrem em breve" |
| `Inscrições até` | sim, a coluna | o último dia. Vazia, o edital fica em "Em preparação" |
| `Horário` | não | a hora em que fecha no último dia, **no horário de Dourados** ("17h"). Num edital nacional a página mostra também a de Brasília, uma hora a mais |
| `Resultado em` | não | o dia do resultado (o preliminar, quando há dois), para "Fecharam há pouco" |
| `Valor` | não | quanto e para quantos ("R$ 210.243,60 para 6 iniciativas") |
| `Quem pode` | não | uma linha, sem jargão |
| `Resumo` | não | num edital fechado, a linha do resultado ("Saiu o resultado em 14/11: 10 propostas e R$ 11 mil em cachês."); num em preparação, o que já se sabe |
| `Edital` | não | o link do edital (o PDF, o Diário Oficial): "Ler o edital" |
| `Página oficial` | não | o link da página do edital, onde estão as inscrições |
| `Resultado` | não | o link do resultado, nos fechados |
| `Atividade` | não | o código do prazo na agenda (o fim do link dele, `ev-2026-11-10-…`): "O prazo na agenda", quando a linha da agenda está visível |
| `Conferido em` | não | o dia em que a equipe conferiu no edital ou na página oficial |
| `Fonte` | não | onde a equipe conferiu ("no edital publicado no Diário Oficial de Dourados de 09/11") |
| `Visível` | não | desmarcada = rascunho, não aparece |
| `Notas internas` | não | de onde veio cada coisa (os itens do edital) e o que falta confirmar; o arquivo é público |

Só o essencial: quem quiser se inscrever lê o edital, e a página diz isso no fim da lista. Tudo vem do edital ou da página oficial, com o link junto; nada suposto. Uma retificação ou uma prorrogação muda a linha (o prazo novo) e o `Conferido em`. Cada edital tem a sua mensagem de WhatsApp: aberto, anunciado, encerrado (ou o resultado) e em preparação. Para mostrar o convite "Mande para o NOS" no fim da lista, coloque o link (um formulário ou um WhatsApp) em `CALLS_SUGGEST_URL`.

## Varredura do Instagram

A agenda e as notícias saem dos posts das páginas listadas em `tools/instagram/pages.json`. Para ler o que há de novo:

```sh
python3 tools/instagram/scan.py
```

O script abre uma janela do navegador e lê o feed "Seguindo" da conta da varredura (só as contas que ela segue, do post mais novo para o mais antigo, sem sugestões nem anúncios). Ele rola até a última varredura, como uma pessoa lendo o feed. Dos posts novos das páginas da lista, guarda a data, a legenda, os coautores, o local, todas as imagens e o texto escrito nelas. Desde 29/11/2026 ele tira tudo isso dos dados que o próprio feed carrega enquanto rola, sem abrir a página de cada post; só abre um post quando o feed não trouxe os dados dele, e o `README.md` diz quantos foram. O lembrete de evento do Instagram não vem nesses dados, mas nenhum post das varreduras desde 01/11 tinha um. As imagens são baixadas e lidas enquanto ele segue, e uma colaboração entre duas páginas da lista é lida uma vez só. No teste de 29/11 ele leu dois dias de posts em 3 minutos; antes, uma semana levava mais de uma hora. Vai devagar de propósito, com pausas sorteadas entre um passo e outro, para o Instagram não bloquear; rode uma ou duas vezes por semana, não mais. Se o Instagram mostrar algum aviso ("Tente novamente mais tarde", "comportamento automatizado", um pedido para confirmar a conta), o script para na hora e deixa a janela aberta: resolva o aviso à mão e espere alguns dias antes de rodar de novo. Na primeira vez, ou se o Instagram pedir, entre na janela com a conta da varredura, nunca com a sua conta pessoal: o script espera e continua sozinho. O nome dessa conta fica em `~/.local/share/nos-dourados/instagram-account`, fora do repositório; sem esse arquivo o script não tem como conferir a conta. Se a janela estiver em outra conta, ele para e avisa. Deixe a janela aberta até ele terminar; ela fecha sozinha. Abra essa janela só pelo script, nunca no seu Chromium: o Chromium do sistema guarda os cookies com outra chave, e a conta sai do login. Precisa do `playwright-cli` (`npm i -g @playwright/cli`) e do `tesseract` com o português.

**A conta segue as páginas.** Pelo feed o script quase não abre páginas, e em 23/11 o feed trouxe todos os posts da semana. Para isso a conta precisa seguir todas as páginas da lista, e de preferência só elas: uma página que ela não segue nunca aparece no feed. O script confere quantos perfis a conta segue e avisa no `README.md` quando são menos do que as páginas da lista. As páginas que ainda não têm `lastScan` são lidas pelo perfil, e também as que o feed não alcançou. Para ler todas pelo perfil, uma a uma, como antes (é também o jeito de saber qual página a conta não segue):

```sh
python3 tools/instagram/scan.py --perfis
```

**O que ele guarda.** Tudo vai para `tools/instagram/dumps/<dia-hora>/`, fora do git: um `README.md` com o resumo, um arquivo por página e as imagens em `img/` (pelo feed, só as páginas com posts novos têm arquivo, e o `feed.md` lista todos os posts que o feed mostrou e para que página cada um foi). Daí é só pedir a um agente (ou ler você mesmo) para transformar o que interessa em atividades e notícias, pela regra de "O que entra na agenda e nas notícias". Se a varredura parar no meio, rode de novo: cada página continua de onde parou.

**A lista.** São as páginas que acompanhamos: todas as organizações do levantamento que têm Instagram, tenham ou não aparecido na agenda ou nas notícias, mais as que a equipe acrescentar. Em `pages.json`, cada página é uma linha:

| campo | o que é |
|---|---|
| `handle` | o @ da página, sem a arroba |
| `name` | o nome da organização como aparece na agenda (coluna `Organização`) |
| `sector` | o setor dela, um dos nove da agenda |
| `lastScan` | a última varredura; o script preenche. Também aceita só a data (`2026-11-01`) |
| `lastPost` | o código do post mais novo que a última varredura viu; o script preenche |

Para **acrescentar** uma página, adicione uma linha com `handle`, `name` e `sector`, e siga a página com a conta da varredura: sem `lastScan`, a primeira leitura pega os últimos `newPageDays` dias (em `settings`, no começo do arquivo, junto de `maxPostsPerPage`, o máximo de posts novos lidos por página). Para **parar** de ler uma, apague a linha e deixe de seguir a página. `python3 tools/instagram/scan.py simteddourados` lê só essa página.

Depois da varredura o `pages.json` fica alterado, com as datas novas: faça o commit dele junto com as atividades.

## Varredura dos editais

Os editais saem das fontes listadas em `tools/editais/fontes.json`, 25 desde 25/11/2026:

- **Diários oficiais:** o Diário Oficial de Dourados e o de Mato Grosso do Sul (só os atos da FCMS e da Fundesporte).
- **Dourados e o Estado:** os sites da Prefeitura, da FCMS e da Fundesporte (as notícias e as páginas, onde a SEMC guarda cada edital) e a Agência de Notícias de MS.
- **Federais:** as listas de editais do Ministério da Cultura e da Funarte, e as notícias do MinC, da Fundação Palmares e dos Ministérios do Esporte, dos Povos Indígenas e da Igualdade Racial.
- **Estatais e privadas:** os patrocínios da Itaipu (incluindo os editais sociais com a Caixa), da Transpetro, da Petrobras, do BNDES, do Instituto Cultural Vale e da Mapfre, a Bolsa ZUM/IMS, o Sesc (nacional e MS), o Fundo Social do Sicredi Centro-Sul MS/BA e o Cultura e Mercado, um site que junta editais.

Para ler o que há de novo, peça a um agente a "varredura dos editais", ou rode você mesmo, na pasta do site:

```sh
python3 -I tools/editais/editais.py
```

Não abre navegador nem usa conta: lê cada fonte desde a última leitura, uma página por vez, devagar. Nos diários oficiais ele lê o PDF de cada edição (precisa do `pdftotext`) e separa os trechos que falam de edital perto de cultura, esporte ou lazer. Nos sites, busca as notícias com "edital", "chamamento", "inscrições", "premiação" e "seleção", e as páginas alteradas. Nas listas de editais abre só os que ainda não tinha visto. Nas páginas que anunciam uma seleção por ano (Petrobras, Vale, Mapfre…) mostra as linhas com datas e valores que mudaram. E lê de novo a página oficial de cada edital aberto da planilha, e dos que fecharam há pouco, para ver se o prazo mudou, se saiu o resultado ou se a página mudou de endereço.

**De quanto em quanto tempo.** Rode uma vez por semana, ou no máximo a cada duas. O Diário Oficial do Estado só mostra as edições da última semana, mais ou menos, e as notícias do MinC só as 15 mais novas. O que sair da lista antes da varredura se perde, e o `README.md` da varredura avisa quando isso acontece.

**O que ele guarda.** Tudo vai para `tools/editais/dumps/<dia-hora>/`, fora do git: um `README.md` com o resumo, um arquivo por fonte, o `abertos.md` (os editais da planilha, lidos de novo) e o texto das edições dos diários em `diario/`. O agente confere cada achado no edital, atualiza `data/editais.csv` e escreve ali o `editais-candidatos.md` para a equipe escolher.

**A lista.** Cada fonte é uma linha de `fontes.json`. O script preenche `lastRead` e, nas listas, os editais já vistos. `python3 -I tools/editais/editais.py fcms` lê só essa fonte, `--since 01/11/2026` lê de novo desde esse dia e `--list` mostra quando cada uma foi lida. Acrescentar ou tirar uma fonte é decisão da equipe. Depois da varredura o `fontes.json` fica alterado: faça o commit dele junto com os editais.

## Editando o mapa

A página Mapa lê um arquivo por camada em `data/mapa/` (a lista `MAP_LAYERS`, no `js/config.js`, dá a ordem, o nome e o desenho de cada camada). Cada lugar precisa das **coordenadas exatas**: só com o endereço, o ponto cairia longe do lugar.

| coluna | o que o site faz |
|---|---|
| `Nome` | obrigatória: o grupo, a feira, o espaço ("Camará", "Feira dos Ipês"). Um nome com vários lugares aparece agrupado na lista |
| `Lugar` | onde fica, quando o lugar tem nome ("Casulo – Espaço de Cultura e Arte") |
| `Endereço` e `Bairro` | o endereço por escrito, no cartão e na mensagem |
| `Coordenadas` | obrigatória: "latitude, longitude", como o Google Maps copia ("-22.2158, -54.8353") |
| `Quando` | os dias e horários; vários separados por `;` ("Infantil: Qui 19h30 às 20h30; Juvenil e adulto: …") |
| `Descrição` | uma ou duas frases sobre o lugar |
| `Contato` | celulares com DDD viram link de WhatsApp; fixos, de ligação. Sem DDD, o número aparece como veio |
| `Instagram` e `Link` | o perfil e um link de ação |
| `Fonte` | o post ou o perfil de onde veio o lugar ("Ver a fonte") |
| `Última revisão` | obrigatória: o dia (dd/mm/aaaa) em que alguém conferiu o lugar com a fonte. Passado um ano sem revisão (`MAP_REVIEW_MONTHS`), o lugar sai do mapa sozinho, até alguém conferir de novo e escrever a data nova |
| `Visível` | desmarcada esconde o lugar |
| `Notas internas` | o site ignora (mas ela fica pública, como o arquivo) |

A camada da capoeira (`data/mapa/capoeira.csv`) é a planilha do Mapa da Capoeira do COMAFRO Dourados, com as colunas dela (`Grupo`, `Nome do Endereço`, `Nome do Responsável`, `Horários de Treino`, `Telefone de Contato`, `Instagram`, `Endereço`, `Coordenadas`, `Plus Code`, `Última revisão em`, `Mostrar no Mapa`): quem confere os grupos é o COMAFRO. Para atualizar, copie de novo a planilha deles para esse arquivo. Desde 04/12/2026 o arquivo difere da planilha num ponto: nas linhas do Camará no Casulo e na Escola Municipal Weimar Gonçalves Torres, o responsável é o "Contra Mestre Ned", o título que a equipe confirmou, onde a planilha dizia "Professor Ned" (cópia de 11/11/2026). Ao copiar de novo, mantenha o "Contra Mestre Ned" até o COMAFRO corrigir a planilha deles.

As coordenadas de um endereço de Dourados saem do Cadastro de Endereços do Censo 2022 do IBGE (o script `scripts/coordenadas.py` da pasta do levantamento, fora deste repositório) ou do Google Maps (botão direito no lugar, e copiar os números). Aldeias, retomadas, terreiros, o quilombo, acampamentos e casas de pessoas só entram no mapa por decisão da equipe (em 11/11/2026 ela manteve o treino de capoeira na AJI, na Aldeia Bororó, e o Templo Girassol).

A coluna `Instagram` é o perfil do próprio lugar: o de outra organização (o DCE numa universidade) vai só na `Fonte`. Para tirar um lugar do mapa sem mexer na planilha do COMAFRO, ponha o código dele (o que aparece depois do `#` no endereço, `mapa#…`) em `MAP_HELD` (`js/config.js`), com o motivo. Os acentos que a planilha do COMAFRO perdeu ("Jardim Italia") são corrigidos na leitura, pela lista `SPELLING` do `js/places.js`; vale mandar a lista para o COMAFRO corrigir na planilha deles.

Lugares no mesmo endereço (um grupo que treina na sede de um sindicato) aparecem como um ponto só, e o cartão de cada um mostra os outros. Uma camada nova é um arquivo novo em `data/mapa/`, com as mesmas colunas, e uma linha em `MAP_LAYERS` (com o desenho dela em `js/icons.js`). Para mostrar o convite "Falta algum lugar?", coloque em `MAP_SUGGEST_URL` (`js/config.js`) o link de um formulário ou de um contato da equipe.

## Rodando localmente

O navegador não deixa ler os CSVs abrindo as páginas direto do arquivo (`file://`), então suba o servidor do projeto:

```sh
python3 tools/serve.py
```

e acesse <http://localhost:8000> (o Início; a agenda está em `/agenda`, as notícias em `/noticias`, os editais em `/editais` e o mapa em `/mapa`). Ele responde como o GitHub Pages, que abre o `agenda.html` em `/agenda`: os links do site não têm o `.html`, e com o `python3 -m http.server` eles dariam erro 404. Para usar outra porta, passe o número: `python3 tools/serve.py 8765`. Para ver o tema escuro ou outra hora do céu sem mexer no relógio, acrescente `?tema=escuro` (ou `claro`) e `?ceu=amanhecer` (ou `dia`, `entardecer`, `noite`) ao endereço.

## Publicando

Qualquer hospedagem estática serve (GitHub Pages, Netlify, Cloudflare Pages…): é só publicar a pasta inteira. No GitHub Pages: em *Settings → Pages*, escolha *Deploy from a branch*, o ramo `main` e a pasta `/ (root)`; o site fica em `https://<usuário>.github.io/<repositório>/` (ele funciona dentro de uma subpasta como essa).

### A agenda assinada (`agenda.ics`)

"Salvar tudo na agenda" assina o arquivo `agenda.ics`, na raiz do site. Os apps de agenda (Google, iPhone, Outlook) buscam esse arquivo sozinhos, de tempos em tempos, então ele precisa estar publicado junto com o site. Ele é gerado a partir da agenda (de todos os meses) e fica no repositório; um *hook* do git o refaz a cada commit, a partir do que vai no commit, e o põe no mesmo commit, junto com o `data/agenda/index.json`, a lista dos meses. O mesmo *hook* confere se cada linha está no arquivo do seu mês. Quem muda os arquivos de `data/agenda/` não precisa lembrar de mais nada.

Num clone novo, ative os hooks uma vez (eles estão em `.githooks/`):

```sh
git config core.hooksPath .githooks
```

- `node tools/agenda-ics.mjs --check` diz se o `agenda.ics` está em dia, e `node tools/month-files.mjs --check` se as linhas (da agenda e das notícias) estão nos meses certos e os `index.json` em dia; sem `--check`, os dois refazem os arquivos na mão. Precisam do Node 22 ou mais novo, como o hook.
- Não edite o `agenda.ics` nem o `index.json` à mão. Num conflito de merge neles, resolva os arquivos dos meses e refaça os dois (`node tools/month-files.mjs && node tools/agenda-ics.mjs`) em vez de juntar os textos.
- Se a agenda tiver um erro que impeça o site de lê-la (uma linha no mês errado, um arquivo sem a coluna `Título` ou `Dia`, colunas diferentes entre os meses, uma linha visível sem título ou sem data), o commit é recusado, com a explicação.

O site está em https://nos.dourados.social (GitHub Pages, domínio no arquivo `CNAME`). Se o endereço mudar:

- troque `SITE_URL` em `js/config.js` (ele entra no fim de cada mensagem de WhatsApp, com o endereço da página, sem o `.html`: `/agenda`, `/noticias`, `/editais`, `/mapa`);
- no `<head>` das cinco páginas (`index.html`, `agenda.html`, `noticias.html`, `editais.html`, `mapa.html`), troque o endereço nas tags da prévia do link (`canonical`, `og:url`, `og:image`…). Os endereços precisam ser completos: sem eles, o WhatsApp e as redes mostram a prévia só com título e descrição, sem a imagem `assets/og-image.png`.

## Funcionando sem internet e instalando como app

O site funciona sem internet e pode ser instalado como app no celular e no computador (PWA).

- **Sem internet.** O service worker (`sw.js`) busca tudo primeiro na rede e só usa a cópia guardada quando a rede falha: quem está online vê as planilhas atuais e a versão publicada do site (com o cache normal do navegador, de alguns minutos). Já na primeira visita ele guarda o site inteiro (as cinco páginas e o que elas carregam, a lista `SHELL`, no `sw.js`), a agenda e as notícias dos últimos meses, os editais e os lugares do mapa; os meses mais antigos ficam guardados depois de abertos uma vez. Sem conexão, o site abre com a última cópia salva e avisa: "Sem conexão. Mostrando a agenda salva em…" (ou "as notícias salvas", "os editais salvos", "os lugares salvos"); um mês nunca aberto diz que não deu para carregá-lo. O panfleto também é gerado sem internet. O desenho do mapa vem da internet (OpenFreeMap): sem conexão, o Mapa mostra a lista dos lugares por camada.
- **Arquivos novos.** Se a página passar a carregar um arquivo novo (um módulo em `js/`, uma folha de estilo, uma fonte, um ícone), acrescente-o à lista `SHELL` do `sw.js`; senão ele só fica disponível sem internet a partir da segunda visita. Não é preciso mudar versão a cada publicação: cada resposta da rede atualiza a cópia.
- **App instalável.** O `manifest.webmanifest` tem o nome, as cores, os ícones e as capturas de tela que aparecem na hora de instalar. O app abre com o celular em pé ou deitado.
- **Ícones, prévia do link e capturas de tela** são gerados a partir de HTML: `assets/icon.html` (ícones do app e do navegador), `assets/og-image.html` (prévia do link, 1200 × 630) e o próprio site, num dia fixo (capturas). Depois de mudar o nome, a marca ou as cores, refaça tudo com `node assets/render.cjs` (ou só `icons`, `og` ou `shots`). Ele precisa do Playwright com um Chromium: na pasta do projeto, `npm i --no-save playwright-core` e `npx playwright-core install chromium` (ou aponte `PLAYWRIGHT_CORE` e `CHROMIUM` para os que você já tem).

## Personalizando

Tudo que costuma mudar fica em `js/config.js`:

- `AGENDA_DIR`: a pasta da agenda, um arquivo por mês (`data/agenda/`).
- `NEWS_DIR` e `NEWS_KINDS`: a pasta das notícias (`data/noticias/`) e os tipos de notícia, na ordem dos filtros.
- `MONTH_FOLDERS`: as pastas de arquivos por mês (a agenda e as notícias), que o modo sem internet guarda e o commit confere.
- `CALLS_CSV_URL`: de onde vêm os editais (`data/editais.csv`).
- `CALLS_CLOSED_DAYS`: por quantos dias um edital fica em "Fecharam há pouco" depois do prazo (30).
- `CALL_AREAS`: as áreas dos editais, na ordem dos filtros (Cultura, Esporte e lazer).
- `CALLS_SUGGEST_URL`: o link do convite "Mande para o NOS" no fim dos editais (vazio esconde o convite).
- `MAP_REVIEW_MONTHS`: quantos meses um lugar do mapa fica no site sem revisão (12).
- `MAP_LAYERS`: as camadas do mapa, na ordem dos filtros, cada uma com seu arquivo e seu desenho.
- `MAP_SUGGEST_URL`: o link do convite "Falta algum lugar?" (vazio esconde o convite).
- `MAP_HELD`: lugares fora do mapa por enquanto, pelo código, com o motivo.
- `MAP_TILES` / `MAP_GLYPHS`: de onde vêm o desenho do mapa e as letras dos nomes de ruas (OpenFreeMap, sem chave).
- `APP_NAME` / `APP_FULL_NAME`: o nome (NOS) e o nome por extenso.
- `CITY` / `HOME_CITY`: a cidade da agenda; atividades com `Cidade` vazia ou igual a ela são "daqui".
- `SITE_URL`: endereço do site, colocado no fim das mensagens.
- `TIME_ZONE`: o fuso da agenda (Dourados), para os horários na agenda de cada pessoa.
- `FEED_FILE`: o nome do arquivo da agenda assinada (`agenda.ics`).
- `UNTIMED_TYPES`: os tipos de atividade de um dia que não mostram horário, em vez de "Horário a confirmar" (um prazo, por exemplo).
- `SECTOR_SERIES`: a cor fixa de cada setor sugerido.
- `EXTRA_HOLIDAYS`: feriados locais, marcados como os nacionais (`js/holidays.js`).
- `ORG_NAMES`: nomes por extenso das organizações.

**Cores, tema claro e escuro, o céu.** Todas as cores do site e dos panfletos ficam em `css/theme.css`, em duas camadas: a paleta (as cores: barro, terra roxa, urucum, ipê-rosa, ipê-amarelo, as faixas do céu de cada hora, as cores dos grupos) e os papéis (para que serve cada cor: o chão, os cartões, a tinta, o destaque, o céu…). O resto do CSS só usa os papéis. O tema escuro troca os papéis, não a paleta. Os panfletos não seguem o tema da página: cada um tem o céu da hora da atividade (amanhecer, dia, entardecer ou noite; sem horário, o dia), com o barro embaixo, ou a terra roxa à noite. As cores do `<meta name="theme-color">` das cinco páginas e `theme_color`/`background_color` no `manifest.webmanifest` não leem variáveis: se mudar o céu do dia ou o barro, troque-as à mão e refaça ícones, prévia do link e capturas com `node assets/render.cjs`.

Outros textos:

- Frase final das mensagens de WhatsApp: `CLOSING_LINE` (atividades), `NEWS_CLOSING_LINE` (notícias), `CALLS_CLOSING_LINE` (editais) e `MAP_CLOSING_LINE` (lugares do mapa) em `js/whatsapp.js` (usam `APP_NAME`, `HOME_CITY` e `SITE_URL`).
- Para trocar o nome do site, além de `APP_NAME`/`APP_FULL_NAME`, mude o `<title>`, a descrição e as tags `og:` no `<head>` das cinco páginas e o `<h1>` escondido logo abaixo do `<body>`; o nome do app instalável fica no `manifest.webmanifest` e no `apple-mobile-web-app-title` das páginas. A marca é um desenho de NOS (`MARK` em `js/icons.js`): com outro nome, o site escreve a palavra no lugar dela até que se desenhe uma marca nova. Depois refaça os ícones e a prévia com `node assets/render.cjs`.
- Estilos de panfleto: lista `FLYER_STYLES` em `js/flyer.js`, com o visual em `css/flyers.css`. Cada panfleto é uma paisagem do mundo Céu · Terra: o céu da hora da atividade, a faixa no horizonte e a terra com a atividade. O `js/flyer.js` planeja as quebras de linha pelas larguras medidas das fontes; se trocar fonte ou peso, meça de novo com `.impeccable/flyer-metrics.html`.
- A faixa do horizonte é a imagem `assets/faixa.svg` (provisória). Quando a faixa das artistas da Reserva chegar, ela entra no lugar desse arquivo e o crédito no rodapé das cinco páginas muda junto.

## Design

O design está na pasta `design/`, em HTML, um arquivo por tela: a direção Céu · Terra aprovada (que o site segue), as outras direções da rodada (Pipas, guardada para depois, e a base Céu), a pesquisa da faixa, a marca (e as cinco propostas de onde ela saiu), os quatro panfletos e as três ideias do Mapa (a C, Camadas, é a que foi construída). Para ver todos lado a lado, como numa página do Figma, use o [htmlboard](https://github.com/luizcarlos1405/htmlboard) (precisa do Node.js): na pasta do projeto, rode `npx htmlboard design --root .` e abra `http://localhost:3000`. Arraste ou role para andar, Ctrl + rolagem (ou pinça) para dar zoom, clique duas vezes num design para enquadrá-lo; `/` busca e `?` mostra os atalhos. A tela acompanha os arquivos: salvou, atualizou.

As cores, fontes e cantos vêm das variáveis do `css/theme.css` (as direções da rodada têm cada uma sua folha de estilo em `design/assets/`). Para acrescentar um design, copie o arquivo mais parecido, edite (o tamanho vai na tag `<meta name="htmlboard">` do próprio arquivo) e inclua o nome do arquivo na seção certa de `design/designs.json`. Uma proposta nova fica num arquivo próprio, ao lado do design atual, até ser aprovada.

## Estrutura

```
index.html          o Início
agenda.html         a agenda
calendario.html     o endereço antigo da agenda (leva para agenda.html)
noticias.html       as notícias
editais.html        os editais
mapa.html           o mapa
css/theme.css       cores (paleta e papéis, claro e escuro, o céu de cada hora), fontes e cantos
css/style.css       estilos do site
css/flyers.css      os estilos de panfleto
manifest.webmanifest  o app instalável: nome, cores, ícones e capturas de tela
sw.js               o funcionamento sem internet
assets/icon.html    origem dos ícones do app e do navegador
assets/og-image.html  origem da prévia do link
assets/render.cjs   gera ícones, prévia do link e capturas de tela (e anota em cada PNG de onde ele vem)
assets/icons/       ícones e favicons
assets/faixa.svg    a faixa do horizonte (arte provisória)
assets/screenshots/ capturas de tela do app instalável
fonts/              fontes hospedadas no próprio site: Bricolage Grotesque e Inter (o site e os panfletos); licenças em fonts/OFL-*.txt (a da Barlow fica pela marca, desenhada a partir dela)
js/config.js        configurações (planilhas, nome, cidade, endereço do site, setores, feriados locais, nomes das organizações)
js/page.js          o que as páginas compartilham (cabeçalho, avisos, área de transferência, leitura das planilhas, modo sem internet)
js/month-files.js   lê uma pasta de arquivos por mês (a agenda, as notícias): o índice e só os meses que a página mostra
js/sky.js           o céu desta hora e o tema claro ou escuro
js/head.js          o topo que fica na tela quando a página rola (e dobra no computador e no Início)
js/home.js          o Início
js/app.js           carrega a agenda e liga a interface da agenda
js/noticias.js      a página das notícias
js/news.js          lê as linhas das notícias
js/editais.js       a página dos editais
js/calls.js         lê as linhas dos editais e separa cada um pelas datas (abertos, em breve, fechados, em preparação)
js/mapa.js          a página do mapa: o mapa, as camadas, a lista e o cartão de cada lugar
js/places.js        lê os arquivos do mapa (as colunas do COMAFRO também)
js/map-style.js     as cores do mapa (o Céu · Terra, claro e escuro) para o MapLibre
js/review.js        a data da última revisão e o prazo para revisar (mapa)
js/contacts.js      lê os telefones e os perfis do Instagram como foram digitados nas planilhas (mapa)
js/agenda.js        a lista: os dias e as atividades
js/month.js         o mês
js/flyer.js         estilos de panfleto e exportação PNG
js/save-menu.js     "Salvar na minha agenda" e "Salvar tudo na agenda": as opções de cada aparelho
js/ics.js           a atividade como arquivo de agenda (.ics) e nos formulários do Google Agenda e do Outlook; a agenda inteira para assinar
tools/month-files.mjs  confere os arquivos por mês (agenda e notícias) e gera o index.json de cada pasta (--check: tudo em dia?; --fix: põe cada linha no seu mês)
tools/folders.mjs   as pastas de arquivos por mês e como ler cada uma
tools/agenda-ics.mjs  gera o agenda.ics a partir de todos os meses (--check: ele está em dia?)
tools/instagram/    a varredura do Instagram: a lista de páginas (pages.json), o script (scan.py) e o que ele leu (dumps/, fora do git)
tools/editais/      a varredura dos editais: a lista de fontes (fontes.json), o script (editais.py) e o que ele leu (dumps/, fora do git)
agenda.ics          a agenda assinada por "Salvar tudo na agenda" (gerado: não edite à mão)
.githooks/          conferem os meses e refazem os index.json e o agenda.ics a cada commit (ative com git config core.hooksPath .githooks)
js/whatsapp.js      montador das mensagens de WhatsApp (atividade, notícia, edital e lugar)
js/colors.js        cores dos setores
js/holidays.js      feriados nacionais
js/icons.js         ícones, o desenho da marca NOS e os traços à mão
js/csv.js           leitor de CSV
js/events.js        normaliza linhas, datas e horários
js/vendor/          html-to-image, que gera o PNG, e MapLibre GL, que desenha o mapa (licenças ao lado)
data/agenda/        a agenda: um arquivo por mês (AAAA-MM.csv), o sem-data.csv (rascunhos sem data) e o index.json (gerado)
data/noticias/      as notícias, do mesmo jeito
data/editais.csv    os editais: uma linha por edital
data/mapa/          os lugares do mapa: um arquivo por camada (capoeira.csv é a planilha do COMAFRO)
design/             o design: uma página HTML por tela, agrupadas em design/designs.json
```

## Desenvolvimento

- `CLAUDE.md`: arquitetura, regras do código e decisões (em inglês, como todo o código).
- `PRODUCT.md`: para quem é o site e o que ele precisa fazer.
- `DESIGN.md` e `.impeccable/design.json`: o sistema visual ("Céu · Terra"); os desenhos estão em `design/`.
- `.impeccable/`: o resumo da direção visual, o laboratório de panfletos (`flyer-lab.html`), a medição das fontes dos panfletos (`flyer-metrics.html`) e o script de capturas para revisão (`capture.cjs`).
- `.claude/`: a skill [Impeccable](https://github.com/pbakaus/impeccable) para o Claude Code (Apache-2.0; licença e origem em `.claude/skills/impeccable/`), e `.mcp.json`, o MCP da Namecheap para quando o site tiver domínio.

