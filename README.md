# SNOWKITE 3D

Браузерная 3D-игра про сноукайтинг на реальном склоне горы Титлис (Швейцария).

**[Играть](https://chechiq.github.io/snowkite-3d-play/)**

## Управление

По умолчанию включён «Реализм». Для долгих полётов выбери «Аркаду» в настройках (Tab). Браузер запомнит выбор.

| Клавиша | Действие |
| :--- | :--- |
| Мышь | Вести кайт |
| Колёсико / Shift | Настроить тягу / притянуть планку |
| A / D | Поставить доску на кант |
| W / S | Сгруппироваться / сделать зарезку |
| C | Тормозить боком на скорости выше 15 км/ч. A и D выбирают сторону |
| Space | Короткое нажатие для подскока, удержание для заряда. На кромке кикера срабатывает Perfect Pop |
| V | Переключить камеру по кругу — Монопод, Обзор, Первое лицо, Кайт-дрон |
| B / M | Следующий трек / включить или выключить звук |
| G | Показать или скрыть призрак |
| H / U | Подсказки / весь интерфейс |
| T | Поставить или переставить маркер на склоне |
| R | Повторить заезд. С маркером: нажать — вернуться к нему, удержать — снять его и начать с вершины |
| K / J | Хаб и споты / участвовать в гонке |
| Enter | Чат комнаты: открыть строку, ещё раз — отправить. Esc закрывает |
| Backspace | Пропустить обучение |
| Tab / Esc | Настройки / пауза |

Можно играть на геймпаде Xbox или PlayStation: правый стик ведёт кайт, левый управляет доской, прыжок на A / ✕. Все кнопки показаны в паузе.

## Общий хаб и стиль

На склоне видно других игроков, которые сейчас в игре. Без сети заезд идёт в одиночку. Отключить хаб или скрыть чужие принты можно в «Стиле».

«Стиль» открывается из меню и паузы. Там меняются цвета кайта, куртки и штанов, а на купол можно нарисовать принт или загрузить картинку. Принт видят все в хабе. Имя задаётся там же или на стартовом экране.

Чат видят все, кто сейчас в комнате. Когда она пустеет, история стирается. Скрыть его можно в «Стиле».

Панель «Хаб» (K) показывает игроков комнаты, лидеров спотов и ближайшую гонку. Кнопка «К игроку» ставит на склон чуть выше него. Заезд с маркера или рядом с игроком в рекорды не идёт.

- **Споты:** Арка, Хижина, Канатка, Скальная стена, Карнизы. Лучшая посадка в зоне делает лидером, пока в комнате кто-то есть. Считаются и прыжки с маркера.
- **Гэпы:** Arch Thread, Roof Drop, Gondola Clear, Cliff Skim.
- **Гонки:** каждые 3,5 минуты, если в комнате хотя бы двое. Отсчёт 15 секунд, общий старт на синей или красной, на заезд 4 минуты 20 секунд.

## Трюки

| Где | Управление | Трюк |
| :--- | :--- | :--- |
| Снег | Q или E, нажать / удержать | Revert 180 / Butter Spin |
| Снег | ЛКМ + W / S | Nose Press / Tail Press. Добавь Q или E для Butter 360. Прыжок из него даёт +20% закрутки |
| Снег | ЛКМ + A или D выше 45 км/ч | Hand-Drag |
| Воздух | A и D / W и S / Q и E | Спин / сальто / бочка. Комбинируй для Rodeo, Misty, Корка и Арабки |
| Воздух | ЛКМ + W / A или без направления / S / D | Nosebone / Method / Stalefish / Japan. Дожми за 0,4 с для Tweaked (+40%) |
| Воздух | ЛКМ + Q или E | Shifty (+20%) |
| Выше 3 м | Удерживая ЛКМ, заново нажми Space | Board-Off. Верни доску до посадки. Late Catch за 0,08–0,35 с до снега даёт +300 |
| Выше 3,5 м, кайт выше 50° | Заново нажми Space без ЛКМ | Deadman. Оставь время на выход из трюка |
| Воздух | ПКМ | Кайт-луп, выше 12 м Megaloop, на снижении Heli-Loop для мягкой посадки |

Чистая посадка Stomp даёт +25% и 3 секунды на продолжение связки.

## Материалы и лицензии

- **Рельеф горы Titlis:** Federal Office of Topography swisstopo (©swisstopo), набор данных [swissALTI3D](https://www.swisstopo.admin.ch/en/height-model-swissalti3d) (Open Government Data).
- **Небо (HDRI) и фотоскан валуна:** [Poly Haven](https://polyhaven.com) (CC0 1.0).
- **PBR-текстуры снега и скал:** [ambientCG](https://ambientcg.com) (CC0 1.0).
- **Модель райдера (доработана):** [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) (MIT License, © 2020 Microsoft).
- **Шрифт:** [IBM Plex Sans](https://github.com/IBM/plex) (SIL OFL 1.1, © 2019 IBM Corp.).
- **3D-графика:** [Three.js](https://threejs.org/) (MIT).

<details>
<summary>Microsoft Rocketbox, IBM Plex Sans и Three.js — тексты лицензий</summary>

MIT License

Copyright (c) 2020 Microsoft

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

Copyright 2019 IBM Corp. All rights reserved. IBMPlexSans-Italic[wdth,wght].ttf: Copyright 2019 IBM Corp. All rights reserved.

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.

---

The MIT License

Copyright © 2010-2026 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

</details>
