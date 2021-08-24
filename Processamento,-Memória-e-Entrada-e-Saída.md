# Memórias

## As memórias (variáveis) que temos, com base nas informações dispostas no texto da questão anterior são essas: 

nomePaciente, modoSuspensaoPeso1, condicaoParada, condicaoParada2: caracter
 velocidadeOrtese, pesoPaciente, velocidadeEsteira: real

pacienteSuspenso, orteseAcoplada: logico
 
padraoMarcha, estadoEsteira: logico

 estadoOrtese, estadoZeroG, sinalLuminoso: logico
 
alturaSolo, coleteVestido, bora, opcao, modoSuspensaoPeso2, modoZeroEstado, modoZeroEstado2 , subirDescer, op2: inteiro

# Processamento

Processamento:  O processamento de informações que temos na situação descrita seria: 

inicializar variável modoSuspensaoPeso com o texto desabilitado;

inicialização da variável alturaSolo com o valor zero;

variável pesoPaciente recebe o valor zero quando o valor for maior do que 136;

variável estadoZeroG recebe o valor verdadeiro ou falso quando o usuário informar se o colete foi o não vestido;

variável modoSuspensaoPeso1 recebe o texto Dinâmico quando a variável pesoPaciente for menor do que 69;

a variável modoZeroEstado recebe o valor 1 quando a variável pesoPaciente for menor do que 69;

a variável modoZeroEstado recebe o valor 0 quando a variável pesoPaciente for maior do que 68;

a variável modoSuspensaoPeso1 recebe o texto Estático quando a variável modoSuspensoaPeso2 recebe o valor zero;

a variável modoZeroEstado recebe o valor zero quando a variável modoSuspensaoPeso2 for diferente do valor um e zero;

a variável alturaSolo é incrementada com o valor um a cada repetição;

a variável pacienteSuspenso recebe o valor Verdadeiro quando a variável subirDescer contiver o valor um;

a variável pacienteSuspenso recebe o valor Falso quando a variável subirDescer contiver o valor zero  e alturaSolo tiver o valor zero;

a variável alturaSolo é decrementada com o valor um a cada repetição;

a variável alturaSolo recebe o valor zero quando a mesma tiver o valor alturaSolo igual a zero ou alturaSolo for menor que zero;

a variável pacienteSuspenso recebe o valor Falso quando a variável alturaSolo for igual a zero ou alturaSolo for menor que zero;

a variável condicaoParada recebe o texto p quando a variável alturaSolo for igual a zero ou alturaSolo for menor que zero;

a variável modoZeroEstado recebe o valor zero quando a variável subirDescer for diferente de zero, diferente de um e três;

a variável modoZeroEstado recebe o valor um quando o valor da variável subirDescer for igual a três;

a variável orteseAcoplada recebe o valor Verdadeiro quando a variável de op2 for igual a um e quando a variável alturaSolo for maior que zero;

a vairável alturaSolo é decrementada com o valor um até o valor de alturaSolo ser igual a zero;

a variável pacienteSuspenso é atualizada com o valor Falso quando o valor da variável alturaSolo for igual a zero;

a variável orteseAclopada recebe o valor Falso quando a o valor da variável op2 for igual a zero ou outro valor;


# Entrada e Saída
## Entrada

O usuário insere no software do equipamento zeroG as informações de peso, nome e altura;

O usuário informa se o paciente vestiu o colete de suspensão;

O usuário dar comando On no equipamento ZeroG ® para ligar;

O usuário informa o modo de suspensão - Dinâmico/Estático;

O usuário informa as opções do menu que deseja navegar;

O usuário informa as opções se deseja subir ou descer no zeroG;

no modo subir o usuário informa a condição de parada ou de subir;

no modo descer o usuário informa a condição de parada ou de descer;

O usuário informa a velocidade da esteira;

O usuário informa se a órtese está acoplada


## Saída de Dados:

Exibe a mensagem na tela para o usuário inserir o nome do paciente;

Exibe a mensagem na tela  para o usuário inserir o peso do paciente;

Exibe a mensagem na tela para o usuário a indagação se o paciente está com o colete vestido;

exibe a mensagem ao usuário pedido que ele realize a vestimenta do colete;

Exibe ao usuário um painel com informações;

Exibe menu com opções: Modos do Zero G, Descer ou Subir, Usar o Lokomat e sair;

Em Modos do ZeroG, exibe uma indagação sobre qual modo o usuário deseja utilizar;

Em modos do ZeroG, exibe a opção escolhida pelo usuário;

Se o usuário informou uma opção distinta das que foram impressas na tela, o sistema exibe a mensagem que o mesmo utilize uma das opções informadas;

Em Descer ou Subir, o sistema exibe uma mensagem informando qual ação o usuário deseja realizar, se ele deseja descer ou subir;

Na opção subir, ele imprime uma orientação sobre quais teclas usar para parar ou continuar;

Na opção subir, quando usuário apertar a letra “p” o sistema exibe a mensagem de subida interrompida;

Se o paciente se encontrar no solo, o sistema imprime na tela a mensagem que o paciente já se encontra no solo;

Na opção descer, ele imprime uma orientação sobre quais teclas usar para parar ou continuar.;

em descida, quando altura atingir o limite de descida, o sistema exibe a mensagem que a descida chegou ao seu limite;

em descida, quando a variável condicaoParada2 tiver a letra “p” o sistema informa ao usuário que a descida foi interrompida;
 
em descida, se o usuário informar algo diferente do que foi solicitado por mensagem na tela, o sistema irá exibir uma mensagem solicitando que faça a inserção das opções descritas acima;
 
Na opção Lokomat, o sistema indaga se o usuário fez o acoplamento da órtese no paciente;

Quando o usuário digitar a opção 1, o sistema exibe que a informação que o usuário está com os pés no chão e que o equipamento de órtese está ligado;

Se o usuário digitar 0 ou outro número, o sistema exibe a mensagem informando que o usuário precisa ajustar a órtese no corpo do paciente;

O sistema exibe a informação de um sinal luminoso indicado que está preparado para o processo de treino do paciente.

# Estruturas de Repetição e Decisão

Enquanto o paciente não tiver o peso adequado para o uso do equipamento, refaça a coleta novamente do peso;

Se o peso do paciente for maior > 136 kg o paciente não poderá usar o equipamento;

Se o colete estiver vestido no paciente e todas as fitas estiverem afiveladas ao corpo do paciente então prossiga para etapa seguinte;

Se o equipamento ZeroG ® estiver ligado passe para a etapa seguinte;

O peso suportado pelo o equipamento em modo estático é de até 136 kg e no modo dinâmico de 68 kg;

Se o procedimento de acoplamento do paciente a órtese foi realizado então prossiga com o passo seguinte;

Se o equipamento da Lokomat ®  estiver ligado passe para próxima etapa;

Se a velocidade informada da órtese estiver dentro do limite de velocidade que paciente pode caminhar, prossiga para a etapa seguinte.


