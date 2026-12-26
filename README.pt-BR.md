# Planejador de Torneios entre Amigos · ARA 4565

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4565/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4565/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Torneios entre Amigos logo">

**Planejador local de torneios entre amigos com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de torneios entre amigos com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Plano com prazo vira número semanal: o que falta dividido pelas semanas restantes. Ajuste o ritmo, não a diversão.
- Chave entre amigos pede rodadas suíças e pausa para lanche: todo mundo joga toda rodada, ninguém é eliminado para a cozinha.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45650> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Rodadas de torneio planejadas** = `26.0`
- **Já feito** = `6.5`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `9.0`

Saídas:

- **Falta fazer**: `19.5`
- **Necessário por semana**: `2.17`
- **Projeção no prazo**: `15.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4565 demo
Friendly Tournaments Planner
{"agent": "ara4565", "name": "Friendly Tournaments Planner", "inputs": [26.0, 6.5, 1.0, 9.0], "result": [19.5, 2.17, 15.5, 25.0]}
$ ./bin/ara4565 calculate 26.0 6.5 1.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4565","port":45650}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Chave entre amigos pede rodadas suíças e pausa para lanche: todo mundo joga toda rodada, ninguém é eliminado para a cozinha.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
