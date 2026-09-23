# Editar

O formulário fica à esquerda e o papel à direita. O que você muda aparece na hora. O zoom só afeta a tela.

![A estação, com a capa ao lado do formulário](images/overview.jpg)

A primeira abertura traz a **Serpente Negra**. Para a operação do clã, use os campos por cima ou comece um **Novo dossiê**, que abre só com a capa.

## O que guardar

Neste navegador fica um dossiê. **Novo dossiê** e **Restaurar exemplo**, no fim do formulário, substituem o que está aberto.

Antes de trocar, baixe o **JSON**. Ele reabre a operação em **Importar JSON**, neste computador ou em outro. O **PDF** é o briefing pronto para a pasta do clã. Uma pasta com o PDF e o JSON de cada noite é o arquivo.

| Botão | O que sai |
| --- | --- |
| Exportar PDF | O pacote inteiro, uma via para cada número de cópia |
| Exportar PNG | Um zip com a imagem de cada folha, no mesmo sentido do papel |
| Imprimir | A4, retrato ou paisagem, como está na tela |
| JSON | O dossiê editável |
| Importar JSON | Abre um arquivo desses de novo |

**Cópia nº** é a via que você está vendo. **De** é o total. A exportação numera de 01 até esse total.

## Identidade do clã

| Campo | Onde aparece |
| --- | --- |
| Nome da unidade / clã | Capa e cabeçalho de cada folha. Um campo só |
| Sigla | Ao lado do nome, em todas as folhas. Também no selo e no patch, quando não há imagem |
| Lema | Sob o nome, na capa |
| Logo do clã | Capa, cabeçalho e assinatura |
| Distintivo / patch | Canto do cabeçalho, nas folhas que levam o distintivo |

Solte a imagem na área pontilhada ou use **Escolher arquivo**.

## Documento

**Tipo** escolhe o nome do papel: OPORD, FRAGO, WARNORD, CONOPS, comunicado, convocação, boletim, SITREP, AAR, CASEVAC, HVT, ORBAT ou intel. Escolher um tipo também liga a folha correspondente.

**Classificação** muda a cor da capa, das faixas e da marca d'água.

| No papel | Equivalente NATO |
| --- | --- |
| OSTENSIVO | UNCLASSIFIED |
| RESERVADO | RESTRICTED |
| CONFIDENCIAL | CONFIDENTIAL |
| SECRETO | SECRET |
| ULTRA-SECRETO | TOP SECRET |

