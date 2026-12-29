# Домашні завдання

| № | Тема | Звіт | Файли проєкту | Здача |
|---|------|------|---------------|-------|
| 1 | Робоче середовище, пошук компонента | [README](homework_01/README.md) | — | [hw01](https://github.com/anhro/hardware-development/releases/tag/hw01) |
| 2 | Основні поняття в електроніці | [README](homework_02/README.md) | LTspice: [`homework_02/`](homework_02/) | [hw02](https://github.com/anhro/hardware-development/releases/tag/hw02) |
| 3 | Компонентна база: пасивні та активні компоненти | [README](homework_03/README.md) | — | [hw03](https://github.com/anhro/hardware-development/releases/tag/hw03) |
| 4 | Аналогова схемотехніка. Симуляції схем | [README](homework_04/README.md) | LTspice: [`homework_04/`](homework_04/) | [hw04](https://github.com/anhro/hardware-development/releases/tag/hw04) |
| 5 | Цифрова схемотехніка. Симуляції схем | [README](homework_05/README.md) | LTspice, розрахунок ЦАП (`.xlsx`) | [hw05](https://github.com/anhro/hardware-development/releases/tag/hw05) |
| 6 | Інтерфейс KiCad та створення проєкту | [README](homework_06/README.md) | [`inverter.kicad_sch`](../motor-drive-controller/hardware/kicad/inverter.kicad_sch) | [hw06](https://github.com/anhro/hardware-development/releases/tag/hw06) |
| 7 | Архітектура MCU та системи живлення | [README](homework_07/README.md) | [`mcu.kicad_sch`](../motor-drive-controller/hardware/kicad/mcu.kicad_sch), [`.ioc`](../motor-drive-controller/firmware/motor-drive-controller.ioc) | [hw07](https://github.com/anhro/hardware-development/releases/tag/hw07) |
| 8 | Електричні двигуни. Принципи роботи і керування | [README](homework_08/README.md) | [`gate-driver.kicad_sch`](../motor-drive-controller/hardware/kicad/gate-driver.kicad_sch), [`mcu.kicad_sch`](../motor-drive-controller/hardware/kicad/mcu.kicad_sch), [`.ioc`](../motor-drive-controller/firmware/motor-drive-controller.ioc) | [hw08](https://github.com/anhro/hardware-development/releases/tag/hw08) |
| 9 | Проєктування "minimal system board" | [README](homework_09/README.md) | [`mcu.kicad_sch`](../motor-drive-controller/hardware/kicad/mcu.kicad_sch), [`gate-driver.kicad_sch`](../motor-drive-controller/hardware/kicad/gate-driver.kicad_sch), [`inverter.kicad_sch`](../motor-drive-controller/hardware/kicad/inverter.kicad_sch), [`.ioc`](../motor-drive-controller/firmware/motor-drive-controller.ioc) | [hw09](https://github.com/anhro/hardware-development/releases/tag/hw09) |
| 10 | Джерела живлення. Частина 1 | [README](homework_10/README.md) | [`power.kicad_sch`](../motor-drive-controller/hardware/kicad/power.kicad_sch), [`motor-drive-controller.kicad_sch`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_sch), [`lib/parts/SS10P4`](../motor-drive-controller/hardware/kicad/lib/parts/SS10P4/) | [hw10](https://github.com/anhro/hardware-development/releases/tag/hw10) |
| 11 | Джерела живлення. Частина 2 | [README](homework_11/README.md) | [`motor-drive-controller.kicad_sch`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_sch) | [hw11](https://github.com/anhro/hardware-development/releases/tag/hw11) |
| 12 | Основи PCB Layout та технології виробництва | [README](homework_12/README.md) | [`motor-drive-controller.kicad_pcb`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb), [`motor-drive-controller.kicad_sch`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_sch) | [hw12](https://github.com/anhro/hardware-development/releases/tag/hw12) |
| 13 | Трасування (Routing) та полігони | [README](homework_13/README.md) | [`motor-drive-controller.kicad_pcb`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb), [`motor-drive-controller.kicad_dru`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_dru), [`inverter.kicad_sch`](../motor-drive-controller/hardware/kicad/inverter.kicad_sch), [`tools/check-parallel.py`](../tools/check-parallel.py) | [hw13](https://github.com/anhro/hardware-development/releases/tag/hw13) |
| 14 | Трасування проєкту: лінії живлення 12V, 12_M, 5V, 3V3 | [README](homework_14/README.md) | виконано в рамках ДЗ 13: [`motor-drive-controller.kicad_pcb`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb) | [hw14](https://github.com/anhro/hardware-development/releases/tag/hw14) |
| 15 | Електромагнітна сумісність (EMC/EMI) | [README](homework_15/README.md) | [`motor-drive-controller.kicad_pcb`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb), [`motor-drive-controller.kicad_dru`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_dru), [`tools/check-gnd-tongues.py`](../tools/check-gnd-tongues.py) | [hw15](https://github.com/anhro/hardware-development/releases/tag/hw15) |
| 16 | Підготовка файлів для виробництва | [README](homework_16/README.md) | [`motor-drive-controller.kicad_pcb`](../motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb), [`tools/kicad-outputs.sh`](../tools/kicad-outputs.sh) (`make fab`) | [hw16](https://github.com/anhro/hardware-development/releases/tag/hw16) |
| 17 | Основи 3D-моделювання | [README](homework_17/README.md) | Fusion 360: [`hardware/fusion/`](../motor-drive-controller/hardware/fusion/) (`.f3z`, `.step`, `.stl`) | [hw17](https://github.com/anhro/hardware-development/releases/tag/hw17) |

**Здача:** Release `hwNN` — зафіксований стан на момент здачі з готовими файлами
(звіт `.docx`, схема PDF, BOM); PR — завдання на перевірці. Після прийняття PR
зливається в `master` і позначається тегом `hwNN` (див. [`docs/workflow.md`](../docs/workflow.md)).

ДЗ 1–7 перенесені з `.docx` (pandoc) без змін змісту. Починаючи з ДЗ 6 схеми
живуть у проєкті [`motor-drive-controller`](../motor-drive-controller/).
Починаючи з ДЗ 8 кожне завдання здається через Pull Request; у папці завдання,
крім звіту, лежать опис PR (`pull-request.md`) і перевірка за чеклістом
(`checklist.md`).

Новий звіт: `cp -r assignments/TEMPLATE assignments/homework_NN`,
`.docx` для сайту: `make report HW=NN`.
