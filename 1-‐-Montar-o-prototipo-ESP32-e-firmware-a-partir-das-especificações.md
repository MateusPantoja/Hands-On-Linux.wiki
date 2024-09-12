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

Os pinos de Entrada e Saída (E/S) escolhidos para controle do LED e leitura do sensor LDR foram os pinos GPIO32 e GPIO33, respectivamente. A escolha dos mesmos foi feita durante a montagem do circuito e verificação se atendiam aos requisitos de E/S digital e analógica. As próximas figuras apresentam um esquema gráfico do circuito montado e uma foto real do protótipo montado em bancada.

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
$ sudo modprobe cp210x
```

Em seguida, o comando abaixo foi inserido e a porta do tipo ttyUSB*, correspondente a ESP32 pode ser reconhecida.
```bash
// lista os dispositivos conectados ao barramento serial (tty*)
$ ls /dev/tty*
```

# 2. Programação do Firmware

Após a configuração do setup inicial para programação do firmware, ou seja, a montagem do circuito e reconhecimento do dispositivo ESP32 pelo SO do Linux, as próximas etapas foram a construção do firmware com base nos requisitos estabelecidos no enunciado da atividade.

## 2.1 Configuração Inicial

Primeiramenta, foram atribuidos valores as variáveis correspondens aos pinos, leds e sensores, conforme o trecho do código abaixo. Os valores dos pinos foram atribuidos de acordo com os escolhidos durante a montagem do circuito (GPIO32 e 33). Para os valores iniciais das variáveis `ledValue` e `ldrValue`, foram utilizados os valores indicados no enunciado. Para a variável `ldrMax`, foi atribuído um valor máximo após procedimento de calibração, que será descrito mais a frente nesta seção.

```C
// Definação de variáveis
int ledPin = 33;
int ledValue = 0;

int ldrPin = 32;
int ldrValue = 10;
int ldrMax = 4045;
```

Em seguida, a função padrão `setup()` do Arduino foi modificada para atender aos requisitos do enunciado, conforme o código abaixo.

```
// Função setup de configuração
void setup() {
    Serial.begin(115200);
    
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);

    analogWrite(ledPin, 10);
    
    delay(2000);
    Serial.printf("SmartLamp Initialized.\n");

    // Uncomment line bellow to recalibrate LDR max value
    // calibrate_ldrMax();
}
```

Foram adicionados os comandos `analogWrite(ledPin, 10)`, responsável por iniciar a luminosidade do LED com o valor 10; e a função `calibrate_ldrMax()`, que quando descomentada é responsável por executar o procedimento de calibração.

## 2.2 Programação de Loop principal

## 2.3 Programação de função `processCommand()`
## 2.4 Programação de função `ledUpdate()`
## 2.5 Programação de função `ldrGetValue()`
## 2.6 Programação de função `calibrate_ldrMax()`

# 3. Teste do firmware em laboratório

## 3.1 Gravação de Firmware

Descrever possiveis duvidas e soluções da atividade
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)
Talvez seja necessário segurar por 5 segundos o botão IO0 no momento do carregamento do firmware (durante a mensagem Connecting........................ do Arduino IDE)