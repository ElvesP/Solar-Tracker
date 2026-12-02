# Solar Tracker

Aplicação web desenvolvida em Django para acompanhar dados de um sistema solar fotovoltaico num único lugar.

O projecto fornece uma base para registar e consultar informação relevante sobre a produção de energia solar, facilitando o acompanhamento do desempenho do sistema.

## Tecnologias

- Python 3.14
- Django 6
- Django REST Framework (API)
- Django Channels + Daphne (WebSockets / ASGI)
- Redis (channel layer, via `channels_redis`)
- PostgreSQL (via `psycopg2`)
- MQTT (via `paho-mqtt`)
- django-allauth (autenticação)
- pandas, NumPy, SciPy e pvlib (análise de dados e modelação solar)

## Requisitos

- Python 3.14 ou superior
- PostgreSQL
- Redis

## Instalação

Crie e ative um ambiente virtual.

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Configuração

Crie um ficheiro `.env` na raiz do projecto com as variáveis de ambiente necessárias (por exemplo, credenciais da base de dados PostgreSQL, ligação ao Redis e configuração do broker MQTT). As variáveis são carregadas através de `python-dotenv`.

## Execução

Aplique as migrações e inicie o servidor de desenvolvimento:

```bash
python manage.py migrate
python manage.py runserver
```

Abra `http://127.0.0.1:8000/` no navegador.

## Actualizar dependências

Depois de instalar novos pacotes no ambiente virtual, actualize o `requirements.txt`:

```powershell
pip freeze | Out-File -Encoding utf8 requirements.txt
```