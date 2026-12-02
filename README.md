# Sistema de Rastreamento Solar baseado em IoT

Trabalho de Licenciatura, Universidade Eduardo Mondlane.
Autor: Pedro, Elves Benjamim.

Sistema que orienta um painel solar com dois servomotores para seguir o Sol, mede o desempenho do painel e as condições ambientais, e envia os dados em tempo real para uma aplicação web, onde podem ser acompanhados e controlados remotamente.

## Visão geral

O projecto tem dois componentes que comunicam por MQTT:

| Componente | Pasta | Descrição |
|---|---|---|
| Software do microcontrolador | `Esp32/` | ESP32 que controla o rastreador, lê os sensores e publica dados |
| Aplicação web | `Web Application/` | Servidor Django que recebe, guarda e apresenta os dados e envia comandos |


## Estrutura do repositório

```
.
├── Esp32/                                  # Software do microcontrolador
│   ├── Software-Microcontrolador/
│   │   └── Software-Microcontrolador.ino   # Código principal do ESP32
│   └── README.md                           # Documentação do software
├── Web Application/                        # Aplicação web (Django)
│   ├── solar_tracker_system/               # App principal do sistema
│   │   ├── api/...                         # Endpoints REST (Django REST Framework)
│   │   ├── migrations/...                  # Migrações da base de dados
│   │   ├── mqtt/...                        # Cliente MQTT: recebe dados do ESP32 e envia comandos
│   │   ├── services/...                    # Lógica de negócio (ex.: cálculos solares, processamento de leituras)
│   │   ├── static/...                      # Ficheiros estáticos (CSS, JavaScript, Icons, imagens)
│   │   ├── templates/...                   # Páginas HTML
│   │   ├── __init__.py                     # Marca a pasta como pacote Python
│   │   ├── admin.py                        # Registo dos modelos no painel de administração
│   │   ├── apps.py                         # Configuração da app Django
│   │   ├── models.py                       # Modelos de dados (tabelas da base de dados)
│   │   ├── tests.py                        # Testes automatizados
│   │   ├── urls.py                         # Rotas da app
│   │   └── views.py                        # Vistas que tratam os pedidos e devolvem as páginas
│   ├── web_application/                    # Configuração do projecto Django
│   │   ├── __init__.py                     # Marca a pasta como pacote Python
│   │   ├── asgi.py                         # Ponto de entrada ASGI (HTTP + WebSockets, via Daphne/Channels)
│   │   ├── settings.py                     # Definições do projecto (base de dados, apps, Channels, etc.)
│   │   ├── urls.py                         # Rotas principais do projecto
│   │   └── wsgi.py                         # Ponto de entrada WSGI (servidores síncronos)
│   ├── manage.py                           # Utilitário de linha de comandos do Django
│   ├── README.md                           # Documentação da aplicação web
│   └── requirements.txt                    # Dependências Python
└── README.md                               # Este ficheiro (visão geral do projecto)
```

### Resumo por componente

| Caminho | Função |
|---|---|
| `Esp32/` | Tudo o que corre no microcontrolador: leitura de sensores, controlo dos servos, GPS, ecrã TFT, Bluetooth e MQTT |
| `Web Application/` | Servidor que recebe os dados por MQTT, guarda-os, apresenta-os em tempo real e envia comandos de controlo |
| `solar_tracker_system/` | Código da aplicação em si: modelos, vistas, API, integração MQTT e lógica de negócio |
| `web_application/` | Configuração global do Django (definições, rotas e pontos de entrada WSGI/ASGI) |
| `manage.py` | Executa migrações, arranca o servidor, cria utilizadores administradores, etc. |