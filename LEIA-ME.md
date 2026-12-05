# Editor Assistente v2.1.0 — identificação do fotógrafo por QR Code

- **Identificação por QR Code:** botão "Identificações (QR)..." no painel
  "Origem e identificação". Gera um arquivo de QR Code por profissional/câmera
  (`EA-ID-<nome>.png`, com o QR e o nome em texto grande). O arquivo fica na
  raiz do cartão do fotógrafo; na análise, o programa identifica o cartão
  sozinho e preenche o profissional — sem depender do campo, que sempre traz
  o último nome e podia ser esquecido sem trocar. A cópia-mestre de cada ID
  fica na pasta do evento, em `identificacoes/`.
- **Devolver o ID ao cartão:** depois de uma descarga sem falhas de um cartão
  identificado, o programa pergunta se grava o arquivo de ID de novo no
  cartão — porque o arquivo some quando o cartão é formatado. A resposta fica
  no registro e no relatório. Com falhas, não pergunta (o cartão não deve ser
  formatado mesmo).
- O arquivo de ID não é copiado como foto nem contado nos "Outros ignorados".
  Se houver mais de um arquivo de ID no cartão, o programa avisa e não
  preenche o profissional. A fila de cartões não detecta ID (usa o nome
  informado ao adicionar). O QR carrega `EA-ID:<nome>` e o nome do arquivo
  identifica — não é preciso decodificar os pixels do QR.
- Nada do 01 ao 08 mudou de número ou de lugar.

# Editor Assistente v2.0.0 — interface neon

- **Visual novo:** interface neon em CustomTkinter, tema escuro, janela maior
  (1280x900). Painel "Origem e identificação" com origem, profissional/câmera,
  modo e os botões Analisar e Adicionar à fila; cartões por tipo de mídia
  (JPG, RAW, Vídeos, Áudio) com contagem; progresso grande; destinos
  primário e de cópias com barras de espaço; fila de cartões e rodapé com
  Descarregar, Descarregar fila, Ejetar e Ver relatório.
- **O que não mudou:** as regras de descarga (copia, nunca move; nunca apaga
  nem formata o cartão), a estrutura 01–08, levas, checklist, manifest,
  retomada e alertas continuam iguais — só a tela mudou.
- **Build novo:** as dependências vão em `requirements.txt` e o build gera
  uma pasta (`editor-assistente-windows`, com o `EditorAssistente.exe`
  dentro), não mais um .exe único. O workflow roda um teste rápido da
  interface (`python app.py --smoke-test`) antes de compilar.

# Editor Assistente v1.8.3 — evento em primeiro + trava do evento + cópias ocultas

- **Evento em primeiro lugar:** o campo "1) Evento" (data + nome) agora
  fica antes do cartão de origem — é ele que define a pasta do evento
  e não muda durante o dia. O cartão virou "2)", o profissional "3)"
  e a pasta base "4)".
- **Travar o evento:** botão "Travar" ao lado do nome do evento. Travado,
  a data e o nome ficam bloqueados para edição — não dá para apagar sem
  querer no meio do uso. "Destravar" libera de novo. A trava é salva e
  lembrada na próxima abertura.
- **Cópias só aparecem se ligadas:** a chave mestra "Fazer cópias em
  outra unidade (02, 04, 06, 08)" agora fica antes da pasta das cópias.
  Desmarcada, a pasta das cópias, os checkboxes de quais cópias fazer
  (JPG 02, vídeo 04, RAW 06, áudio 08) e o cartão de destino das cópias
  ficam ocultos — a tela fica só com o primário. Marcada, tudo reaparece.

# Editor Assistente v1.8.2 — progresso gradativo por bytes + visual do mockup

- **Progresso de verdade:** antes a barra só era atualizada uma vez por
  cartão, no fim da cópia — por isso ficava em 0% o tempo todo e pulava
  para 100% no fim. Agora a cópia é feita em blocos de 1 MB e a barra
  avança por bytes escritos (primário + cópias), então ela sobe
  gradativamente durante a cópia, inclusive em vídeo grande. Arquivos
  já conferidos (retomada) ou já existentes no destino também contam
  na barra, para ela sempre chegar a 100%.
- **Visual mais perto do mockup:** os cartões de destino agora são
  cartões brancos com o título dentro (antes era o LabelFrame antigo),
  e o botão "Descarregar" ficou verde, como o botão de ação do mockup.

