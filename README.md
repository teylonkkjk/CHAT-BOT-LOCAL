# Chatbot Local (Django + Ollama)

Aplicação web em **Django** integrada ao servidor local do **Ollama** para conversar com modelos de linguagem rodando 100% offline, com respostas transmitidas em tempo real via `StreamingHttpResponse` e histórico persistido em **SQLite**.

---

## Funcionalidades

- **Streaming de respostas em tempo real:** consome `ollama.chat(..., stream=True)` diretamente na view Django e entrega os tokens incrementalmente pela rota `/send/`.
- **Memória de contexto por sessão no banco:** armazena mensagens de usuário e assistente no model `Message` (`CHATBOT/models.py`) e envia as últimas 20 mensagens da conversa como contexto para o modelo.
- **Prompt de sistema configurado:** instrui o modelo (`llama3.1:8b`) a responder de forma técnica e comentada.
- **Privacidade local:** toda a inferência e persistência ocorre na máquina do usuário, sem envio de prompts para APIs externas.

## Estrutura principal

- `core/settings.py` — configuração Django e banco SQLite (`db.sqlite3`).
- `CHATBOT/urls.py` — rotas `/` (`chat_interface`), `/send/` (`send_message`) e `/admin/`.
- `CHATBOT/models.py` — model `Message` (`role`, `content`, `timestamp`).
- `CHATBOT/views.py` — renderização do chat e streaming HTTP conectado ao Ollama.
- `CHATBOT/templates/index.html` — interface do chat.

## Como executar

1. Instale e inicie o [Ollama](https://ollama.com/) e baixe o modelo configurado em `CHATBOT/views.py`:

```bash
ollama pull llama3.1:8b
```

2. Crie um ambiente virtual, instale as dependências (`django` e o SDK Python `ollama`):

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
pip install django ollama
```

3. Aplique as migrações e suba o servidor local:

```bash
python manage.py migrate
python manage.py runserver
```

Acesse `http://127.0.0.1:8000` no navegador.
