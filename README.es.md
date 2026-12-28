# 🌐 ARA 5862 · Cronista · Observatorios y Planetarios

[![CI](https://github.com/allyxzs/ara5862/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5862/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5862/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5862/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5862/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Observatorios y Planetarios** en el rol de **Cronista**. **Función:** Diario de sesiones de planetario asistidas. Registra sesiones, momentos, bocetos y retrospectivas.

- 🌐 Diario de sesiones de planetario asistidas
- 🌐 Observatorios y Planetarios: escribe el momento mientras está fresco
- 🌐 Revisa antes fecha, lugar, fase de la Luna y condiciones del cielo
- 🌐 Deja que tus ojos se adapten a la oscuridad por 20 minutos

## Captura
![ARA 5862 screenshot](docs/screenshot.png)

## Demostración
![ARA 5862 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5862.cr` with specs in `spec/ara5862_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
