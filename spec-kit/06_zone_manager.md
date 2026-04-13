# Модуль 06 — Zone Manager

## Цель
Единый слой управления жизненным циклом зон (FVG/OB/Breaker): создание, продление, смена статуса, удаление, лимиты.

## API
```
f_zone_create(kind, side, top, bot, start_bar) -> Zone
f_zone_extend(z)                // right = bar_index
f_zone_set_status(z, status)    // меняет стиль графики
f_zone_delete(z)                // .delete() для box/line/label
f_zones_enforce_limit(arr, max) // удаляет старейшие при переполнении
f_zones_tick(arr)               // вызывается на каждом баре: продлевает активные, проверяет break
```

## Состояния (единый FSM)
```
active → tested → mitigated/broken → (delete | grey)
```
- `active`: цена ни разу не касалась зоны.
- `tested`: первое касание.
- `mitigated` (для FVG): заполнение 100%.
- `broken` (для OB/Breaker): закрытие за границей.

## Правила стилизации по статусу
| Статус     | Заливка  | Граница  |
|------------|----------|----------|
| active     | bg alpha | solid    |
| tested     | bg alpha | dashed   |
| mitigated  | серая    | dotted   |
| broken     | удалить или серая (по настройке `*_hide_broken`) |

## Ограничения Pine
- `max_boxes_count=500`, `max_lines_count=500`, `max_labels_count=500` (объявлены в модуле 00).
- Per-type лимиты (`fvg_max_boxes`, `ob_max_boxes`, `brk_max_boxes`) обеспечивают запас.

## Критерии приёмки
- [ ] Все графические объекты удаляются вместе с Zone (нет утечек `box.all`).
- [ ] `f_zones_tick` идемпотентен (повторный вызов не меняет состояние).
- [ ] Модули 03/04/05 используют **только** API Zone Manager'а, прямых `box.new` у них нет.

## Тест-кейсы
1. Создать 15 FVG при лимите 10 → в массиве ровно 10, `array.size(box.all)` стабилизировалась.
2. Zone active → tested: border сменился на dashed.
3. f_zone_delete после удаления — повторный вызов не падает (idempotent guard).