# Editor Assistente v1.8.1 — correção do visual (só layout, sem mudar função)

- Os cartões de destino e o progresso grande existiam desde a v1.7.0,
  mas estavam no fim da janela, abaixo da área visível — por isso o
  app parecia igual ao de antes. Agora eles ficam logo depois dos
  botões Analisar/Descarregar, na ordem do mockup aprovado, e a
  janela ganhou rolagem, então nada mais fica cortado.
- A largura do conteúdo agora acompanha a janela (antes o lado direito
  ficava cortado); a fileira de checkboxes foi dividida em duas linhas
  e os rótulos das pastas passam a incluir o áudio: primário
  01, 03, 05, 07 e cópias 02, 04, 06, 08.

# Editor Assistente v1.8.0 — áudio (07/08) + modo multicâmera

- **Áudio:** novo tipo, com as pastas **07_Audio** (primário) e
  **08_Audio_Copia** (cópia), planas por profissional/câmera. Formatos:
  WAV, MP3, M4A, FLAC, AAC, AIF/AIFF, OGG e Opus. A cópia 08 entra na
  chave mestra de cópias e tem o seu checkbox "Cópia do áudio (08)".
  A análise mostra a contagem de áudios; o relatório e o checklist
  também (o CSV ganhou a coluna "audio").
- **Modo multicâmera:** seletor "Modo: Equipe / Multicâmera" (salvo
  na configuração). No modo multicâmera o campo "Profissional" vira
  "Câmera" e a subpasta passa a ser o nome da câmera (ex.:
  Camera_Palco, Camera_Baterista), com lista de sugestões separada
  da de profissionais. Relatório e checklist mostram "Câmera:" nesse
  modo. Todo o resto funciona igual.
- Nada do 01 ao 06 mudou de número ou de lugar.

# Editor Assistente v1.7.0 — novo visual (inspirado no Descarrega, só visual)

- **Cabeçalho do evento:** cartão no topo com o nome do evento, a
  data e um selo com o nome do profissional, numa cor que é sempre
  a mesma para aquele profissional (paleta fixa de 6 cores).
- **Cartões de destino:** "Primário (D:) — 01, 03, 05" e "Cópias
  (outra unidade) — 02, 04, 06", cada um com a sua barra de espaço.
- **Progresso grande:** barra alta com o percentual em destaque e
  uma linha de status ("Pronto", "Copiando…", "Concluído").
- **Tema claro/escuro:** botão "Tema: claro/escuro" no cabeçalho;
  a escolha é salva e lembrada na próxima abertura.
- Nenhuma função mudou: pastas, levas, checklist, manifest,
  retomada, alertas e a chave de cópias continuam iguais.

# Editor Assistente v1.6.1 — cópias como opção (mais rápido sem backup na hora)

- Nova chave mestra **"Fazer cópias em outra unidade (02, 04, 06)"**,
  ligada por padrão. Desmarcada, a descarga vai só para o primário
  (01, 03, 05) e fica mais rápida — o backup fica para depois, manual.
  As 3 opções por tipo (JPG, vídeo, RAW) ficam cinzas enquanto a
  chave estiver desligada. A escolha é salva na configuração e
  lembrada na próxima abertura. A análise avisa "Cópias DESLIGADAS"
  e o espaço necessário passa a contar só o primário.

# Editor Assistente v1.6.0 — ideias do Descarrega (retomada, corrompido, contador zerado, espaço)

- **Retomada persistente:** cada descarga conferida é registrada em
  `manifest-descarga.json` na pasta do evento. Se a descarga parar no
  meio (cabo, HD, luz) ou o mesmo cartão voltar, a próxima análise
  mostra quantos arquivos já estão conferidos e quantos bytes faltam,
  e a descarga pula os conferidos sem recopiar. Quem decide é o HD,
  não a memória: só conta como conferido se o arquivo existir no
  destino com o mesmo tamanho (e mesmo hash, quando a verificação
  por hash estiver ligada). Se alguém apagar ou mover um arquivo do
  HD, ele volta a ser copiado.
