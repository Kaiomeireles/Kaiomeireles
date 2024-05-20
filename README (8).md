---

# Sistema de Monitoramento de Temperatura e Pulso para o Hospital do Instituto da Criança e do Adolescente

## Descrição do Projeto
Este projeto consiste em um sistema de monitoramento de temperatura e pulso, desenvolvido para ser utilizado no Hospital do Instituto da Criança e do Adolescente. O sistema é capaz de medir a temperatura ambiente e o pulso de um paciente e enviar esses dados para uma plataforma de monitoramento centralizada utilizando o protocolo MQTT.

## Componentes Utilizados
- **ESP32:** Placa de desenvolvimento utilizada para controlar e enviar os dados.
- **Sensor de Temperatura (DHT11):** Utilizado para medir a temperatura ambiente.
- **Sensor de Pulso (PulseSensor):** Responsável por medir o pulso do paciente.
- **Display LCD (16x2):** Utilizado para exibir os valores medidos localmente.
- **WiFi:** Utilizado para conectar o dispositivo à rede local e enviar os dados para a plataforma centralizada.
- **MQTT:** Protocolo de mensagens utilizado para enviar os dados para a plataforma de monitoramento.

## Arquitetura do Sistema
![Arquitetura do Sistema](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Captura%20de%20tela%202024-05-20%20130719.png)

### Descrição da Arquitetura
1. **Sensores:** Coletam dados de temperatura e pulso.
2. **ESP32:** Processa os dados dos sensores e os envia via WiFi.
3. **Broker MQTT:** Recebe os dados enviados pelo ESP32.
4. **Node-RED:** Plataforma de monitoramento que processa e exibe os dados em um dashboard.

## Como Usar com Node-RED

1. **Instalação do Node-RED:**
   - Instale o Node-RED em seu sistema, se ainda não estiver instalado.
   - Comando de instalação: `npm install -g --unsafe-perm node-red`

2. **Instalação de Bibliotecas:**
   - `node-red-dashboard`: Para criar o dashboard.
     ```bash
     cd ~/.node-red
     npm install node-red-dashboard
     ```
   - `node-red-node-serialport`: Para comunicação serial com o ESP32.
     ```bash
     cd ~/.node-red
     npm install node-red-node-serialport
     ```

3. **Importação do Fluxo no Node-RED:**
   - Importe o fluxo Node-RED fornecido no repositório ([fluxo.json](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Wokwi%20MQTT.zip)) para configurar o dashboard e a lógica de processamento dos dados.

## Configuração do Projeto
### Hardware
1. **Conexões:**
   - Conecte o sensor de temperatura (DHT11) ao pino D4 do ESP32.
   - Conecte o sensor de pulso ao pino A0 do ESP32.
   - Conecte o display LCD aos pinos especificados no código (D1, D2, D3, D5, D6, D7).
   - Certifique-se de alimentar o ESP32 de acordo com as especificações da placa.

2. **Diagrama de Conexões:**
   ![Esquema de Conexões](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Captura%20de%20tela%202024-05-20%20131109.png)

### Software
1. **Configuração de Rede e MQTT:**
   - Modifique as configurações de rede WiFi (SSID e senha) e o endereço do servidor MQTT no código do ESP32.
   ```cpp
   #define WIFI_SSID "your_wifi_ssid"
   #define WIFI_PASSWORD "your_wifi_password"
   #define MQTT_SERVER "your_mqtt_server_address"
   ```

2. **Carregamento do Código:**
   - Carregue o código fornecido no ESP32 utilizando a IDE Arduino ou outra ferramenta de programação compatível.
   - Código exemplo: [sensor_temperatura_pulso.ino](dispositivos-iot/sensor_temperatura_pulso.ino)

### Funcionamento
1. **Conexão à Rede WiFi e MQTT:**
   - O dispositivo irá se conectar à rede WiFi especificada e ao servidor MQTT.
   - Código de conexão WiFi e MQTT:
   ```cpp
   void setup() {
       // Configuração WiFi
       WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
       while (WiFi.status() != WL_CONNECTED) {
           delay(1000);
       }

       // Configuração MQTT
       client.setServer(MQTT_SERVER, 1883);
       client.setCallback(callback);
   }

   void loop() {
       // Reconexão MQTT
       if (!client.connected()) {
           reconnect();
       }
       client.loop();
   }
   ```

2. **Leitura e Publicação dos Dados:**
   - O dispositivo irá ler os valores do sensor de temperatura e do sensor de pulso periodicamente.
   - Os valores medidos serão exibidos no display LCD localmente.
   - Os valores também serão enviados via MQTT para a plataforma de monitoramento centralizada.
   - Código de leitura e publicação:
   ```cpp
   void loop() {
       // Leitura dos Sensores
       float temperatura = dht.readTemperature();
       int pulso = analogRead(PULSO_PIN);

       // Exibição no LCD
       lcd.setCursor(0, 0);
       lcd.print("Temp: " + String(temperatura) + "C");
       lcd.setCursor(0, 1);
       lcd.print("Pulso: " + String(pulso));

       // Publicação via MQTT
       client.publish("hospital/temperatura", String(temperatura).c_str());
       client.publish("hospital/pulso", String(pulso).c_str());

       delay(2000);  // Atraso entre leituras
   }
   ```

3. **Reconexão Automática:**
   - Caso a conexão com o servidor MQTT seja perdida, o dispositivo tentará se reconectar automaticamente.

## Demonstração das Funcionalidades
Para uma demonstração prática das funcionalidades, siga as etapas abaixo:

1. **Conexão e Configuração:**
   - Conecte o ESP32 à rede WiFi e ao servidor MQTT configurados.
   - Verifique a comunicação e a publicação dos dados.

2. **Visualização no Node-RED Dashboard:**
   - Abra o dashboard do Node-RED e visualize os dados de temperatura e pulso em tempo real.

3. **Demonstração Vídeo:**
   - Assista ao vídeo explicativo clicando [aqui](https://www.youtube.com/watch?v=PNZRzyraub0&ab_channel=KaioMeireles).

## Simulação no Wokwi
- Você pode simular o projeto no Wokwi clicando [aqui](https://wokwi.com/projects/393814468498605057).

## Estrutura do Repositório
- [Aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Wokwi%20MQTT.zip): Contém o código-fonte do projeto.
- `README.md`: Documentação detalhada do projeto.
- `docs`: Contém diagramas e documentação adicional.
- `dispositivos-iot`: Código para os sensores de temperatura e pulso.
- `backend`: Fluxo Node-RED e configuração do back-end.
- `mqtt-broker`: Configuração do broker MQTT.
- `imagens`: Imagens do hardware, Node-RED e dashboard.

## Licença
Este projeto está licenciado sob a [Licença MIT](https://opensource.org/licenses/MIT).

## Contato
Para mais informações ou suporte, entre em contato com [Kaio Meireles] em [kaio.meireles@outlook.com].

## Notas Adicionais
- Este projeto pode ser expandido para incluir mais sensores ou funcionalidades, conforme necessário pelo Hospital do Instituto da Criança e do Adolescente.
- Certifique-se de seguir todas as regulamentações e protocolos de segurança ao implementar este sistema em um ambiente hospitalar.

## Contribuidores
- Kaio Vinicius Meireles Alves RM553282
- Lucas Alves de Souza RM553956
- Lucas de Freitas Pagung RM553242
- Guilherme Fernandes de Freitas RM554323
- João Pedro Chizzolini de Freitas RM553172

---
