# Contrato de API · AP3 (previsão da temperatura)

Esta página documenta **o que a AP3 acrescenta** ao contrato do TermoLOG. A base é o [Contrato de API do TermoLOG](https://github.com/ES2-UFPI/TermoLOG/wiki/Arquitetura-Contrato-de-API), que continua valendo **sem nenhuma mudança** para tudo o que já existia.

O servidor é a cópia do TermoLOG dentro do TermoStats, em `termolog/` (ver [[Origem do TermoLOG|Origem-do-TermoLOG]]). O repositório do TermoLOG não é alterado (decisão de 30/11/2026).

> **Estado em 30/11/2026:** implementado em `termolog/backend/previsoes/`, com testes automatizados sobre o PostgreSQL. Ainda **não rodou contra leituras reais** dos nós.

## Convenções

As mesmas do contrato do TermoLOG:
- datas em ISO 8601, com fuso; o backend responde em UTC;
- autenticação por `Authorization: Bearer <token>`, obtido em `POST /auth/login`;
- erros no formato `{ "detail": "..." }`.

Rotas **Logado** aceitam qualquer perfil (administrador ou visualizador).

## Etapa por etapa: da leitura à previsão

```mermaid
sequenceDiagram
    participant N as Nó de borda
    participant G as Nó central (gateway)
    participant A as API (cópia do TermoLOG)
    participant T as Tarefa de previsão (thread da API)
    participant P as Painel
    N->>G: leitura (LoRa)
    G->>A: POST /gateways/{id}/leituras (sem mudança)
    A->>A: grava em leituras e aplica a regra de faixa (alertas, sem mudança)
    loop a cada PREVISAO_INTERVALO_S
        T->>A: sensores ativos com leitura nova sem previsão
        T->>T: monta a série e chama o modelo
        T->>A: grava em previsoes
    end
    P->>A: GET /salas/{id}/previsao
    P->>A: GET /sensores/{id}/previsoes
```

1. **Ingestão (sem mudança).** O gateway envia o lote como no contrato do TermoLOG, seção 1. A leitura é gravada, e a regra de faixa decide os alertas e as notificações. **A previsão não participa dessa decisão** (RF-13): ela não cria, não segura e não atrasa nenhum alerta.
2. **Quem precisa de previsão.** A cada `PREVISAO_INTERVALO_S` segundos (padrão 60), a tarefa de fundo procura os sensores **ativos** cuja última leitura (pela `data_hora`) ainda não tem previsão do modelo e do horizonte configurados.
   - Com dois workers da API, um *advisory lock* do PostgreSQL deixa um só processo rodar cada rodada.
   - Cada sensor roda num *savepoint*: um erro num sensor não desfaz a previsão dos outros.
   - Só a **última** leitura de cada sensor ganha previsão. Com leituras mais rápidas que a rodada (modo de teste a 20 s) ou depois de a fila do gateway descarregar, as leituras intermediárias ficam sem previsão. A avaliação offline cobre todas.
   - A restrição única `(sensor_id, base_data_hora, modelo, horizonte_s)` impede previsão repetida.
3. **Série de entrada.** A tarefa lê as leituras de temperatura do sensor nas últimas `PREVISAO_CONTEXTO_H` horas (padrão 24 h), até a última leitura.
   - O **passo** é a mediana dos intervalos entre essas leituras: 600 s em produção, 20 ou 60 s no modo de teste. `PREVISAO_PASSO_S` fixa o passo. O passo é inferido porque o `intervalo_leitura_s` da sala ainda vem `null` no TermoLOG (US03).
   - As leituras vão para uma grade regular ancorada na última leitura. Cada leitura ocupa o ponto mais próximo da sua hora.
   - **Ponto sem leitura é lacuna e não é interpolado.** O modelo recebe a lacuna como `NaN`.
   - A grade tem no máximo 2048 pontos, o limite do Chronos-Bolt.
   - Só entram leituras feitas na **sala atual** do sensor: se ele mudou de sala, a série da sala antiga não entra.
   - O sensor não recebe previsão nessa rodada em dois casos:
     - com menos de `PREVISAO_MINIMO_LEITURAS` leituras (padrão 3);
     - quando o horizonte efetivo (`passos × passo`) fica a mais de 25 % do pedido. É o caso de lacunas que levam a mediana a 1200 s: com h = 30 min, isso daria 40 min.
4. **Previsão.** O modelo (`PREVISAO_MODELO`) recebe a série e devolve os quantis 0,1, 0,5 e 0,9 da temperatura no instante `alvo = base + passos × passo`, com `passos = round(h / passo)` e *h* = `PREVISAO_HORIZONTE_MIN` (padrão 30 min). Os modelos estão em [[Modelo de Previsão|Modelo-de-Previsao]].
5. **Gravação.** A previsão vai para a tabela `previsoes` (migration `0022`). A tabela guarda também a temperatura atual, o passo, os pontos com leitura e o tempo da chamada ao modelo (`duracao_ms`, para o CT-32).
6. **Consulta.** O painel lê as duas rotas abaixo.
7. **Comparação com o real.** Quando a leitura do instante alvo chega, `GET /sensores/{id}/previsoes` passa a mostrar o erro. É o que o CT-43 mede em operação.

## Rotas consumidas do TermoLOG (sem mudança)

| Rota | Quem usa | Para quê |
|---|---|---|
| `POST /auth/login` | `integracao/importar_api.py` | obter o token |
| `GET /sensores/{id}/leituras` | `integracao/importar_api.py` | baixar a série para a avaliação offline (`previsao/avaliar.py`) |
| `POST /gateways/{id}/leituras` | nó central | ingestão; é ela que alimenta a previsão |

## Rotas novas

### GET `/salas/{id}/previsao` · Logado

A previsão mais recente de cada sensor ativo da sala, com o risco de a temperatura sair da faixa no horizonte.

- **200:**

  ```json
  {
    "sala_id": 1,
    "nome": "Laboratório",
    "faixa": { "temperatura_min": 18.0, "temperatura_max": 26.0, "umidade_min": null, "umidade_max": null },
    "modelo": "chronos-bolt-tiny",
    "horizonte_min": 30.0,
    "previsoes": [
      {
        "sensor_id": 3,
        "base_data_hora": "2026-12-01T15:00:00Z",
        "alvo_data_hora": "2026-12-01T15:30:00Z",
        "temperatura_atual": 25.1,
        "temperatura_prevista": 25.6,
        "intervalo": { "p10": 25.2, "p90": 26.1 },
        "risco": "possivel",
        "gerada_em": "2026-12-01T15:00:41Z"
      }
    ]
  }
  ```

- `previsoes` vem em ordem de `sensor_id`. Sensor ativo sem previsão do modelo e do horizonte configurados, **feita nesta sala**, não aparece. Uma sala sem previsões devolve a lista vazia.
- `temperatura_prevista` é a mediana (p50). O `intervalo` vai do quantil 0,1 ao 0,9. Nos baselines, que não têm incerteza, as três medidas são iguais.
- `base_data_hora` é a `data_hora` da última leitura usada, o "agora" da previsão. `alvo_data_hora` é o instante previsto.
- `risco` compara o intervalo com a faixa de temperatura da sala:

  | `risco` | Quando |
  |---|---|
  | `alto` | o intervalo p10–p90 inteiro está fora da faixa |
  | `provavel` | a mediana está fora |
  | `possivel` | só uma ponta do intervalo está fora |
  | `baixo` | o intervalo inteiro está dentro |
  | `sem_faixa` | a sala não tem limite de temperatura |

  O `risco` é **informativo**: não gera alerta nem notificação.
- **404:** `{ "detail": "sala não encontrada" }`
- **422:** `id` fora de 1 a 2 147 483 647 (o INTEGER do PostgreSQL).
- **401:** sem sessão, como nas outras rotas Logado.

### GET `/sensores/{id}/previsoes` · Logado

O histórico das previsões do sensor, cada uma com a leitura real do instante alvo, quando ela já existe. É a rota do CT-43 e do gráfico previsto × real.

- **Query:**
  - `inicio` e `fim` (ISO 8601, opcionais) filtram pela `base_data_hora`. Sem fuso, valem como UTC.
  - `modelo` (opcional; padrão: o `PREVISAO_MODELO` atual) permite ver previsões guardadas de outro modelo.
  - `limite` (padrão 1000, máximo 5000): devolve as `limite` previsões **mais recentes** do filtro, em ordem cronológica. `total` diz quantas o filtro tem.
- **200:**

  ```json
  {
    "sensor_id": 3,
    "modelo": "chronos-bolt-tiny",
    "horizonte_min": 30.0,
    "total": 2,
    "resumo": { "quantidade": 2, "com_real": 1, "mae": 0.12, "rmse": 0.12, "erro_max": 0.12, "mae_persistencia": 0.3 },
    "itens": [
      {
        "base_data_hora": "2026-12-01T14:30:00Z",
        "alvo_data_hora": "2026-12-01T15:00:00Z",
        "temperatura_atual": 24.8,
        "temperatura_prevista": 24.98,
        "intervalo": { "p10": 24.7, "p90": 25.3 },
        "temperatura_real": 25.1,
        "erro": 0.12,
        "duracao_ms": 41.7
      }
    ]
  }
  ```

- Os itens vêm em ordem de `base_data_hora`.
- `temperatura_real` é a leitura do sensor mais próxima de `alvo_data_hora`, a no máximo **meio passo** dela. Fica `null` quando a leitura ainda não chegou ou quando o alvo caiu numa lacuna, e nesse caso `erro` também é `null`.
- `erro = temperatura_real − temperatura_prevista`, em °C.
- `resumo` usa só os itens **devolvidos** que têm `temperatura_real`:
  - `mae`, `rmse` e `erro_max` são do modelo;
  - `mae_persistencia` é o erro de quem previsse "a temperatura de agora" nas **mesmas** previsões, para comparar com o baseline (CT-25).
- **404:** `{ "detail": "sensor não encontrado" }`
- **422:** `{ "detail": "inicio não pode ser depois de fim" }`, `limite` fora de 1 a 5000, ou `id` fora do INTEGER.

## Configuração (variáveis de ambiente da API)

| Variável | Padrão | O que faz |
|---|---|---|
| `PREVISAO_LIGADA` | `true` | `false` desliga a tarefa de fundo; as rotas continuam respondendo |
| `PREVISAO_MODELO` | `persistencia` | `persistencia`, `tendencia`, `chronos-bolt-tiny`, `chronos-bolt-mini`, `chronos-bolt-small` ou `chronos-bolt-base` |
| `PREVISAO_HORIZONTE_MIN` | `30` | horizonte *h* em minutos (tempo físico) |
| `PREVISAO_CONTEXTO_H` | `24` | histórico usado como entrada, em horas |
| `PREVISAO_PASSO_S` | vazio | vazio = mediana dos intervalos entre as leituras |
| `PREVISAO_MINIMO_LEITURAS` | `3` | mínimo de leituras no contexto para prever |
| `PREVISAO_INTERVALO_S` | `60` | espera entre as rodadas da tarefa |
| `COM_CHRONOS` (build) | `false` | `true` instala o torch (CPU) e o `chronos-forecasting` na imagem |

Uma variável inválida impede a API de subir com a tarefa ligada. Vale para `PREVISAO_MODELO=lstm` e também para um Chronos sem o torch instalado. A ideia é o erro aparecer na hora, e não ficar escondido no log.

## Banco: tabela `previsoes` (migration `0022`, com `downgrade`)

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | integer | chave |
| `sensor_id`, `sala_id` | integer | `RESTRICT`, como nas leituras; a sala é a do momento da previsão |
| `modelo` | varchar(40) | nome do previsor |
| `horizonte_s` | integer | *h* em segundos |
| `passo_s` | float | passo da grade usado |
| `base_data_hora`, `alvo_data_hora` | timestamptz | o "agora" e o instante previsto |
| `temperatura_atual`, `temperatura_p10`, `temperatura_p50`, `temperatura_p90` | float | °C |
| `pontos_com_leitura`, `pontos` | integer | completude da entrada |
| `duracao_ms` | float | tempo só da chamada ao modelo |
| `gerada_em` | timestamptz | `now()` |

Também tem a restrição única `(sensor_id, base_data_hora, modelo, horizonte_s)` e o índice `(sensor_id, alvo_data_hora)`.

## O que fica de fora

- **Climatização (ar-condicionado):** a previsão **não aciona nem altera** o controle do AC. As rotas `/salas/{id}/climatizacao` e as telas do painel continuam como no contrato do TermoLOG, e os comandos do AC não são entrada do modelo.
- **Previsão da umidade:** o modelo é univariado, só temperatura.
- **Telas do painel:** as rotas existem; as telas da AP3 entram depois no `termolog/frontend`.
- **Aviso de sensor mudo (CT-05R):** pendência registrada como issue do TermoStats.