- **Alerta de arquivo possivelmente corrompido/interrompido:** na
  análise e no relatório, com o aviso "não formate o cartão antes
  de ver". Sinais: tamanho 0; vídeo MP4/MOV sem o índice `moov`
  nem no início nem no fim; vídeo com menos de 1 KB; arquivo
  `.rsv`/`.tmp`/`.part` no cartão. É um alerta, não um laudo — o
  arquivo é copiado mesmo assim, junto com o resto.
- **Contador zerado (C9999 → C0001):** quando a câmera vira o
  contador, o programa avisa na análise e no relatório e coloca
  os arquivos pós-virada numa subpasta `ZEROU - A PARTIR DE C0001`
  dentro da pasta de destino deles, sem renomear nada.
- **Barra de espaço ao vivo:** na análise, uma barra mostra o
  espaço livre/total em D: e, quando há pasta de cópias, o livre
  e o necessário também na unidade das cópias.
- Nada muda na estrutura 01–06, nas levas, no checklist nem nas
  regras de segurança (copia, nunca move; nunca apaga/formata).

# Editor Assistente v1.5.2 — exe renomeado

- O arquivo .exe passa a se chamar **`EditorAssistente.exe`**
  (antes: `DXIngestEventos.exe`), e o artefato do build passa
  a se chamar **`editor-assistente`**.
- Para isso valer no build, é preciso atualizar o workflow
  `.github/workflows/build-windows.yml` pela web (a integração
  do Muse não tem permissão de Workflows, como nas outras
  vezes): trocar `--name DXIngestEventos` por
  `--name EditorAssistente`, `name: dx-ingest-eventos` por
  `name: editor-assistente` e `path: dist/DXIngestEventos.exe`
  por `path: dist/EditorAssistente.exe`. O arquivo
  `WORKFLOW-BUILD-WINDOWS.yml.txt` deste projeto já está com
  essas 3 trocas prontas para colar.
- O arquivo de configuração ao lado do .exe continua se
  chamando `dx-ingest-config.json` de propósito, para não
  perder os profissionais e pastas já salvos.

# Editor Assistente v1.5.1 — novo nome do aplicativo

- A partir desta versão o aplicativo passa a se chamar
  **Editor Assistente** (antes: DX Ingest Eventos). Só o nome
  na janela e na documentação mudou — nenhuma função mudou.
- O arquivo .exe gerado pelo build atual ainda se chama
  `DXIngestEventos.exe`; renomear o .exe exige uma edição no
  workflow do GitHub Actions (feita pela web, como antes).

# DX Ingest Eventos v1.5.0 — leva só na 01 (JPG)

