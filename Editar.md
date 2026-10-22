# Editar

O menu fica à esquerda e o papel à direita. Tudo o que você muda aparece na hora, então dá para preencher e conferir ao mesmo tempo.

O menu não mostra mais tudo de uma vez. Ele segue o dossiê folha por folha: primeiro **Geral**, com o que vale para o pacote inteiro, depois a capa, a ordem, a linha do tempo e assim por diante. Em cada folha aparecem só os campos que estão nela.

![A estação: Geral à esquerda e o pacote em miniatura à direita](images/overview.jpg)

Na primeira vez, o OPORD abre com a **Serpente Negra** preenchida. Você pode escrever a operação do clã por cima dela ou clicar em **Novo dossiê** para começar do zero.

## O caminho mais curto

Se é a sua primeira operação, faça nesta ordem:

1. Clique em **Novo dossiê**, escolha o tipo (OPORD, comunicado, SITREP…) e marque as folhas que vão no pacote.
2. Em **Geral**, preencha a identidade do clã: nome, sigla e logo. Isso vale para todas as folhas, e fica para as próximas operações.
3. Clique em **Próxima** e vá folha por folha. Em cada uma, abra os blocos e preencha.
4. Use **Pré-visualizar** para ver o pacote inteiro antes de mandar.
5. Clique em **Exportar PDF** para mandar ao clã e em **JSON** para guardar uma cópia que dá para editar depois.

O resto desta página explica cada parte com mais calma.

## Não perca o que você fez

O navegador guarda um dossiê por vez. **Restaurar exemplo** apaga o que está aberto e coloca a Serpente Negra no lugar. **Novo dossiê** só troca quando você clica em **Criar dossiê**. Se desistir no meio, **Cancelar** volta para o que estava aberto.

Por isso, antes de trocar de operação, baixe o **JSON**. É com ele que você reabre a operação depois, em **Importar JSON**, no mesmo computador ou em outro. O **PDF** é o briefing pronto para distribuir. Guardando o PDF e o JSON de cada noite numa pasta, você tem o arquivo inteiro do clã.

| Botão | O que sai |
| --- | --- |
| Exportar PDF | O pacote inteiro, uma via para cada número de cópia |
| Exportar PNG | Um zip com a imagem de cada folha, no mesmo sentido do papel |
| Pré-visualizar | Abre o dossiê inteiro numa janela, sem o menu. Clique numa folha para voltar a editá-la |
| Imprimir | A4, retrato ou paisagem, com todas as folhas |
| JSON | O dossiê, para editar de novo |
| Importar JSON | Abre um arquivo desses |

Sobre as cópias: se você vai distribuir cinco vias numeradas, coloque 5 em **De**, na capa. O PDF sai com as cinco, de 01 a 05. **Cópia nº** só escolhe qual delas aparece na tela.

## O menu

Em cima do papel fica o **seletor de páginas**: Geral e depois cada folha do pacote, na ordem. Clique em qualquer uma para voltar e mudar o que quiser. No pé do menu, **Anterior** e **Próxima** fazem o mesmo caminho em sequência.

Cada folha tem os campos agrupados em blocos. Todos começam fechados, e embaixo do nome de cada um aparece o que tem dentro. Clique no nome para abrir.

Quando você clica num campo, o trecho dele **acende em dourado no papel**. Funciona ao contrário também: clique num pedaço da folha e o menu abre o bloco certo e põe o cursor no campo. Se aquele campo for do Geral, como o logo ou a classificação, o menu vai até lá. Clicar no logo de qualquer folha já abre o seletor de imagem.

![O campo com foco acende o trecho dele na folha](images/realce.jpg)

O menu também muda de tamanho. Arraste a borda direita dele para alargar ou estreitar, e dê dois cliques nela para voltar ao padrão. **◂ Recolher** esconde o menu, e **▸ Menu**, no canto do papel, traz ele de volta.

## Novo dossiê

O novo dossiê começa por duas perguntas.

**Qual é o tipo de documento?** É o nome que vai no papel e na capa. Os tipos aparecem em grupos:

| Grupo | Tipos |
| --- | --- |
| Ordens | OPORD, FRAGO, WARNORD, CONOPS |
| Comunicados | Comunicado, convocação, boletim |
| Relatórios | SITREP, AAR, intel |
| Folhas avulsas | CASEVAC, HVT, ORBAT |

