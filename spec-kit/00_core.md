# Модуль 00 — Core / Каркас

## Цель
Создать базу индикатора: декларация, глобальные типы, константы, утилиты, общие массивы зон. Всё остальное импортируется в этот скелет.

## Задачи
1. `//@version=5` + `indicator("SMC Pro", overlay=true, max_boxes_count=500, max_lines_count=500, max_labels_count=500)`.
2. Определить user-defined types (UDT) — единый контракт для всех модулей:
   ```pine
   type Zone
       int    id
       string kind          // "FVG" | "OB" | "BRK"
       string side          // "bull" | "bear"
       float  top
       float  bot
       int    start_bar
       int    end_bar
       string status        // "active" | "tested" | "mitigated" | "broken"
       box    bx
       line   mid
       label  lbl
   type Swing
       int   bar
       float price
       bool  is_high        // true=SH, false=SL
       string label         // "HH"|"HL"|"LH"|"LL"
   ```
3. Глобальные массивы: `var array<Zone> fvgs`, `obs`, `brks`; `var array<Swing> swings`.
4. Утилиты:
   - `f_mid(top, bot) => (top+bot)/2`
   - `f_new_id()` — инкремент счётчика
   - `f_push_limited(arr, item, max)` — push с удалением head при переполнении (и `.delete()` графических объектов)
   - `f_in_zone(price, z)` — цена внутри зоны
   - `f_body_engulf(i1, i2)` — поглощение тел

## Входы / Выходы
- **Inputs:** нет (все inputs — в модуле 09).
- **Exports:** типы + массивы + утилиты, доступные всем модулям через единый файл.

## Критерии приёмки
- [ ] Компилируется пустым (без plot/box).
- [ ] `max_*_count` выставлены.
- [ ] UDT и массивы объявлены `var`.
- [ ] Утилиты покрыты ручным тестом: push сверх лимита удаляет старейшую зону **и** связанные `box/line/label`.

## Тест-кейсы
1. Добавить 11 фейковых зон при `max=10` → в массиве 10, `box.all` не растёт бесконечно.
2. `f_in_zone` для price == top и price == bot → `true`.
