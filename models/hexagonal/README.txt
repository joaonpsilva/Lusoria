LUSORIA: MODELOS PARA O MAPA HEXAGONAL (TABLETOP SIMULATOR)

Versao em teste. Os modelos para as pecas quadradas continuam na pasta models.

MODELOS
01-Base.obj     33,3 mm entre lados, 34,4 mm de altura. Seis portoes com ranhura por baixo.
04-Castelo.obj  Torre. 27,8 mm entre lados, 22,4 mm de altura. Seis portoes com ranhura.
11-Estrada.obj  Da aresta ao centro da peca. O bico fica no centro e o topo plano na aresta.

Peca de mapa: 50 mm entre lados opostos, 58 mm de canto a canto.
A aldeia e as restantes pecas sao as da pasta models.

IMPORTAR
Segue os passos de ../README-TTS.txt e usa ../white.png como imagem.
A escala e a mesma dos outros modelos: milimetros divididos por 25,4, com Y para cima.
Para a peca de mapa bater certo, os 50 mm entre lados sao 1,9685 unidades.

ESTRADAS DEBAIXO DA BASE E DA TORRE
O colisor automatico e uma caixa cheia e nao conhece as ranhuras.
Na base e na torre, liga Non-Convex e bloqueia a peca (tecla L) depois de a colocar.
Por testar dentro do jogo.

VERIFICACAO
Malhas fechadas e com menos de 25 000 vertices. A base tem curvas um pouco mais
simples do que o modelo de impressao para caber nesse limite.
Os ficheiros ainda nao foram abertos no Tabletop Simulator.
