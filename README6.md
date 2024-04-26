Claro! Aqui está um exemplo de README para o código que você forneceu:

---

# Medição de Distância Ultrassônica e Leitura do Sensor LDR

Este é um exemplo de código Arduino que realiza medição de distância usando um sensor ultrassônico e leitura de luminosidade utilizando um sensor LDR (Light Dependent Resistor). Os dados são então serializados em formato JSON e enviados pela porta serial.

## Requisitos

- Arduino IDE instalado no seu computador.
- Biblioteca ArduinoJson instalada na sua Arduino IDE. Você pode encontrar instruções de instalação [aqui](https://arduinojson.org/v6/doc/installation/).

## Componentes Utilizados

- Sensor ultrassônico HC-SR04.
- Sensor LDR.
- Arduino (qualquer modelo que tenha pelo menos duas portas digitais e uma porta analógica).

## Conexões

- Conecte o pino TRIG do sensor ultrassônico ao pino 10 do Arduino.
- Conecte o pino ECHO do sensor ultrassônico ao pino 8 do Arduino.
- Conecte o pino do sensor LDR a qualquer porta analógica do Arduino (neste exemplo, estamos utilizando o pino A0).

## Funcionamento

1. O código realiza uma medição de distância utilizando o sensor ultrassônico e calcula a distância em centímetros.
2. Também faz uma leitura do sensor LDR para obter a luminosidade ambiente.
3. Os dados são então armazenados em um objeto JSON.
4. O objeto JSON é serializado e enviado pela porta serial em formato legível.

## Instalação e Uso

1. Abra o código na Arduino IDE.
2. Conecte seu Arduino ao computador.
3. Selecione o tipo de placa e a porta correta na Arduino IDE.
4. Faça o upload do código para o Arduino.
5. Abra o Monitor Serial na Arduino IDE para visualizar os dados enviados.

## Notas

- Certifique-se de ter instalado a biblioteca ArduinoJson antes de compilar o código.
- Ajuste os pinos de acordo com a sua configuração de hardware, se necessário.

![MQTT](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/MQTT%20Websocket%20Client%20-%20Google%20Chrome%204_25_2024%2010_50_25%20PM.png)
![Node-Red](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/MQTT%20Websocket%20Client%20-%20Google%20Chrome%204_25_2024%2010_50_30%20PM.png)


##Codigo
#include <ArduinoJson.h> // Inclua a biblioteca ArduinoJson

int cm = 0;
int triggerPin = 10;
int echoPin = 8;
int ldrPin = A0; // Defina o pino para o sensor LDR

long readUltrasonicDistance(int triggerPin, int echoPin)
{
  pinMode(triggerPin, OUTPUT);  
  digitalWrite(triggerPin, LOW);
  delayMicroseconds(2);
 
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);  
  pinMode(echoPin, INPUT);
  
  return pulseIn(echoPin, HIGH);
}

void setup()
{
  Serial.begin(9600);
}

void loop()
{  
  cm = 0.01723 * readUltrasonicDistance(triggerPin, echoPin);
  int ldrValue = analogRead(ldrPin); // Leitura do sensor LDR

  // Criar um objeto JSON
  StaticJsonDocument<200> doc;
  doc["distance_cm"] = cm; // Adicionar a variável cm ao JSON
  doc["ldr"] = ldrValue; // Adicionar a leitura do LDR ao JSON

  // Serializar o objeto JSON para enviar pela porta serial
  serializeJson(doc, Serial);
  Serial.println(); // Adicionar uma quebra de linha para separar os dados

  delay(4000); 
}


## Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir um problema ou enviar uma solicitação de recebimento para melhorar este exemplo.

---

Você pode ajustar este README conforme necessário, adicionando mais detalhes ou informações específicas sobre o seu projeto.

## Nomes

- Kaio Vinicius Meireles Alves RM 553282
- Guilherme Fernandes de Freitas RM 554323
- Joao Pedro RM 553172
- Lucas Alves de Souza RM 553956
- Lucas Pagung de Freitas RM 553242
