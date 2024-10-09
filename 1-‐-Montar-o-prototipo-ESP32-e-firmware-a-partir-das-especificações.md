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


<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/f707b6ca-bcb0-4ee9-938f-09cd3c6a31f0" alt="Circuito." align="center" width=500 /> 
<br><br>
<img src="https://github.com/user-attachments/assets/02eda101-d05d-4356-8674-c820391a6558" alt="Prototipo." align="center" width=520 /> 
</td></tr></table>

Após a montagem do circuito, a alimentação do protótipo foi feita por meio de um cabo USB, conectado na ESP32 e no notebook de teste.

# Reconhecimento da ESP32 pelo SO Linux

Após a conclusão da montagem do circuito, foi verificado se o dispositivo ESP32 estava sendo reconhecido pela interface USB do Linux, por meio do seguinte comando no terminal linux:

```bash
// lista os dispositivos conectados ao barramento serial (tty*)
$ ls /dev/tty*
```

Entretanto, o SO do nosso notebook de teste não reconheceu a placa ESP32, logo a equipe percebeu que precisava habilitar o respectivo driver para que a ESP32 pudesse ser reconhecida. Isto foi feito por meio dos comandos a seguir:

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

Primeiramenta, foram atribuidos valores as variáveis correspondens aos pinos, leds e sensores, conforme o trecho do código abaixo. Os valores dos pinos foram atribuidos de acordo com os pinos escolhidos durante a montagem do circuito (GPIO26 e 27). Para os valores iniciais das variáveis `ledValue` e `ldrValue`, foram utilizados os valores indicados no enunciado. Para a variável `ldrMax`, foi atribuído um valor máximo após procedimento de calibração, que será descrito mais a frente nesta seção.

```C
// Definação de variáveis
int ledPin = 33;
int ledValue = 0;

int ldrPin = 32;
int ldrValue = 10;
int ldrMax = 4045;
```

Em seguida, a função padrão `setup()` do Arduino foi modificada para atender aos requisitos do enunciado, conforme o código abaixo.

