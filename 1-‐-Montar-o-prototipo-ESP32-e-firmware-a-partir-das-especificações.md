Este relatório tem como objetivo descrever em detalhes as etapas necessárias para a realização da tarefa ***1 - Montar o prototipo ESP32 e firmware a partir das especificações***. Os membros da equipe 3 que trabalharam nessas atividades e suas respectivas funcões foram:

- Lahis Almeida: Montagem de protótipo, programação do firmware, documentação;
- Mateus Pantoja: Montagem de protótipo, programação do firmware e revisões de código;
- Itala: revisões do código e documentação;

As seções a seguir apresentam como o protótipo foi montado, programação do firmware na placa ESP32 e a documentação dos testes realizados em laboratório:

# 1. Montagem do protótipo

A primeira etapa realizada foi a montagem do prótótipo. Com base no conhecimento de Sistemas Embarcados dos integrantes da equipe, foram montados os circuitos do LED e do sensor LDR em uma protoboard. Os componentes eletrônicos utilizados foram:

- LED Azul;
- Resistor de 10k e 200 ohms;
- Sensor LDR;
- Placa ESP32;

Os pinos de Entrada e Saída (E/S) escolhidos para controle do LED e leitura do sensor LDR foram os pinos GPIO33 e GPIO32, respectivamente. A escolha dos mesmos foi feita durante a montagem do circuito e verificação se atendiam aos requisitos de E/S digital e analógica. As próximas figuras apresentam um esquema gráfico do circuito montado e uma foto real do protótipo montado em bancada.

Após a montagem do circuito, a alimentação do protótipo foi feita por meio de um cabo USB, conectado na ESP32 e no notebook de teste.

# Reconhecimento da ESP32 pelo SO linux

Após a conclusão da montagem do circuito, foi verificado se o dispositivo ESP32 estava sendo reconhecido pela interface USB do Linux, por meio do seguinte comando no terminal linux:

```bash
// lista os dispositivos conectados ao barramento serial (tty*)
$ ls /dev/tty*
```

Entretanto, o SO do nosso notebook de teste não reconheceu a placa ESP32, logo a equipe percebeu que precisavamos habilitar o respectivo driver para que a ESP32 pudesse ser reconhecida. Isto foi feito por meio dos comandos a seguir

```bash
// habilita o drive linux da conversor serial/USB da ESP32 (cp210x)
sudo modprobe cp210x
```

Em seguida, o comando abaixo foi inserido e a porta do tipo ttyUSB*, correspondente a ESP32 pode ser reconhecida.
```bash
// lista os dispositivos conectados ao barramento serial (tty*)
$ ls /dev/tty*
```

# 3. Testes em laboratório

Após a montagem

# Rascunho para ser excluido ao final da task
Descrever possiveis duvidas e soluções da atividade
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

Dicas
Verifique se o driver padrão do esp32 está carregado no notebook, o Arduino IDE não reconhecerá o ESP32 se o driver não estiver rodando.
Use 255 como o valor máximo enviado para o LED
Talvez seja necessário segurar por 5 segundos o botão IO0 no momento do carregamento do firmware (durante a mensagem Connecting........................ do Arduino IDE)