# Software Microcontrolador ESP32

**Universidade Eduardo Mondlane — Trabalho de Licenciatura**
*Desenvolvimento de um Sistema de Rastreamento Solar, baseado em IoT, para Monitoramento e Controlo Remoto de Painel Solar*
Autor: Pedro, Elves Benjamim

Software (`Software-Microcontrolador.ino`) para um ESP32 que orienta um painel solar com dois servomotores, mede as suas grandezas eléctricas e ambientais, e comunica com um sistema web via MQTT. A configuração é feita por Bluetooth.

---

## Funcionalidades

- **Rastreamento solar** em azimute e elevação, em modo automático (segue os ângulos enviados pelo servidor) ou manual.
- **Monitoramento**: tensão e corrente do painel, iluminância, temperatura e posição actual (azimute e elevação).
- **Comunicação MQTT** com o servidor (recepção de comandos e dados solares, envio do dashboard).
- **Sincronização de hora** por GPS (com fix real) e NTP como alternativa.
- **Localização** obtida do GPS e guardada na memória não volátil (NVS) quando muda 200 m ou mais.
- **Configuração por Bluetooth**: broker MQTT, IDs do painel e do utilizador, offset angular e rede WiFi.
- **Display TFT** com hora, data, modo, estado das ligações e ícones de notificação.
- **Persistência**: a última configuração (incluindo a última rede WiFi) é carregada no arranque.


## Compilação

### Placa
- Arduino IDE com o *core* **esp32** (Espressif).
- Placa: **ESP32 Dev Module**.
- Se der erro de tamanho, use um esquema de partições maior: *Tools → Partition Scheme → Huge APP*. O WiFi e o Bluetooth juntos ocupam muita flash.

### Bibliotecas (Library Manager)

| Biblioteca |
|---|
| Adafruit BMP280 Library |
| Adafruit GFX Library |
| Adafruit QMC5883P |
| Adafruit ST7735 and ST7789 Library |
| ArduinoJson |
| BH1750 |
| ESP32Servo |
| PubSubClient |
| TinyGPSPlus |

`WiFi`, `BluetoothSerial`, `Preferences`, `SPI` e `Wire` já vêm com o *core* do ESP32.

### Antes de gravar
Edite os valores por defeito no início do ficheiro:

```cpp
String wifiSsid     = "...";   // rede WiFi inicial
String wifiPassword = "...";
String mqtt_broker  = "...";   // IP do broker
String PANEL        = "...";   // ID do painel
String USER         = "...";   // ID do utilizador
const char* TIME_ZONE = "CAT-2";  // Moçambique (UTC+2)
```

Estes valores só são usados enquanto não houver nada guardado na NVS. Depois da primeira configuração por Bluetooth, passam a valer os guardados.

---

## Funcionamento

### 1. Arranque
1. Carrega a configuração da NVS (rede WiFi, broker, IDs, offset) e a última localização.
2. Liga ao WiFi, inicia o Bluetooth (`SolarTracker-ESP32`), os sensores, o GPS e o display.
3. Entra no **ecrã de calibração**.

### 2. Calibração de orientação
O sistema só começa a rastrear depois de a calibração terminar. Rode o painel até a leitura do magnetómetro ficar em **0° / 360° (±1°)**, isto é, apontado a norte. A declinação magnética usada é de **−10,5°** (`DECLINATION`). Depois disso, o ecrã principal aparece e os servos e o MQTT são activados.

### 3. Sincronização de hora
| Situação | Fonte de hora |
|---|---|
| GPS com fix real e data plausível (ano 2025–2099) | **GPS** (re-sincroniza a cada 60 s) |
| Sem fix de GPS, WiFi com internet | **NTP** (`pool.ntp.org`, `time.google.com`) |
| GPS perdido depois de sincronizado | Relógio interno do ESP32 |

O GPS só é aceite com fix, porque a biblioteca TinyGPS++ pode marcar data e hora como válidas mesmo sem fix, com valores zerados. O fuso horário é `CAT-2`.

### 4. Ciclo principal
- A cada 500 ms: verifica WiFi, actualiza a hora, a localização, os sensores e o display, e tenta ligar ao MQTT se estiver desligado.
- A cada 5 s (com MQTT ligado): verifica se mudou o dia e, **só durante o dia** (entre nascer e pôr do sol), publica o dashboard.
- Os servos movem-se continuamente em direcção aos ângulos pedidos.

### 5. Controlo dos servos
- **Azimute**: `servo = 90 + ANGLE_OFFSET − azimute_solar`, limitado a 0–180°, com movimento suave de 1° a cada 20 ms.
- **Elevação**: servo controlado por velocidade, com realimentação do ângulo medido pelo MPU6500. Tolerância de 3,9°, limites 2° a 100°. Para se o sensor falhar.

### 6. Mudança de dia
Se a data do ESP32 for diferente da data dos últimos dados solares recebidos, o dispositivo republica `/info` (latitude e longitude) para pedir novos dados ao servidor. Repete no máximo a cada 30 s.

