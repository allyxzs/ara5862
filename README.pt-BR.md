# 🌐 ARA 5862 · Cronista · Observatórios e Planetários

[![CI](https://github.com/allyxzs/ara5862/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5862/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5862/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5862/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5862/)

## Sobre
Agent local-first e trilíngue de céu noturno para **Observatórios e Planetários** no papel de **Cronista**. **Função:** Diário de sessões de planetário assistidas. Registre sessões, momentos, esboços e retrospectivas.

- 🌐 Diário de sessões de planetário assistidas
- 🌐 Observatórios e Planetários: escreva o momento enquanto está fresco
- 🌐 Confira antes data, lugar, fase da Lua e condições do céu
- 🌐 Deixe os olhos se adaptarem ao escuro por 20 minutos

## Print
![ARA 5862 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5862 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade, segurança e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Segurança do céu: nunca olhe direto para o Sol; observação solar apenas com filtro solar certificado. Ferramenta educativa, sem substituir previsões oficiais nem orientação de observatórios.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5862.cr` with specs in `spec/ara5862_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