```C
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

Foram adicionados os comandos `analogWrite(ledPin, 10)`, responsável por iniciar a luminosidade do LED com o valor 10; e a função `calibrate_ldrMax()`, que quando descomentada é responsável por executar o procedimento de calibração da variável `ldrMax`.

## 2.2 Programação de Loop principal

Após a configuração inicial, a função padrão `loop()` do Arduino foi populada com o código para leitura dos comandos seriais e com a chamada da função `processCommand()`, responsável por disparar ações de acordo com os comandos recebidos.

```C
// Função loop será executada infinitamente pelo ESP32
void loop() {
    // Fica a espera de comandos seriais 
    while (Serial.available() == 0)
    {     
      // Lê o comando serial
      String command = Serial.readString();  
      processCommand(command);
    }   
}
```

A função de loop() será executada indefinidamente pelo ESP32, logo estará sempre a espera de comandos seriais.

## 2.3 Programação da função `processCommand()`

Após a programação do loop principal, foi realizada a programação da função `processCommand`. Ela é responsável por receber um comando serial e verificar se o mesmo é igual (ou não) aos comandos do enunciado, ou seja, `SET_LED`, `GET_LED`, `GET_LDR`. Caso os comandos sejam válidos, as funções `ledUpdate`, `ldrGetValue()`, `ldrGetValue()`, são disparadas e é realizado um envio de resposta de acordo com o comando recebido, respectivamente. Do contrário, a resposta enviada pela placa ESP32 será `ERR Unknown command`.

```C
// Função responsável por processar comandos
void processCommand(String command) 
{
    // Remove qualquer eventual caracter \r\n no final do comando serial
    String driver_command = command;
    driver_command.trim();  
    
    // ---- Condições que comparam comandos pré-estabelecidos e executam ações correspondentes
    // Checa se o comando SET_LED foi recebido na serial
    if (driver_command.indexOf("SET_LED") == 0) 
    {
      int index = driver_command.indexOf("SET_LED");
      ledValue = driver_command.substring(index + 8).toInt();
      if (ledValue >= 0 && ledValue <= 100)
      {
        ledUpdate(ledValue);
        Serial.printf("RES SET_LED %d\r\n", ledValue);  
      }
      else
      {
        Serial.printf("RES SET_LED %d\r\n", -1);  
      }
    }
    // Checa se o comando GET_LED foi recebido na serial
    else if (driver_command == "GET_LED") 
    {
      Serial.printf("RES GET_LED %d\r\n", ledValue);  
    }
    // Checa se o comando GET_LDR foi recebido na serial
    else if (driver_command == "GET_LDR")
    {
      ldrValue = ldrGetValue();
      Serial.printf("RES GET_LDR  %d\r\n", ldrValue);  
    }
    // Checa se o comando qualquer outro comando diferente dos pre-estabelecidos foi recebido na serial
    else
    {
      Serial.println("ERR Unknown command");
    }   
}
```

## 2.4 Programação das funções `ledUpdate()` e `ldrGetValue()`

Na sequência da programação da função `processCommand()`, foram programadas as funções `ledUpdate()` e `ldrGetValue()`. A função `ledUpdate()` é responsável por atualizar o valor do LED por meio do inteiro 'X' recebido pelo comando `SET_LED X`. Para isto, primeiramente deve-se fazer uma normalização dos valores de 0-100 para 0-255, conforme descrito no enunciado da atividade. Esta normalização foi realizada utilizando a função built-in `map()` do Arduino. Em seguida, o valor normalizado foi escrito no pino que o LED está conectado, modificando sua intensidade. O código abaixo apresenta a função `ledUpdate()`.

```C
// Função para atualizar o valor do LED
void ledUpdate(int ledValue) {
    // Normalizeação do valor do LED antes de envio para a porta correspondente
    int ledValueNormalized = map(ledValue, 0, 100, 0, 255);

    // Envio de valor normazliado para a porta correspondente
    analogWrite(ledPin, ledValueNormalized);
}
```

A função `ldrGetValue()` é responsável por ler o valor do sensor LDR, normalizar o valor lido, e retorná-lo. A leitura do valor do sensor LDR foi feita utiliando a função `analogRead(ldrPin)`. Em seguida, foi realizada a normalização do valor lido para a escala de 0-ldrMax para 0-255, conforme descrito no enunciado da atividade. Esta normalização também foi realizada utilizando a função built-in `map()` do Arduino. Por fim, o valor normalizado foi passado como retorno da função. O código abaixo apresenta a função `ldrGetValue()`.

```
// Função para ler o valor do LDR
int ldrGetValue() {
    // Leitura do sensor LDR
    int value = analogRead(ldrPin); 
    //Serial.printf("LDR sensor value: %d\n", value);

    // Normalização do valor do sensor LDR para a faixa de 0 a 100
    int ldrNormalizedValue = map(value, 0, ldrMax, 0, 100);
    return ldrNormalizedValue;
}
```

## 2.5 Programação de função `calibrate_ldrMax()`

Para conseguir achar um valor máximo para leitura do LDR, a função `calibrate_ldrMax()` foi criada. ElA é chamada no setup da função e, assim que o firmware é gravado na ESP32, permite ao usuário, por meio de um loop infinito, encontrar o valor máximo de luminosidade de acordo com o ambiente em que o protótipo se encontra. O valor máximo pode ser encontrado, por exemplo, quando se aponta uma lanterna de celular para o sensor LDR.

```
// Função responsável por calibrar o valor máximo do LDR
void calibrate_ldrMax()
{   
  // O Loop abaixo é utilizado para encontrar o valor maximo do LDR ao
  // se apontar, por exemplo, a lanterna do celular para o sensor)       
  while (true)
  {
    // Leitura de valor do sensor LDR
    int value = analogRead(ldrPin); 
    Serial.printf("LDR sensor value: %d\n", value);
    delay(500);
  }
}
```

Após o valor máximo ser encontrado, basta atribuir seu valor a variável ldrMax e deve-se também comentar a função `calibrate_ldrMax()`, pois não será mais necessária no ambiente em questão.

# 3. Teste do firmware em laboratório

Por fim, a última etapa da atividade foi gravar o firmware desenvolvido no protótipo e verificar se seu funcionamento estava de acordo com as regras do enunciado. Foi realizada a gravação de firmware e as seções a seguir atestam o bom funcionamento em todos os comandos do enunciado.

# 3.1 Teste do comando SET_LED

A figura abaixo exemplifica o comportamento esperado do firmware ao receber o comando SET_LED 50. Nela, pode ser visto que o led muda a intensidade de acordo com o comando recebido. O firmware responde RES SET_LED 1, pois se trata de um comando válido.

<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/2ab53416-2ac3-40e3-9775-20f5d8448ec0" alt="SET_LED_50." align="center" width=500 /> 
</td></tr></table>



A figura abaixo exemplifica o comportamento esperado do firmware ao receber o comando SET_LED 500. Nela, pode ser visto que o led não muda de intensidade de acordo com o comando recebido, pois a faixa de não está entre 0-100. O firmware responde RES SET_LED -1, pois se trata de um comando inválido.

<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/30c1ae55-92d7-4553-aa3e-4f0b03e3c1c8" alt="SET_LED_500." align="center" width=500 />
<br><br>
<img src="https://github.com/user-attachments/assets/c082af58-0b25-4512-8ff6-94addf150fe6" alt="SET_LED_50." align="center" width=500 /> 
</td></tr></table>

# 3.2 Teste do comando GET_LED

A figura abaixo exemplifica o comportamento esperado do firmware ao receber o comando GET_LED. Nela, pode ser visto que o firmware responde ao comando com o último valor de luminosidade configurado (RES GET_LED Y).

<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/c4c6e223-6298-4d5c-ab6f-f09b9a1d4cc5" alt="GET_LED." align="center" width=500 /> 
</td></tr></table>

# 3.3 Teste do comando GET_LDR

A figura abaixo exemplifica o comportamento esperado do firmware ao receber o comando GET_LDR. Nela, pode ser visto que o firmware responde ao comando com o último valor de lido pelo sensor LDR (RES GET_LDR Z).

<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/54f22df0-e038-4037-8a6c-9adf5e0c25c1" alt=GET_LDR align="center" width=500/>
<br><br>
</td></tr></table>

Por fim, decidimos mostrar um exemplo do funcionamento da função de calibração do valor máximo da escala do LDR. A figura a seguir mostrar a função `calibrate_ldrMax()` em execução e um celular apontado para o sensor LDR com o objetivo de obter o valor máximo do sensor para o ambiente em questão.

<table align="center"><tr><td align="center" width="9999">
<img src="https://github.com/user-attachments/assets/c2baac69-5ce4-4719-8b00-34055359f473" alt=GET_LDR align="center" width=500/>
<br><br>
</td></tr></table>