![Primeiro passo: o tipo de documento](images/novo-tipo.jpg)

**Quais folhas entram?** Cada tipo já vem com as folhas que ele costuma ter, marcadas. As outras ficam logo abaixo, desmarcadas. A folha do próprio tipo não pode sair: um SITREP sem a folha SITREP não faz sentido. A miniatura ao lado mostra o pacote enquanto você marca.

| Tipo | Folhas que vêm marcadas |
| --- | --- |
| OPORD | Capa, OPORD, linha do tempo, escalação, ORBAT, mapa e intel |
| FRAGO | Capa, OPORD, linha do tempo e mapa |
| WARNORD | Capa, OPORD, linha do tempo e escalação |
| CONOPS | Capa, OPORD, linha do tempo, mapa e intel |
| Comunicado e boletim | Capa e comunicado |
| Convocação | Capa, comunicado e escalação |
| SITREP | Capa, SITREP e mapa |
| AAR | Capa, AAR, linha do tempo e mapa |
| Intel | Capa, intel, mapa e HVT |
| CASEVAC | Capa e CASEVAC |
| HVT | Capa, HVT e intel |
| ORBAT | Capa, ORBAT e escalação |

![Segundo passo: as folhas do pacote](images/novo-folhas.jpg)

Nas ordens (OPORD, FRAGO, WARNORD e CONOPS), esse passo também oferece um **modelo de missão**, que é opcional: assalto, defesa, comboio ou reconhecimento. O modelo marca as folhas daquele tipo de missão, e você ainda pode tirar ou pôr outras. Ao criar, o dossiê já vem com um roteiro para você reescrever: assunto, situação, intenção do comandante, execução, logística, ROE e os marcos da linha do tempo. O nome da operação fica vazio, para você preencher. **Nenhum** volta às folhas padrão do tipo.

Para trocar o tipo depois, crie outro dossiê. Assim o pacote não fica com folhas que eram do tipo anterior.

## Geral

É o que vale para o pacote inteiro. Enquanto você está no Geral, o papel mostra todas as folhas em miniatura. Clique numa miniatura para editar aquela folha, ou na faixa de classificação para abrir o bloco Classificação.

O tamanho das miniaturas fica na pílula do canto inferior direito, com **−**, **+** e o slider. O alfinete prende a pílula no topo do papel, para ela acompanhar a rolagem. Clique de novo para soltar. O OPORD lembra da sua escolha.

### Identidade do clã

Aqui entra o que faz o papel ser do seu clã, e não de um clã qualquer. Como isso se repete nas folhas, fica tudo num lugar só. Preenchido uma vez, vale para as próximas operações também.

| Campo | Onde aparece |
| --- | --- |
| Nome da unidade / clã | Na capa e no cabeçalho de cada folha |
| Sigla | Ao lado do nome, em todas as folhas. Também no selo e no patch quando eles não têm imagem, e no REL TO |
| Lema | Embaixo do nome, na capa |
| Logo do clã | Na capa, no cabeçalho e, se você quiser, na assinatura |
| Distintivo / patch | No canto do cabeçalho |

Para as imagens, arraste o arquivo até a área pontilhada ou use **Escolher arquivo**.

### Classificação

**Classificação** muda a cor da capa, das faixas e da marca d'água. Os nomes seguem os graus brasileiros, e o seletor mostra o equivalente da OTAN entre parênteses:

| No papel | Equivalente OTAN |
| --- | --- |
| OSTENSIVO | UNCLASSIFIED |
| RESERVADO | RESTRICTED |
| CONFIDENCIAL | CONFIDENTIAL |
| SECRETO | SECRET |
| ULTRA-SECRETO | TOP SECRET |

