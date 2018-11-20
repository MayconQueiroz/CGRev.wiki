Arquivos utilizados pelo programa possuem a extensão .acr

## Estruturação básica

O cabeçalho do arquivo possui 1 byte dividido em

| Bits (Big endian) | Descrição |
| -- | ------------ |
| 1-4  | Versão do arquivo |
| 5  | (0)Perfil/(1)Cena |
| 6  | Específico Perfil/Cena |
| 7-8 | Não utilizados |

## Perfil

### V0

Na versão 0 gravavam todos os pontos sequenciais, caso o perfil fosse fechado, o ponto inicial era reescrito no final para garantir que o perfil iniciaria e terminaria no mesmo ponto.

### V1

Na versão 1, o sexto bit é utilizado para indicar se a forma é fechada (ponto final = ponto inicial) para criação das arestas, onde 1 é fechado e 0 não é fechada.

Após o cabeçalho, são inseridos todos os pontos, um a um com duas coordenadas em formato _double_, sendo x e y respectivamente. Através do bit de forma fechada, é criada uma aresta adicional que vai do último ponto lido até o primeiro.

## Cena

### V0

Na versão 0, após o cabeçalho, há um byte que indica o que virá em seguida, podendo ser 

| Valor | Item | Leitura posterior necessária |
| -- | ---- |  ---- |
| 0 | Objeto | Pode-se ler o próximo byte diretamente já que nenhuma informação adicional é inserida |
| 1 | Ponto | Deve-se ler três valores _double_ x, y e z coordenadas do ponto a ser inserido na lista |
| 2 | Aresta | Deve-se ler seis valores _double_, que correspondem as coordenadas x, y e z do ponto inicial da aresta e x, y e z do ponto final da aresta |

Nesta versão, não existe nenhuma utilização dos dados dos pontos, sendo que estes são completamente dispensáveis; caso hajam dois objetos, todas as arestas do primeiro objeto precisam ser identificadas antes do byte de identificação que indica o segundo objeto apareça, pois este byte iniciará um novo objeto no programa.

### V1

Na versão 1, após o cabeçalho, pode-se encontrar os objetos descritos no formato que se segue

| Índice | Offset (Bytes) | Tamanho (Bytes) | Conteúdo |
| -------|------- | --------------- | -------- |
| 0 | 0 | 6 | Cor RGB do objeto |
| 1 | 6 | 1 | 1 indica que o objeto é fechado, 0 indica que é aberto. Neste caso, fechado indica que o objeto não possui a parte interna visível |
| 2 | 7 | 2 | Quantidade de pontos descritos a seguir |
| 3 | 9 | N*24 | Coordenadas x, y e z de cada um dos pontos que compõe o objeto (três double) | 
| 4 | 9+(N*24) | 2 | Quantidade de arestas descritas a seguir |
| 5 | 11+(N*24) | M*8 | 4 short int contendo respectivamente: Índice do ponto inicial, índice do ponto final, índice da face da esquerda, índice da face da direita | 
| 6 | 11+(N\*24)+(M\*8) | 2 | Quantidade de faces descritas a seguir | 
| 7 | 13+(N\*24)+(M\*8) | F*3 | Primeiro byte em 0, indica nova face, em 1 indica continuação da face atual. Dois bytes seguintes, índice da aresta na face.¹ | 

¹ Ex.: 0(Nova face)12(Primeira aresta da face)1(Continua na mesma face)13(Segunda aresta da face)1(Continua na mesma face)8(Terceira aresta da mesma face)0(Nova face)9(Primeira aresta da nova face)[...]

* Índices 0 ao 7 se repetem para cada objeto da cena
* Índice 3 se repete a quantidade de vezes que Houverem pontos na cena (informados pelo índice 2)
* Índice 5 se repete a quantidade de vezes que Houverem arestas na cena (informadas pelo índice 4)
* Índice 7 se repete a quantidade de vezes que Houverem faces na cena (informadas pelo índice 6)

### V2

Na versão 2, após o cabeçalho, pode-se encontrar os objetos escritos via função do java "writeObject", implementada na classe "ObjectOutputStream". Isto acaba deixando os arquivos mais pesados, mas garante a leitura. Nesta versão apenas os objetos são descritos.