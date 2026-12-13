# Análise de Playlists do YouTube

Aplicação web que analisa uma playlist do YouTube e mostra estatísticas e gráficos sobre as músicas, os artistas e as visualizações.

## O que faz

- Lê o link da playlist (parâmetro `list` da URL)
- Busca título, músicas, canais, visualizações e duração pela **YouTube Data API v3**, página por página
- Mostra a distribuição de músicas por artista e outros gráficos com **Chart.js**
- Mostra as músicas com mais e com menos visualizações
- Usa o **Google Gemini** para resumir em uma frase o estilo musical da playlist
- Conta os vídeos privados ou indisponíveis

## Tecnologias

- **Back-end:** Python, Flask, flask-cors, Requests, pandas, python-dotenv
- **IA:** Google Gemini (google-genai)
- **Front-end:** HTML, CSS, JavaScript, Chart.js

## Como rodar

1. Crie e ative um ambiente virtual:
   ```bash
   python -m venv venv
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt google-genai
   ```
3. Crie um arquivo `.env` na raiz com as suas chaves:
   ```
   API_KEY=sua_chave_da_youtube_data_api
   GEMINI_API_KEY=sua_chave_do_gemini
   ```
4. Inicie o servidor e abra http://127.0.0.1:5000:
   ```bash
   python apiIntegration.py
   ```

## Rotas da API

| Método | Rota | Descrição |
|---|---|---|
| GET | `/playlistAnalys?id=<id_da_playlist>` | Retorna os dados e as estatísticas da playlist |
| POST | `/genreDices` | Envia a lista de músicas e retorna o resumo do estilo musical feito pelo Gemini |