As quatro capas coloridas estão em [Folhas](Folhas#capa).

**Restrições / caveats** são as marcas de quem pode ler o papel. Elas aparecem no cabeçalho e no rodapé: EYES ONLY, NOFORN, ORCON e WNINTEL. **REL TO** diz para quem o documento foi liberado. Com o campo vazio, ele usa a sigla do clã, como `REL TO FALCÃO`, e acompanha se a sigla mudar. Escreva outro nome só quando for liberar para outro grupo.

### Papel

**Sentido** é retrato ou paisagem. O PDF e o PNG saem no sentido que você escolher.

**Idioma do papel** pode ser Português ou English. Muda os rótulos impressos.

**Furos na folha** desenha os três furos de fichário na lateral. No retrato, a folha é dividida em três partes iguais, com um furo no meio de cada. Se desligar, a folha sai lisa.

### Folhas do pacote

**No pacote** mostra as folhas que já estão no dossiê. O botão de cada uma tira aquela folha. **Adicionar folha** acrescenta uma que ainda não está e já abre ela para você preencher.

Embaixo vem a ordem das folhas. As setas mudam a posição, e clicar no nome abre a folha.

**+ Página em branco** cria uma folha com faixa, marca d'água e o logo. Ela é a única com título livre. Tem também **Linha menor** e **Texto**, e se marcar **Pautada** ganha linhas para anotar na mesa.

## Capa

### Operação e emissão

**Nome da operação** e **codinome**. O nome aparece na capa e no título de várias folhas, no formato `OP. SERPENTE NEGRA`. No comunicado, a capa mostra o assunto do comunicado.

**Controle e emissão** junta o número da cópia, o total de vias (**De**), o número de controle, o DTG de emissão e o local. O DTG é o grupo data-hora no formato militar. **Carimbar DTG agora** preenche com a hora atual em Zulu. O DTG e o local também saem no cabeçalho das outras folhas.

### Marca d'água

A marca d'água vale para todas as folhas do pacote.

![Seletor da marca d'água](images/marca-seletor.jpg)

**Marca d'água** pode ser:

- Nenhuma
- Texto grande na diagonal
- Mosaico repetido

Se o **Texto da marca d'água** ficar vazio, entra o nome da classificação (CONFIDENCIAL, SECRETO…).

**Figura por baixo** pode ser:

- Nenhuma
- O logo do clã, o mesmo do Geral
- Outra imagem, só para a marca d'água

A figura fica grande e clarinha no centro da folha, por baixo do texto. **Texto confidencial por cima** coloca a palavra grande na diagonal em cima da figura. **Cor do texto** usa a cor da classificação ou outra, se você quiser combinar com o logo.

### Carimbos

Cada carimbo aparece com uma caixa, o nome e a folha onde ele cai (capa, OPORD, anexo de intel ou todas). Marque a caixa para ligar o carimbo: aí ele abre os campos para editar. Desmarcado, ele fica fechado e some da folha.

![Carimbos: só o ligado abre os campos](images/marca-seletor-aberto.jpg)

**Termo em inglês** escolhe CLASSIFIED, UNCLASSIFIED, RESTRICTED, CONFIDENTIAL, SECRET ou TOP SECRET. **Outro texto** e **Texto do carimbo** aceitam qualquer palavra. **Linha de baixo** é a linha menor do carimbo. No carimbo CÓPIA, essa linha é o número da via.

## Ordem

A ordem tem duas folhas e segue as cinco partes clássicas (SMEAC): situação, missão, execução, logística e comando.

A **OPORD 1/2** traz o cabeçalho de mensagem (número da ordem, assunto, origem, destino, cópia para, precedência, hora-H, fuso, AO, grid, carta e terreno) e as três primeiras partes:

1. **Situação:** forças inimigas, forças amigas, destacamentos, tempo e terreno, e **considerações civis** (vila habitada, prédios protegidos, toque de recolher). Embaixo do inimigo cabe a **linha de ação provável do inimigo**: o que ele deve fazer quando houver contato. Ela só aparece se você preencher.
2. **Missão:** quem, o quê, quando, onde e para quê.
3. **Execução:**
   - **Intenção do comandante:** para que serve a operação e como ela deve terminar. É o que o grupo segue quando o plano não der certo.
   - Conceito.
   - Tarefas.
   - Coordenação.

A **OPORD 2/2** traz o resto:

4. **Logística.**
5. **Comando e comunicações:** posição do comandante e do posto de comando, a tabela de redes (nome, frequência e indicativo), desafio, senha, **senha corrida** e sucessão de comando.

No bloco **Sinais** entram os sinais visuais e a pirotecnia (o que quer dizer cada cor de fumaça ou de flare), os sinais de reconhecimento e as **palavras-código**, uma por linha, como `JACKPOT` = HVT capturado. **+ Palavra-código** acrescenta outra. Na folha, só sai o que estiver preenchido.

Depois vêm as **ROE**, as regras de engajamento, e o **fechamento**:

- **ACUSAR RECEBIMENTO**, ligado por padrão, pede que cada destinatário confirme que recebeu a ordem.
- A assinatura.
- Os **anexos**, que saem sozinhos das folhas do pacote, com letras A, B, C… na ordem de Geral. Os mapas viram um anexo só, e os cartões de HVT também. A capa, o comunicado, o SITREP e o AAR são documentos à parte e ficam fora da lista. O anexo de intel usa a letra que recebeu na lista.
- A **distribuição**: para quem vai cada via.

## Assinatura

Toda folha que assina tem o bloco **Assinatura**: o comunicado, a OPORD 2/2, o SITREP, o AAR, o ORBAT, a escalação e o CASEVAC.

![O bloco Assinatura e a assinatura na folha](images/assinatura.jpg)

**Comandante, posto, indicativo e função** saem embaixo da linha.

**Ao lado da assinatura** pode ser:

- O logo do clã, que é o padrão
- A insígnia da patente de quem assina, um pin de gola pelo código OTAN, ou um pin que o seu clã enviou
- Uma foto do signatário, como o avatar do jogo

**Assinatura** é o que vai em cima da linha:

- Nenhuma, só a linha
- O nome numa letra cursiva, com 15 estilos para escolher. Vazio, usa o nome do signatário
- Uma imagem da sua assinatura. Assine num papel branco, fotografe e recorte. PNG com fundo transparente fica melhor

**Repetir a mesma assinatura em todas as folhas que assinam** vem marcada. Assim, mudar numa folha muda em todas. Desmarque numa folha para ela ter uma assinatura própria, como um SITREP assinado por outra pessoa. Ela começa como cópia da comum. Marque de novo para voltar a usar a comum.

As insígnias seguem o código de patentes da OTAN: praças de OR-1 a OR-9, oficiais técnicos de WO-1 a WO-5, aspirante OF-D e oficiais de OF-1 a OF-10. Por que o código e não o desenho de um país? Porque o código serve para qualquer clã e qualquer jogo. Primeiro você escolhe a **Força**: Exército, Marinha ou Força Aérea. O pin é o mesmo, muda só o nome. O OF-2 é Capitão no Exército e Capitão-Tenente na Marinha, e em inglês sai Captain e Lieutenant, conforme o idioma do papel. Se você ainda não escreveu o posto, ele vem junto com a insígnia.

O desenho é genérico, feito pelo próprio OPORD. As praças levam divisas e os oficiais técnicos uma barra. Os oficiais levam estrelas de quatro pontas, com barra embaixo de major a coronel, e os generais estrelas de cinco.

O seu clã tem as próprias insígnias? Use **Pins do clã**. O botão **+ Enviar** sobe um ou vários de uma vez, e PNG com fundo transparente fica melhor. Os pins ficam guardados no dossiê e no JSON, e servem para todas as assinaturas. Dê um nome a cada um. Ele vira o posto, se o campo estiver vazio.

As listas de insígnias e de letras começam fechadas, mostrando o que está escolhido. Clique no nome para abrir.

## As outras folhas

Cada folha tem os blocos dela. A imagem de cada uma está em [Folhas](Folhas).

| Folha | O que preencher |
| --- | --- |
| Comunicado / convocação | Número, origem, audiência, assunto, texto, determinações, vigência e distribuição. Para a noite de jogo: apresentação, comparecimento, servidor, ponto de reunião, mods, slotting e uniforme |
| Linha do tempo | Hora-H e fuso. Depois, uma marca por linha (`H-30`, `H`, `EXFIL`), com DTG e o que acontece |
| Escalação | Elemento, vaga, indicativo e o nome de quem joga |
| SITREP | Origem, destino, período, inimigo, forças amigas, situação própria, pendências e intenção |
| AAR | DTG, local, baixas e BDA (a avaliação do dano causado). Depois: o que aconteceu, o que manter (o que funcionou), o que melhorar (o que falhou) e as lições |
| AAR — execução | Entra sozinha quando há marcos na linha do tempo, mapas de LZ, PZ ou objetivo, elementos no ORBAT ou ações. A hora real de cada marco, a situação de cada objetivo, as baixas de cada elemento e as ações para a próxima |
| ORBAT | Uma linha por elemento: escalão, designação, indicativo, chefe, efetivo e tarefa |
| HVT | Um cartão por alvo: retrato, nome, alias, CAPTURE / KILL / WANTED, função, nacionalidade, grid, último avistamento, descrição, armamento, associados e orientação. **+ Cartão de HVT** cria outra folha |
| CASEVAC (9 linhas) | Local do PZ, frequência, precedência dos pacientes, equipamento, tipo, segurança, marcação, nacionalidade e terreno. Cada campo já diz qual é a linha |
| Anexo de intel | Até quatro placas por folha: imagem, legenda, grid, fonte, DTG e o texto do carimbo daquela placa. A quinta abre outra folha |

**AAR — execução.** A hora real aceita o DTG inteiro (`230204ZSEP26`) ou só a hora (`0204`). A folha calcula a diferença para o planejado (`+4 min`, `no horário`) e pinta o atraso de vermelho. Os objetivos podem estar cumpridos, parciais ou não cumpridos.

Em **Baixas por elemento**, cada linha do ORBAT recebe KIA, WIA e o estado ACE: verde, âmbar ou vermelho. Em **Ações para a próxima**, cada lição vira uma ação de manter ou de melhorar, com um responsável, para quem vai cobrar na próxima noite. **+ Ação** acrescenta outra.

**Carimbo das fotos.** O **Texto do carimbo** no topo do anexo vale para todas as placas que não têm texto próprio. **Carimbo nas fotos** desligado esconde todos.

## Mapas

Em **Adicionar folha**, no Geral, ligue **Mapa**. Cada lugar vira uma folha: o mapa geral numa, o LZ mais de perto noutra, depois o PZ e o objetivo. **+ Outro mapa** acrescenta a próxima, e **Remover este mapa** tira a folha aberta.

No exemplo, PZ quer dizer Pickup Zone, o ponto onde a aeronave busca o grupo. LZ é onde ela deixa o grupo. Se o seu clã fala EZ, é só mudar o nome do lugar.

| Campo | Exemplo |
| --- | --- |
| Nome do lugar | `LZ HAWK`. É o título da folha e também nomeia a linha do objetivo no AAR |
| Legenda da folha | `Clareira oeste · H-30` |
| Tipo do mapa | Área, LZ, PZ, Objetivo ou Outro |
| Imagens | Zoom e drone, ou uma imagem só |
| Zoom do mapa | O mapa do jogo, bem perto daquele ponto. Com as duas imagens, fica à esquerda |
| Legenda do zoom | `Zoom`, `Mapa`, `Foto` ou outro texto |
| Vista de drone | A foto aérea do mesmo ponto. Com as duas imagens, fica à direita |
| Legenda do drone | `Drone` ou outro texto |
| Localização no grid | `166127` |
| Azimute após o desembarque | Só no LZ. `090 — leste, para o complexo` |
| Marcação | Só no PZ. `Fumaça verde + IR strobe` |
| Proa de decolagem | Só no PZ. `270 — vento de 270` |
| Direção de entrada | Só no objetivo. `Face noroeste, junto à rodovia` |
| Pontos de referência | Clareira, trilha, prédio, estrada |
| Observações da região | Luz, vento, o que não atravessar |

**Tipo do mapa** decide quais notas aparecem embaixo da imagem. Grid, pontos de referência e observações entram em todos os tipos. O resto depende do tipo, como a tabela mostra.

**Uma imagem, maior** mostra só o zoom ou só o drone, o que você escolher em **Qual imagem**. No retrato, essa imagem ocupa até metade da folha. Com as duas, elas ficam lado a lado, do mesmo tamanho.

**Grade por cima do mapa** desenha uma grade sobre o zoom. Se o print do jogo já tem a grade, deixe desligada. Ligada, **Colunas** e **Linhas** definem o tamanho da malha.

**Página inteira** só funciona na paisagem. A imagem ocupa todo o espaço embaixo do cabeçalho e das faixas, e as notas não aparecem.
