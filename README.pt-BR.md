# 🧺 ARA 6122 · Cronista · Piquenique e Parque

[![CI](https://github.com/allyxzs/ara6122/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6122/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6122/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6122/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6122/)

## Sobre
Agent local-first e trilíngue de lazer para **Piquenique e Parque** no papel de **Cronista**. **Função:** Tardes no parque e receitas testadas. Registre momentos, fotos descritas em palavras e retrospectivas.

- 🧺 Tardes no parque e receitas testadas
- 🧺 Piquenique e Parque: escreva o momento enquanto está fresco
- 🧺 Confira antes o tempo, horários e regras locais
- 🧺 Deixe espaço no plano para descanso e surpresas

## Print
![ARA 6122 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6122 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6122.cr` with specs in `spec/ara6122_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
