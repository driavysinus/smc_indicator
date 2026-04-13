# Модуль 11 — Info Table

Ссылка: §9.4.

## Цель
Табличка в углу графика с текущим состоянием SMC.

## Inputs
- `table_show` (bool, true)
- `table_position` (enum: top_right/top_left/bottom_right/bottom_left, default top_right)
- `table_text_size` (enum: tiny/small/normal, default small)

## Содержимое (строки)
| Строка            | Значение                                        |
|-------------------|-------------------------------------------------|
| Trend             | up / down / none (из модуля 01)                 |
| Last BOS          | up / down + bars ago                            |
| Active FVG        | `bull: N  bear: M`                              |
| Active OB         | `bull: N  bear: M`                              |
| Active Breaker    | `bull: N  bear: M`                              |
| Nearest zone ↑    | тип + цена (ближайшая зона выше `close`)        |
| Nearest zone ↓    | тип + цена (ближайшая зона ниже `close`)        |

## Реализация
- `var table tbl = table.new(position, columns=2, rows=7, border_width=1)`.
- Обновление только на `barstate.islast` — не трогать на каждом баре.
- Цвет строки Trend: зелёный/красный/серый.
- "Nearest zone" — проход по объединению `fvgs + obs + brks`, фильтр по `status=active`, min/max расстояние до `close`.

## Критерии приёмки
- [ ] Таблица создаётся один раз, обновляется только на последнем баре.
- [ ] При `table_show=false` таблица удаляется (`table.delete`).
- [ ] "Nearest zone" корректно считает тип и границу.

## Тест-кейсы
1. Нет активных зон → строки показывают `-`.
2. Trend=up, last BOS 12 баров назад → отображается "up | BOS ↑ 12b".
