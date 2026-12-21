# Fotografia de rua · Guia de prática · ARA 3554

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja uma rotina leve de prática de quadros de rua: sessões, quadros, revisão e meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja uma rotina leve de prática de quadros de rua: sessões, quadros, revisão e meta de 4 semanas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Sessões curtas repetidas vencem sessões heroicas puladas.
- É na revisão que o olho se treina de verdade.
- Conte quadros feitos e revisados, não horas estimadas.
- Termine cada sessão escolhendo o primeiro quadro de amanhã.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:35540> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Sessões de prática por semana** = `3.0`
- **Minutos por sessão** = `15.0`
- **Quadros por sessão** = `60.0`
- **Parcela de revisão (%)** = `25.0`

Saídas:

- **Horas de prática por semana**: `0.75`
- **Quadros por semana**: `180.0`
- **Minutos de revisão por semana**: `11.25`
- **Meta de sessões em 4 semanas**: `12.0`

```console
$ ./bin/ara3554 demo
Street Photography Practice Coach
{"agent": "ara3554", "name": "Street Photography Practice Coach", "inputs": [3.0, 15.0, 60.0, 25.0], "result": [0.75, 180.0, 11.25, 12.0]}
$ ./bin/ara3554 calculate 3.0 15.0 60.0 25.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3554","port":35540}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não fotômetro: a matemática de exposição é exata para o modelo (EV, stops, pares equivalentes), mas cena real, medição e gosto decidem o quadro. Armazenamento e impressão são estimativas - verifique backups e impressões de teste. Suas fotos nunca saem desta máquina.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