As quatro capas coloridas estão em [Folhas](Folhas#capa).

**Sentido:** Retrato ou Paisagem. O PDF e o PNG saem nesse tamanho.

**Furos na folha** liga os três furos da lombada. No retrato, a folha se divide em três faixas iguais e cada furo fica no centro da sua faixa. Desligado, a folha sai lisa.

**Idioma do papel:** Português ou English. Mudam os rótulos impressos e o texto que um modelo pronto escreve.

**Modelo pronto** troca o nome, o assunto, a hora, a área e o corpo da ordem pelo roteiro daquele tipo, e liga as folhas da tabela. O logo do clã fica.

| Modelo | Folhas que liga |
| --- | --- |
| Assalto | Capa, OPORD, linha do tempo, escalação, ORBAT |
| Defesa | As mesmas do assalto |
| Comboio | As do assalto, mais o CASEVAC |
| Reconhecimento | Capa, OPORD, linha do tempo, intel, SITREP |

**Restrições / caveats** entram no cabeçalho e no rodapé: EYES ONLY, NOFORN, ORCON e WNINTEL. **REL TO** entra na mesma faixa. O nome ao lado é editável e começa com a sigla do clã, como `REL TO FALCÃO`.

**Nº de controle** vai na capa, ao lado da cópia.

**No pacote** lista o que já está no dossiê. O botão tira a folha. **Adicionar modelo** coloca uma folha que ainda não está.

### Ordem e títulos

Em **Ordem e títulos**, cada folha ligada tem **Título nesta folha**. Vazio deixa o nome de sempre. **Subir** e **Descer** mudam o lugar dela no pacote.

**+ Página em branco** cria uma folha com faixa, marca d'água e o logo. Ela entra antes das fotos. Os campos são **Título**, **Linha menor** e **Texto**. **Pautada** desenha linhas para anotar na mesa. **Remover página** tira essa folha.

## Origem, destino e tempo

Origem (FROM), destino (TO), info (CC), precedência (FLASH, IMEDIATO, PRIORIDADE, ROTINA), DTG de emissão, local, número da ordem, carta / mapa e fuso. A hora-H da missão aparece na linha do tempo junto com o fuso.

## Missão

Nome da operação, codinome, assunto, hora-H, área de operações, grid e terreno. O nome entra no título de várias folhas, no formato `OP. SERPENTE NEGRA`.

## Corpo da ordem

A seção **Corpo (SMEAC)** alimenta a ordem. As redes e as regras de engajamento saem na segunda página, com a assinatura.

1. Forças inimigas, forças amigas, destacamentos, tempo e terreno
2. Missão: quem, o quê, quando, onde, para quê
3. Conceito, tarefas e coordenação
4. Logística
5. Comando e comunicações
6. **ROE**

**Comando e redes** alimenta a assinatura e a tabela de redes dessa página: comandante, posto, indicativo, função, uma linha por rede (nome, frequência, indicativo), desafio, senha e sucessão.

## As outras folhas

O nome da seção no formulário é o nome da folha. A imagem de cada uma está em [Folhas](Folhas).

| Seção | O que preencher |
| --- | --- |
| Comunicado / convocação | Número, audiência, assunto, texto, determinações, vigência, distribuição. Para a noite de jogo: apresentação, comparecimento, servidor, ponto de reunião, mods, slotting, uniforme |
| SITREP | Período, inimigo, forças amigas, situação própria, pendências, intenção |
| AAR | O que aconteceu, o que funcionou, o que falhou, lições, manter, melhorar, baixas, BDA |
| CASEVAC (9 linhas) | Local do PZ, frequência, precedência dos pacientes, equipamento, tipo, segurança, marcação, nacionalidade, terreno. O rótulo de cada linha está no campo |
| HVT | Um cartão por alvo: retrato, nome, alias, CAPTURE / KILL / WANTED, função, nacionalidade, grid, último avistamento, descrição, armamento, associados, orientação |
| ORBAT | Uma linha por elemento: escalão, designação, indicativo, chefe, efetivo, tarefa |
| Linha do tempo | Marca (`H-30`, `H`, `EXFIL`), DTG e o que acontece. **+** acrescenta uma marca |
| Escalação | Elemento, vaga, indicativo e o nome de quem joga |
| Anexo de intel | Uma placa por foto: imagem, legenda, grid, fonte, DTG e o texto do carimbo daquela placa. **Texto do carimbo** no topo vale para as placas sem texto próprio. **Carimbo nas fotos** esconde todos. Vazio nos dois some o carimbo |

## Mapas

Em **Adicionar modelo**, ligue **Mapa**. Cada lugar é uma folha: o mapa geral numa, o LZ mais fechado noutra, o PZ e o objetivo nas seguintes. **+ Outro mapa** acrescenta a próxima.

| Campo | Exemplo |
| --- | --- |
| Título | `LZ HAWK` |
| Legenda da folha | `Clareira oeste · H-30` |
| Tipo do mapa | Área, LZ, PZ, Objetivo ou Outro |
| Imagens | Zoom e drone, ou uma imagem só |
| Zoom do mapa | O mapa do jogo, mais fechado naquele ponto. Com as duas, fica à esquerda |
| Legenda do zoom | `Zoom`, `Mapa`, `Foto` ou outro texto |
| Vista de drone | A foto aérea do mesmo ponto. Com as duas, fica à direita |
| Legenda do drone | `Drone`, ou outro texto |
| Localização no grid | `166127` |
| Azimute após o desembarque | Só no LZ. `090 — leste, para o complexo` |
| Marcação | Só no PZ. `Fumaça verde + IR strobe` |
| Proa de decolagem | Só no PZ. `270 — vento de 270` |
| Direção de entrada | Só no objetivo. `Face noroeste, junto à rodovia` |
| Pontos de referência | Clareira, trilha, prédio, via |
| Observações da região | Luz, vento, o que não cruzar |

**Tipo do mapa** escolhe o que aparece embaixo da imagem. Área e Outro levam grid, referências e observações. O LZ acrescenta o azimute após o desembarque. O PZ troca esse azimute pela marcação e pela proa de decolagem. O objetivo leva a direção de entrada.

**Imagens** em **Uma imagem, maior** deixa só o zoom ou só o drone, o que estiver em **Qual imagem**. No retrato, essa figura ocupa até metade da folha. Com as duas, elas ficam lado a lado, no mesmo tamanho.

**Legenda do zoom** e **Legenda do drone** escolhem Zoom, Drone, Mapa ou Foto. **Outra** abre o texto livre. Vazio usa Zoom e Drone.

**Grade por cima do mapa** desenha uma grade no zoom. Se o print do jogo já veio quadriculado, deixe desligada. Com ela ligada, **Colunas** e **Linhas** definem a malha.

**Página inteira** vale no modo paisagem. A imagem ocupa o resto da folha, embaixo do cabeçalho e das faixas. As notas saem. Se as duas imagens estão ligadas, entra o zoom. No retrato, a opção não muda a folha: use uma imagem só.

PZ, no exemplo, é Pickup Zone: o ponto onde a aeronave busca o grupo. LZ é onde ela desembarca. Para escrever EZ no papel, mude o título da folha.

**Remover mapa** tira aquela folha.

## Carimbos e marca d'água

A marca vale para todas as folhas.

![Seletor da marca d'água, com o texto na diagonal e os carimbos](images/marca-seletor.jpg)

**Marca d'água**

- Nenhuma
- Texto grande na diagonal
- Mosaico repetido

**Texto da marca d'água** vazio usa a classificação (CONFIDENCIAL, SECRETO…).

**Figura por baixo**

- Nenhuma
- Logo do clã, o mesmo da identidade
- Outra imagem, só para a marca

A figura fica grande e clara, no centro, por baixo do texto. O logo pequeno da capa e do cabeçalho continua no lugar.

![Figura por baixo como outra imagem, com a cor do texto escolhida](images/marca-seletor-aberto.jpg)

**Texto confidencial por cima** deixa a palavra grande na diagonal sobre a figura. Desligado, fica só a figura. O mosaico, quando escolhido, continua à parte.

**Cor do texto** usa a cor da classificação, ou uma cor escolhida para combinar com o logo.

Os carimbos são os blocos embaixo. Cada um diz em qual folha cai: capa, OPORD, anexo de intel, ou todas. Ligar o chip carimba aquela folha.

**Termo em inglês** grava CLASSIFIED, UNCLASSIFIED, RESTRICTED, CONFIDENTIAL, SECRET ou TOP SECRET. **Outro texto** e **Texto do carimbo** aceitam qualquer palavra, em português ou inglês. **Linha de baixo** é a segunda linha do carimbo, por exemplo CLASSIFIED debaixo de CONFIDENTIAL. No carimbo CÓPIA, essa linha é o número da via.

O oval começa como CONFIDENCIAL. A faixa colorida é que segue a classificação.
