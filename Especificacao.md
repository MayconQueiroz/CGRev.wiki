Especificação originalmente retirada de http://www.inf.unioeste.br/~adair/CG/Trabalhos/Trabalho%201%20-%20CG%202018.pdf

Modelagem de objetos é o processo da computação gráfica onde são criadas representações de objetos reais ou imaginários. Diversas técnicas são utilizadas para realizar modelagem de objetos, como: instanciamento primitivo, modelagem CSG, modelagem por representação de fronteiras, modelagem baseada em características, metaballs e outras. Na modelagem baseada em características (_sweep_) objetos 3D podem ser gerados por extrusão, revolução, deslizamento ou lançamento (_loft_). Neste trabalho objetos 3D devem ser construídos usando exclusivamente a técnica de revolução, que consiste em modelar um perfil 2D que deverá ser rotacionado de θ° ao longo de um dos eixos principais (x, y ou z).

O processo para se gerar um objeto 3D, por revolução, é exemplificado na figura abaixo. 
![](https://4.bp.blogspot.com/-LRwqNQkukH8/Wywmp7fembI/AAAAAAAAAPI/_5OuB60PRl8oUN28LFqRt5ZBKAZGhcm_gCLcBGAs/s1600/Nil.png)

Da esquerda para a direita: Modelo do perfil 2D, Definição dos parâmetros de rotação, Sólido gerado por revolução do perfil
modelado.

Na figura mais a esquerda, um perfil 2D é modelado usando uma sequência de linhas (_polyline_). Com a _polyline_ selecionada, abre-se um diálogo para configurar os parâmetros da revolução (figura do meio); os parâmetros essenciais para a revolução são três: O ângulo 0 < θ ≤ 360, o número de seções a serem geradas e o eixo sobre o qual deverá ser feita a revolução. Ao final do processo o objeto 3D modelado segundo o perfil e os parâmetros definidos pelo usuário serão apresentados em todas as janelas do software.

## Requisitos

1) O sistema deve apresentar 3 janelas de visualização em vista ortográfica: frente, lateral e topo (20 pontos); 

2) O sistema deve permitir ao usuário modelar qualquer perfil 2D e gerar o sólido corresponde por revolução, usando os parâmetros ângulo, número de seções e eixo de revolução. Diversos sólidos podem ser modelados em uma mesma cena (20 pontos);

3) O sistema deve apresentar o objeto modelado em representação aramada (_wireframe_), sem e com ocultação de superfícies (20 pontos);

4) Os objetos 3D modelados podem sofrer transformações geométricas de translação, rotação e escala. Estas operações devem ser realizadas apenas nas janelas das vistas ortográficas, respeitando seus respectivos eixos. Por exemplo, na vista frontal o objeto só pode sofre translação e rotação nos eixos X e Y. A operação de escala sempre deve ser realizadas nas três dimensões; o objeto aumenta ou diminui proporcionalmente, em todas as direções (20 pontos);

5) Durante a execução do aplicativo o usuário poderá salvar e abrir outras cenas (objetos) modeladas, sem necessitar encerrar e reiniciar a execução do aplicativo (20 pontos);

6) O sistema deverá permitir a edição das propriedades associadas às fontes luminosas ambiente e pontuais (intensidades e posição), dos materiais (Ka’s, Kd’s, Ks’s e n) associados aos objetos, assim como dos parâmetros da cena e da câmera: Posição do observador, ponto observação, vetor _view-up_, distância ao plano de projeção, dimensões do mundo devem ser editáveis em tempo de execução, sem que seja necessário reiniciar o software (20 pontos);

7) A vistas ortográficas, além de apresentarem os objetos em _wireframe_ (item 3) deverão apresentar os objetos em sombreamento constante. (30 pontos);

8) O sistema deve apresentar uma quarta janela de visualização para os objetos, correspondente a vista perspectiva. Esta janela deverá apresentar o objeto em representação _wireframe_ e sombreamento Gouraud, este acompanhado do algoritmo de
ocultação de superfícies _z-buffer_. (50 pontos).

## Entrega

- **Etapa 1: 12/06/2018 (100 pontos)** ~ Adiado para **19/06/2018** devido a semana de paralisação (Nº 022/2018-GRE ~ N 024/2018-GRE)

**Requisitos** 1, 2, 3, 4 e 5.

- **Etapa 2: 07/08/2018 (100 pontos)** ~ Adiado para **14/08/2018** devido a semana de paralisação (Nº 022/2018-GRE ~ N 024/2018-GRE)

**Requisitos** 6, 7, 8.

Na entrega da Etapa 2 problemas detectados na Etapa 1 poderão ser corrigidos e, com isso, a nota da implementação daquela etapa será revista.

Nas entregas das etapas do trabalho os alunos serão arguidos, individualmente, acerca dos métodos empregados, decisões de projeto, lógica de programação, estruturas de dados utilizadas, sintaxe da linguagem de desenvolvimento, etc. À arguição será atribuída uma nota de 0 a 100. Diferentemente da nota da implementação, a nota da arguição não será revisada na Etapa 2. A nota final de cada Etapa do trabalho será a média aritmética entre a nota da implementação e a nota da arguição. 