- **Leva por cartão, só na 01:** cada descarga de um profissional
  vira `Cartao_1`, `Cartao_2`... SÓ em `01_Fotos_JPG`, para o
  2º profissional trabalhar por leva. Ex.:
  `01_Fotos_JPG\Fotografo_01\Cartao_1\`.
  As pastas 02 a 06 ficam planas, só por profissional, sem
  Cartao_N: `02_Fotos_JPG_Copia\Fotografo_01\`,
  `03_Videos\Fotografo_01\`, `05_RAW\Fotografo_01\` etc.
  A próxima leva é automática, pelo maior número já existente
  em 01. JPG já descarregado numa leva anterior (mesmo nome e
  tamanho, e hash se a verificação estiver ligada) NÃO é
  duplicado em 01 na leva nova — só os JPGs novos entram —,
  mas a cópia plana em 02 é garantida.

# DX Ingest Eventos v1.4.0 — levas, checklist e cartões plugados

- **Leva por cartão (opção 2, v1.4 — superada pela v1.5):** cada descarga de um profissional
  vira `Cartao_1`, `Cartao_2`... dentro da pasta dele, em todas
  as pastas (01 a 06). Ex.: `01_Fotos_JPG\Fotografo_01\Cartao_1\`.
  A próxima leva é automática, pelo maior número já existente.
  Arquivo já descarregado numa leva anterior (mesmo nome e
  tamanho, e hash se a verificação estiver ligada) NÃO é
  duplicado na leva nova — só os arquivos novos são copiados.
- **Checklist do evento (opção 3):** cada descarga é registrada
  em `checklist-descargas.csv` dentro da pasta do evento
  (data/hora, profissional, leva, origem, JPG/RAW/vídeo,
  copiados, pulados, falhas, devolvido). Na tela, a lista do
  evento mostra quem já descarregou, e o botão "Marcar cartão
  devolvido" marca a linha selecionada como devolvida.
- **Cartões plugados (opção 4):** botão "Cartões plugados..."
  ao lado da origem lista as unidades removíveis do Windows
  (E:, F:...); é só escolher uma como origem, em vez de
  procurar a pasta na mão. A prévia já mostra qual leva
  (Cartao_N) será usada na próxima descarga.
- Atenção: eventos antigos, sem Cartao_N, continuam como
  estavam — só os novos usam levas.

# DX Ingest Eventos v1.3.0 — cópias em outra unidade/pasta

- **Nova estrutura, numeração global:** primário fica em D:,
  cópias vão para outra unidade ou pasta a definir.
  - D: (primário): `01_Fotos_JPG`, `03_Videos`, `05_RAW`
  - Cópias: `02_Fotos_JPG_Copia`, `04_Videos_Copia`, `06_RAW_Copia`
  - Os nomes não têm mais "Sincronizar" nem "Backup".
  - Se a pasta de cópias estiver vazia na tela, as cópias
    continuam em D:, nos mesmos números 02, 04 e 06, para
    não perder a cópia por esquecimento.
  - Pastas de eventos antigos (01_Sincronizar etc.) não são
    migradas automaticamente — só os novos eventos usam a
    estrutura nova.
- O espaço livre agora é conferido separadamente: D: para o
  primário, pasta de cópias para as cópias.
- Novo checkbox "Cópia do RAW (06)", ao lado de JPG (02) e
  vídeo (04).

# DX Ingest Eventos v1.2.0 — "quero tudo"

- **Splash sem borda branca:** a janela do splash agora usa cor-chave
  transparente no Windows, então só o círculo do logo aparece,
  sem o quadrado branco em volta. Se o sistema não suportar
  transparência, cai para fundo preto.
- **Staging — pasta só pronta pro editor:** os arquivos vão
  primeiro para `.staging` dentro da pasta do evento, fora das
  pastas de sincronização. Só depois da conferência eles são
  movidos (renomeados, rápidos, na mesma unidade) para as pastas
  finais, e então copiados para as pastas de cópia. O editor/sync
  nunca vê arquivo incompleto.
- **Verificação por hash (opcional):** checkbox "Verificação
  completa por hash". Quando ligada, confere o conteúdo (SHA-256)
  das cópias novas e, se um arquivo já existente tiver o mesmo
  tamanho mas conteúdo diferente (corrompido), ele é recopiado.
  Mais lenta, use principalmente para RAW/backup.
- **Alerta de par RAW/JPG:** na análise, avisa quantos JPG estão
  sem RAW e quantos RAW estão sem JPG (mesmo nome base).
- **Fila de cartões + perfis:** adicione vários cartões
  (origem + profissional) à fila e descarregue um atrás do outro,
  no mesmo evento. Profissionais, evento, pasta base e backup
  externo ficam salvos em `dx-ingest-config.json` ao lado do .exe,
  para não digitar tudo de novo no próximo evento.
- **Backup externo opcional (só RAW):** informe uma pasta base
  externa (ex.: `E:\Backup`) e o RAW vai também para lá, além
  do backup em D:. A cópia em D: protege contra apagar sem
  querer, não contra falha do HD D:.
- **Som + ejetar com segurança:** som de conclusão diferente
  de som de falha (Windows), e botão "Ejetar com segurança"
  que só libera após descarga sem falhas — ele abre a janela
  de remoção segura do Windows para escolher o cartão.
- Extensão nova: vídeo Insta360 `.insv`.

# DX Ingest Eventos v1.1.0

## Novidade da v1.1: logo e ícone

- Ao abrir, o app mostra um splash com o logo audiovisual completo
  (`#digaxiiiss`), que some sozinho em cerca de 1,5 segundo, sem
  exigir clique.
- O ícone do .exe e da janela é derivado do logo: o diafragma do
  logo + uma seta de descarga, em preto e branco, legível em
  tamanho pequeno.
- Como a integração do GitHub só empurra texto, os arquivos binários
  (PNG/ICO) NÃO vão ao repo: o `generate_assets.py` guarda o logo
  em base64 (texto) e recria `assets/logo.png`, `assets/icon.png`
  e `assets/icon.ico` no runner, antes do PyInstaller. O workflow
  já inclui esse passo.

