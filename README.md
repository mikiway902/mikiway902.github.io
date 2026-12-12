# Михаил Сладков

**Газотурбинные двигатели и инженерные расчёты на Python**

Учусь на 5-м курсе МГТУ им. Н. Э. Баумана. Рассчитываю проточную часть компрессоров и турбин, строю модели деталей в CAD и провожу расчёты в ANSYS Workbench. На Python автоматизирую подбор параметров и проверку расчётных таблиц.

[GitHub](https://github.com/mikiway902) · [mikhail9022@yandex.ru](mailto:mikhail9022@yandex.ru) · [+7 993 902-73-30](tel:+79939027330)

## Курсовые проекты

### [Осевой компрессор газотурбинной установки](https://github.com/mikiway902/Compressors_Kurs_Final)

Подобрал параметры первой ступени, рассчитал течение по средней линии тока и построил профили лопаток в трёх сечениях. При расходе воздуха 58,7 кг/с и частоте 8 600 об/мин расчётная степень повышения давления составила **18,06**. Отклонение от задания — 0,76 %.

[![Рост полного давления и удельная работа 13 ступеней компрессора](https://raw.githubusercontent.com/mikiway902/CompressorStageDB/main/results/stages.png)](https://github.com/mikiway902/CompressorStageDB)

[Проверка расчёта в SQLite](https://github.com/mikiway902/CompressorStageDB) · Наибольшая удельная работа приходится на 11-ю ступень — 37,49 кДж/кг.

### [Двухступенчатая турбина](https://github.com/mikiway902/Turbinis-Curs)

Для турбовального двигателя с целевой мощностью **110 кВт** рассчитал две ступени турбины, построил профили лопаток и проверил прочность. Опубликовал расчётный ноутбук, ведомости и чертежи в форматах DXF и PDF.

[![Три сечения рабочей лопатки второй ступени в одном масштабе](https://raw.githubusercontent.com/mikiway902/BladeSectionLab/main/results/sections.png)](https://github.com/mikiway902/BladeSectionLab)

[Геометрия сечений в Python](https://github.com/mikiway902/BladeSectionLab) · От втулки к периферии площадь пера меняется с 40,76 до 20,38 мм². Пунктиром показаны главные оси инерции.

## Газовая динамика

- [Истечение воздуха из бака](https://github.com/mikiway902/TankPressureCalc) — изменение давления, массового расхода и скорости бака во времени. Python, NumPy и Matplotlib.
- [Приведённая плотность потока массы](https://github.com/mikiway902/PyFlowDensityCalc) — вычисление функции q(λ) для разных показателей адиабаты. Тензорные операции PyTorch, графики и экспорт в Excel.

## Образование и навыки

**МГТУ им. Н. Э. Баумана** · Москва, 2022–2028  
Факультет «Энергетическое машиностроение», специальность 24.05.02 «Проектирование авиационных и ракетных двигателей».

- **CAD** — КОМПАС-3D, T-FLEX CAD, Autodesk Inventor, Siemens NX.
- **CAE** — ANSYS Workbench, включая Static Structural, Modal, Thermal и Fluent.
- **Расчёты** — PTC Mathcad, MATLAB, Excel.
- **Программирование** — Python, SQL, SQLite, NumPy, SciPy, pandas, Matplotlib, openpyxl, PyTorch, scikit-learn.
- **Языки** — русский родной, английский B2.
