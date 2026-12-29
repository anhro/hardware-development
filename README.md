# Hardware Development: від схеми до прототипу

[![CI](https://github.com/anhro/hardware-development/actions/workflows/ci.yml/badge.svg)](https://github.com/anhro/hardware-development/actions/workflows/ci.yml)

Навчальний репозиторій курсу: домашні завдання та наскрізний проєкт —
**контролер BLDC-двигуна** на STM32F405 (трифазний інвертор 12 В / 5 А).

**Поточний стан:** виконано ДЗ 1–11 (ДЗ 12, 13, 15 і 16 — в роботі; ДЗ 14 виконано в рамках ДЗ 13).
Схема: силовий інвертор (AOD4184A), драйвер затворів DRV8305, MCU STM32F405
з конфігурацією CubeMX, блок живлення 12 → 5 → 3.3 В; прошивка збирається в CI.
Друкована плата — розміщення компонентів (ДЗ 12) і трасування силової частини:
доріжки 3.5 мм, полігони, Kelvin-підключення шунтів, лінії живлення 12V, 12_M, 5V, 3V3
(ДЗ 13, 14); повне трасування, суцільні шари GND In1/In2 і stitching via, DRC 0 (ДЗ 15);
Gerber і drill для JLCPCB (`make fab`), тестове замовлення (ДЗ 16).
Відкриті інженерні питання — у [`design-notes.md`](motor-drive-controller/docs/design-notes.md).

| Що | Де |
|----|----|
| Звіти домашніх завдань і посилання на здачу (Release / PR) | [`assignments/`](assignments/) |
| Проєкт курсу: схема, прошивка, документація | [`motor-drive-controller/`](motor-drive-controller/) |
| Власні макетні проєкти (breadboard): схема, фото, прошивка | [`prototypes/`](prototypes/) |
| Як переглянути роботу (для викладача) | [`docs/reviewer-guide.md`](docs/reviewer-guide.md) |
| Процес роботи, інструменти, правила репозиторію | [`docs/workflow.md`](docs/workflow.md) |
| Релізи (звіт `.docx`, схема PDF, BOM для кожного ДЗ) | [Releases](https://github.com/anhro/hardware-development/releases) |

## Швидкий старт

```bash
git clone https://github.com/anhro/hardware-development.git
cd hardware-development
make setup          # git-налаштування + завантаження datasheets
make help           # усі команди
```

Основні команди:

| Команда | Результат |
|---------|-----------|
| `make datasheets` | завантажує PDF за маніфестами `datasheets.txt` |
| `make hardware` | ERC, схема у PDF → `build/hardware/`, файли для виробництва → `build/hardware/manufacturing/` |
| `make fab` | лише `manufacturing/`: `gerber/` (Gerber, drill), `assembly/` (BOM, позиції), `<проєкт>-fab.zip` |
| `make report HW=08` | звіт ДЗ 8 у `.docx` → `build/reports/` |
| `make firmware` | збірка прошивки (CMake + arm-none-eabi-gcc) |
| `tools/check-parallel.py <плата>.kicad_pcb` | паралельні ділянки ліній PWM і аналогових ліній на платі |
| `tools/check-gnd-tongues.py <плата>.kicad_pcb --refill [--png карта.png]` | вузькі язики заливки GND (< 1 мм) на F.Cu/B.Cu; полігони перезаливаються в тимчасовій копії |
| `make hardware PROJECT=stepper-motor` | те саме для іншого проєкту (корінь або `prototypes/`); так само `firmware` |

Потрібно: `git`, `make`, `python3`; для звітів — `pandoc` **або** Docker;
для схем — KiCad 10 **або** Docker; для прошивки — STM32CubeCLT або
`gcc-arm-none-eabi` + `cmake` + `ninja`. Для VS Code є рекомендовані розширення
(`.vscode/extensions.json`).

## Здача домашнього завдання

```
гілка hwNN → коміти → push → Pull Request (посилання на сайт курсу + .docx)
          → правки в тій самій гілці → Merge (merge commit) → тег hwNN → Release
```

CI перевіряє кожен PR (ERC, схема PDF, BOM, звіти `.docx`, прошивка) і за тегом
`hwNN` створює Release. Для кожного PR у папці завдання ведуться опис
(`pull-request.md`) і перевірка за чеклістом (`checklist.md`); шаблон чекліста —
[`.github/pull_request_template.md`](.github/pull_request_template.md).
Детально — [`docs/workflow.md`](docs/workflow.md).

## Структура

```
.
├── assignments/                 # ДЗ: README.md (звіт) + images/ + симуляції *.asc
│   └── homework_NN/             #   з ДЗ 8 — також pull-request.md, checklist.md
├── motor-drive-controller/
│   ├── docs/                    # архітектура, інженерні рішення
│   ├── hardware/
│   │   ├── kicad/               # проєкт KiCad: листи MCU, Gate Driver, Inverter, Power
│   │   │   └── lib/parts/<PART>/ # символ, <PART>.pretty/ (footprint), 3D
│   │   ├── fusion/              # корпус у Fusion 360: .f3z, збірка .step, кришки .stl
│   │   ├── simulations/ltspice/ # симуляції вузлів
│   │   └── datasheets/          # лише маніфест datasheets.txt, PDF — локально
│   └── firmware/                # STM32CubeMX (.ioc) + CMake-проєкт + HAL
├── prototypes/                  # власні макетні проєкти, структура як у проєкті курсу
│   └── <name>/                  #   README.md (фото макета, таблиця з'єднань),
│                                #   docs/images/, hardware/{kicad,datasheets}/, firmware/
├── docs/                        # процеси та інструкції
├── tools/                       # скрипти автоматизації
├── .github/
│   ├── workflows/ci.yml         # CI: схема/BOM/прошивка всіх проєктів, звіти, релізи
│   └── pull_request_template.md # чекліст PR
└── Makefile
```
