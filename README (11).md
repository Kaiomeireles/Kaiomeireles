# Projeto CoralTurtle

## Nomes e RMs
- Kaio Vinicius Meireles Alves RM553282
- Lucas Alves de Souza RM553956
- Lucas de Freitas Pagung RM553242

### Descrição do Projeto

O projeto CoralTurtle visa monitorar a qualidade da água dos oceanos dentro de um coral utilizando uma plataforma ESP32 equipada com sensores. O objetivo é detectar a presença de detritos (plásticos, vidros, etc.) e medir a temperatura da água para identificar possíveis contaminações, como óleo. O sistema coleta e transmite dados em tempo real, contribuindo para a preservação dos ecossistemas marinhos.

### Instruções de Uso

1. **Montagem do Hardware:**
   - Conecte o sensor de temperatura DS18B20 ao ESP32.
   - Conecte o sensor ultrassônico HC-SR04 ao ESP32.
   - Conecte o LCD 16x2 ao ESP32 para exibição dos dados.

2. **Configuração do Software:**
   - Baixe e instale o Arduino IDE.
   - Instale a biblioteca necessária para ESP32, DS18B20, HC-SR04 e LCD.
   - Configure a rede WiFi no código e os parâmetros do broker MQTT.

3. **Carregar o Código:**
   - Carregue o código-fonte no ESP32 através do Arduino IDE.

4. **Execução:**
   - Ligue o sistema.
   - Os dados de temperatura e detecção de detritos serão exibidos no LCD e transmitidos via MQTT.

### Requisitos

- **Hardware:**
  - ESP32
  - Sensor de Temperatura DS18B20
  - Sensor Ultrassônico HC-SR04
  - LCD 16x2
  - Fonte de alimentação adequada

- **Software:**
  - Arduino IDE
  - Bibliotecas para ESP32, DS18B20, HC-SR04 e LCD
  - Conexão WiFi
  - Broker MQTT (e.g., Mosquitto)

### Informações Relevantes

- **MQTT Broker:** Configure o broker MQTT com as credenciais corretas e ajuste os tópicos conforme necessário no código.
- **Localização:** Coloque o dispositivo submerso em um coral fictício ou em uma estrutura adequada para proteção e melhor coleta de dados.
- **Manutenção:** Verifique periodicamente os sensores para garantir a precisão dos dados.

### Simulação Wokwi

Para facilitar a compreensão do projeto, você pode visualizar uma simulação no Wokwi clicando [aqui](https://wokwi.com/projects/399334869149912065)

### Vídeo Explicativo

Assista ao vídeo explicativo [aqui](https://youtu.be/IV25eKL6LPc).

### Código Fonte

Esse é o codigo em Python em zip clicando [aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Grafico.zip)

