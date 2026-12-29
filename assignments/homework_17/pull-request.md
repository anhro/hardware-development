## Завдання

Основи 3D-моделювання:
- експортувати модель друкованої плати з KiCad;
- імпортувати модель плати у FreeCAD або Fusion 360;
- розробити 3D-модель корпусу з урахуванням габаритів плати, розташування компонентів, роз'ємів і монтажних отворів.

**Звіт по 17 домашньому завданню:** [`assignments/homework_17/README.md`](../blob/hw17/assignments/homework_17/README.md).

## Що зроблено

Для плати `motor-drive-controller` (70 × 113 × 1.6 мм) у Fusion 360 змодельовано корпус
із двох кришок. Плата кріпиться саморізами M3 через 4 монтажні отвори.

![Верхня кришка](../blob/hw17/assignments/homework_17/images/Top_Case.png?raw=true)

**1. Експорт плати з KiCad.** 3D-модель плати з усіма компонентами експортовано в STEP:
`kicad-cli pcb export step`. Моделі є для всіх компонентів. STEP плати в git не
зберігається, бо відтворюється цією командою.

**2. Імпорт у Fusion 360.** За STEP плати знято вихідні дані для корпусу: контур,
координати монтажних отворів, висоти компонентів, положення роз'ємів і кнопки скидання.

**3. Корпус.**

| Деталь | Габарити, мм | Елементи |
|--------|--------------|----------|
| Нижня кришка (`Bottom_Case`) | 77 × 120 × 5 | 4 стійки під монтажні отвори, буртик по периметру для фіксації верхньої кришки |
| Верхня кришка (`Top_Case`) | 77 × 120 × 16.7 | вирізи в торці під роз'єми, отвір до кнопки скидання, 4 отвори під саморізи M3 |

Кришки змодельовано окремими дизайнами й зібрано з платою в головному дизайні
`Enclosure_Project`.

**4. Перевірка.** Розрізи збірки через монтажні отвори, кнопку скидання й роз'єм.

![Розріз через монтажні отвори](../blob/hw17/assignments/homework_17/images/Enclosure_Project_Section_Mounting_Holes.png?raw=true)

![Розріз через кнопку скидання](../blob/hw17/assignments/homework_17/images/Enclosure_Project_Section_Reset_Button.png?raw=true)

## Де дивитися

- **Звіт:** [`assignments/homework_17/README.md`](../blob/hw17/assignments/homework_17/README.md)
- **Вихідник Fusion 360:** [`Enclosure_Project.f3z`](../blob/hw17/motor-drive-controller/hardware/fusion/Enclosure_Project.f3z): головна збірка з усіма підключеними дизайнами
- **Збірка для будь-якого CAD:** [`Enclosure_Project.step`](../blob/hw17/motor-drive-controller/hardware/fusion/Enclosure_Project.step)
- **Кришки для 3D-друку:** [`Bottom_Case.stl`](../blob/hw17/motor-drive-controller/hardware/fusion/Bottom_Case.stl), [`Top_Case.stl`](../blob/hw17/motor-drive-controller/hardware/fusion/Top_Case.stl). GitHub показує STL в інтерактивному 3D-переглядачі.
- **Плата:** [`motor-drive-controller.kicad_pcb`](../blob/hw17/motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb)
- **Звіт `.docx`, схема PDF, BOM:** вкладка **Checks → CI → Artifacts**.

Локально:
- `kicad-cli pcb export step --subst-models -o motor-drive-controller.step motor-drive-controller/hardware/kicad/motor-drive-controller.kicad_pcb` — STEP плати;
- `make report HW=17` — звіт у `.docx`.

## Відкриті питання

- Посадку кришок, вирізи під роз'єми і доступ до кнопки треба перевірити на надрукованому прототипі.

## Чекліст

**Звіт**
- [x] Звіт у Markdown, зображення в `images/`
- [x] Документація проєкту оновлена: індекс ДЗ, структура репозиторію

**Завдання**
- [x] Модель плати експортовано з KiCad у STEP
- [x] Модель імпортовано у Fusion 360
- [x] Корпус враховує габарити плати, компоненти, роз'єми й монтажні отвори
- [x] Розрізи збірки: монтажні отвори, кнопка скидання, роз'єм

**Репозиторій**
- [x] Вихідник `.f3z`, збірка `.step`, кришки `.stl` у `hardware/fusion/`
- [x] STEP плати не комітиться, бо генерується (`.gitignore`)
- [x] `.f3d`, `.f3z`, `.stl` позначено як binary в `.gitattributes`
