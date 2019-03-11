Para utilização do sistema pode-se consultar os seguintes tópicos de ajuda

1. [Sobre a tela principal](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#sobre-a-tela-principal)
    * [Opções de objetos](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-objetos)
       * [Seleção](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#seleção)
       * [Translação](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#translação)
       * [Rotação](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#rotação)
       * [Escala](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#escala)
       * [Apagar](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#apagar)
       * [Alterar cor](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#seleção-da-cor-do-objeto)
    * [Opções de ambiente](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-ambiente)
       * [Redesenhar](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#redesenhar)
       * [Modo de Apresentação](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-apresentação-dos-objetos)
       * [Opções de visualização perspectiva](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-visualização-perspectiva)
2. [Desenhando um perfil](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#desenhando-um-perfil)
    * [Opções de rotação](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-rotação)
    * [Opções de desenho](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#opções-de-desenho)
    * [Desenhando uma curva](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#desenhando-uma-curva)
3. [Selecionando modelos pré-configurados](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#selecionando-modelos-pré-configurados)

## Sobre a tela principal

Ao abrir o programa, a seguinte tela será exibida

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://2.bp.blogspot.com/-3zUWwrn3VxU/Wy2K1MqUlMI/AAAAAAAAAPY/iBCblo_y4ZQpJd-e8JX7-BBeWi1G8wEtACLcBGAs/s1600/Perfil1.png)

Pode-se observar em tal tela quatro painéis de desenho: frontal, lateral, topo e perspectiva. Na área a direita da janela, existem duas abas como na imagem, a aba de objetos permite a criação e manipulação de objetos enquanto a aba de ambiente permite configurações de como os objetos são exibidos em tela. Cada uma das funcionalidades será melhor explicada em sequência.

Para criação de um objeto, deve-se pressionar o botão "Adicionar" na aba Objetos da tela principal. Para mais detalhes sobre a criação de objetos ver [Desenhando um perfil](https://github.com/MayconQueiroz/CGRev/wiki/Manual-do-Usuario#desenhando-um-perfil). 

Com a inserção, os objetos são automaticamente desenhados em tela, como apresentado a seguir, onde objetos selecionados tem a aresta pintada em azul, enquanto objetos não selecionados possuem arestas pretas.

<<Figura>>

### Opções de objetos

#### Seleção

Para a realização de qualquer operação sobre objetos, é preciso que algum objeto esteja selecionado, objetos podem ser selecionados nos painéis frontal, lateral ou topo; neste sistema, a seleção de objetos funciona por proximidade ao centro do objeto, onde o centro mais próximo é selecionado.

Quando uma das ferramentas Mover, Rotacionar ou Redimensionar estiver selecionada, se não houverem objetos selecionados, basta clicar sobre um dos painéis ortográficos para realizar a operação de seleção de um objeto, a ferramenta continuará disponível, para manipulação imediata do objeto como apresentado nas telas a seguir.

<<Figura>> - Mover selecionado sem objetos selecionados
<<Figura>> - Selecionando um objeto (dois em tela)
<<Figura>> - Movendo o objeto selecionado

Caso queira apenas selecionar um objeto, é possível utilizar a opção "Selecionar" na aba Objetos. Caso já tenha um objeto selecionado e seja clicado novamente sobre um painel com a ferramenta de seleção ativa, a seleção alternará para o segundo objeto mais próximo do clique como apresentado nas telas a seguir.

<<Figura>> - Selecionar ativo sem objetos selecionados
<<Figura>> - Seleção de um objeto (três em tela)
<<Figura>> - Clique na mesma posição para alternar entre os objetos selecionados

Para desselecionar um objeto, pode-se utilizar o botão "Desselecionar" na aba Objetos ou clicar com o botão direito sobre uma das vistas, o último útil para efetuar operações sobre vários objetos sem a necessidade de recorrer ao botão no limite direito da tela.

#### Translação

Com um objeto selecionado, é possível movê-lo selecionando o botão "Mover" na aba Objetos, que ficará alternado. Para mover, basta pressionar o cursor sobre qualquer posição em qualquer vista ortográfica e com o cursor pressionado, mover o cursor para qualquer direção dentro do painel (é permitido que o objeto continue sendo movido mesmo após o cursor sair do painel). A cada unidade movimentada para qualquer direção o objeto é redesenhado para apresentar o resultado parcial da operação. Para concluir a operação de translação, basta soltar o cursor com o objeto na posição desejada.

<<Figura>> - Objeto selecionado, cursor sobre o painel (próximo ao objeto)
<<Figura>> - Cursor em posição final

#### Rotação

Com um objeto selecionado, é possível rotacioná-lo selecionando o botão "Rotacionar" na aba Objetos, que ficará alternado. Para rotacionar, basta pressionar o cursor sobre qualquer posição em qualquer vista ortográfica e com o cursor pressionado, mover o cursor no eixo horizontal dentro do painel (é permitido que o objeto continue sendo movido mesmo após o cursor sair do painel)(movimentos verticais não influenciam no cálculo final, sendo considerada apenas a componente horizontal). A cada unidade movimentada, o objeto é redesenhado para apresentar o resultado parcial da operação. Para concluir a operação de rotação, basta soltar o cursor com o objeto na posição desejada.

<<Figura>> - Objeto selecionado, cursor sobre o painel (próximo ao objeto)
<<Figura>> - Cursor em posição final

#### Escala

Com um objeto selecionado, é possível redimensioná-lo selecionando o botão "Redimensionar" na aba Objetos, que ficará alternado. Para redimensionar, basta rolar a roda do mouse para aumentar ou diminuir o objeto que será redesenhado em tela para apresentar o resultado da operação.

<<Figura>> - Objeto selecionado, cursor sobre o painel (próximo ao objeto)
<<Figura>> - Objeto aumentado
<<Figura>> - Objeto diminuído

#### Apagar

Com um objeto selecionado, é possível apagá-lo pressionando o botão "Apagar" na aba Objetos. Esta operação não têm confirmação e não é possível desfazê-la.

<<Figura>> - Objeto selecionado, cursor sobre o painel (próximo ao objeto)
<<Figura>> - Objeto apagado

#### Seleção da cor do objeto

Com um objeto selecionado, é possível alterar a sua cor pressionando o botão "Alterar cor" na aba Objetos. Será então exibida a seguinte tela.

<<Figura>> - Tela de seleção de cor

Nesta tela, basta selecionar a cor que se quer para o objeto e fechar a janela já que a cor é aplicada automaticamente.

### Opções de ambiente

#### Redesenhar

Caso houverem problemas de exibição, pode-se pressionar o botão "Redesenhar" na aba Ambiente para reiniciar todas as câmeras; botão apresentado abaixo

<<Figura>>

#### Opções de apresentação dos objetos

Os objetos (não) podem ser apresentados de diferentes formas, todas podem ser selecionadas através dos respectivos botões na aba Ambiente
* Wireframe sem ocultação de linhas
* Wireframe com ocultação de linhas
* Sombreamento constante
* Sombreamento Gouraud

#### Opções de visualização perspectiva

É possível alterar a posição do ponto da câmera (VRP) e do ponto focal (P), alterando o valor para x, y e/ou z nos campos do painel Ambiente e utilizando a opção "Aplicar" no mesmo painel

## Desenhando um perfil

Para desenhar um perfil, deve-se selecionar a opção "Adicionar" na aba "Objetos", após selecionada tal opção a seguinte tela aparecerá

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-Vmz607P5cDg/W1-pM-d79oI/AAAAAAAAATY/VLbtUMoP99IISmhzlff0OZaPTFv6MYs5wCLcBGAs/s1600/Perfil1.png)

Em tal tela, a linha vertical da esquerda representa o eixo y, onde o ponto mais próximo dela possui coordenadas 0 em x; enquanto a linha horizontal inferior representa o eixo x, onde o ponto mais próximo dela possui coordenadas 0 em y. Vale ressaltar que o perfil criado será sempre rotacionado em relação a linha vertical da esquerda, mesmo que o eixo de rotação tenha sido alterado.

Para desenhar um perfil, basta clicar dentro da área delimitada pela borda para marcar um ponto. Com dois pontos, o sistema automaticamente criará uma aresta como apresentado na figura abaixo

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://4.bp.blogspot.com/-QUcQFHkPPi8/W2BfO32RY0I/AAAAAAAAAVY/rce_J_Y4esMgPAFmjAjRSsa0IC9IiqEjQCLcBGAs/s1600/Perfil2.png)

### Opções de rotação

Para não realizar uma revolução completa, basta inserir no campo "Ângulo" na aba Rotacionar um valor inferior a 360, que indicará o ponto máximo que a revolução acontecerá em graus. 

Caso queira alterar o eixo de rotação, basta selecionar outro eixo ao invés do y (default) na opção eixo de rotação. Pode-se observar que quando esta opção é selecionada, as labels superior esquerda ao painel, direita inferior ao painel e as identificadoras de posição do ponteiro sobre o painel serão alteradas indicando novos valores coomo apresentado na figura abaixo.

<<Figura>>

### Opções de desenho

Para selecionar um ponto no eixo da esquerda (zerar a coordenada x), basta selecionar a opção "Selecionar Eixo" na aba Perfil, basta então clicar em qualquer ponto da janela que apenas a altura será considerada e a coordenada x será zerada como apresentado nas figuras abaixo o traçado de uma aresta com a utilização de tal ferramenta.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-dH1VxGVcuug/W2BfO8ylNGI/AAAAAAAAAVg/wOp-Yk5B7h4gZWF0q8cTBzLCOkYpTKDFACLcBGAs/s1600/Perfil3.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-pGJvORrH37c/W2BfPf22aJI/AAAAAAAAAVk/P01PA-0NWX8lngZKAzaky__pLf6TzKM8QCLcBGAs/s1600/Perfil4.png)

Para fechar a forma no eixo com uma linha reta horizontal, basta selecionar a opção "Fecha Eixo", que criará uma linha horizontal com a mesma coordenada y do ultimo ponto inserido mas com x zerado como apresentado na figura abaixo

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://4.bp.blogspot.com/-E0iCBwyvKgY/W1-pSu71buI/AAAAAAAAAUM/ks8M0KzJjf4HtgZddwI8coMsTAOWeLAtQCLcBGAs/s1600/Perfil5.png)

É possível também fechar formas desenhadas (com três pontos ou mais), para isto basta selecionar a opção "Fechar forma", que gera uma aresta do último ponto até o primeiro. Devido a uma limitação, se fechado um perfil, o usuário fica impedido de continuar o desenho. Nas figuras abaixo, pode-se observar duas arestas desenhadas e logo após a seleção da opção para fechar a forma.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-PkAuTke638Q/W2BfPoM1pgI/AAAAAAAAAVo/hXblcEUHTVgqJGJxZacJKqXe2OVnNGogQCLcBGAs/s1600/Perfil6.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-V3XY8I_mGsY/W1-pTiBiarI/AAAAAAAAAUU/u1Bp_oCVfGwhkt-hep3Y-No5Z2aFWCu6gCLcBGAs/s1600/Perfil7.png)

Para apagar a última aresta criada, basta selecionar a opção "Apaga". Como apresentado nas figuras abaixo

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-SzNhTQdO9JQ/W2BfQN2YPFI/AAAAAAAAAVs/ZCKfbdLVYd8IyL1XL1HavNRaC5wZwbZ6ACLcBGAs/s1600/Perfil8.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-m2nzmXKMwCc/W1-pUos4HDI/AAAAAAAAAUc/3p_eVA5GUUoruxV2dD1FK1NVysPchf17ACLcBGAs/s1600/Perfil9.png)

Caso seja criada uma curva de Bezier, a opção aparagá apenas a última aresta da curva.

### Desenhando uma curva

Através do software é possível desenhar uma curva de Bezier para maior precisão de elementos curvos em cena. Para isto, basta que pelo o menos um ponto tenha sido inserido na área de desenho; seleciona-se então a opção "Iniciar/Parar" na área de Bezier.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://2.bp.blogspot.com/-PNU460toF3g/W2BfOHRmQrI/AAAAAAAAAVI/mPYlVWopGy09qvBdgxhlvS_rSav7WFvtQCLcBGAs/s1600/Perfil10.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-9wgDehnYf4Q/W1-pNd6xzTI/AAAAAAAAATg/Jlmwm32vELYCy5xCkqSEjb8LpdkeqZ7xwCLcBGAs/s1600/Perfil11.png)

O quadrado azul apresenta o primeiro ponto da curva; em seguida devem-se definir os pontos 2, 3 e 4 respectivamente como apresentado nas figuras a seguir sendo os pontos 2 e 3 pontos de controle e 4 o ponto final.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-5dDPTtYfKqE/W2BfOIv8kII/AAAAAAAAAVQ/3L9JvqmPQX4xb-zoaWfMgSjdPk-9DPFCACLcBGAs/s1600/Perfil12.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-sGMIN8ZhL1s/W2BfOIfE2jI/AAAAAAAAAVM/fGFv9hIcp0UQSztUHb0_LfJ0Wic-YAyUACLcBGAs/s1600/Perfil13.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://4.bp.blogspot.com/-8iOzGvWQrNU/W2BfOgLcS6I/AAAAAAAAAVU/fCV6BaUh2oQbf1-wuJtmvTu_FHwB2VcDwCLcBGAs/s1600/Perfil14.png)

Caso algum ponto fique fora da posição desejada, é possível movê-lo, clicando sobre o ponto, arrastando e soltando sobre a nova posição desejada como no exemplo a seguir com o ponto 2.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-Ytg5XXVP-cs/W2BfOiqMcHI/AAAAAAAAAVc/mTyxJu-FeysLJkcHCE4bDugz2skEtkT6ACLcBGAs/s1600/Perfil15.png)

Quando concluída, a curva pode ser anexada ao desenho final pressionando novamente o botão "Iniciar/Parar". Uma vez finalizada, a curva não pode mais ser editada, mas mais curvas podem ser inseridas seguindo o mesmo processo.

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://2.bp.blogspot.com/-WPHPKnayzcU/W1-pPtcdV8I/AAAAAAAAAT0/-BS6Bqp7y9EXeEbU5M3GVOZFq8sDVziTgCLcBGAs/s1600/Perfil16.png)

Pode-se ainda alterar a quantidade de segmentos que aproximarão a curva (até 50), alterando o valor apresentado no campo logo abaixo do botão "Iniciar/Parar" como apresentado nas figuras a seguir

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://1.bp.blogspot.com/-TPy-3k7YxiA/W1-pQP33_oI/AAAAAAAAAT4/qnpHFQ6s6GoGVp_R3Vfuo8huwkQQ9iCtgCLcBGAs/s1600/Perfil17.png)

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://3.bp.blogspot.com/-kUGBYNge4h8/W1-pQnippuI/AAAAAAAAAT8/znuP-E6KVBEW7JdAFf7nIDohCURxOL5XACLcBGAs/s1600/Perfil18.png)

### Selecionando Modelos pré-configurados

O programa possui modelos pré-configurados disponíveis para seleção. Para escolher algum destes modelos, basta selecionar a opção "Carregar Modelos" e a janela abaixo aparecerá

![Infelizmente alguém tá tirando a minha imagem do ar. Me manda um email cobrando: mayconq96@gmail.com](https://2.bp.blogspot.com/-Bt0c-hm-Z-A/W1-pM0tWLWI/AAAAAAAAATU/6-I7pQFK3h8d3nuS9qMW6_OZO3YSZQPXwCLcBGAs/s1600/Modelos1.png)

Basta selecionar um dos modelos no painel da direita e uma visualização prévia é apresentada no painel a esquerda. A esfera e o toroide podem ter a quantidade de segmentos alterada através do campo abaixo do painel. Uma vez selecionado, o modelo pode ser carregado a janela do perfil utilizando a opção "Selecionar".


