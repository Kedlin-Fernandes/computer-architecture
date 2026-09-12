# 🖥️ Arquitetura de Computadores
## 🎯 O Desafio
 O projeto consiste em simular o funcionamento interno de um processador  dentro de duas arquiteturas diferentes VLIW e Vetorial no Logisim Evolution. O desafio foi projetar o *datapath* (caminho de dados) e as unidades de controle para as arquiteturas, principalmente pela limitação da quantidade de registradores, a necessidade de realizar o `load` e o `store` do endereços da memória e a adequação da lógica para condizer com a ISA das arquiteturas. 

## 📄 Descrição

Simulação do processador nas arquitetura VLIW e Vetorial para soma de dois vetores armazenados na memória RAM. É feito o load, store dos valores somados.

Caso queira maiores informações sobre o trabalho ou a tabela ISA (instruções) das arquiteturas, acesse [`enunciado.pdf`](enunciado.pdf)

## 📥 Instruções de instalação

### ❗Pré-requisitos
* LogisimEvolution versão 4.1.0

Caso não possua o software, o download pode ser feito através do github oficial [`logisim-evolution`](https://github.com/logisim-evolution/logisim-evolution)

Depois de clonar e acessar o repositório, execute o arquivo `.circ`

### Caso VLIW: 
Acesse a Memória (azul) através da lupa e carregue o arquivo `codigo_vliw`. Em seguida acesse cada uma das unidades de controle (UC_L1, por exemplo) através da lupa e faça o upload do arquivo correspondente (`uc_vliw_l1`, por exemplo). 

Obs: Os lanes 3 e 4 são do tipo ULA e possuem os mesmos valores para os sinais de controle, portante é o mesmo arquivo `uc_vliw_l3_l4`

Caso esteja usando o modo rigoroso, ative o botão de `reset` e ative alguns ciclos do clock antes de iniciar a execução. 

Feito isso, acesse `simular` e selecione para `ativar o clock`

É possível observar a saída acessando o mesmo lugar onde foi inserido o código na memória.

### Caso Vetorial: 
Acesse a Memória (azul) através da lupa e carregue o arquivo `codigo_vetorial`. Em seguida acesse a unidades de controle (UC verde) através da lupa e faça o upload do arquivo `uc_vetorial` 

Caso esteja usando o modo rigoroso, ative o botão de `reset` e ative alguns ciclos do clock antes de iniciar a execução. 

Feito isso, acesse `simular` e selecione para `ativar o clock`

É possível observar a saída acessando as quatro memórias vetoriais (amarelo). Nessa arquitetura a saída fica compartilhada entre elas devido a limitações do software. 

## VLIW

Nessa arquitetura é possível executar até 4 instruções simultaneamente, considerando que o programador se encarregará de não permitir conflito de registradores nem de dados no código.

A cada ciclo, é feita a decodificação de 4 instruções que estão separadas em "lanes especializadas" da seguinte forma:
|Lane 1|Lane 2|Lane 3|Lane 4|
|:---:|:---:|:---:|:---:|
|Load|Jumps|ULA | ULA|
|Store| Branches| Mov(cpy) | Mov(cpy)|
|Movh / Movl| | | |

Só pode haver instruções dos tipos descritos em cada lane. Caso não tenha nenhuma habíl, é possível preencher a lane com `nop` (não operação)

Caso seja do interesse, esse é o arquivo com o código assembly usado para resolver o problema das somas dos vetores: [`assembly_vliw.pdf`](vliw/assembly_vliw.pdf)

### Datapath
![Diagrama do datapath da arquitetura VLIW no Logisim](vliw/datapath_vliw.png)

### Unidade de controle

Possui 4 unidades de controle, cada uma especializada numa lane.

#### LANE 1:
* `OP_ST` - responsável por identificar quando é um store
* `OP_LD` - responsável por identificar quando é um load
* `S_D1` - responsável por escolher o dado de entrada do data 1 podendo ser o valor da ULA (0), o valor do load (1)
* `S_Ra4` - responsável por definir o ra=0 para instruções do tipo I, no caso do lane 1 seria as instruções movh e movl
* `OK_W_L1` - responsável por avisar que o lane 1 quer escrever no banco de registradores
* `moveC` - responsável por indicar a saída movlow 

#### LANE 2:
* `OP_BRZI` - responsável por identificar que a instrução é um brzi
* `OP_BRZR` - responsável por identificar que a instrução é um brzr
* `OP_JUMP` - responsável por identificar que a instrução é um jump

Serve para a lógica do Pc não mudar sempre que a FU branch sinaliza verdadeiro, assim só ocorre a substituição do valor do Pc quando ambos sinais (ULA e UC) forem verdadeiros.

#### LANE 3:
* `aluC1` - responsável por identificar qual instrução da ULA será feito
* `OK_W_L3` - responsável por avisar que o lane 3 quer escrever no banco de memória
* `S_D2` - responsável por escolher o dado de entrada do data 2 podendo ser o valor da ULA (0), o valor armazenado em outro registrador (1) 

#### LANE 4:
* `aluC2` - responsável por identificar qual instrução da ULA será feito
* `OK_W_L4` - responsável por avisar que o lane 4 quer escrever no banco de memória
* `S_D3` - responsável por escolher o dado de entrada do data 3 podendo ser o valor da ULA (0), o valor armazenado em outro registrador (1) 

## Vetorial

Nessa arquitetura é possível executar instruções escalares, que atuam como processador monociclo, ou vetoriais que executam 4 operações do mesmo tipo ao mesmo tempo. 

A cada ciclo é feita a decodificação da instrução. Se for do tipo escalar, o módulo vetorial fica bloqueado e vice-versa.  

Caso seja do interesse, esse é o arquivo com o código assembly usado para resolver o problema das somas dos vetores: [`assembly_vetorial.pdf`](vetorial/assembly_vetorial.pdf)

### Datapath
![Diagrama do datapath da arquitetura Vetorial no Logisim](vetorial/datapath_vetorial.png)

### Unidade de controle

Usamos apenas uma unidade de controle nessa arquitetura. Temos os seguintes sinais:
* `op_w` - serve para habilitar a escrita no banco de registradores
* `op_ld` - indica quando uma instrução é do tipo load
* `op_st` - indica quando uma instrução é do tipo store
* `mov` - serve para indicar o tipo de mov, se movh(1) ou movl(0)
* `s_imm` - serve para controlar se a ULA receberá um imediato ou o valor b do banco de registradores
* `op_brzr` - serve para indicar que a instrução é do tipo brzr
* `op_ula` - serve para controlar qual operação será feita na ULA
* `tipo` - serve para controlar quando uma instrução é vetorial (1) ou escalar (0)
* `src_data` - controla qual dado vai entrar no banco de registradores serial, pode ser da ULA (00), load (01) ou cpy (10)


## 📈 Resultados e Aprendizados
* **Ciclo de processamento de instruções:** Aprendi a sequência integral de como as instruções são buscadas, decodificadas, executadas e armazenadas em diferentes arquiteturas.

* **Tipos de organização:** Lidar com diferentes arquiteturas me fez ter adaptabilidade para escrever em assembly de ISAs distintas e compreender com mais facilidade como funciona cada uma.

* **Resolução de Restrições em Baixo Nível:** Aprendi a contornar limitações de hardware estruturando lógicas de desvio e resolvendo problemas sem depender de operações específicas de deslocamento lógico, precisando traduzir e ajustar toda a lógica diretamente para a memória de instruções em formato hexadecimal puro.

* **Execução em cadeia de várias instruções:** Compreendi várias formas de execução paralela de instruções. 