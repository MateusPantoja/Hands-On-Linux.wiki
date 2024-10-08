Este relatório tem como objetivo descrever em detalhes as etapas necessárias para a realização da tarefa ***4.1 - Adicionar DHT no protótipo e firmware***. Os membros da equipe 3 que trabalharam nessas atividades e suas respectivas funcões foram:

- Pedro Mendes: Montagem de protótipo, programação do firmware, documentação;
- Nelson Enrique: Montagem de protótipo, programação do firmware;

As seções a seguir apresentam como o protótipo foi montado, programação do firmware na placa ESP32 e a documentação dos testes realizados em laboratório:

# 1 - Montagem do protótipo

Conecte o pino 1 (à esquerda) do sensor a +3.3V 

Conecte o pino 2 do sensor ao seu DHTPIN

Conecte o pino 3 (à direita) do sensor ao GROUND (se o seu sensor tiver 3 pinos)

Conecte o pino 4 (à direita) do sensor ao TERRA e deixe o pino 3 VAZIO (se seu sensor tiver 4 pinos)

Conecte um resistor de 10K do pino 2 (dados) ao pino 1 (potência) do sensor


# 2 - Adição dos Comandos DHT

Foi realizada a programação da função `processCommand`. Ela é responsável por receber um comando serial e verificar se o mesmo é igual (ou não) aos comandos do enunciado, ou seja, `SET_LED`, `GET_LED`, `GET_LDR`. Caso os comandos sejam válidos, as funções `ledUpdate`, `ldrGetValue()`, `ldrGetValue()`, são disparadas e é realizado um envio de resposta de acordo com o comando recebido, respectivamente. Do contrário, a resposta enviada pela placa ESP32 será `ERR Unknown command`.

Foi adicionado na função `processCommand`, os comandos `GET_TEMP`, `GET_HUMI` para adquirir os dados do sensor de DHT 11. Caso seja chamado os comandos foi adicionado os comandos `tempGetValue()` e `humiGetValue()` são responsável pela aquisição dos dados.

