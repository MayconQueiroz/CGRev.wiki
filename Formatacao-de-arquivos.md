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

Versão 1 ainda não definida