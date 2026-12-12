---
title: Михаил Сладков — инженерные расчёты и газотурбинные двигатели
lang: ru
description: Проектирование компрессоров и турбин, газовая динамика и автоматизация расчётов на Python. Портфолио студента МГТУ им. Н. Э. Баумана.
---

<style>
body { background:#fff; border-top:5px solid #007779; }
.markdown-body.container-lg { max-width:860px; line-height:1.67; color:#203d54; font-size:17px; }
.markdown-body > h1:first-child:has(a[href="https://mikiway902.github.io/"]) { display:none; }
.markdown-body > h1 { font-size:clamp(2rem,6.8vw,3.8rem); padding:0; line-height:1.09; margin:0 0 16px; border:0; letter-spacing:-.04em; color:#132e47; }
.markdown-body > h1 + p { color:#007779; font-size:clamp(1.05rem,3vw,1.35rem); line-height:1.4; }
.markdown-body h2 { color:#49677a; margin:44px 0 20px; padding-top:20px; border:0; border-top:1px solid #cedce4; font-size:14px; letter-spacing:.12em; text-transform:uppercase; }
.markdown-body h3 { margin:30px 0 10px; font-size:clamp(1.24rem,4vw,1.6rem); letter-spacing:-.02em; }
.markdown-body a { color:#006d71; text-decoration:underline; text-underline-offset:.18em; text-decoration-color:#9bc9c9; }
.markdown-body a:hover, .markdown-body a:focus-visible { color:#ac3e14; }
.markdown-body img { display:block; width:100%; margin:20px 0 8px; }
.markdown-body p:has(img) + p { font-size:.94rem; color:#415d72; line-height:1.5; margin-bottom:34px; }
.markdown-body li { margin-bottom:8px; }
@media (max-width:560px) { .markdown-body.container-lg { font-size:16px; } .markdown-body > p:nth-of-type(3) a { display:inline-block; } }
@media print { .markdown-body img { max-width:73%; } .markdown-body h2, .markdown-body h3 { break-after:avoid; } }
</style>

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
