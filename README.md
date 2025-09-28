# Chat em Tempo Real com FastAPI, MongoDB e WebSocket

Este projeto é um sistema de chat em tempo real desenvolvido com FastAPI, MongoDB (Atlas) e WebSocket. Ele permite que múltiplos usuários troquem mensagens instantaneamente via interface web.

## Funcionalidades
- Envio e recebimento de mensagens em tempo real
- Interface web simples (HTML, CSS, JS)
- Backend assíncrono com FastAPI
- Persistência das mensagens no MongoDB

## Estrutura do Projeto

```
app/
	main.py           # Inicialização do FastAPI
	database.py       # Conexão com MongoDB
	models.py         # Modelos de dados
	ws_manager.py     # Gerenciamento de WebSocket
	routers/
		messages.py     # Rotas de mensagens
	static/
		html/
			index.html    # Interface do chat
		css/
			style.css     # Estilos
		js/
			chat.js       # Lógica do frontend
requirements.txt    # Dependências
.env                # Configurações de ambiente
```

## Como Executar
1. Clone o repositório e acesse a pasta do projeto.
2. Crie e ative um ambiente virtual (opcional):
	 ```powershell
	 python -m venv venv
	 .\venv\Scripts\Activate
	 ```
3. Instale as dependências:
	 ```powershell
	 pip install -r requirements.txt
	 ```
4. Configure o arquivo `.env` com sua URL do MongoDB Atlas e nome do banco.
5. Execute o servidor:
	 ```powershell
	 uvicorn app.main:app --reload
	 ```
6. Acesse `http://localhost:8000/static/html/index.html` no navegador.

## Teste de Conexão com MongoDB
O arquivo `testemongo.py` pode ser usado para testar a conexão e inserção no banco.

## Principais Dependências
- FastAPI
- Uvicorn
- Motor (MongoDB async)
- python-dotenv
- Pydantic

## Observações
- O projeto utiliza WebSocket para comunicação em tempo real.
- As mensagens são salvas na coleção `messages` do MongoDB.
- O frontend é estático e simples, podendo ser customizado.

---
Desenvolvido para disciplina de Banco de Dados Não Relacionais.