---

## MQTT

Porta `1883`, sem autenticação nem TLS. O *client ID* é `ESP-<efuse MAC>`.

### Subscreve

| Tópico | Payload | Efeito |
|---|---|---|
| `solar/<PANEL>/sunservice` | `{"sunrise":"2026-12-03T05:12:00","sunset":"2026-12-03T18:30:00"}` | Define o período diurno. As duas datas têm de ser do mesmo dia (ISO 8601). |
| `solar/<PANEL>/control` | `{"azimuth":120.5,"elevation":45,"mode":"manual"}` | Define o azimute solar, a elevação e o modo (`manual` ou `automatic`). Todos os campos são opcionais. |

### Publica

| Tópico | Payload | Quando |
|---|---|---|
| `solar/<USER>/<PANEL>/info` | `{"latitude":-25.9,"longitude":32.5}` | Localização nova (mudança ≥ 200 m) e pedido de dados de um novo dia |
| `solar/<USER>/<PANEL>/dashboard` | ver abaixo | A cada 5 s, só de dia |

```json
{
  "data": { "voltage": 0.0, "current": 0.0, "luminosity": 0.0, "temperature": 0.0 },
  "position": { "actual_azimuth": 0.0, "actual_elevation": 0.0 }
}
```

---

## Configuração por Bluetooth

Emparelhe com o dispositivo **`SolarTracker-ESP32`** e use uma app de terminal serial Bluetooth. Envie **um JSON por linha**, terminado em `\n`, com no máximo 512 caracteres. Os campos são todos opcionais, mas é preciso enviar pelo menos um.

| Campo | Tipo | Regra |
|---|---|---|
| `mqtt_broker` | texto | Endereço IPv4 válido |
| `panel_id` | texto | 1 a 64 caracteres |
| `user_id` | texto | 1 a 64 caracteres |
| `angle_offset` | número | −90 a 90 (graus) |
| `wifi_ssid` | texto | 1 a 32 caracteres. Exige `wifi_password` na mesma mensagem |
| `wifi_password` | texto | Vazio (rede aberta) ou 8 a 63 caracteres. Sozinho, aplica-se à rede actual |

### Exemplos

Mudar de rede WiFi:
```json
{"wifi_ssid":"MinhaRede","wifi_password":"minhasenha123"}
```

Rede aberta:
```json
{"wifi_ssid":"RedeAberta","wifi_password":""}
```

Mudar o broker e o offset de uma vez:
```json
{"mqtt_broker":"192.168.1.50","angle_offset":-5.5}
```

### Respostas

```json
{"status":"success","message":"Configuracao actualizada"}
{"status":"success","message":"Configuracao guardada. A ligar a nova rede WiFi"}
{"status":"error","message":"SSID invalido (1 a 32 caracteres)"}
```

Ao trocar de rede, chega depois uma segunda mensagem com o resultado:

```json
{"status":"success","message":"WiFi ligado","ssid":"MinhaRede","ip":"192.168.1.20"}
{"status":"error","message":"Falha ao ligar a rede WiFi. Verifique SSID e password","ssid":"MinhaRede"}
```

> A configuração é guardada **antes** de confirmar a ligação. Se a rede estiver errada, o Bluetooth continua a funcionar e pode reenviar os dados certos.

---

## Memória não volátil (NVS)

| Namespace | Chaves | Conteúdo |
|---|---|---|
| `mqtt-config` | `broker`, `panel`, `user`, `angle`, `ssid`, `wpass` | Configuração recebida por Bluetooth, incluindo a última rede WiFi |
| `solar-tracker` | `latitude`, `longitude`, `loc_valid` | Última localização obtida pelo GPS |

---

## Segurança

- A palavra-passe WiFi é guardada **em texto simples** na NVS.
- O Bluetooth não tem PIN. Quem estiver ao alcance pode alterar a configuração.
- O MQTT usa a porta 1883 sem autenticação nem encriptação.
- Não publique o código com credenciais reais.

---

## Estrutura do código

| Secção | Descrição |
|---|---|
| Pinos e constantes | Definições de hardware, calibração dos sensores analógicos |
| `loadConfiguration` / `saveConfiguration` | Leitura e escrita da NVS |
| `processBluetoothMessage` / `checkBluetooth` | Comandos de configuração por Bluetooth |
| `feedGPS` / `updateGPSLocation` | Leitura NMEA e gestão da localização |
| `gpsTimeIsReliable` / `updateSystemTime` | Lógica de hora GPS e NTP |
| `check_WiFi` / `check_MQTT` | Ligações de rede |
| `readSensors` / `getPanelVoltage` / `getPanelCurrent` | Medições |
| `updateServo*Movement` | Controlo dos servos |
| `processSunservice` / `processControl` | Tratamento das mensagens MQTT recebidas |
| `publishInfo` / `publishDashboard` | Mensagens MQTT enviadas |
| `draw*` / `updateDisplay` | Interface no TFT |
| `setup` / `loop` | Arranque e ciclo principal |