# pH-module

ADC module for a pH channel with an SPI interface based on the **ADS1232** and full galvanic isolation.

## Purpose

The module is designed to measure the signal from a pH electrode (high-impedance, low-level signal) using a high-precision 24-bit ADC **ADS1232** and transmit data over SPI. Full galvanic isolation ensures safety and noise immunity between the measurement side and the digital side.

## Key specifications

- ADC: **ADS1232** (24-bit, low-noise, built-in PGA)
- Interface: **SPI**
- **Full galvanic isolation** (power and signals)
- pH electrode connection via BNC

## Repository contents

| File | Description |
|---|---|
| `pH.kicad_pro` | KiCad project |
| `pH.kicad_sch` | Module schematic (main) |
| `pwr.kicad_sch` | Power / isolation schematic |
| `pH.kicad_pcb` | PCB layout |
| `pH.kicad_prl` | Local KiCad settings (not for collaboration) |

## Development tool

The project is made in **KiCad**. Open `pH.kicad_pro`.

## License

Free distribution. See the [LICENSE](LICENSE) file.

---

# pH-module (RU)

Модуль АЦП для pH-канала с интерфейсом SPI на базе **ADS1232** и полной гальванической развязкой.

## Назначение

Модуль предназначен для измерения сигнала pH-электрода (высокоомный, малый по уровню сигнал) с высокоточным 24-битным АЦП **ADS1232** и передачей данных по SPI. Полная гальваническая развязка обеспечивает безопасность и защиту от помех между измерительной частью и цифровой стороной.

## Основные характеристики

- АЦП: **ADS1232** (24 бит, low-noise, встроенный PGA)
- Интерфейс: **SPI**
- **Полная гальваническая развязка** (питание и сигналы)
- Подключение pH-электрода с BNC

## Состав репозитория

| Файл | Описание |
|---|---|
| `pH.kicad_pro` | Проект KiCad |
| `pH.kicad_sch` | Схема модуля (основная) |
| `pwr.kicad_sch` | Схема питания / развязки |
| `pH.kicad_pcb` | Печатная плата |
| `pH.kicad_prl` | Локальные настройки KiCad (не для совместной работы) |

## Инструмент разработки

Проект выполнен в **KiCad**. Открывайте `pH.kicad_pro`.

## Лицензия

Свободное распространение. См. файл [LICENSE](LICENSE).