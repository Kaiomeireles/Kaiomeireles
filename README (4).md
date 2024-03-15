# Monitoramento Ambiental com Node-RED e Arduino

Este é um projeto de monitoramento ambiental utilizando um microcontrolador Arduino, sensores de temperatura e umidade DHT11, um sensor de luminosidade (LDR) e um sensor ultrassônico para medir a distância.

## Hardware Necessário

- Arduino Uno ou compatível
- Sensor de temperatura e umidade DHT11
- Sensor de luminosidade (LDR)
- Sensor ultrassônico (HC-SR04)
- Jumpers e cabos para conexões

## Instalação de Bibliotecas

Este projeto faz uso das seguintes bibliotecas:

- ArduinoJson: Para serialização de dados em formato JSON. Pode ser instalada através do Library Manager do Arduino IDE.
- DHT: Biblioteca para o sensor de temperatura e umidade DHT11.

Certifique-se de instalar essas bibliotecas antes de compilar o código.

## Conexões de Hardware

### Pinagem:

- **LDR**: Conecte o terminal do LDR ao pino analógico A3 do Arduino.
- **DHT11**: Conecte o pino de dados do sensor ao pino digital 7 do Arduino.
- **Sensor Ultrassônico HC-SR04**: Conecte o pino TRIGGER do sensor ao pino digital 9 e o pino ECHO ao pino digital 8 do Arduino.

## Funcionamento do Código

Para uma descrição detalhada do funcionamento do código e como ele interage com o Arduino, veja [aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/ArduinoJSON).


### Funções Principais:

- `readLDR()`: Função para ler o valor do sensor de luminosidade (LDR) e retornar o valor lido.
- `readUltrasonicDistance(int triggerPin, int echoPin)`: Função para medir a distância usando o sensor ultrassônico e retornar o valor da distância em centímetros.
- `readDHT()`: Função para ler os valores de temperatura e umidade do sensor DHT11, além de ler o valor do LDR e medir a distância usando o sensor ultrassônico. Os valores lidos são então serializados em formato JSON e enviados pela porta serial.

### Loop Principal:

No loop principal, a função `readDHT()` é chamada a cada 3 segundos para atualizar os dados e enviá-los pela porta serial.

## Como Usar com Node-RED

1. Instale o Node-RED em seu sistema, se ainda não estiver instalado.
2. Instale as seguintes bibliotecas do Node-RED:
   - `node-red-dashboard`: Para criar o dashboard.
   - `node-red-node-serialport`: Para comunicação serial com o Arduino.
3. Configure o Node-RED para receber dados do Arduino via porta serial.
4. Crie um dashboard no Node-RED com três gráficos separados para distância, temperatura e luminosidade.
5. Para uma descrição detalhada do funcionamento do código e como ele interage com o Node-RED, veja [aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/flows.json).
## Imagens

1. Imagem do Arduino:
   ![Arduino](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/WhatsApp%20Image%202024-03-14%20at%2010.25.06%20PM.jpeg)

2. Imagem do Node-RED:
   ![Node-RED](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/WhatsApp%20Image%202024-03-14%20at%2010.33.56%20PM.jpeg)

3. Imagem do Dashboard:
   ![Dashboard](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/WhatsApp%20Image%202024-03-14%20at%2010.33.31%20PM.jpeg)

## Notas

- Certifique-se de ter os sensores devidamente alimentados e conectados corretamente para um funcionamento adequado.
- Ajuste os valores de calibração conforme necessário para atender às suas condições ambientais específicas.
- No Node-RED, crie um dashboard com três gráficos separados para mostrar os dados de distância, temperatura e luminosidade.

## Contribuidores
- Kaio Vinicius Meireles Alves RM553282
- Lucas Alves de Souza RM553956
- Lucas de Freitas Pagung RM553242
- Guilherme Fernandes de Freitas RM554323
- João Pedro Chizzolini de Freitas RM553172
