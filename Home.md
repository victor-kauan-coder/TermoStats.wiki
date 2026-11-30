# TermoStats

Repositório da equipe 01 em Tópicos em Sistemas Computacionais I (IoT/AIoT), UFPI, 2026.2.

- **Produto:** o TermoLOG, que monitora a temperatura e a umidade de salas com ESP32 e DHT22, por LoRa, e avisa quando a sala sai da faixa.
- **Na AP3:** o servidor também **prevê a temperatura da sala nos próximos 30 minutos**, a partir das leituras anteriores.

## Páginas

| Página | O que tem |
|---|---|
| [[Origem do TermoLOG|Origem-do-TermoLOG]] | por que o TermoLOG foi copiado para `termolog/`, de qual commit, e o que mudou na cópia |
| [[Contrato de API AP3|Contrato-de-API-AP3]] | o que a AP3 acrescenta ao contrato do TermoLOG: rotas de previsão, tabela, configuração e o fluxo etapa por etapa |
| [[Modelo de Previsão|Modelo-de-Previsao]] | o modelo pronto (Chronos-Bolt, sem treino), os baselines, a avaliação offline e as limitações |

## Onde está cada coisa no repositório

| Pasta | O que tem |
|---|---|
| `termolog/` | cópia do TermoLOG `8b1ad35` com as adaptações da AP3 (backend, frontend, firmware) |
| `termolog/backend/previsoes/` | a previsão no servidor |
| `previsao/` | avaliação offline da previsão (`avaliar.py`) |
| `pipeline/` | limpeza e sincronização dos dados (CT-18 a CT-20) |
| `integracao/` | `importar_api.py`, que traz as leituras da API para o pipeline |
| `firmware/termolog-adaptacoes/` | os patches do firmware, como registro |
| `AP3-*.md` | plano, roteiro de testes e leitura do firmware da AP3 |
| `docs/` | relatório em LaTeX |
