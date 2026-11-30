# Modelo de previsão (DP-17)

**Pergunta:** para onde vai a temperatura da sala nos próximos *h* minutos (proposta: *h* = 30 min), a partir das leituras anteriores do próprio sensor?

**Resposta da AP3:** um **modelo pronto, usado sem treino**, o Chronos-Bolt, comparado com dois baselines que também não treinam. A previsão roda **no servidor** (DP-9), dentro da cópia do TermoLOG em `termolog/backend/previsoes/`. A avaliação offline usa as **mesmas funções** (`previsao/avaliar.py`).

## Decisões de 30/11/2026

| Decisão | Motivo |
|---|---|
| **Sem treino** | Até 30/11 não havia coleta contínua a 600 s, e a entrega é em 07/12. Treinar um modelo próprio pediria vários dias só para o treino. Os dados da AP2 têm uma tarde e um único evento. |
| **Modelo pronto: Chronos-Bolt** (Amazon, Apache-2.0) | Modelo de fundação de séries temporais, pré-treinado em um grande conjunto de séries públicas e sintéticas. Prevê *zero-shot*: recebe o histórico e devolve quantis, sem ajuste. Roda em CPU, aceita lacuna (`NaN`) sem interpolar e tem variantes pequenas. |
| **Univariado** | Entra só a série de temperatura: nem umidade nem comandos do ar-condicionado entram no modelo. |
| **Não mexe no AC** | A previsão é informativa: **não aciona nem altera o controle do AC** nem os alertas. O controle pelo painel continua como no TermoLOG. Os comandos registrados (`integracao/importar_api.py --sala`) aparecem só como contexto nos gráficos, sem métrica por comando: a análise do erro usa os trechos de variação rápida da própria série. |
| **Tempo físico** | O passo da grade é inferido das leituras e *h* é dado em minutos. O mesmo modelo serve à produção (600 s) e ao modo de teste (20 ou 60 s) (DP-11). |

**Alternativas descartadas:**

| Alternativa | Por quê |
|---|---|
| TimesFM (Google) | maior: cerca de 200 M parâmetros na versão atual `[A]` |
| TTM (IBM) | pede contexto de 512 pontos ou mais, ou seja, 3,5 dias a 600 s |
| Regressão linear própria | exige treino |
| LSTM | exige muito mais dados do que a coleta da AP3 vai ter |

**Risco registrado:** a descrição da AP3 (Aula 01) cita "treinamento". A pergunta vai ao docente em 02/12. Se ele exigir treino, a saída mais barata é uma regressão linear treinada entrar como comparação.

## Os previsores (`termolog/backend/previsoes/previsor.py`)

| `PREVISAO_MODELO` | O que faz | Parâmetros |
|---|---|---|
| `persistencia` | baseline: ŷ(t+h) = y(t) | 0 |
| `tendencia` | baseline: reta de mínimos quadrados nos pontos com leitura dos últimos 30 min, estendida até *h* a partir da última leitura | 0 |
| `chronos-bolt-tiny` | Chronos-Bolt *zero-shot* | 8 652 672 `[V]` |
| `chronos-bolt-mini` | idem | cerca de 21 M `[A]` |
| `chronos-bolt-small` | idem | 47 718 016 `[V]` |
| `chronos-bolt-base` | idem | cerca de 205 M `[A]` |

Os quatro devolvem os quantis 0,1, 0,5 e 0,9 do instante alvo. A previsão é a mediana, e o intervalo p10–p90 dá o `risco` de sair da faixa (ver [[Contrato de API AP3|Contrato-de-API-AP3]]).

Detalhes do Chronos-Bolt conferidos em 30/11/2026 com `chronos-forecasting` 2.3.2, torch 2.15.0+cpu e Python 3.12 no Windows `[V]`:
- contexto máximo de 2048 pontos, com os mais antigos cortados;
- `NaN` aceito no contexto;
- a biblioteca recomenda *h* ≤ 64 passos. A 600 s, 30 min dão 3 passos. A 20 s dão 90, acima do recomendado: ela avisa, e a qualidade pode cair. É o que o CT-48 confere.

## Avaliação offline (`previsao/avaliar.py`)

```bash
python previsao/avaliar.py dados/<coleta>/saida/leituras.csv \
    --modelos persistencia,tendencia,chronos-bolt-tiny,chronos-bolt-small \
    --horizonte-min 30 --contexto-h 24 --validacao-ate "AAAA-MM-DD HH:MM"
```

