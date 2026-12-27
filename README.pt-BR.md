# Curador de Curtas Animados · ARA 5064

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5064/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5064/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Curtas Animados logo">

**Curador de curtas animados com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de curtas animados com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela estante que você realmente tem: obras suas, minutos e notas neste aparelho vencem qualquer top dez global, e trechos ficam curtos e com crédito.
- Curta merece seus minutos com uma ideia virada por completo: apresente nos primeiros dez segundos, vire uma vez e termine antes de o público olhar o relógio.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50640> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (curtas animados)** = `34.0`
- **Já classificados** = `8.5`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `8.0`

Saídas:

- **Falta classificar**: `25.5`
- **Necessário por semana**: `3.19`
- **Projeção de classificados**: `24.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5064 demo
Animated Shorts Curator
{"agent": "ara5064", "name": "Animated Shorts Curator", "inputs": [34.0, 8.5, 2.0, 8.0], "result": [25.5, 3.19, 24.5, 25.0]}
$ ./bin/ara5064 calculate 34.0 8.5 2.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5064","port":50640}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Curta merece seus minutos com uma ideia virada por completo: apresente nos primeiros dez segundos, vire uma vez e termine antes de o público olhar o relógio.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
