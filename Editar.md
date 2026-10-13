# Editar

O formulário fica à esquerda e o papel à direita. Tudo o que você muda aparece na hora, então dá para ir preenchendo e conferindo ao mesmo tempo. O zoom mexe só na tela, não no papel.

![A estação, com a capa ao lado do formulário](images/overview.jpg)

Na primeira vez, o OPORD abre com a **Serpente Negra** preenchida. Você pode escrever a operação do clã por cima dela ou clicar em **Novo dossiê** para começar do zero, só com a capa.

## O caminho mais curto

Se é a sua primeira operação, faça nesta ordem:

1. Em **Identidade do clã**, coloque o nome, a sigla e o logo. Isso vale para todas as folhas.
2. Em **Documento**, escolha a classificação e um **Modelo pronto**. O modelo já liga as folhas que aquele tipo de missão costuma ter.
3. Preencha **Missão** e o **Corpo (SMEAC)**. É o texto da ordem.
4. Acrescente mapas, fotos e o que mais precisar em **Adicionar modelo**.
5. Clique em **Exportar PDF** para mandar ao clã e em **JSON** para guardar uma cópia que dá para editar depois.

O resto desta página explica cada parte com mais calma.

## Não perca o que você fez

O navegador guarda um dossiê por vez. **Novo dossiê** e **Restaurar exemplo**, lá no fim do formulário, apagam o que está aberto e colocam outro no lugar.

Por isso, antes de trocar de operação, baixe o **JSON**. É com ele que você reabre a operação depois, em **Importar JSON**, no mesmo computador ou em outro. O **PDF** é o briefing pronto para distribuir. Guardando o PDF e o JSON de cada noite numa pasta, você tem o arquivo inteiro do clã.

| Botão | O que sai |
| --- | --- |
| Exportar PDF | O pacote inteiro, uma via para cada número de cópia |
| Exportar PNG | Um zip com a imagem de cada folha, no mesmo sentido do papel |
| Imprimir | A4, retrato ou paisagem, como está na tela |
| JSON | O dossiê, para editar de novo |
| Importar JSON | Abre um arquivo desses |

Sobre as cópias: se você vai distribuir cinco vias numeradas, coloque 5 em **De**. O PDF sai com as cinco, de 01 a 05. **Cópia nº** só escolhe qual delas aparece na tela.

## Identidade do clã

Aqui entra o que faz o papel ser do seu clã, e não de um clã qualquer.

| Campo | Onde aparece |
| --- | --- |
| Nome da unidade / clã | Na capa e no cabeçalho de cada folha |
| Sigla | Ao lado do nome, em todas as folhas. Também vai no selo e no patch quando eles não têm imagem |
| Lema | Embaixo do nome, na capa |
| Logo do clã | Na capa, no cabeçalho e na assinatura |
| Distintivo / patch | No canto do cabeçalho, nas folhas que levam o distintivo |

Para as imagens, arraste o arquivo até a área pontilhada ou use **Escolher arquivo**.

## Documento

**Tipo** é o nome que vai no papel: OPORD, FRAGO, WARNORD, CONOPS, comunicado, convocação, boletim, SITREP, AAR, CASEVAC, HVT, ORBAT ou intel. Quando você escolhe um tipo, a folha dele já entra no pacote.

**Classificação** muda a cor da capa, das faixas e da marca d'água. Os nomes seguem os graus brasileiros, e a tabela mostra o equivalente da OTAN:

| No papel | Equivalente OTAN |
| --- | --- |
| OSTENSIVO | UNCLASSIFIED |
| RESERVADO | RESTRICTED |
| CONFIDENCIAL | CONFIDENTIAL |
| SECRETO | SECRET |
| ULTRA-SECRETO | TOP SECRET |

