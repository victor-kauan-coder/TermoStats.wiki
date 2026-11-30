# Origem do TermoLOG dentro do TermoStats

O produto da equipe, o **TermoLOG** ([ES2-UFPI/TermoLOG](https://github.com/ES2-UFPI/TermoLOG), licença MIT), foi **copiado** para dentro do TermoStats na pasta `termolog/`. Assim, a AP3 adapta o produto sem tocar no repositório original.

## Decisão (DP-16, 30/11/2026)

- O repositório do TermoLOG **não muda** por causa da AP3: nada de branch, issue ou PR lá.
- Tudo o que a AP3 muda fica no TermoStats: código, issues e PRs.
- Rotas novas ou mudanças de contrato são documentadas **nesta wiki** ([[Contrato de API AP3|Contrato-de-API-AP3]]). A wiki do TermoLOG continua sendo a referência do contrato original.
- O que puder ser importado do TermoLOG é importado e adaptado aqui, em vez de reescrito.

## O que foi copiado

- **Commit:** `8b1ad35` (`8b1ad35141dde93af8d905bdb631c7979980be06`), o `main` de 24/11/2026, que já contém a `dev` `1ebbcd7`. Era a última versão commitada em 30/11/2026.
- **Conteúdo:** backend (FastAPI + PostgreSQL), frontend (React Native web), firmware (`no_borda` e `no_central`), `docs/`, `Dockerfile`, `docker-compose*.yml` e `.env.example`.
- **Ficou de fora:** `.github/`, porque os workflows não rodam dentro de uma subpasta.
- **Comando** (fins de linha LF, sem conversão):

  ```bash
  git -C TermoLOG -c core.autocrlf=false archive 8b1ad35 | tar -x -C TermoStats/termolog
  ```

## O que mudou na cópia

| Mudança | Arquivos | Por quê |
|---|---|---|
| Patch `0001`: mediana de 5 amostras em rajada no nó de borda | `termolog/firmware/termolog/no_borda/`, `termolog/README.md` | DP-15 (filtro) |
| Patch `0002`: log `[C]`/`[E]`/`[R]` e `boot` na NVS | `no_borda/`, `no_central/`, `README.md` | testes de bancada da AP3 |
| Módulo `previsoes`, migration `0022` e testes | `termolog/backend/previsoes/`, `migrations/versions/0022_cria_previsoes.py`, `tests/test_previsoes_*.py`, `main.py`, `models.py` | DP-17 ([[Modelo de Previsão|Modelo-de-Previsao]]) |
| Chronos-Bolt opcional na imagem e variáveis `PREVISAO_*` | `Dockerfile`, `docker-compose.yml`, `.env.example`, `requirements-previsao.txt` | idem |

**Os patches** continuam guardados em `firmware/termolog-adaptacoes/` como registro. Na cópia, foram aplicados assim, a partir da raiz do TermoStats:

```bash
git apply --directory=termolog firmware/termolog-adaptacoes/0001-*.patch
git apply --directory=termolog firmware/termolog-adaptacoes/0002-*.patch
```

**Para ver todas as diferenças** em relação à origem:

```bash
mkdir /tmp/origem
git -C ../TermoLOG -c core.autocrlf=false archive 8b1ad35 | tar -x -C /tmp/origem
diff -r --exclude=.venv --exclude=__pycache__ --exclude=.github /tmp/origem termolog
```

## O que não mudou

- **Climatização (AC por infravermelho):** as rotas `/salas/{id}/climatizacao`, a tabela `comandos_climatizacao`, as telas do painel e o LED IR no GPIO17 do nó de borda ficam como vieram e continuam funcionando. A previsão não aciona nem altera o controle do AC (DP-17).
- **Frontend:** copiado sem mudança. As telas da AP3 (previsão da sala, previsto × real) entram depois.

## Verificado e não verificado (30/11)

**Verificado:**
- os dois patches aplicam sem conflito sobre a cópia;
- a suíte do backend passa: 904 testes num PostgreSQL 17 local, incluindo os da previsão;
- o `ruff` está limpo.

**Não verificado:**
- o firmware da cópia não foi recompilado nem gravado: não há `arduino-cli` nem `pio` neste notebook. Os tamanhos compilados estão no `LEIAME.md` dos patches, medidos antes;
- o frontend da cópia não foi rodado;
- a cópia ainda não rodou com os nós reais.
