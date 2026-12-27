# Guía de Museos Comunitarios · ARA 5743

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5743/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5743/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Museos Comunitarios logo">

**Guía interactiva de museos comunitarios con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de museos comunitarios con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer paso cuidadoso, no todo el archivo: quien llega aprende terminando una caja bien hecha, con la guía abierta junto a la mesa.
- Un museo comunitario es memoria con puerta: objetos prestados con historias, etiquetas escritas por vecinos y un catálogo que cualquiera puede revisar.
- El progreso es información, no presión: una semana de archivo más lenta es un dato para el plan, y el cuidado con originales frágiles va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu archivo, nombres, fechas o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:57430> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (exposiciones de museo comunitario)** = `28.0`
- **Temas ya cubiertos** = `7.0`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `9.0`

Salidas:

- **Temas restantes**: `21.0`
- **Necesario por semana**: `2.33`
- **Proyección de cubiertos**: `16.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5743 demo
Community Museums Guide
{"agent": "ara5743", "name": "Community Museums Guide", "inputs": [28.0, 7.0, 1.0, 9.0], "result": [21.0, 2.33, 16.0, 25.0]}
$ ./bin/ara5743 calculate 28.0 7.0 1.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5743","port":57430}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu archivo, nombres y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Los archivos personales y familiares quedan solo en este dispositivo: nombres, fechas, escaneos y notas nunca se suben. Comparte solo lo que es tuyo compartir, con consentimiento de las personas vivas nombradas. Un museo comunitario es memoria con puerta: objetos prestados con historias, etiquetas escritas por vecinos y un catálogo que cualquiera puede revisar.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (57xx · Memoria, Archivos y Preservación Digital).
