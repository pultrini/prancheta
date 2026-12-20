# Prancheta

> Plataforma em Go que orquestra a análise de partidas de futebol: busca o vídeo, divide em clips de 30 s, envia ao motor de IA em Python ([FootballMetricsAI](https://github.com/pultrini/FootballMetricsAI)), guarda os resultados e calcula métricas agregadas.

**Status:** planejamento. Nenhum código escrito ainda.

## Objetivo

Este é um projeto de estudo. O produto importa, mas o objetivo principal é **aprender Go a fundo**: como a linguagem funciona, boas práticas, arquitetura e as peculiaridades que a diferenciam de Python (erros como valores, interfaces implícitas, concorrência com goroutines e channels, `context`, ausência de herança).

O Python continua sendo dono da visão computacional e do ML (YOLO, ByteTrack, homografia, xG). O Go é a plataforma ao redor: ingestão, orquestração, persistência, métricas e API.

## Visão geral do fluxo

```
fonte do jogo (YouTube / outra)
        │  1. buscar vídeo
        ▼
   Prancheta (Go)
        │  2. dividir em clips de 30 s
        │  3. enfileirar jobs
        │  4. pool de workers envia cada clip ao Python
        ▼
FootballMetricsAI (Python)  ──►  JSON (contratos v1)
        │
        ▼
   Prancheta (Go)
        │  5. validar e salvar
        │  6. agregar métricas por partida / time / jogador
        ▼
   API REST (consulta de partidas, clips e métricas)
```

## Componentes planejados

| Componente | Responsabilidade |
|---|---|
| **Ingestão** | Obter o vídeo da fonte e extrair clips de 30 s (provavelmente `yt-dlp` + `ffmpeg` via `os/exec`) |
| **Fila e workers** | Pool de goroutines que processa clips em paralelo, com limite de concorrência, timeout, retry e cancelamento via `context` |
| **Runner Python** | Adaptador que envia um clip ao FootballMetricsAI e recebe o JSON de volta |
| **Validação** | Structs Go espelhando `contracts/v1/` do projeto Python; rejeitar saída fora do contrato |
| **Armazenamento** | Persistência de partidas, clips, eventos e métricas (SQLite no início, Postgres depois) |
| **Métricas** | Agregação dos eventos dos clips (posse, passes, finalizações, xG acumulado etc.) |
| **API** | Endpoints REST para submeter partidas, acompanhar o progresso e consultar resultados |

## Arquitetura (esboço)

Hexagonal no estilo Go, com interfaces definidas **no lado de quem consome**:

```
prancheta/
├── cmd/
│   └── prancheta/        # main: só monta as dependências e inicia o serviço
├── internal/
│   ├── domain/           # entidades e regras (Match, Clip, Event, Metric)
│   ├── app/              # casos de uso (SubmitMatch, ProcessClip, ComputeMetrics)
│   └── adapters/
│       ├── http/         # API REST
│       ├── storage/      # repositórios (SQLite/Postgres)
│       ├── source/       # obtenção e corte do vídeo
│       └── analyzer/     # cliente do FootballMetricsAI
├── migrations/
├── docs/
└── README.md
```

## Decisões em aberto

1. **Como o Go fala com o Python?**
   - `os/exec` chamando o CLI `football-analytics analyze` (mais simples, bom para começar).
   - Serviço HTTP (FastAPI) no lado Python.
   - gRPC, mais robusto, mas com mais atrito.
   - Proposta inicial: começar com `os/exec` atrás de uma interface `Analyzer`, para trocar depois sem mexer no restante.
2. **Clips independentes perdem continuidade.** IDs de tracking, homografia e posse de bola são calculados por clip. Como agregar métricas de uma partida inteira? Opções: sobreposição entre clips, reconciliação de jogadores por cor de uniforme/posição, ou agregar só eventos (passes, finalizações, xG), que são mais robustos. Precisa ser investigado com saídas reais.
3. **Fonte dos vídeos.** Baixar do YouTube pode violar os termos de uso e envolve direitos autorais. Para um projeto de estudo, preferir vídeos próprios, com licença aberta ou dados de teste. A camada `source` fica atrás de uma interface justamente para isso.
4. **Banco de dados.** SQLite para a primeira versão; migrar para Postgres se a concorrência pedir.
5. **Fila.** Começar em memória (channels). Persistir jobs só se fizer sentido para o aprendizado.

## Fases

| Fase | Entrega | Foco de aprendizado |
|---|---|---|
| 1 | Módulo Go, estrutura de pastas, structs dos contratos v1, leitura e validação de um `report.json` real | Módulos, pacotes, `encoding/json`, erros, testes em tabela |
| 2 | API HTTP com `net/http`, handlers, middleware, logs com `slog` | Interfaces pequenas, injeção de dependência, `httptest` |
| 3 | Persistência com `database/sql` e migrations | `context`, transações, padrão repository |
| 4 | Corte de clips e runner do Python via `os/exec` | Processos externos, streams, tratamento de falhas |
| 5 | Fila e pool de workers | Goroutines, channels, `sync`, `errgroup`, race detector |
| 6 | Agregação de métricas da partida | Modelagem de domínio, testes com dados reais |
| 7 | Robustez e operação: graceful shutdown, retries, observabilidade, Dockerfile multi-stage | Operar um serviço de verdade |

## Stack prevista

- **Go** 1.22+ (roteamento do `net/http` já resolve a maior parte; evitar frameworks no início)
- **SQLite** → Postgres
- **ffmpeg** e **yt-dlp** (ou equivalente) para vídeo
- **FootballMetricsAI** (Python 3.12, `uv`) como motor de análise
- `testing` da biblioteca padrão, `slog` para logs

## Princípios

- Biblioteca padrão primeiro; dependências externas só com motivo claro.
- Interfaces pequenas, definidas onde são usadas.
- Erros tratados explicitamente e com contexto (`fmt.Errorf("...: %w", err)`).
- Todo trabalho concorrente recebe `context.Context` e é cancelável.
- Testes desde a fase 1, rodando com `go test -race ./...`.
- O contrato JSON com o Python é a fronteira: o Go não conhece detalhes internos do pipeline.
