# Monitoramento Ambiental IoT: Integração ESP32, MQTT e Oracle SQL

## 📝 Descrição do Projeto
Este projeto consiste em uma plataforma de monitoramento climático inteligente que integra dados de sensores locais (simulados via ESP32) com dados meteorológicos em tempo real de uma API externa (OpenWeather). A solução utiliza uma arquitetura baseada em eventos com protocolo MQTT para comunicação, processamento via Node-RED e persistência robusta em banco de dados Oracle SQL.

## 🏗️ Arquitetura da Solução
A arquitetura foi desenhada para garantir escalabilidade e integridade dos dados:

- **Dispositivo IoT:** ESP32 simulado enviando telemetria (Temperatura e Umidade) via JSON.
- **Protocolo de Comunicação:** MQTT utilizando broker privado HiveMQ (porta 8883 com TLS).
- **Processamento de Dados:** Node-RED atuando como middleware para filtragem, conversão de tipos e orquestração de logs.
- **Integração Externa:** Consumo de API RESTful (OpenWeatherMap) para comparação de dados regionais.
- **Persistência:** Banco de Dados Oracle SQL para armazenamento histórico de leituras.
- **Visualização:** Dashboard interativo no Node-RED com indicadores (Gauges) e gráficos históricos.

## 🛠️ Tecnologias Utilizadas
- **Linguagens:** C++ (Firmware ESP32), JavaScript (Lógica Node-RED), SQL (Oracle DDL/DML).
- **Ferramentas:** Node-RED, Oracle SQL Developer, HiveMQ Cloud, Arduino IDE.
- **APIs:** OpenWeatherMap API.

## 📂 Estrutura de Arquivos
```
/esp32        -> Código-fonte .ino para o firmware do microcontrolador
/node-red     -> Arquivo .json para importação do fluxo
/database     -> Script .sql para criação da tabela e restrições
```

## 🚀 Como Executar

### 1. Banco de Dados
Execute o script SQL fornecido no seu ambiente Oracle para criar a tabela `TB_CLIMA_IOT`.

### 2. Node-RED
Importe o arquivo JSON e configure:
- Credenciais do cluster HiveMQ
- API Key do OpenWeather

### 3. ESP32
Carregue o código no microcontrolador (ou simulador), garantindo que:
- Wi-Fi esteja configurado corretamente
- Credenciais MQTT estejam válidas

### 4. Dashboard
Acesse:
```
http://localhost:1880/ui
```
para visualizar o monitoramento em tempo real.
