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




