# README - Sistema de Monitoramento de Temperatura e Pulso para o Hospital do Instituto da Criança e do Adolescente

## Descrição do Projeto
Este projeto consiste em um sistema de monitoramento de temperatura e pulso, desenvolvido para ser utilizado no Hospital do Instituto da Criança e do Adolescente. O sistema é capaz de medir a temperatura ambiente e o pulso de um paciente e enviar esses dados para uma plataforma de monitoramento centralizada.

## Componentes Utilizados
- ESP32: Placa de desenvolvimento utilizada para controlar e enviar os dados.
- Sensor de Temperatura: Utilizado para medir a temperatura ambiente.
- Sensor de Pulso: Responsável por medir o pulso do paciente.
- LCD: Display utilizado para exibir os valores medidos localmente.
- WiFi: Utilizado para conectar o dispositivo à rede local e enviar os dados para a plataforma centralizada.
- MQTT: Protocolo de mensagens utilizado para enviar os dados para a plataforma de monitoramento.
## Como Usar com Node-RED

1. Instale o Node-RED em seu sistema, se ainda não estiver instalado.
2. Instale as seguintes bibliotecas do Node-RED:
   - `node-red-dashboard`: Para criar o dashboard.
   - `node-red-node-serialport`: Para comunicação serial com o ArduinoESP32.
3. Para uma descrição detalhada do funcionamento do código e como ele interage com o Node-RED, veja [aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/node-red.json).

## Configuração do Projeto
### Hardware
- Conecte os sensores de temperatura e pulso aos pinos especificados no código.
- Conecte o display LCD aos pinos especificados no código.
- Certifique-se de alimentar o ESP32 de acordo com as especificações da placa.
1. Imagem do Arduino:
   ![ArduinoESP32](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Node-RED%20_%20Fluxo%202%20-%20Google%20Chrome%2003_04_2024%2020_31_07.png)

2. Imagem do Node-RED:
   ![Node-RED](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Node-RED%20_%20Fluxo%202%20-%20Google%20Chrome%2003_04_2024%2020_31_01.png)

3. Imagem do Dashboard:
   ![Dashboard](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Node-RED%20Dashboard%20-%20Google%20Chrome%2003_04_2024%2020_30_40.png)
### Software
- Carregue o código fornecido no ESP32 utilizando a IDE Arduino ou outra ferramenta de programação compatível.
- Certifique-se de modificar as configurações de rede WiFi (SSID e senha) e o endereço do servidor MQTT, se necessário.

## Funcionamento
- O dispositivo irá se conectar à rede WiFi especificada e ao servidor MQTT.
- Ele irá ler os valores do sensor de temperatura e do sensor de pulso periodicamente.
- Os valores medidos serão exibidos no display LCD localmente.
- Os valores também serão enviados via MQTT para a plataforma de monitoramento centralizada.
- Caso a conexão com o servidor MQTT seja perdida, o dispositivo tentará se reconectar automaticamente.

## Video Explicativo

- Para entender melhor como funciona clicando [aqui](https://www.youtube.com/watch?v=PNZRzyraub0&ab_channel=KaioMeireles)

## Simulação no Wokwi

- Você pode simular o projeto no Wokwi clicando [aqui](https://wokwi.com/projects/393814468498605057).
- Estrutura do Repositório
- [aqui](https://github.com/Kaiomeireles/Kaiomeireles/blob/main/Wokwi%20MQTT.zip): Contém o código-fonte do projeto.
- README.md: Documentação detalhada do projeto.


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