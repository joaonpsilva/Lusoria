LUSORIA v0.3: MODELOS PARA O TABLETOP SIMULATOR

Construcoes e figuras novas para o mapa hexagonal, aprovadas em 30 de dezembro de 2026.
Os modelos das pastas models e models/hexagonal nao mudaram.

MODELOS (largura x profundidade x altura, em mm)
01-Base.obj                 38 x 33 x 35
02-Feitoria.obj             28 x 24 x 23
03-Feitoria-melhorada.obj   28 x 26 x 26
04-Torre.obj                25 x 22 x 29
11-Estrada.obj               6 x 25 x 2    da aresta ao centro da peca de mapa
15-Aldeia.obj               18 x 18 x 12   no canto entre tres pecas
21-Trabalhador.obj          12 x 12 x 22
22-Cobrador.obj             12 x 12 x 22
23-Explorador.obj           12 x 12 x 25

Peca de mapa: 50 mm entre lados opostos, 1,9685 unidades.
Os marcadores de regiao e o ouro continuam a ser os da pasta models.

IMPORTAR
Segue os passos de ../README-TTS.txt e usa ../white.png como imagem.
Escala: milimetros divididos por 25,4, com Y para cima.

ESTRADAS DEBAIXO DA BASE E DA TORRE
O colisor automatico e uma caixa cheia e nao conhece as ranhuras.
Na base e na torre, liga Non-Convex e bloqueia a peca (tecla L) depois de a colocar.

VERIFICACAO
Malhas fechadas e com menos de 25 000 vertices. A base e as figuras tem menos
triangulos do que os modelos de impressao.
Os ficheiros ainda nao foram abertos no Tabletop Simulator.
