Documentação do projeto:

![](https://i.imgur.com/fNHtodI.png)

A máquina inicializa-se no estado de FETCH, nesta ocorre as seguintes mudanças:
Desativa c_sel, para garantir que o programa pegue program_counter;
Ativa ir_enable , para que ele pegue a instrução  da ram;
Desativa flags_reg_enable, pc_enable, write_reg_enable e halt, para garantir que não aconteça uma escrita/leitura indesejada;
E então pula para o estado de Decode.

No estado de DECODE:
Desativa ir_enable, para garantir que não pule uma instrução;
Decodifica a instrução recebida, caso for uma instrução que utiliza a ULA (ADD, SUB, AND, OR), define o valor de operation;
Em caso de branch condicional (B_ZERO e B_NEG), verifica as flags da ULA para confirmar o pulo na memória;
Então o próximo estado é definido conforme a instrução decodificada;

No estado de NOP:
Faz com que a máquina não realize nenhuma ação;
Desativa todos os seletores;
Então o seu próximo estado é o PROX, neste acontece o incremento do program_counter;

HALTI:
Faz com que todos os seletores se desativem;
Ativa a flag de halt indicando o fim da operação da máquina;
Sendo o próximo estado HALTI para garantir que a máquina não realize mais nenhuma operação.

LOAD:
Faz com que todos os seletores se desativem, para garantir que a memória esteja pronta para ser lida;
E então salta para o estado LOAD1, neste que a memória será carregada.

LOAD1:
Ativa o c_sel e write_reg_enable para que a memória seja carregada no registrador;
E então salta pro estado PROX.

STORE:
Desativa o addr_sel para que a posição de memória atual seja mem_addr;
E ativa o ram_write_enable para que possibilite a gravação na RAM;
E então salta pro estado PROX.

MOVE:
Desativa ir_enable para que não passe outra instrução;
Desativa flags_reg_enable para que não altere as flags;
Desativa o c_sel para que a informação seja a que vem da ULA;
Ativa write_reg_enable para que permita a gravação do resultado da ULA para o registrador de destino;
Operation recebe "00" para realizar um "OR" na ULA, permitindo passar a informação correta;
E então salta pro estado PROX.
