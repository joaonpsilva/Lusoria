LUSORIA v0.3: MODELOS PARA O TABLETOP SIMULATOR

Construcoes e figuras para o mapa hexagonal, aprovadas em 30 de dezembro de 2026.
Os marcadores de regiao e o ouro sao os mesmos da v0.2.

MODELOS (largura x profundidade x altura, em mm)
01-Base.obj                 38 x 33 x 35
02-Feitoria.obj             28 x 24 x 23
03-Feitoria-melhorada.obj   28 x 26 x 26
04-Torre.obj                25 x 22 x 29
11-Estrada.obj               6 x 25 x 2    da aresta ao centro da peca de mapa
12-1 a 12-6-Regiao.obj      13 x 12 x 2    marcadores de regiao
13-Ouro.obj                 moeda
15-Aldeia.obj               18 x 18 x 12   no canto entre tres pecas
21-Trabalhador.obj          12 x 12 x 22
22-Cobrador.obj             12 x 12 x 22
23-Explorador.obj           12 x 12 x 25
24-Barco.obj                16 x 11 x 19   marcador de pontos, em tiles/rio_pontos.png

Peca de mapa: 50 mm entre lados opostos, 1,9685 unidades.

IMPORTAR
1. Objects > Components > Custom > Model.
2. Model/Mesh: o ficheiro .obj. Diffuse/Image: white.png.
3. Color Tint: a cor do jogador (vermelho, azul, laranja ou branco).
4. Type: Figurine para as figuras, Generic para construcoes, estradas e
   marcadores, Coin para o ouro.
5. Escolhe Cloud quando o jogo perguntar, para os outros jogadores verem.
Escala: milimetros divididos por 25,4, com Y para cima. Usa a mesma escala em todos.

ESTRADAS DEBAIXO DA BASE E DA TORRE
O colisor automatico e uma caixa cheia e nao conhece as ranhuras.
Em Collider, usa 01-Base-Collider.obj na base e 04-Torre-Collider.obj na torre.
Deixa Non-Convex desligado. Assim as pecas mexem-se e as estradas cabem por baixo.

VERIFICACAO
As construcoes e figuras tem malhas fechadas e menos de 25 000 vertices.
Os ficheiros ainda nao foram abertos no Tabletop Simulator.