# DX Ingest Eventos v1.0.0 — protótipo (base)

Programa Windows para descarga de cartões em eventos. Copia, nunca move.
Não apaga nem formata o cartão. Não sobe nada para o Drive por conta própria.

## O que ele faz

1. Você escolhe o cartão/pasta de origem, o evento (data + nome) e o profissional
   (ex.: `Fotografo_01`, `Cinegrafista_01`).
2. Clica em **Analisar cartão**: ele mostra quantos JPG, RAW e vídeos achou,
   quanto vai copiar (JPG e vídeo contam 2x, por causa da cópia) e quanto
   espaço livre há no destino.
3. Clica em **Descarregar**: ele copia para a estrutura abaixo e confere
   por tamanho ao final, gerando `relatorio-descarga.txt` dentro da pasta
   do evento.

```
D:\Eventos\<AAAA-MM-DD>_<Nome do evento>\
  01_Fotos_JPG_Sincronizar\<Profissional>\
  02_Fotos_JPG_Copia\<Profissional>\
  03_Videos_Sincronizar\<Profissional>\
  04_Videos_Copia\<Profissional>\
  05_RAW_Backup\<Profissional>\
  relatorio-descarga.txt
```

- JPG -> 01 + 02 (a 02 pode ser desligada na tela, se não quiser a cópia)
- Vídeo (MP4, MOV, MXF, MTS, M2TS, AVI, WMV, MKV) -> 03 + 04
- RAW (CR2, CR3, NEF, ARW, RAF, DNG, RW2, ORF e outros) -> só 05
- Arquivos de outro tipo são ignorados e contados como "Outros".
- Mesmo nome de arquivo de profissionais diferentes não se sobrescreve:
  fica em subpasta por profissional, e dentro da mesma pasta um nome
  repetido com conteúdo diferente ganha sufixo `_1`, `_2`...
- Se o arquivo já existir no destino com o mesmo tamanho, ele é pulado
  e registrado no relatório (a 2ª descarga do mesmo cartão não duplica).
- Só depois de conferir as pastas, ejete o cartão. Formatar é manual,
  fora do programa, de propósito.

## Como gerar o .exe (mesmo esquema do DX Downloader)

A integração do Muse não consegue criar repositórios no GitHub (erro 403),
então o passo 1 é manual, igual ao dos outros apps:

1. No GitHub, crie o repositório (sugestão: `dx-ingest-eventos`).
   Pode ser público ou privado, como preferir.
2. Me avise que criou. Eu subo o `app.py` e este LEIA-ME para a `main`.
3. No GitHub, crie o arquivo `.github/workflows/build-windows.yml`
   colando o conteúdo de `WORKFLOW-BUILD-WINDOWS.yml.txt` deste projeto.
   Esse commit dispara o build.
4. Quando o build ficar verde, baixe o artefato `dx-ingest-eventos`
   (arquivo `DXIngestEventos.exe`, portátil, sem instalar).
5. Na 1ª execução o Windows pode avisar "editor desconhecido"
   (SmartScreen, porque o .exe não é assinado). É o mesmo aviso do
   DX Downloader.
6. Se for testar uma versão nova, apague o .exe antigo antes — os
   artefatos têm sempre o mesmo nome.

## Teste recomendado antes de usar num evento real

1. Crie uma pasta de teste imitando um cartão, com 2 ou 3 JPG, 1 RAW
   e 1 vídeo pequeno.
2. No programa, mude a pasta base de destino para uma pasta de teste
   (não D: ainda) e faça a descarga.
3. Confira: pastas 01 a 05, subpasta do profissional, relatório,
   e rode de novo para ver que a 2ª vez só pula arquivos.
4. Só depois use com D: e com um cartão real — e confira o relatório
   antes de ejetar o cartão.

## Limites da v1 (de propósito)

- Verificação por tamanho, não por hash completo (rápido para vídeos
  grandes; um arquivo com mesmo nome e mesmo tamanho é tratado como
  já copiado).
- Sem renomeação, sem apagar foto ruim e sem upload para o Drive —
  isso continua com o editor.
- Sem detecção automática de cartão: você escolhe a pasta de origem.
- Windows apenas; a pasta base padrão é `D:\Eventos`, mas pode ser
  alterada na tela.