As quatro capas coloridas estão em [Folhas](Folhas#capa).

**Sentido** é retrato ou paisagem. O PDF e o PNG saem no sentido que você escolher.

**Furos na folha** desenha os três furos de fichário na lateral. No retrato, a folha é dividida em três partes iguais, com um furo no meio de cada. Se desligar, a folha sai lisa.

**Idioma do papel** pode ser Português ou English. Muda os rótulos impressos e o texto que o modelo pronto escreve.

**Modelo pronto** preenche o nome, o assunto, a hora, a área e o corpo da ordem com um roteiro daquele tipo de missão, e liga as folhas da tabela abaixo. O logo do clã não muda.

| Modelo | Folhas que liga |
| --- | --- |
| Assalto | Capa, OPORD, linha do tempo, escalação, ORBAT |
| Defesa | As mesmas do assalto |
| Comboio | As do assalto, mais o CASEVAC |
| Reconhecimento | Capa, OPORD, linha do tempo, intel, SITREP |

**Restrições / caveats** são as marcas de quem pode ler o papel. Elas aparecem no cabeçalho e no rodapé: EYES ONLY, NOFORN, ORCON e WNINTEL. **REL TO** fica na mesma faixa e diz para quem o documento foi liberado. O nome ao lado dele você pode editar, e ele começa com a sigla do clã, como `REL TO FALCÃO`.

**Nº de controle** vai na capa, ao lado do número da cópia.

**No pacote** mostra as folhas que já estão no dossiê. O botão ao lado de cada uma tira aquela folha. Para acrescentar uma que ainda não está, use **Adicionar modelo**.

### Ordem e títulos

Cada folha ligada tem o campo **Título nesta folha**. Deixe vazio para usar o nome de sempre, ou escreva outro. **Subir** e **Descer** mudam a posição da folha no pacote.

**+ Página em branco** cria uma folha com faixa, marca d'água e o logo, que entra antes das fotos. Ela tem **Título**, **Linha menor** e **Texto**. Se marcar **Pautada**, ganha linhas para anotar na mesa. **Remover página** apaga essa folha.

## Origem, destino e tempo

É o cabeçalho de mensagem da ordem: origem (FROM), destino (TO), com cópia para (CC), precedência (FLASH, IMEDIATO, PRIORIDADE ou ROTINA), DTG de emissão, local, número da ordem, carta ou mapa usado e fuso. O DTG é o grupo data-hora no formato militar. A hora-H da missão aparece na linha do tempo, junto com o fuso.

## Missão

Nome da operação, codinome, assunto, hora-H, área de operações, grid e terreno. O nome aparece no título de várias folhas, no formato `OP. SERPENTE NEGRA`.

## Corpo da ordem

A seção **Corpo (SMEAC)** é o texto da ordem. SMEAC são as cinco partes clássicas: situação, missão, execução, apoio (logística) e comando. As redes e as regras de engajamento saem na segunda página, junto com a assinatura.

1. Situação: forças inimigas, forças amigas, destacamentos, tempo e terreno
2. Missão: quem, o quê, quando, onde e para quê
3. Execução: conceito, tarefas e coordenação
4. Logística
5. Comando e comunicações
6. **ROE**, as regras de engajamento

**Comando e redes** preenche a assinatura e a tabela de rádio dessa segunda página: comandante, posto, indicativo, função, uma linha por rede (nome, frequência e indicativo), desafio, senha e a sucessão de comando.

## As outras folhas

Cada seção do formulário tem o mesmo nome da folha que ela preenche. A imagem de cada uma está em [Folhas](Folhas).

| Seção | O que preencher |
| --- | --- |
| Comunicado / convocação | Número, audiência, assunto, texto, determinações, vigência e distribuição. Para a noite de jogo: apresentação, comparecimento, servidor, ponto de reunião, mods, slotting e uniforme |
| SITREP | Período, inimigo, forças amigas, situação própria, pendências e intenção |
| AAR | O que aconteceu, o que funcionou, o que falhou, lições, o que manter, o que melhorar, baixas e BDA (a avaliação do dano causado) |
| CASEVAC (9 linhas) | Local do PZ, frequência, precedência dos pacientes, equipamento, tipo, segurança, marcação, nacionalidade e terreno. Cada campo já diz qual é a linha |
| HVT | Um cartão por alvo: retrato, nome, alias, CAPTURE / KILL / WANTED, função, nacionalidade, grid, último avistamento, descrição, armamento, associados e orientação |
| ORBAT | Uma linha por elemento: escalão, designação, indicativo, chefe, efetivo e tarefa |
| Linha do tempo | Marca (`H-30`, `H`, `EXFIL`), DTG e o que acontece. O **+** acrescenta outra marca |
| Escalação | Elemento, vaga, indicativo e o nome de quem joga |
| Anexo de intel | Uma placa por foto: imagem, legenda, grid, fonte, DTG e o texto do carimbo daquela placa |

Sobre o carimbo das fotos: o **Texto do carimbo** no topo do anexo vale para todas as placas que não têm texto próprio. **Carimbo nas fotos** desligado esconde todos. Se o texto ficar vazio no topo e na placa, aquela placa sai sem carimbo.

## Mapas

Em **Adicionar modelo**, ligue **Mapa**. Cada lugar vira uma folha: o mapa geral numa, o LZ mais de perto noutra, depois o PZ e o objetivo. **+ Outro mapa** acrescenta a próxima.

No exemplo, PZ quer dizer Pickup Zone, o ponto onde a aeronave busca o grupo. LZ é onde ela deixa o grupo. Se o seu clã fala EZ, é só mudar o título da folha.

| Campo | Exemplo |
| --- | --- |
| Título | `LZ HAWK` |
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

**Imagens** em **Uma imagem, maior** mostra só o zoom ou só o drone, o que você escolher em **Qual imagem**. No retrato, essa imagem ocupa até metade da folha. Com as duas, elas ficam lado a lado, do mesmo tamanho.

**Legenda do zoom** e **Legenda do drone** oferecem Zoom, Drone, Mapa e Foto. **Outra** deixa você escrever o que quiser. Se ficar vazio, sai Zoom e Drone.

**Grade por cima do mapa** desenha uma grade sobre o zoom. Se o print do jogo já tem a grade, deixe desligada. Ligada, **Colunas** e **Linhas** definem o tamanho da malha.

**Página inteira** só funciona na paisagem. A imagem ocupa todo o espaço embaixo do cabeçalho e das faixas, e as notas não aparecem. Se as duas imagens estiverem ligadas, fica o zoom. No retrato, a opção não muda nada. Para uma imagem maior no retrato, use uma imagem só.

**Remover mapa** tira aquela folha.

## Carimbos e marca d'água

A marca d'água vale para todas as folhas do pacote.

![Seletor da marca d'água, com o texto na diagonal e os carimbos](images/marca-seletor.jpg)

**Marca d'água** pode ser:

- Nenhuma
- Texto grande na diagonal
- Mosaico repetido

Se o **Texto da marca d'água** ficar vazio, entra o nome da classificação (CONFIDENCIAL, SECRETO…).

**Figura por baixo** pode ser:

- Nenhuma
- O logo do clã, o mesmo da identidade
- Outra imagem, só para a marca d'água

A figura fica grande e clarinha no centro da folha, por baixo do texto. O logo pequeno da capa e do cabeçalho continua onde estava.

![Figura por baixo como outra imagem, com a cor do texto escolhida](images/marca-seletor-aberto.jpg)

**Texto confidencial por cima** coloca a palavra grande na diagonal em cima da figura. Desligado, fica só a figura. O mosaico, se você escolheu, continua do mesmo jeito.

**Cor do texto** usa a cor da classificação ou outra cor, se você quiser combinar com o logo.

Embaixo da marca d'água ficam os carimbos: EYES ONLY, CÓPIA, DESTROY AFTER ACTION e outros. Cada um diz em qual folha cai (capa, OPORD, anexo de intel ou todas). Ligue o chip para carimbar aquela folha.

**Termo em inglês** escolhe CLASSIFIED, UNCLASSIFIED, RESTRICTED, CONFIDENTIAL, SECRET ou TOP SECRET. **Outro texto** e **Texto do carimbo** aceitam qualquer palavra, em português ou em inglês. **Linha de baixo** é a linha menor do carimbo, como CONFIDENTIAL embaixo de CONFIDENCIAL. No carimbo CÓPIA, essa linha é o número da via.

O carimbo oval começa escrito CONFIDENCIAL, seja qual for a classificação. Quem muda de cor com a classificação são as faixas.