O que o script faz:
- **Origens.** Cada leitura é uma origem, ou seja, o "agora" de uma previsão.
- **Entrada.** É montada por `preparar_entrada` (`serie.py`), **a mesma função do servidor**: só leituras até a origem, e o passo é a mediana dos intervalos da janela de cada origem.
- **Quando a origem conta.** O alvo precisa ter sido medido (a no máximo meio passo). O contexto precisa ter ≥ 3 leituras (o mesmo critério do servidor) e ≥ 80 % dos pontos da grade. Os 80 % são a proposta do CT-21; o servidor não exige completude, e `--completude-min 0` reproduz o servidor.
- **Separação temporal.** Nada é treinado, mas há escolhas a fazer: variante, contexto e *h*. Os conjuntos são três:
  - **validação:** origens com o **alvo** antes de `--validacao-ate`; é onde se fazem as escolhas;
  - **teste:** origens a partir do corte, abertas uma vez;
  - **fronteira:** origens antes do corte com alvo depois dele; ficam fora das métricas.

  O script imprime o SHA-256 da entrada (CT-26).
- **Métricas.**
  - MAE, RMSE, erro máximo, MAE ÷ MAE da persistência, cobertura do intervalo p10–p90 (só para o Chronos; nos baselines o intervalo é um ponto) e tempo por previsão (mediana e p95).
  - Cada métrica sai para o conjunto todo e separada em trechos **rápidos** e **estáveis**.
  - Um trecho é **rápido** quando a temperatura **já vinha mudando**: |atual − leitura de *h* atrás| ≥ 0,5 °C, proposta. O critério usa só o passado, para não favorecer nenhum modelo.
- **Otimização e benchmarking** (CT-29). Comparar as variantes tiny, mini, small e base e os contextos de 6, 12 e 24 h em erro, tempo e parâmetros. É a "Tabela 8" da Aula 17, só que no servidor.

### Primeiro teste com os dados da AP2 (só para ver o código rodar)

Rodado em 30/11 sobre a campanha de 24/10.

- **Parâmetros:** passo de 5 s, *h* = 10 min, contexto de 30 min, completude mínima de 50 %. A validação vai até 17:00 e o teste vem depois.
- **Por que não é resultado:**
  - a campanha é uma tarde só, a 5 s e não a 600 s;
  - *h* = 120 passos fica acima do recomendado pelo Chronos;
  - a parte de validação tem a troca do ar.
- **O que mostrou:** o pipeline roda de ponta a ponta.
- **Teste, 141 origens:**

  | Modelo | MAE | MAE ÷ persistência | Tempo mediano |
  |---|---|---|---|
  | persistência | 0,139 °C | 1,00 | — |
  | tendência | 0,077 °C | 0,55 | — |
  | chronos-bolt-tiny | 0,073 °C | 0,52 | cerca de 45 ms |
  | chronos-bolt-small | 0,053 °C | 0,38 | cerca de 148 ms |

- **Validação, 207 origens com a subida rápida** (mais 23 de fronteira, fora das métricas): todos os modelos ficaram **piores** que a persistência. A tendência teve 1,30 × o MAE da persistência, o tiny 1,16 × e o small 1,10 ×.
- **Conclusão:** os números da AP3 só valem sobre a coleta contínua a 600 s.

## Limitações conhecidas

- Sem treino, o modelo não conhece a sala: ele extrapola o padrão recente da série. Depois de uma mudança brusca, que ele não tem como ver antes, o erro sobe. O teste da AP2 já mostrou isso.
- A 600 s, o limite de Nyquist é de 20 min. O modelo prevê a tendência lenta, e não um degrau de poucos minutos.
- A imagem Docker com o Chronos (`COM_CHRONOS=true`) tem 2,12 GB por causa do torch `[V]`. Sem ele, a API roda com os baselines.
- Pesos baixados do Hugging Face no primeiro uso. Sem internet nesse momento, o Chronos não carrega. A imagem Docker guarda os pesos num volume.
- **Memória:** cada worker da API (são dois no contêiner) carrega o próprio Chronos. O *lock* evita trabalho em dobro, mas não a carga do modelo. Com o `-base`, a memória dobra.
- **Desempenho:** não há índice em `leituras(sensor_id, data_hora)`, só em `(sala_id, data_hora)`. A busca dos sensores pendentes varre a tabela a cada rodada. Com dias de coleta isso ainda cabe, mas é o primeiro ponto a otimizar. Exigiria uma migration e mudaria um teste de migrations do TermoLOG.
- **Sensor sem previsão possível:** um sensor que não tem leituras suficientes, ou cujo horizonte sai da tolerância, é verificado de novo a cada rodada.
- Na API, só a **última** leitura de cada sensor recebe previsão em cada rodada. Depois de uma fila do gateway descarregar muitas leituras de uma vez, as intermediárias ficam sem previsão em operação. A avaliação offline cobre todas.
